---
title: Batch quals vectorized evaluation
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0015
status: done
parents:
- t-0003
intention: How does batch_qual.rs implement vectorized predicate evaluation? What predicates are supported?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0003-data-flow-read-path]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

**Location**: `/Users/urso/workspace/src/github.com/xataio/pg_deltax/main/src/scan/exec/batch_qual.rs`

### Supported Operators (BatchCompareOp enum)
- **Comparison**: `=`, `<>`, `<`, `<=`, `>`, `>=`
- **Pattern**: `LIKE` (`~~`), `NOT LIKE` (`!~~`)
- **Set**: `IN` (via ScalarArrayOpExpr)

### Supported Data Types
**Numeric/pass-by-value** (direct datum comparison):
- INT2, INT4, INT8
- FLOAT4, FLOAT8
- BOOL
- DATE, TIMESTAMP, TIMESTAMPTZ

**Text types** (handled separately via dictionary pushdown):
- TEXT, VARCHAR, BPCHAR

### Architecture

1. **Extraction** (`extract_batch_quals`, lines 449-828): Parses PostgreSQL qual list (OpExpr, ScalarArrayOpExpr, bare Var/BoolExpr nodes) into `BatchQual` structs. Handles:
   - `Var op Const` and `Const op Var` (with operator flipping)
   - RelabelType unwrapping for int2->int4 coercions
   - Boolean simplifications (`val_bool` -> `= true`, `NOT val_bool` -> `= false`)

2. **LIKE optimization** (`compile_like_pattern`, lines 277-310): Pre-compiles patterns into fast paths:
   - `%foo%` -> `Contains` (str::contains)
   - `foo%` -> `StartsWith`
   - `%foo` -> `EndsWith`
   - `foo` -> `Exact`
   - Complex patterns -> `General` (full SQL LIKE matching)

3. **Evaluation** (`evaluate_batch_quals`, lines 376-438): Selection vector filtering:
   - Takes column data as `Vec<(Datum, bool)>` (value, is_null)
   - ANDs predicates into boolean selection vector
   - NULLs always evaluate to false (SQL three-valued logic)
   - Text predicates handled during decompression (pre_selection), skipped here

4. **Vectorized filter primitives** (lines 120-225): Type-specialized functions (`apply_batch_filter_i64`, `_i32`, `_f64`, etc.) that iterate column slices and update selection vector in place. Generic inner helper enables LLVM auto-vectorization.

### Thread Safety
`BatchQual` implements `Send + Sync` (lines 56-57) for parallel aggregation when all quals reference numeric types (no PG pointers in datum).
