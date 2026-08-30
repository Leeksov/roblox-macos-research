# Luau VM Internals — macOS

## Key addresses

| Component | Address | Size | Description |
|-----------|---------|------|-------------|
| `luau_load` | `0x102C29870` | 5916B | Top-level bytecode deserializer |
| `bytecode_authenticate` | `0x1014FFE90` | 520B | Signature verification orchestrator |
| `parse_signature_trailer` | `0x1015000E8` | 668B | Extract signature from bytecode end |
| `verify_hash_galois` | `0x1015010A8` | — | GF(2^128) polynomial hash core |
| `telemetry_report` | `0x101500418` | 1200B | cr_sigver/cr_err crash reporter |
| `stats_increment` | `0x101500958` | — | Atomic verification counters |
| `InitFunc_7566` | `0x1014FF9EC` | 1052B | Bytecode + codegen FFlag registration |

## Opcode encryption

Multiplication factor: **x203** (vs iOS x227).

Two 256-byte permutation tables (T1 on-wire→internal, T2 internal→standard)
follow the same architecture as iOS. The encoder formula:
```
enc[standard_S] = T1[(203 * S) & 0xFF] = invT2[S]
```

## NativeCodeGen (JIT)

macOS has **Luau NativeCodeGen** enabled — iOS does not. Controlled by:

| FFlag | Global | Default | Purpose |
|-------|--------|---------|---------|
| `DebugLuauCodegenAll` | `byte_1071E9220` | 0 | Force codegen on all functions |
| `DebugDisableCodegen` | `byte_1071E9358` | 0 | Disable codegen |
| `DebugDisableOptimizedBytecode` | `byte_1071E9340` | 0 | Disable optimized bytecode |
| `LuauCodegenStatsEventHundredthsPercent` | `dword_1071E9238` | 0 | Codegen telemetry sampling |
| `DebugNcgBasicUsageMetricsReportEverything` | `byte_1071E9250` | 0 | NCG metrics |
| `CloudClientLuauExecutionEnabled` | `byte_1071E9268` | 0 | Cloud Luau |
| `LsbRccOptimizationForAll` | `byte_1071E9298` | 0 | LSB/RCC optimization |

`mprotect` (23 callers on macOS) is used partly for JIT page management —
making allocated code pages executable.

## FLog channels

- `lua/bytecode` — `dword_1071E91C8`
- `lua/codegen` — `dword_1071E91CC`
- `lua/codegenpages` — `dword_1071E91D0`
