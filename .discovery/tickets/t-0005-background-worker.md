---
title: Background worker
type: discovery-ticket
tags:
- discovery
- ticket
- onboarding
- worker
scope: src/worker.rs
id: t-0005
status: done
parents:
- t-0001
- t-0002
intention: What maintenance happens automatically?
created: "2026-05-22"
updated: "2026-05-22"
---

## Findings

The background worker (`src/worker.rs`) runs every 60 seconds and performs four automatic maintenance tasks for each registered deltatable:

### 1. Drain Default Partition (lines 70-88, 143-240)
Moves rows that landed in the `<table>_default` partition into proper time-based partitions. This handles late-arriving or out-of-range data:
- Detaches the default partition temporarily
- Creates missing partitions for the distinct time intervals found
- Moves rows via `INSERT INTO parent SELECT * FROM default`
- Truncates and re-attaches default partition

### 2. Pre-create Future Partitions (lines 91-110)
Calls `partition::ensure_future_partitions(client, ht, 3)` to maintain 3 future partitions ahead of current time. Prevents inserts from going to the default partition for near-future data.

### 3. Auto-compress Partitions (lines 113-121)
Calls `crate::compress::auto_compress_partitions(client, ht)` to compress eligible partitions. Compression eligibility is determined elsewhere (likely based on partition age/activity).

### 4. Auto-drop Expired Partitions (lines 124-132)
Calls `partition::auto_drop_partitions(client, ht)` to enforce retention policy by dropping partitions older than the configured retention period.

### Safety Features
- **Replica detection** (lines 36-44): Skips all maintenance if `pg_is_in_recovery()` returns true
- **Catalog check** (lines 49-56): Skips if extension not yet installed (deltax_deltatable table missing)
- **Signal handling** (line 26): Responds to SIGHUP and SIGTERM for graceful shutdown
- **Requires `shared_preload_libraries`**: Worker is registered at extension load time via `register_bgworker()` (lines 13-21)

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete
