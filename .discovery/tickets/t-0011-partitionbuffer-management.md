---
title: PartitionBuffer management
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0011
status: done
parents:
- t-0002
intention: How PartitionBuffer accumulates rows per partition, manages typed column buffers, handles flush triggers
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0002-data-flow-write-path]]

## Findings

### PartitionBuffer structure (src/copy.rs:577-616)

Per-partition accumulator during COPY backfill with these key fields:
- `partition_id`, `partition_schema`, `partition_table` - partition identity
- `typed_cols: Vec<TypedColumn>` - columnar buffers for each column
- `row_count: usize` - current rows in buffer (reset after flush)
- `total_rows: i64` - total rows written to partition
- `next_segment_id: i32` - auto-incrementing segment counter
- `blob_buffer`, `bloom_buffer`, `text_length_buffer`, `valbitmap_value_buffer` - auxiliary compressed data buffers
- `meta_insert_rows`, `colstats_insert_rows` - batched SQL VALUES for companion tables

### TypedColumn enum (src/compress.rs:1011-1020)

Type-safe columnar storage with variants:
- `Text(Vec<Option<String>>)`, `Bytes(Vec<Option<Vec<u8>>>)`
- `Int16`, `Int32`, `Int64`, `Float32`, `Float64`, `Bool`

Key methods: `split_off(at)`, `extend(other)`, `push_from(src, idx)` for buffer manipulation.

### Flush triggers (src/copy.rs:1507-1509, 1558-1560)

Segment flush when `row_count >= segment_size`:
```rust
if pbuf.row_count >= state.segment_size {
    flush_segment(pbuf, state);
}
```

Called from:
1. `handle_copy_row()` after each row append (line 1507)
2. `merge_and_flush_results()` after merging worker batches (line 1558)
3. End-of-COPY cleanup for remaining rows (line 984-985)

### flush_segment() operation (src/copy.rs:2286-2510)

1. Creates companion tables on first flush (meta, colstats, blobs, blooms)
2. Sorts rows by `order_by` columns
3. Computes ndistinct statistics
4. Extracts segment_by values from first row
5. Parallel compression via `parallel_compress_cols()`
6. Builds meta row (segment_id, segment_by vals, time min/max, row_count)
7. Accumulates blobs in `blob_buffer` (deferred batch insert)
8. Resets `row_count` to 0, clears `typed_cols`

### Blob buffer size trigger (src/copy.rs:569)

`MAX_BLOB_BUFFER_SIZE` (default ~256MB) triggers early blob flush when partition switches or buffer grows too large.

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
