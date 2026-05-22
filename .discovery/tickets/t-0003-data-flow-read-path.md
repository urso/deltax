---
title: "Data flow: read path"
type: discovery-ticket
tags:
- discovery
- ticket
- onboarding
- read-path
scope: src/scan/
id: t-0003
status: done
parents:
- t-0001
intention: How are queries executed and data decompressed?
created: "2026-05-22"
updated: "2026-05-22"
---

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete

## Findings

### Hook Registration (src/scan/mod.rs:76-131)
At extension load, multiple PostgreSQL hooks are registered:
- `set_rel_pathlist_hook` - detects compressed partitions, injects custom scan paths
- `create_upper_paths_hook` - enables COUNT(*)/aggregate pushdown
- `get_relation_info_hook` - patches `rel->tuples`/`rel->pages` for compressed partitions (heap is truncated so defaults would be 0)
- `planner_hook` - post-processes plan tree for JSONB-extract optimization
- `ExecutorStart_hook` - blocks DML on compressed partitions

### Custom Scan Nodes
Five custom scan types are defined:
1. **DeltaXDecompress** - main decompression node for reading compressed segments
2. **DeltaXAppend** - coordinates parallel scans across multiple partitions
3. **DeltaXCount** - COUNT(*) pushdown (reads segment metadata only)
4. **DeltaXMinMax** - MIN/MAX pushdown
5. **DeltaXAgg** - general aggregate pushdown

### Decompression Flow (src/scan/exec/decompress.rs)

**BeginCustomScan** (line 512-623):
1. Parse `custom_private` to get companion table OID and needed column indices
2. Load metadata via SPI (`load_metadata`)
3. Load segment data via direct heap scan (`load_segments_heap`)
4. Extract batch quals for vectorized evaluation
5. Set up Top-N optimization if LIMIT present
6. Sort segments by `min_time` for time-ordered output

**DecompressState** (line 30-130) tracks:
- Column metadata (names, types, typmods)
- Current segment data and row cursor
- Segment pruning filters (segment-by values, time bounds)
- Batch quals for vectorized filtering
- Top-N buffer for LIMIT optimization
- Parallel scan state (`pscan`) for worker coordination

### Key Optimizations
- **Segment pruning**: time bounds and segment-by filters skip segments before decompression
- **Batch quals**: vectorized evaluation skips PG's per-row ExecQual when all quals are handled
- **Lazy detoasting**: for Top-N queries, columns are detoasted only as needed
- **Selection vector**: tracks which rows pass batch quals for selective decompression
- **Parallel execution**: DeltaXAppend coordinates workers via DSM (dynamic shared memory)

### Module Structure
- `hook.rs` - planner hook logic, companion OID caching
- `path.rs` - custom path/scan node creation
- `cost.rs` - cost estimation for custom scan nodes
- `exec/decompress.rs` - main decompression execution
- `exec/segments.rs` - segment loading and filtering
- `exec/batch_qual.rs` - vectorized predicate evaluation
- `exec/datum_utils.rs` - datum decompression utilities
- `explain.rs` - EXPLAIN output for custom scans
