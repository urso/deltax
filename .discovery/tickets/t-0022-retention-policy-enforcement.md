---
title: Retention policy enforcement
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0022
status: done
parents:
- t-0005
intention: How does auto_drop_partitions work? What config controls retention period? How are partitions selected for removal?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0005-background-worker]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete - retention enforcement fully documented

## Findings

### Configuration

Retention is controlled by `drop_after` interval stored in `deltax_deltatable` catalog table.

- `deltax_set_retention(relation, drop_after)` - sets retention policy (src/partition.rs:509)
- `deltax_remove_retention(relation)` - clears retention policy (src/partition.rs:534)
- Catalog functions in src/catalog.rs:326-347 persist to `deltax_deltatable.drop_after`

### auto_drop_partitions function (src/partition.rs:555-637)

Called by background worker for each deltatable. Returns count of dropped partitions.

**Selection criteria:**
- Partitions where `range_end < now() - drop_after`
- Uses mock-aware `now_usec()` for testability with `pg_deltax.mock_now` GUC

**Drop process:**
1. Query `deltax_partition` for eligible partitions (line 566-573)
2. For compressed partitions: drop companion tables (`_blobs`, `_blooms`, `_text_lengths`, `_colstats`, `_meta`) in `_deltax_compressed` schema (line 601-607)
3. Detach partition from parent table (line 613-619)
4. Drop the partition table (line 621-624)
5. Remove from `deltax_partition` catalog (line 627-633)

### Worker integration (src/worker.rs:123-124)

Background worker calls `auto_drop_partitions(client, ht)` for each deltatable during its periodic maintenance loop.
