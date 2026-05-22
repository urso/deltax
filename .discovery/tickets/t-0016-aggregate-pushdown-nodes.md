---
title: Aggregate pushdown nodes
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0016
status: done
parents:
- t-0003
intention: How do DeltaXCount, DeltaXMinMax, and DeltaXAgg implement aggregate pushdown? What aggregates are supported?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0003-data-flow-read-path]]

## Findings

Three CustomScan node types implement aggregate pushdown, each with increasing generality:

### 1. DeltaXCount (src/scan/path.rs:536-675)
- **Purpose**: Fast path for `COUNT(*)` with no GROUP BY, no HAVING
- **How it works**: Returns pre-computed row count from segment metadata (`_<partition>_meta`)
- **Cost**: Extremely low (startup=1.0, total=2.0) - metadata-only, no decompression
- **Constraint**: Falls through to DeltaXAgg if WHERE clause present (to avoid overcounting)

### 2. DeltaXMinMax (src/scan/path.rs:678-971)
- **Purpose**: Metadata-only aggregates on columns with per-segment stats
- **Supported aggregates** (via `MetaAggKind` enum, line 702-708):
  - `Min` - MIN(col)
  - `Max` - MAX(col)  
  - `Sum` - SUM(col)
  - `CountCol` - COUNT(col)
  - `CountStar` - COUNT(*)
- **How it works**: Reads from `_<partition>_colstats` and `_<partition>_meta` tables
- **Cost**: Low - no decompression needed

### 3. DeltaXAgg (src/scan/path.rs:975-end, exec in src/scan/exec/agg/)
- **Purpose**: General aggregate pushdown with GROUP BY, WHERE, HAVING support
- **Supported aggregates** (from hook.rs:1863, path.rs:993-1005):
  - SUM
  - AVG
  - COUNT
  - COUNT(DISTINCT)
  - MIN/MAX (when metadata path not applicable)
- **Features**:
  - GROUP BY expressions including `regexp_replace`
  - WHERE clause filtering (decompresses data)
  - HAVING clause support
  - Top-N optimization
  - Parallel execution via partial-mode path + Gather + Final Aggregate
- **Expression types** (`AggExpr` enum): Column, LengthOf, AddConst
- **Output transforms**: None, PgUsShift (for timestamptz + interval)

### Planner hook decision flow (src/scan/hook.rs:1861-2568)
1. Single COUNT(*) with no GROUP BY/HAVING/WHERE -> DeltaXCount
2. MIN/MAX/SUM/COUNT on columns with stats, no WHERE -> DeltaXMinMax  
3. Complex aggregates with GROUP BY/WHERE/HAVING -> DeltaXAgg

### GUC controls (src/lib.rs)
- `pg_deltax.disable_agg_fast_paths`: Force DeltaXAgg for correctness testing
- `pg_deltax.disable_agg_partial_path`: Disable partial+Gather path

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
