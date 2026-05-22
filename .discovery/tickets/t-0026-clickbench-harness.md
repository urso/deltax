---
title: ClickBench harness
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0026
status: done
parents:
- t-0006
intention: How does the ClickBench benchmark work? What queries are run? How are results collected and compared?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0006-build-test-workflow]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

### Location
- `clickbench/` directory contains the full harness

### Queries
- 43 ClickBench queries in `clickbench/queries.sql` (lines 1-43, 0-indexed)
- Cover aggregations, GROUP BY, DISTINCT, LIKE filters, ORDER BY, date ranges
- Queries numbered 0-42 (Q=N corresponds to line N+1 in queries.sql)

### Benchmark Modes (clickbench/Makefile)
1. **bench-full**: Full run - install, download parquet, load, 43 queries (3 tries each with cold cycles), data-size capture
2. **bench**: Queries-only against already-loaded DB, same cold-cycle methodology
3. **bench-concurrent**: 10-connection sustained-throughput test, merges into existing results JSON

### Cold Cycle Methodology
- Uses shared driver from ClickBench repo (`lib/benchmark-common.sh`)
- Between cold tries: stop PG, wait, drop OS caches, start PG, verify

### Results Collection
- `build-result.py` parses benchmark output
- Extracts: load_time, triplets [t1,t2,t3] per query, data_size, concurrent_qps, concurrent_error_ratio
- Output: `results/pg_deltax.json` + archived to `results/history/<timestamp>_<commit>/`
- Copies to ClickBench repo and regenerates HTML comparison

### Correctness Verification
- `make reference`: Run vanilla PG on separate EC2, capture query results
- `make verify`: Compare pg_deltax results against `reference_results.json`
- `verify_results.py`: Builds reference JSON and checks against it

### Key Files
- `clickbench/Makefile` - orchestrates EC2 benchmark workflow
- `clickbench/queries.sql` - 43 ClickBench queries
- `clickbench/build-result.py` - parses logs into JSON
- `clickbench/verify_results.py` - correctness verification
- `clickbench/reference_results.json` - committed vanilla PG results

### EC2 Workflow
- `make setup EC2=<ip>` - initial install + load
- `make deploy EC2=<ip>` - rsync source, recompile, restart
- `make query EC2=<ip> Q=33` - EXPLAIN ANALYZE single query
- `make query-cold EC2=<ip> Q=7` - cold cache version
