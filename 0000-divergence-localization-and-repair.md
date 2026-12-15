---
layout: default
title: State Divergence Localization and Repair
nav_order: 3
---

- Feature Name: divergence_localization_and_repair
- Start Date: 2026-11-01
- RFC PR:
- Chaguar Component: committer (database CLI, snapshot hasher, sidecar, validator-committer), common
- Chaguar Issue:

> Draft proposal. The RFC number and submission links are unassigned. Items marked
> **To investigate** or **To evaluate** need a check or a measurement before the design is final.

# Summary
[summary]: #summary

[RFC 0004 (Database Snapshot and Checkpoint)](https://github.com/Chaguar/rfcs/blob/9422cd137f3366d1510936a34b4ca6285bf54adc/0004-database-snapshot-and-checkpoint.md)
halts a committer whose state hash does not match the checkpoint the organizations attested to. It
leaves finding where the states differ, and repairing them, as future work. State Divergence
Localization and Repair (SDLR) defines both:

1. **Bucketed state digests.** The snapshot hasher stores a digest per table and per *bucket*, the
   rows whose keys share their first K bits (alternatives: [Merkle trees, positional or `H(key)`
   buckets](#hash-structure)), and derives the root from them at no measurable cost (alternative:
   [keep the root byte-identical](#root-encoding)). Buckets also let one table be hashed in
   parallel. The snapshot transaction carries K
   (alternatives: [K fixed, or K in the channel config](#source-of-k)).
2. **Offline compare and report.** A healthy organization sends its digests, the halted one asks for
   the differing buckets, and receives only their rows (alternative: [a committer
   API](#how-organizations-exchange-data)). The report names the transactions that wrote each
   differing key.
3. **Minimal repair.** Patch replaces only the differing buckets of the diverging clone, makes it
   the live database and continues from the snapshot. No full database is loaded or transferred
   (alternatives: [re-bootstrap, rollback, copying the clone](#repair-method)).

# Motivation
[motivation]: #motivation

When a checkpoint's hash differs from the local one, the validator-committer (VC) records both
hashes and the sidecar stops taking blocks. The operator then has two differing 32-byte hashes and
nothing else:

- **Finding what differs** means dumping and comparing two full state databases. The cost grows
  with the database, not with the divergence: at 100,000 transactions per second, `tx_status` alone
  gains 8.6 billion rows a day.
- **Fixing it** has no tool. `committer db clone` lists and deletes clones. RFC 0004 leaves
  rolling back to an earlier clone as future work, and the committer has no block-store rollback
  command. The [Snapshot Bootstrap RFC](https://github.com/Chaguar/rfcs/pull/12) can rebuild a
  committer from a healthy organization's archive, but that moves and loads the full database.

SDLR finds the differing rows by exchanging megabytes, starts the root-cause analysis from a block
number and a transaction ID, and repairs by writing only the differing buckets: no full
re-bootstrap, and no re-processing of a snapshot interval after a rollback.

# Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

## New concepts

- **Bucket.** The rows of a table whose keys start with the same K bits: a contiguous key range,
  with a SHA-256 digest of its rows (alternatives: [Merkle trees, positional or `H(key)`
  buckets](#hash-structure)). Every table gets 2^K buckets; `tx_status` reads 2K bits to get them
  (see [Key distribution](#key-distribution); alternative: [store TX IDs as
  binary](#stored-form-of-tx-ids)).
- **Bucket bits (K).** Carried by the snapshot transaction, so every organization uses the same
  value, and a network can raise it as its tables grow
  (alternatives: [K fixed, or K in the channel config](#source-of-k)).
- **Snapshot digests.** The root, table and non-empty bucket digests of one snapshot, with its block
  number, K and a format version. Stored in the state database; about 2.3 MB per table at K = 16
  (alternative: [recompute them at compare time](#when-digests-are-computed)).
- **Digest file.** Snapshot digests exported for another organization. A transfer format only
  (alternative: [a committer API](#how-organizations-exchange-data)).
- **Diverging clone.** The clone whose hash did not match the checkpoint.

## Taking a snapshot

As in RFC 0004, except that the snapshot transaction carries K
(alternatives: [K fixed, or K in the channel config](#source-of-k)):

```go
tx := &applicationpb.Tx{
    Namespaces: []*applicationpb.TxNamespace{{
        NsId: committerpb.SnapshotNamespaceID, // "_snapshot"
        ReadWrites: []*applicationpb.ReadWrite{{
            Key:     []byte(committerpb.BucketBitsKey), // "bucket-bits"
            Version: nil,          // nil, as for a checkpoint
            Value:   []byte{16},   // K = 16, i.e. 65,536 buckets per table
        }},
    }},
    // Endorsements satisfying SnapshotEndorsement.
}
```

## When a checkpoint halts the committer

The sidecar stops taking blocks and logs an error such as this one (IDs and hashes shortened):

```
Halting block intake: checkpoint TX [3f9a…] for snapshot block [120000] diverged:
local snapshot hash 7c21… for block 120000 does not match the checkpoint hash 0b4e…
```

**Org A** is the halted organization. **Org B** is one that committed the checkpoint; its committer
keeps running, and its commands read its clone and stored digests, not its live state. The
organizations exchange files (alternative: [a committer API](#how-organizations-exchange-data)).

1. **Org A: find a peer.** Contact an organization that committed the checkpoint.
2. **Org B: export digests** of its clone for the snapshot block:

   ```
   $ committer db divergence export-digests --config vc.yaml --name snapshot_120000 \
       --out digests-120000-orgB.bin
   ```

3. **B → A: the digest file.** Root, table and bucket digests; about 2 MB per table at K = 16.
4. **Org A: compare.** The command takes only the peer's file; the local digests come from the
   state database:

   ```
   $ committer db divergence compare --config vc.yaml --peer digests-120000-orgB.bin
   snapshot block 120000, K=16, format v1
   checkpoint 0b4e…   peer root 0b4e…   local root 7c21…
   tables    41 match, 2 differ
     tx_status     3 of 65,536 buckets differ: 0x3a41 0x9c02 0xe117
     ns_token      1 of 65,536 buckets differ: 0x0f20
   wrote bucket request: request-120000.json (4 buckets)
   ```

   A peer whose root differs from the checkpoint diverged too, possibly the same way, since every
   organization runs the same committer code. Compare says so; pick another peer.
5. **A → B: the bucket request.** The snapshot block and the differing bucket ids per table.
6. **Org B: export the requested rows** from its clone:

   ```
   $ committer db divergence export-rows --config vc.yaml --name snapshot_120000 \
       --request request-120000.json --out rows-120000-orgB.bin
   ```

7. **B → A: the rows file.** Every row of the requested buckets.
8. **Org A: write the report:**

   ```
   $ committer db divergence report --config vc.yaml --name snapshot_120000 \
       --peer-rows rows-120000-orgB.bin --ledger /var/hyperledger/ledger --out divergence-120000/

   tx_status  tx 5be1…  local: COMMITTED @ block 119873 tx 4
                        peer:  ABORTED_MVCC_CONFLICT @ block 119873 tx 4
   ns_token   key "acct/7741"  local: value 0x2d… version 12
                               peer:  value 0x91… version 11
              last written by tx 5be1… @ block 119873 tx 4
   ```

   Both differences point at one transaction the organizations disagreed on. Root-cause analysis
   starts there.
9. **Org A: fix the root cause, then repair:**

   ```
   $ committer db divergence repair patch --config vc.yaml --name snapshot_120000 \
       --peer-rows rows-120000-orgB.bin
   checked: root 0b4e… matches the checkpoint hash for block 120000
   replaced 4 buckets (2 tables, 9 rows) in snapshot_120000
   promoted snapshot_120000 to the state database (previous one kept as committer_diverged)
   block store rolled back to block 119872; resume from block 120000
   ```

Org A sends Org B only bucket ids. Org B never needs Org A's digests or rows.

## Repair options

| option       | defined by             | live state from                   | before resuming                            | continues from              | full-rehash stalls | moved between organizations        |
|--------------|------------------------|-----------------------------------|--------------------------------------------|-----------------------------|--------------------|------------------------------------|
| patch        | SDLR                   | the diverging clone               | replace the differing buckets, check       | the snapshot block          | one                | digests, rows of differing buckets |
| rollback     | SDLR                   | the previous `CHECKPOINTED` clone | none                                       | the previous snapshot block | two                | nothing                            |
| re-bootstrap | Snapshot Bootstrap RFC | a peer's archive of the snapshot  | export, transfer, import the full database | the snapshot block          | one                | the full database                  |

- **A repair proves nothing by itself.** The committer continues from the repaired state's
  snapshot block, recreates that snapshot's hash, and the checkpoint transaction in the following
  blocks verifies it. A wrong repair halts again on the same checkpoint and can be repaired again.
- **Patch checks before it writes.** It re-folds the root from the peer's rows and the stored
  digests, and refuses unless the root equals the checkpoint hash, so wrong rows fail before
  anything changes.
- Patch and rollback run offline, with the committer stopped, and can be re-run if interrupted.
- **Patch is the default** (alternatives: [re-bootstrap, rollback, copying the
  clone](#repair-method)). Rollback needs no peer but re-processes a full snapshot interval.
  Re-bootstrap is the fallback when no local clone can be used: it moves and loads the full
  database, and starts a fresh block store.

## Security and administration impact

- Digest files reveal only hashes. Exported rows reveal state only for the differing buckets, which
  the peer already holds, except a corrupted value, which the peer has never seen. Organizations
  choose the channel (alternative: [a committer API](#how-organizations-exchange-data)).
- A repair needs database administrator credentials, not channel credentials.

# Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

## Bucketed digest scheme

Today the hasher scans each hashed table in primary-key order and folds every row into one SHA-256;
only the root is stored. The hashed set is every `ns_<id>` registered in `ns__meta`, plus
`ns__config`, `ns__meta`, `tx_status` and `ns__checkpoint`. `metadata` and `ns__snapshot` are
local and excluded. SDLR keeps the row encoding and the table combine, and adds the bucket level
(alternatives: [Merkle trees, positional or `H(key)` buckets](#hash-structure)):

```
row        = len(key) ‖ key ‖ len(value) ‖ value [‖ version]   (8-byte lengths; version on ns tables)
K_t        = 2K for tx_status, K for every other table   (2^K buckets either way)
bucket(k)  = the first ⌈K_t/8⌉ bytes of key k, bits past K_t cleared; a short key is zero-padded
digest(b)  = SHA256( row₀ ‖ row₁ ‖ … )   over the rows of bucket b, in primary-key order
table      = SHA256( Σ_{b non-empty, ascending}  b ‖ digest(b) )
root       = SHA256( Σ_tables  len(name) ‖ name ‖ len(table) ‖ table )   (unchanged combine)
```

- Each row is folded once. One bucket fold is live at a time, and the only extra work is one
  finalization per non-empty bucket.
- The bucket never decreases in primary-key order, so each bucket is a contiguous range.
- The bucket id is the key's own prefix, so the encoding puts no bound on K, and the endorsers can
  raise it as tables grow.
- The digests depend only on content, K and the format version, not on page size, worker count,
  table completion order or node count.
- **One table can be hashed in parallel.** Today a table's digest is one SHA-256 chain over all its
  rows, so the hasher gives each table one worker, and the largest table, usually `tx_status`,
  bounds the snapshot's hash time (`service/snapshothasher/hasher.go:51`). Bucket digests are
  independent: several workers can each scan a contiguous range of one table's buckets, and the
  table digest folds their results in bucket order. In memory, 32 workers hash one table 8 to 9
  times as fast as today's chain (measured below).

**CPU cost of hashing one table, measured in memory.** 8,000,000 synthetic rows (32-byte keys,
40-byte values) are hashed with SHA-256 on an Intel Xeon (Cascadelake) host with 16 cores and 32
hardware threads. There are no database reads, so the figures isolate hashing from page I/O.
Throughput is rows hashed per second of wall time; "speed" is today's wall time divided by the
scheme's, in the same run.

| scheme                                               | workers | M rows/s  | speed vs today | digests stored per table |
|------------------------------------------------------|---------|-----------|----------------|--------------------------|
| today: one SHA-256 chain per table                   | 1       | 2.9–3.1   | 1×             | none                     |
| **bucketed: root derived from bucket digests**       | 1       | 2.9       | 0.93–1.01×     | 2 MB                     |
|                                                      | 4       | 9.7–10.4  | 3.3–3.6×       |                          |
|                                                      | 8       | 15.0–17.4 | 5.1–6.0×       |                          |
|                                                      | 16      | 19.2–20.1 | 6.4–6.9×       |                          |
|                                                      | 32      | 24.9–26.8 | 8.2–9.1×       |                          |
| root kept byte-identical, second fold per bucket     | 1       | 1.5       | 0.48×          | 128 KB (4,096 buckets)   |
| per-row binary Merkle tree                           | 1       | 0.8       | 0.26×          | 64 B per row             |

- Today's chain cannot be split, so it has one worker. Each bucketed figure spans three runs at
  K = 16; the table digest was the same for every worker count.
- Scaling flattens past 8 workers: the host has 16 cores on two sockets, and 32 workers share
  hyperthreads. Today's hasher already hashes tables in parallel, so the gain is for a table that
  dominates the hash time, such as `tx_status`.
- The last two rows are one earlier single-worker run at 4,096 buckets. The second fold hashes
  every row twice and the Merkle tree hashes every row and inner node, so neither cost depends on
  the bucket count.
- **To evaluate:** on a database each worker also reads its pages, so the elapsed gain depends on
  the database's read throughput.

No system is deployed yet, so the root encoding can change now (alternative: [keep the root
byte-identical](#root-encoding)). **To evaluate:** the hashing share on a cluster, estimated at
10–50% of the elapsed time for page latencies of 3 to 0.3 ms.

### Where K comes from

- The snapshot transaction carries K (alternatives: [K fixed, or K in the channel
  config](#source-of-k)) as its single read-write, with key `bucket-bits`, a one-byte
  value and a nil version: the shape `_checkpoint` already requires. The key is a `committerpb`
  constant, `BucketBitsKey`, beside `SnapshotNamespaceID`. The `_snapshot` form check,
  marker-only today, changes to require it.
- The read-write is never applied. The VC's preparer replaces the `_snapshot` namespace with the
  record it creates and copies K into a new record field; the clone step, which rebuilds the
  record, carries K forward.
- K is ordered and endorsed: `SnapshotEndorsement` covers the namespace's read-writes. The
  coordinator's dependency on the key costs nothing, since the sidecar already drains around each
  snapshot transaction.
- The form check requires only K > 2; there is no range (alternatives: [a range in the channel
  config or in node configuration](#source-of-k)). The admins who endorse the snapshot
  transaction choose K, and `SnapshotEndorsement` enforces their choice. The one-byte value caps K
  at 255. The submitter proposes K from its own row-count estimate.

### Key distribution

- **`tx_status`** keys are TX IDs stored as text: the 64-character lowercase hex of
  SHA-256(nonce ‖ creator). Each byte is one of 16 characters and carries 4 bits, so K bits of
  key reach only 2^(K/2) buckets. Reading 2K bits restores 2^K. With K = 16, two million IDs fill
  256 of the 65,536 buckets at K bits, and all of them at 2K bits, at most 57 rows each
  (measured). An alternative exists: the committer could [store TX IDs as
  binary](#stored-form-of-tx-ids), and `tx_status` would then read K bits like every other table.
- **This relies on the orderer.** Its request filter rejects any TX ID that is not exactly that
  hex
  ([sigfilter.go](https://github.com/Chaguar/orderer/blob/93bb65296431dfbc8f48b32f328e5e2329ef8b9d/common/requestfilter/sigfilter.go#L146-L153),
  [proputils.go](https://github.com/Chaguar/common/blob/8d6cc00f135140a178557b6c87588add20cd2ead/protoutil/proputils.go#L400-L426)),
  but the committer only requires a non-empty ID. An ID in another encoding still hashes
  correctly; it only skews bucket sizes. Raw binary IDs at 2K bits put nearly every row in its
  own bucket (about 36 bytes of digests per TX), and short text IDs crowd a few buckets. The
  hasher cannot decode the hex itself: a decoded prefix no longer follows the stored key order.
  Storing TX IDs as binary would also remove this reliance.
- **User namespaces** keep K bits, and their applications' skew. Skew never affects correctness,
  only the size of a differing bucket (see [Unresolved questions](#unresolved-questions)).

### Storage and lifetime

- The digests are stored as rows of up to 65,536 bucket digests per snapshot and table, about
  2.3 MB each. Each table worker writes its rows when the table finishes. Readers use them only once
  the record is `COMPLETED`, which stays today's small update (alternative: [recompute them at
  compare time](#when-digests-are-computed)).
- They are excluded from the hashed set and deleted with the clone. They are organization-local,
  so the Snapshot Bootstrap RFC's import clears them; the schema names them in its cleanup set.
- **To evaluate:** the write latency of these rows on YugabyteDB.

### Digest file format

```
header   magic "CHSD" ‖ uint16 format_version ‖ uint64 snapshot_block ‖ uint8 K
root     32 bytes
tables   uint32 count, then for each table in combine order:
           len(name) ‖ name ‖ table_digest (32) ‖ uint32 non_empty_buckets
           ‖ { bucket (⌈K_t/8⌉ bytes) ‖ digest (32) } × non_empty_buckets
```

The header makes the file self-describing. Tools refuse another format version, so a future scheme
change fails loudly instead of reading as a divergence.

## Compare protocol

Compare always involves both organizations: a verified checkpoint needs no proof, and a failed one
starts with the operator contacting the other organizations. So SDLR defines no inclusion proofs
(alternatives: [Merkle trees, positional or `H(key)` buckets](#hash-structure)). Each round narrows
the search:

| round | sent                                   | size (1-billion-row table, K = 16) | narrows to             |
|-------|----------------------------------------|------------------------------------|------------------------|
| 0     | root hash                              | already known from the halt        | does the state differ? |
| 1     | B → A: digest file                     | ~2 MB per table                    | the differing buckets  |
| 2     | A → B: bucket request                  | a few bytes per differing bucket   |                        |
| 3     | B → A: rows of the requested buckets   | ~15,000 rows per bucket (~1 MB)    | the differing rows     |

- A sent file holds the sender's data; the receiver's side always comes from its own state
  database. Compare refuses a peer file whose snapshot block, K or format version differs.
- Compare shows the local root, the peer root and the checkpoint hash, which the halt records in
  `SnapshotState.checkpoint_hash` (defined in common, unset today). A peer whose root differs from
  the checkpoint cannot supply rows for a patch.
- Rows are diffed per requested bucket, with one range scan on each side. A table on one side only
  is a difference like any other: compare lists it and requests all its buckets.

## Report

A directory of human-readable files, sorted by the lowest block number involved:

- **`summary.txt`:** which tables match, which differ, and how many buckets differ.
- **`tx_status.txt`:** for each differing transaction, its status and height on each side.
- **`<namespace>.txt`:** for each differing key, the value and version on each side.
- **`writers.txt`:** for each differing key, the transactions that wrote it, from a scan of the
  local block store since the previous verified snapshot. The block store holds each transaction's
  status, so the scan needs no running service.

Write the report before repairing: the repair rolls back the block store the report reads.

## Repair

### The state at the halt

- A clone holds the state just before its snapshot transaction: the regular transactions of the
  snapshot block S, but not the snapshot transaction's status or its `_snapshot` record.
- The state database is ahead of the clone by every block from S to the checkpoint, because intake
  drains only around the snapshot transaction. The last point the checkpoint attests to is S.
- The halted checkpoint is not committed, so the blocks after S deliver it again.

### Procedure

1. **Patch only: check.** Hash the peer's rows per bucket, re-fold the root with the stored digests
   of every other bucket, and refuse unless it equals the checkpoint hash. Refuse a table name that
   fails the namespace-ID rules or is missing from the peer's `ns__meta` rows, since names reach
   DDL. Nothing has changed yet.
2. **Patch only: write.** Replace each differing bucket's key range in the diverging clone with the
   peer's rows. A table only the peer has is created with its namespace functions; one only the
   local side has is dropped.
3. **Promote** (alternative: [copy the clone instead](#repair-method)). Rename the state database
   aside, kept until the checkpoint commits, and rename the clone to the state database's name.
   Rollback promotes the previous `CHECKPOINTED` clone instead, and renames the diverging clone
   aside.
4. **Roll back the block store** to the block before L, the lowest block whose status the patch
   changes, and at most S. Write last-committed as S−1, as the bootstrap import does.
5. **Start the committer.** The sidecar's existing recovery re-appends blocks L to S−1 with their
   repaired statuses, and processing continues from S. The regular transactions of S are
   duplicates, which the VC resolves to their original status.

**Why promotion frees the clone name.** Clones are named `snapshot_<block>`, and the VC reuses a
database that already has the name. Continuing from S processes the snapshot transaction again, so
the VC creates the clone of S. If the old clone still held that name, the VC would rehash it instead
of the repaired state, and the checkpoint would halt again. Promoting or renaming the clone frees
the name.

**To investigate:** on YugabyteDB, renaming a database, and the PITR snapshot schedule that cloning
needs on its source, which a promoted clone does not have.

**A bootstrapped committer** cannot roll its block store back below its bootstrap block S₀. When the
promoted clone is the bootstrap snapshot, the snapshot transaction is processed from the staged
block S₀, as the Snapshot Bootstrap RFC describes; once that block is removed, only patch of a later
snapshot remains.

### The hold

Continuing from S recreates the snapshot, and the checkpoint transaction is held until it is fully
hashed. Patch stalls once, rollback twice. The hold needs a HOLD without a retry limit
([Chaguar/committer#972](https://github.com/Chaguar/committer/pull/972)).

| hashing a 1-billion-row table | page reads per worker               | hashing per worker     | estimated stall |
|-------------------------------|-------------------------------------|------------------------|-----------------|
| today: one worker             | 10⁶ pages × 1–3 ms = 17–50 min      | ~5.5 min at 3 M rows/s | 22–55 min       |
| bucketed: 32 workers          | 31,250 pages × 1–3 ms = 0.5–1.6 min | 37–40 s (measured)     | 1.1–2.2 min     |

A page is 1,000 rows, the default `hash-batch-size`, and each worker reads a page and then hashes
it, as the hasher does today. The hashing figures are the in-memory measurements above. The
32-worker row assumes the database serves 32 readers at the same page latency. **To evaluate:**
both rows on a cluster.

### Constraints

- **Preconditions:** the committer is stopped; the orderers still serve block L; no clone-operation
  reference from the Snapshot Bootstrap RFC holds a clone the repair renames. Otherwise it refuses
  before changing anything. `export-rows` and `report` hold an `EXPORT` reference while they read a
  clone.
- **Re-runnable:** each step checks whether it already ran.

## Clone lifecycle

- A verified clone is a `CHECKPOINTED` one; rollback never promotes an `ABORTED` clone.
- Keep the last `CHECKPOINTED` clone until the next snapshot is checkpointed: rollback needs it.
  Nothing stops `db clone delete` from removing it.
- The diverging clone is protected: the halt leaves its status unchanged, so `db clone delete`
  refuses it.

## Impact per component

- **common:** `committerpb` gains `BucketBitsKey`, and `SnapshotState` gains `bucket_bits` and
  `digest_format_version`. The bucketed scheme and its normative test vectors live here, so tools
  outside the committer can reproduce it.
- **committer:**
  - **Sidecar:** the `_snapshot` form check requires the `bucket-bits` read-write, with K > 2.
  - **VC:** the preparer and the clone step carry K; the halt sets `checkpoint_hash`.
  - **Snapshot hasher:** computes the bucketed scheme, hashes a table's buckets in parallel, and
    stores the digests.
  - **CLI:** a `committer db divergence` group: `export-digests`, `compare`, `export-rows`, `report`
    and `repair {patch,rollback}`. Commands that name a snapshot take the `--tx-id` / `--name`
    selectors of `db clone delete`; `compare` reads it from the peer's file.

# Drawbacks
[drawbacks]: #drawbacks

- **Storage:** about 2.3 MB per table per snapshot at K = 16, doubling with each extra bit.
- **Only as good as the checkpoint.** An aborted snapshot leaves nothing to verify a repair
  against. A checkpoint that matches no organization halts every organization on every restart, and
  neither SDLR nor RFC 0004 gets past it.
- **Every repair waits for a full rehash** before the checkpoint transaction verifies it.
- **Statuses can change after clients received them.** The blocks from L to the halt get their
  repaired statuses; a notification already sent cannot be retracted. The Snapshot Bootstrap RFC
  has the same property before its checkpoint.
- **Patch consumes the diverging clone.** The report and the renamed state database remain as
  evidence.
- **Skewed application keys** make a differing bucket larger to exchange.

# Rationale and alternatives
[alternatives]: #alternatives

## Hash structure

- **A deep Merkle tree or a Merkle-Patricia trie.** Nothing consumes an inclusion proof, and one
  level of buckets already costs only megabytes. A per-row binary Merkle tree measured 3.8× slower
  and stores 64 bytes per row.
- **Leaves indexed by row position.** One missing row, the case SDLR exists to find, shifts every
  later leaf.
- **Buckets by `H(key)`.** Uniform, but a differing bucket is scattered, so rescanning it becomes a
  filtered full scan instead of an index seek.

## Root encoding

- **Keep the root byte-identical.** +110% on hashing, and a patch could no longer check the root
  before writing. No deployed system needs the old encoding.

## Source of K

The root is derived from the bucket digests, so every organization must hash a snapshot with the
same K.

- **K in the snapshot transaction, only K > 2 enforced (chosen).** K travels with the snapshot it
  applies to and is ordered and endorsed under `SnapshotEndorsement`. The admins who endorse it
  know their tables; the endorsement policy, not a range, guards the value. K follows table growth
  with no config change.
- **Fixed in the format.** Nothing to carry or validate. But a bucket grows with its table, and
  changing K changes the root, so every organization must switch at the same block through a new
  format version.
- **K in the channel config.** One network-wide value, set by the channel admins and effective
  from a known block; the config is the source of truth, so no range is needed, and the snapshot
  transaction stays marker-only. But each change of K takes a config update signed by the admins,
  and it needs a new `channelconfig` value type: common rejects a value key it does not know
  ([standardvalues.go](https://github.com/Chaguar/common/blob/8d6cc00f135140a178557b6c87588add20cd2ead/common/channelconfig/standardvalues.go#L62)),
  so every organization must run a version that knows it before a config carries it.
- **K in the snapshot transaction, within a range set in the channel config.** Bounds a careless
  K, but the endorsers already check it, and it needs the same new `channelconfig` value type.
- **A range in node configuration.** Drift between organizations is silent, and different ranges
  fork them: one organization accepts a K that another rejects.

## Stored form of TX IDs

- **Store TX IDs as binary.** The sidecar rejects an ID the orderer would have rejected and decodes
  it once, when it parses the transaction. From there a TX ID is 32 bytes throughout the committer,
  `tx_status` included, so the VC needs no conversion. Every table then reads K bits, bucket sizes
  no longer rest on a check outside the committer, and `tx_status` keys halve.
  - Only the client-facing APIs encode hex again: the query service (`query.proto`) and the
    sidecar's notifications (`notify.proto`, and `TxRef` in `ref.proto`).
  - Internal messages that carry `TxRef` need a `bytes` field, because a proto3 `string` must be
    valid UTF-8.
  - Blocks keep the hex ID, so the block store and block queries are unchanged.

  It is a schema change outside SDLR, possible now because no system is deployed; if it lands,
  `tx_status` drops to K bits.

## When digests are computed

- **Recompute the digests at compare time.** A full scan per side while the committer is halted.

## How organizations exchange data

- **A committer API to fetch the peer's digests.** Needs an authenticated cross-organization
  endpoint on a halted committer; files fit the human step already in the flow.

## Repair method

- **Re-bootstrap from a healthy organization's archive.** Needs no local clone, but moves and loads
  the full database for a divergence of a few rows. It stays the fallback.
- **Roll back to the previous `CHECKPOINTED` clone.** Needs no peer, but re-processes a full
  snapshot interval and stalls twice. It stays an option. See [Repair options](#repair-options).
- **Copy the clone into the state database instead of renaming it.** Keeps the clone, but copies
  the full database on every repair, and on YugabyteDB a database can be cloned only from a source
  with a PITR schedule, which a clone lacks.

# Prior art
[prior-art]: #prior-art

- **Hyperledger Fabric `peer ledgerutil`:** `compare` diffs two peers' snapshot files, and
  `identifytxs` finds the transactions that wrote given keys. SDLR's compare and report follow them,
  but exchange digests first and then only the differing rows.
- **Dynamo and Cassandra anti-entropy:** replicas exchange Merkle trees over key ranges. The buckets
  here are a single level of the same idea.
- **rsync:** block checksums first, then only the differing data.
- **RFC 0003 (Block Data Hash Scheme):** a flat two-layer hash, and the model for a named,
  versioned scheme.

# Testing
[testing]: #testing

- **Scheme:** normative test vectors in common (empty tables, single rows, short keys, several K,
  hex and non-hex IDs); bucket ids never decrease in primary-key order; page size, worker count and
  completion order do not change the exported file.
- **Snapshot transaction:** the form check rejects K ≤ 2, a version, a second or blind
  write, or no write, the same way on every committer; K survives every record transition.
- **Storage:** digest rows of a record that is not `COMPLETED` are never read.
- **Compare:** a modified value, a missing row, an extra row and a missing table are reported
  exactly; a mismatched snapshot block, K or format version is refused; a peer that also diverged is
  reported.
- **Report:** a differing key names the transaction that wrote it, at the right block.
- **Repair, end to end:** two committers with a diverged row; patch and rollback each bring the
  halted one back, the checkpoint transaction commits, and the block store records the repaired
  statuses, including those below S.
- **Repair negatives:** wrong peer rows and an invalid table name are refused before any change; an
  interrupted repair resumes when run again.
- **Harness:** builds on the integration runner from
  [Chaguar/committer#919](https://github.com/Chaguar/committer/pull/919), with a helper that
  injects a divergence into one committer.

# Dependencies
[dependencies]: #dependencies

- **[RFC 0004](https://github.com/Chaguar/rfcs/blob/9422cd137f3366d1510936a34b4ca6285bf54adc/0004-database-snapshot-and-checkpoint.md):**
  the snapshot transaction, hash and clone lifecycle that SDLR extends.
- **[Snapshot Bootstrap RFC](https://github.com/Chaguar/rfcs/pull/12):** clone-operation references,
  snapshot-aware block-store rollback, the staged bootstrap block, and re-bootstrap as the fallback.
- **[Chaguar/committer#972](https://github.com/Chaguar/committer/pull/972):** a HOLD without a retry
  limit.
- **[Chaguar/committer#941](https://github.com/Chaguar/committer/issues/941):** sidecar recovery
  must restore stored statuses, which step 5 relies on.

# Unresolved questions
[unresolved]: #unresolved-questions

Through the RFC process:

- **Exchange:** strictly out-of-band files, or a committer API that would allow automation
  (alternative: [a committer API](#how-organizations-exchange-data))?
- **Skewed application keys:** accept the skew, give each table its own K, or bucket user namespaces
  by `H(key)`?
- **Multi-organization coordination:** does a rollback need coordinated action across
  organizations?

To investigate or evaluate:

- Rename and promotion on YugabyteDB (procedure step 3).
- The hashing share, the hold, and digest-row writes on a cluster.

During implementation: the K the submitting tool proposes by default, the command flags, and how
the tool detects a connected committer service.

Out of scope: block-store verification (`ledgerutil verify`), pruning, bootstrapping, external
transaction indexing, automated cross-organization comparison, and recovery from a checkpoint that
matches no organization.
