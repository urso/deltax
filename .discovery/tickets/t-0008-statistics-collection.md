---
title: Statistics collection
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0008
status: done
parents:
- t-0001
intention: How are planner statistics gathered and used?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0001-repo-overview]]
- Child: [[t-0014-cost-estimation-for-custom-scans]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

### Overview

pg_deltax maintains its own planner statistics instead of relying on PostgreSQL's ANALYZE. Statistics are collected at compression time and written to `pg_class` and `pg_statistic` system catalogs.

### Data Sources

1. **Row count**: `deltax_partition.row_count` - authoritative total rows per partition
2. **Per-column ndistinct**: `deltax_partition.column_ndistinct` (JSONB) - HLL-merged estimate computed during compression
3. **Null fraction**: Derived from `_<partition>_colstats._nonnull_count`

### Collection Flow

1. During compression (`src/compress.rs`, `src/copy.rs`):
   - `compute_segment_ndistinct()` calculates per-segment distinct counts using HLL sketches
   - Results stored in `_colstats` table with `_ndistinct` column
   - `catalog::update_partition_column_ndistinct()` merges segment-level stats into partition-level JSONB

2. Statistics written via `src/stats.rs`:
   - `write_partition_stats()` is the main entry point (line 24)
   - Writes `pg_class.reltuples` and `pg_class.relpages`
   - Upserts `pg_statistic` rows for each column with `stadistinct`, `stanullfrac`, `stawidth`

### Key Implementation Details

**stadistinct encoding** (`src/stats.rs:193-204`):
- Positive value = absolute count (when ndistinct/rows < 0.1)
- Negative value = fraction of rows (when ndistinct/rows >= 0.1)

**Catalog locations**:
- `src/stats.rs` - core statistics writing logic
- `src/catalog.rs:457-508` - `update_partition_column_ndistinct()` aggregates segment stats
- `src/scan/cost.rs:254-290` - `get_column_ndistinct()` retrieves stats for cost estimation

### Usage in Planning

- `src/scan/cost.rs` caches ndistinct per companion OID
- `src/scan/hook.rs:3764-3958` uses ndistinct for GROUP BY cardinality estimation
- Statistics enable proper selectivity estimation (avoiding DEFAULT_EQ_SEL = 0.005)

### Standalone Re-analyze

`deltax_analyze_partition()` UDF can refresh statistics post-compression by summing per-segment ndistinct from `_colstats` (less accurate than HLL merge but better than defaults).
