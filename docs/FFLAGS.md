# Security & Bytecode FFlags — macOS

## NativeCodeGen

| FFlag | Global | Default | Purpose |
|-------|--------|---------|---------|
| `DebugLuauCodegenAll` | `byte_1071E9220` | 0 | Force codegen all functions |
| `DebugDisableCodegen` | `byte_1071E9358` | 0 | Disable codegen |
| `DebugDisableOptimizedBytecode` | `byte_1071E9340` | 0 | Disable optimized bytecode |
| `LuauCodegenStatsEventHundredthsPercent` | `dword_1071E9238` | 0 | Codegen telemetry sampling |
| `DebugNcgBasicUsageMetricsReportEverything` | `byte_1071E9250` | 0 | All NCG metrics |
| `CloudClientLuauExecutionEnabled` | `byte_1071E9268` | 0 | Cloud Luau execution |
| `LsbRccOptimizationForAll` | `byte_1071E9298` | 0 | LSB/RCC optimization |

## Bytecode Verification

| FFlag | Global | Purpose |
|-------|--------|---------|
| `RbxmBytecodeDisablePrehash` | `byte_1071E92C8` | Disable pre-hashing |
| `LoadBytecodeWithSignatureAsHashKey` | `byte_1071E92E0` | Use signature as hash key |
| `RemoveBytecodeCopyOnLoad` | `byte_1071E92F8` | Skip bytecode copy |
| `DebugScriptDebuggingEnabled` | `byte_1071E9328` | Script debugger |

## Performance / Loader

| FFlag | Global | Purpose |
|-------|--------|---------|
| `GameLdrPerformanceReportSwitch1` | `dword_1071E91D8` | Performance reporting |
| `GameLdrPerformanceReportSwitch2` | `dword_1071E91F0` | Performance reporting |
| `GameLdrPerformanceCheckLimit` | `dword_1071E9208` | Check threshold |
| `InitializedOptions` | `byte_1071E9310` | Options init flag |
| `RIDE11755` | `byte_1071E92B0` | Internal feature flag |

## External Anti-Cheat

| FFlag | Global | Purpose |
|-------|--------|---------|
| `MigrateExternalAntiCheatModuleTelemetryToV2` | — | Migrate AC telemetry |
| `DisableExternalAntiCheatModuleLegacyTelemetryMetrics` | — | Kill legacy AC metrics |

## FLog channels

| Channel | Global |
|---------|--------|
| `lua/bytecode` | `dword_1071E91C8` |
| `lua/codegen` | `dword_1071E91CC` |
| `lua/codegenpages` | `dword_1071E91D0` |
