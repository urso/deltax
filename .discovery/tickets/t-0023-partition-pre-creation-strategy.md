---
title: Partition pre-creation strategy
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0023
status: done
parents:
- t-0005
intention: How does ensure_future_partitions work? Why 3 partitions ahead? How are partition boundaries calculated?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0005-background-worker]]

## Findings

### ensure_future_partitions (src/partition.rs:201-251)

Creates partitions ahead of time so inserts never fail due to missing partition.

**Algorithm:**
1. Get partition interval in microseconds from table config
2. Get current time via `now_usec()` (respects `pg_deltax.mock_now` GUC for testing)
3. Align current time DOWN to interval boundary via `align_to_interval()`
4. Loop `i` from 0 to `premake` (inclusive), creating partitions for:
   - start = aligned_now + (i * interval)
   - end = start + interval

**Why 3 partitions ahead?**
- Hardcoded in worker.rs:91: `ensure_future_partitions(client, ht, 3)`
- Creates current partition + 3 future = 4 total partitions always available
- Worker runs every 60s, so even with 1-minute intervals there's buffer
- User can override via `deltax_create_table(..., premake := N)` at table creation

### Boundary calculation (src/partition.rs:68-78)

`align_to_interval(ts_usec, interval_usec)` floors timestamp to interval boundary:
- Uses integer division: `d = ts / interval`
- Handles negative timestamps (pre-1970): if remainder < 0, subtracts 1 from quotient
- Result: `d * interval` gives start of partition containing the timestamp

### Partition naming

`partition_name()` at line 58-65 creates names like `tablename_p20240101` using UTC date from start boundary.

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
