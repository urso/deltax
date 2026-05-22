---
title: Cost estimation for custom scans
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0014
status: done
parents:
- t-0003
- t-0008
intention: How are costs computed for DeltaXDecompress and other custom scan nodes? What factors influence path selection?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0003-data-flow-read-path]]
- Parent: [[t-0008-statistics-collection]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

### Cost Module Location
- `src/scan/cost.rs` — central cost estimation logic (lines 1-631)

### DeltaXDecompress Cost Model (`estimate_cost`)
Location: `src/scan/cost.rs:38-66`

Formula: `startup_cost = 10.0`, `total_cost = startup + segments*100 + rows*0.1`

Factors:
1. **Row count** — from `deltax_partition.row_count` catalog (cached per companion_oid)
2. **Segment count** — derived as `row_count / 100_000` (capped at min 1)
3. **Fallback** — if no catalog data, uses `pg_class.reltuples * 10000` as row estimate

Parallel adjustment: when `workers > 0`, non-startup cost and rows divided by `parallel_divisor(workers)` (mirrors PG's `get_parallel_divisor` from `costsize.c`)

### DeltaXAgg Cost Model (`estimate_agg_cost`)
Location: `src/scan/cost.rs:163-206`

Calibrated constants (Apr 2026, tuned against RTABench):
- `PER_PARTITION = 50.0` (metadata SPI + heap-scan startup)
- `PER_ROW = 0.0005` (20x below PG cpu_tuple_cost)
- `PER_AGG_EXPR = 0.00005` (50x below PG cpu_operator_cost)
- `PER_GROUP = 0.01` (matches cpu_tuple_cost for output)
- `PER_HAVING = 0.00005`

Rationale for low constants: DeltaXAgg parallelizes internally via Rust threads, avoids per-row heap-tuple materialization, and has metadata fast paths (DeltaXMinMax, DeltaXCount).

### Metadata-Only Scans (DeltaXMinMax, DeltaXCount)
Location: `src/scan/path.rs:573-576` and `762-765`

Fixed very low cost: `startup_cost = 1.0`, `total_cost = 2.0` — no decompression needed.

### Parallel Worker Recommendation (`recommend_agg_workers`)
Location: `src/scan/cost.rs:216-237`

Heuristic: `workers = total_segments / 8`, clamped to `max_parallel_workers_per_gather` and `MAX_AGG_WORKER_SLOTS - 1`. Below 16 segments, returns 0 (serial execution).

### Caching
Three thread-local caches invalidated via `invalidate_caches()` on compressed-cache invalidation:
1. `PARTITION_STATS_CACHE` — companion_oid -> (row_count, segment_count)
2. `NDISTINCT_CACHE` — companion_oid -> per-column ndistinct counts (from `deltax_partition.column_ndistinct`)
3. `VALMAP_CACHE` — companion_oid -> per-column value bitmaps (from `deltax_partition.column_valmap`)

### Path Selection Flow
1. Custom paths created in `src/scan/path.rs` (lines 222-237 for DeltaXDecompress)
2. `estimate_cost()` called with companion_oid to get (startup, total, rows)
3. Costs assigned to `cpath.path.startup_cost` and `cpath.path.total_cost`
4. PostgreSQL planner compares against standard SeqScan/IndexScan costs and selects cheapest
