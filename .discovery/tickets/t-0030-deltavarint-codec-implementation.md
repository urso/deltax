---
title: DeltaVarint codec implementation
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0030
status: done
parents:
- t-0019
intention: How does delta-varint encoding work in integer.rs? When does best_encoding prefer it over FOR?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0019-forbitpacked-codec-implementation]]

## Findings

### DeltaVarint Encoding (CompressionType tag = 2)

**Location**: `/Users/urso/workspace/src/github.com/xataio/pg_deltax/main/src/compression/integer.rs`

**Algorithm**:
1. Store first value raw (4 bytes for i32, 8 bytes for i64)
2. For subsequent values, compute delta from previous value
3. Zigzag-encode the delta: maps signed to unsigned so small absolute values produce small unsigned values (0->0, -1->1, 1->2, -2->3, ...)
4. Write zigzag-encoded delta as varint (1-10 bytes, 7 data bits per byte + continuation bit)

**Wire format**:
- i64: `[8B first value LE][varint deltas...]`
- i32: `[4B first value LE][varint deltas...]`

**Functions**:
- `encode_i64/decode_i64` (lines 48-90)
- `encode_i32/decode_i32` (lines 96-134)
- `zigzag_encode/zigzag_decode` (lines 8-14)
- `write_varint/read_varint` (lines 18-42)

### Selection Logic (best_encoding)

**Location**: `/Users/urso/workspace/src/github.com/xataio/pg_deltax/main/src/compression/bitpacked.rs` (lines 324-370)

**Decision process** for both `best_encoding_i32` and `best_encoding_i64`:
1. If all values equal: use **Constant** encoding
2. Otherwise: encode with both FOR+bitpacking and DeltaVarint
3. Pick whichever produces smaller output (ties go to FOR)

```rust
if for_encoded.len() <= delta_encoded.len() {
    (CompressionType::ForBitpacked, for_encoded)
} else {
    (CompressionType::DeltaVarint, delta_encoded)
}
```

### When DeltaVarint wins over FOR

- **Sequential timestamps**: constant-step data compresses very well (deltas all same small value = 1 byte each). Test at line 173-187 shows >2x compression for timestamps at 1-second intervals.
- **Small changes between values**: when deltas are small but the overall range is large, DeltaVarint beats FOR because it doesn't need to store the full bit-width for every value.
- **Negative deltas**: zigzag encoding handles negative deltas efficiently (line 205-209 test).

### When FOR wins

- **Random/high-entropy data**: when deltas vary widely, varints bloat while FOR uses fixed bits per value.
- **Narrow range data**: if all values fit in few bits from min, FOR's fixed overhead is small.

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
