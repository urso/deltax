---
title: "Data flow: write path"
type: discovery-ticket
tags:
- discovery
- ticket
- onboarding
- write-path
scope: src/partition.rs,src/copy.rs,src/compress.rs
id: t-0002
status: done
parents:
- t-0001
intention: How does data enter and get stored?
created: "2026-05-22"
updated: "2026-05-22"
---

## Findings

### Entry Points

Two main write paths exist:

1. **Standard INSERT/COPY** - PostgreSQL routes rows to partitions via native declarative partitioning. Default partition catches out-of-range data. Background worker drains default partition into proper partitions.

2. **COPY with FORMAT deltax_compress** - Direct compressed ingestion (src/copy.rs:699-900). ProcessUtility hook intercepts COPY FROM with FORMAT deltax_compress or deltax_compress_csv.

### Partition Management (src/partition.rs)

- `deltax_create_table()` (line 258) - Converts table to PARTITION BY RANGE, creates initial partitions
- `create_initial_partitions()` (line 139) - Creates partitions from -1 to +premake intervals from now
- `ensure_future_partitions()` (line 201) - Background worker creates future partitions
- Partitions named `{table}_p{YYYYMMDD}` or `{table}_p{YYYYMMDD_HHMM}` for sub-day intervals

### Compressed COPY Path (src/copy.rs)

The `handle_copy_from_deltax_compress()` function:

1. Resolves target table and validates it's a deltax table with compression enabled
2. Loads partition metadata and column kinds
3. Builds `PartitionBuffer` for each partition with typed column buffers
4. Parses input rows, routes by timestamp to correct partition buffer
5. When buffer reaches segment_size, calls `compress_segment()` (line 2120)
6. Writes compressed data to companion tables (_meta, _blobs, _blooms, _text_lengths)

Key structures:
- `PartitionBuffer` - Per-partition accumulator with typed columns
- `TypedColumn` - Column-specific vector (Int64Column, TextColumn, etc.)
- `ColumnKind` - Enum classifying column type for compression

### Compression (src/compress.rs)

- `compress_typed_column()` - Compresses a single column vector
- `compute_segment_blooms()` - Builds bloom filters per segment
- `compute_segment_ndistinct()` - Cardinality estimation
- Companion DDL built by `build_companion_ddl()`

## Relations

- [[t-0005-background-worker]] - Background worker (covers default partition drain)

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete
