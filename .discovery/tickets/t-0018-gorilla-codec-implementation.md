---
title: Gorilla codec implementation
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0018
status: done
parents:
- t-0004
intention: How does XOR-based encoding work for timestamps and floats? What are the space savings?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0004-compression-deep-dive]]

## Findings

Implementation in `/Users/urso/workspace/src/github.com/xataio/pg_deltax/main/src/compression/gorilla.rs`.

### Float Encoding (f64/f32) - XOR-based (Facebook Gorilla paper)

1. First value stored raw (64 or 32 bits)
2. Subsequent values: XOR with previous value
   - If XOR = 0 (identical): single `0` bit
   - If XOR fits in previous "meaningful window": `10` + meaningful bits only
   - Otherwise: `11` + 6-bit leading zeros + 6-bit length + meaningful bits

The "window" optimization reuses the leading/trailing zeros from the previous XOR, avoiding re-encoding the position when consecutive XORs have similar bit patterns.

### Timestamp Encoding (i64) - Delta-of-delta

1. First value: raw 64 bits
2. Second value: raw 64-bit delta from first
3. Subsequent: delta-of-delta with variable-length prefix:
   - `0`: DoD = 0 (1 bit)
   - `10` + 7 bits: DoD in [-63, 64]
   - `110` + 9 bits: DoD in [-255, 256]
   - `1110` + 12 bits: DoD in [-2047, 2048]
   - `1111` + 64 bits: fallback

### Space Savings (from tests)

- **Identical floats**: 100 values compress to <30 bytes (~25x ratio)
- **Constant-interval timestamps**: 10,000 values at >10x compression (DoD=0 requires only 1 bit per value after first two)
- **Sensor-like float data**: >1x compression guaranteed; actual ratio depends on value similarity

### Bit-level I/O

Custom `BitWriter`/`BitReader` structs (lines 10-121) handle sub-byte granularity. All writes are MSB-first.

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
