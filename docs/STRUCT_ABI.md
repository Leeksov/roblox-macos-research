# Struct ABI — macOS vs iOS

Roblox reshuffles Luau struct layouts per build AND per platform.
macOS and iOS use **different** offsets for the same fields.

## lua_State

| Field | macOS | iOS | Stock Luau |
|-------|-------|-----|------------|
| `global` (global_State*) | `0x28` | `0x30` | varies |
| `gt` (global table) | `0x78` | `0x70` | varies |

Derived from `luau_load` disasm: `ADD X0, X26, #0x78` (macOS gt access).

## global_State

| Field | macOS | iOS |
|-------|-------|-----|
| Offset from lua_State | `L + 40` (0x28) | `L + 48` (0x30) |
| Capability flags | `gs + 1224` (0x4C8) | `gs + 1232` (0x4D0) |

Derived from `bytecode_authenticate`:
- macOS: `*(DWORD*)(*(QWORD*)(a1 + 40) + 1224) &= ~0x40000000`
- iOS: `*(DWORD*)(*(QWORD*)(a1 + 48) + 1232) &= ~0x40000000`

## Bytecode auth obfuscation tables

**Byte-identical** between macOS and iOS (shared compiled code):

| Table | macOS address | iOS address | Size |
|-------|--------------|-------------|------|
| T_index1 | `0x105EC83E4` | `0x4EBE7C4` | 10 bytes |
| T_index2 | `0x105EC83EE` | `0x4EBE7CE` | 10 bytes |
| T_values | `0x105EC83F8` | `0x4EBE7D8` | 40 bytes (10 DWORDs) |
| T_divisors | `0x105EC83C0` | `0x4EBE7A0` | 32 bytes (8 DWORDs) |

Data: `T_index1 = {09,09,01,00,02,05,02,00,05,02}`,
`T_index2 = {08,03,04,09,01,05,02,07,00,06}`.

## Signature verification globals

| Global | macOS address | Purpose |
|--------|--------------|---------|
| Auth state/counters | `xmmword_1076E0720` | Stats structure |
| Enforcement toggle | `byte_1071E9418` | 1 = enforce sig check |
| Min bytecode size | `dword_1071E93D0` | Clamped 256–1024 |
| Min sig version config | `dword_1071E93E8` | Version threshold |
| Max sig version | `dword_1071E9400` | Upper bound |
| Signature magic | `0x74110D70` | Same as iOS |

## Notes

Other struct offsets (Proto, Closure, CallInfo, LuaTable, TString) have NOT been
verified on macOS yet — they likely differ from iOS as well. The offsets above
were derived from `luau_load` and `bytecode_authenticate` decompilation; a full
ABI map requires the same emulation-based verification done for iOS.
