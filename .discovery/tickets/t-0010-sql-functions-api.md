---
title: SQL functions API
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0010
status: done
parents:
- t-0001
intention: What user-facing functions are exposed?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0001-repo-overview]]

## Findings

pg_deltax exposes 15 SQL functions via `#[pg_extern]`:

### Table Management (src/partition.rs)
- `deltax_create_table(relation, time_column, partition_interval='1 day', premake=3)` - Convert table to partitioned deltax table
- `deltax_partition_info(relation)` - Returns table of partitions with name, range_start, range_end, is_compressed
- `deltax_deltatable_info(relation)` - Returns schema, table, time_column, partition_interval, num_partitions
- `deltax_set_retention(relation, drop_after)` - Set retention policy
- `deltax_remove_retention(relation)` - Remove retention policy

### Compression (src/compress.rs)
- `deltax_enable_compression(relation, segment_by=[], order_by=[], segment_size=30000, json_extract=NULL)` - Enable compression with optional JSON extraction
- `deltax_set_compression_policy(relation, compress_after)` - Set automatic compression policy
- `deltax_compress_partition(partition)` - Compress single partition
- `deltax_decompress_partition(partition)` - Decompress single partition
- `deltax_analyze_partition(partition)` - Refresh planner stats for compressed partition
- `deltax_analyze_table(relation)` - Refresh stats on all compressed partitions
- `deltax_compression_stats(relation)` - Returns table with partition compression stats (raw_size, compressed_size, etc.)
- `deltax_table_size(relation)` - Returns total size in bytes

### Cache Diagnostics (src/blob_cache/mod.rs)
- `pg_deltax_blob_cache_stats()` - Returns cache stats: entries, bytes_used, bytes_max, hits, misses, evictions
- `pg_deltax_blob_cache_shard_stats()` - Returns per-shard cache stats for debugging

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
