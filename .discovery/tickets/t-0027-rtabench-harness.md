---
title: RTABench harness
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0027
status: done
parents:
- t-0006
intention: How does RTABench compare plain PG vs pg_deltax? What schema and queries are used? How is correctness verified?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0006-build-test-workflow]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

### Schema (5 normalized tables)
Located in `/rtabench/create.sql` and duplicated in `tests/rtabench_data.py`:
- `customers` - customer_id (PK), name, birthday, email, address, city, zip, state, country
- `products` - product_id (PK), name, description, category, price, stock
- `orders` - order_id (PK), customer_id, created_at
- `order_items` - order_id + product_id (composite PK), amount
- `order_events` - order_id, counter, event_created, event_type, satisfaction, processor, backup_processor, event_payload (jsonb)

### Dual-table comparison approach
`tests/rtabench_data.py` creates TWO versions of order_events:
1. `order_events_plain` - standard PostgreSQL table
2. `order_events` - pg_deltax-managed, compressed

Both loaded with identical data. Queries run against both via regex substitution (`\border_events\b` -> `order_events_plain`).

### Benchmark execution (`tests/bench_rtabench.py`)
- Loads 31 queries from `rtabench/queries/*.sql`
- Phase A: runs all queries against plain PG
- Phase B: runs all queries against pg_deltax
- Phase C: correctness verification
- Phase D: summary with speedup calculations

Each query: 1 warmup run + 3 timed runs, reports median.

### Correctness verification
- Results normalized to tuples, sorted, compared
- `LIMIT_TIE_QUERIES` set (10 queries) allows row-count-only matching when ORDER BY has ties
- Mismatches cause test failure with assertion

### Data slicing
- Default: 250K orders (`RTABENCH_ORDERS` env var)
- Downloads CSVs from rtadatasets.timescale.com
- Slices by order_id membership to create referentially-consistent subset
- Cached in `tests/.data/rtabench/`

### pg_deltax configuration for benchmark
- `mock_now = "2024-01-01 00:00:00+00"`
- `partition_interval = "30 days"`, 15 partitions ahead
- `segment_size = 30000`
- `enable_nestloop = off`, `work_mem = '1GB'`
- `pg_deltax.json_extract_mode = 'fields'`
