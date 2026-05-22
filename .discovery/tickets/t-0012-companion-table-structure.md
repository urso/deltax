---
title: Companion table structure
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0012
status: done
parents:
- t-0002
intention: "Deep-dive into _meta, _blobs, _blooms, _text_lengths tables: schema, relationships, how segments map to rows"
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0002-data-flow-write-path]]

## Findings

All companion tables live in schema `_deltax_compressed` with naming pattern `{partition_name}_{suffix}`.

Built by `build_companion_ddl()` in `/Users/urso/workspace/src/github.com/xataio/pg_deltax/main/src/compress.rs:1936`.

### _meta table
Thin segment index with schema:
- `_segment_id INT PRIMARY KEY` - unique segment identifier
- `{segment_by_col} {type}` - one column per segment_by column (for partitioning within compressed data)
- `_min_{time_col}`, `_max_{time_col}` - min/max of time column per segment (for range pruning)
- `_row_count INT` - rows in segment

### _colstats table
Per-column statistics, normalized schema:
- `_col_idx SMALLINT NOT NULL` - column index
- `_segment_id INT NOT NULL` - references _meta._segment_id
- `_min INT8`, `_max INT8` - min/max as int64
- `_sum NUMERIC` - sum for aggregates
- `_nonnull_count INT`, `_nonzero_count INT` - counts
- `_ndistinct INT` - distinct value estimate (HLL-based)
- `PRIMARY KEY (_col_idx, _segment_id)`

### _blobs table
Compressed column data storage:
- `_col_idx SMALLINT NOT NULL` - column index
- `_segment_id INT NOT NULL` - segment reference
- `_data BYTEA COMPRESSION lz4` - compressed column data
- `PRIMARY KEY (_col_idx, _segment_id)`

### _blooms table
Bloom filters for membership testing:
- `_col_idx SMALLINT NOT NULL`
- `_segment_id INT NOT NULL`
- `_num_hashes SMALLINT NOT NULL` - number of hash functions
- `_data BYTEA COMPRESSION lz4 NOT NULL` - bloom filter bits
- `PRIMARY KEY (_col_idx, _segment_id)`

### _text_lengths table
Sidecar for text column lengths (compress.rs:1988-1993):
- `_col_idx SMALLINT NOT NULL`
- `_segment_id INT NOT NULL`
- `_data BYTEA COMPRESSION lz4 NOT NULL` - u32 array of lengths
- `PRIMARY KEY (_col_idx, _segment_id)`

Enables `length(col)`, `col=''`, `col<>''` without detoasting main blob.

### _valbitmap table
Value-presence bitmap for low-cardinality text columns (<=32 distinct values):
- `_col_idx SMALLINT NOT NULL`
- `_segment_id INT NOT NULL`
- `_bits BYTEA COMPRESSION lz4 NOT NULL` - one bit per distinct value
- `PRIMARY KEY (_col_idx, _segment_id)`

Value mapping stored in `deltax_partition.column_valmap`. Enables exact segment pruning for `WHERE col = const`.

### Segment-to-rows mapping
- Each segment contains up to `segment_size` rows (configurable, typically thousands)
- Rows sorted by `order_by` columns within segment
- `_segment_id` is monotonically increasing integer assigned during compression
- Column data split column-major into _blobs table

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
