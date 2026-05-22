---
title: JSONBench harness
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0028
status: done
parents:
- t-0006
intention: How does JSONBench test JSON-heavy workloads? How is the ts column extracted and used? What queries are run?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0006-build-test-workflow]]

## Findings

### Overview
JSONBench tests JSON-heavy analytical workloads using Bluesky social network event data (ndjson format). EC2-only benchmark (no Docker variant). Files in `jsonbench/`.

### Schema and ts column extraction
- Schema: `CREATE TABLE bluesky (ts TIMESTAMPTZ NOT NULL, data JSONB NOT NULL)` (`jsonbench/create.sql`)
- ts extraction: `benchmark.sh:108-114` transforms raw ndjson via jq: `(.time_us|tonumber/1000000|todate)` extracts timestamp from `data->>'time_us'` microseconds field
- This differs from upstream JSONBench (which uses a functional B-tree index); pg_deltax uses segment-level minmax pruning on the sort key instead

### Data loading pipeline
1. Download gzipped ndjson from S3 (SCALE controls file count: 1=1M, 100=100M, 1000=1B rows)
2. Transform to TSV via jq with null-byte sanitization
3. Load via `COPY ... FORMAT deltax_compress` for single-pass load+compression
4. json_extract pre-extracts frequently-queried paths into synthetic columns (`benchmark.sh:151-162`):
   - `x_kind`, `x_did`, `x_time_us`, `x_collection`, `x_operation`

### Queries (5 total, `jsonbench/queries.sql`)
- Q0: Count events by collection type (group by `data->'commit'->>'collection'`)
- Q1: Count events and distinct users per collection for 'create' commits
- Q2: Hourly activity distribution for posts/reposts/likes
- Q3: Find earliest post timestamp per user (first 3)
- Q4: User activity span (max-min post time, top 3)

### Workflow (via `jsonbench/Makefile`)
- `make setup EC2=<ip>` - Full install: PG18, Rust, pgrx, build extension, load data
- `make deploy EC2=<ip>` - Rsync source, recompile, restart PG
- `make bench EC2=<ip>` - Run all 5 queries 3x each, save results
- `make query EC2=<ip> Q=<n>` - EXPLAIN ANALYZE single query

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete
