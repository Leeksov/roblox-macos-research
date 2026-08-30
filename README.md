# Roblox macOS — Anti-Tamper & Security Research

Reverse-engineering of the macOS arm64 (Apple Silicon) RobloxPlayer binary.
Covers anti-tamper, native AC telemetry module, Luau VM internals, and struct ABI.

---

## Key findings

- **No Hyperion/Byfron on macOS** — it is Windows-only. No unusual/encrypted Mach-O sections.
- **Native AC telemetry module exists** (absent on iOS). Scans all loaded `.dylib` files
  and checks SIP status via obfuscated `dlopen("libSystem") + dlsym("csr_get_active_config")`.
  All 10 encrypted strings fully decrypted. Telemetry-only — no local enforcement.
- **P_TRACED debugger check is dead code** — `sub_101932D50` checks `kp_proc.p_flag & 0x800`
  but has zero callers.
- **No ptrace, csops, sandbox_check** imported. No jailbreak/injection file checks.
- **NativeCodeGen (JIT) is enabled** on macOS (disabled on iOS), with 7+ control FFlags.
- **Struct ABI differs from iOS** — `lua_State.gt` at `0x78` (vs iOS `0x70`),
  `global_State` at `L+0x28` (vs `L+0x30`), capability flags at `gs+0x4C8` (vs `0x4D0`).
- **Opcode multiplication factor is x203** (vs iOS x227).
- **Bytecode auth obfuscation tables are byte-identical** between iOS and macOS.
- **Signature verification uses same GF(2^128) Galois hash** as iOS.

---

## Structure

| Document | Contents |
|---|---|
| [`docs/AC_MODULE.md`](docs/AC_MODULE.md) | Native AC telemetry module: dylib scanner, SIP check, all 10 decrypted strings, call chain |
| [`docs/LUAU_VM.md`](docs/LUAU_VM.md) | Luau VM internals: luau_load, interpreter, opcode tables, NativeCodeGen |
| [`docs/STRUCT_ABI.md`](docs/STRUCT_ABI.md) | Struct ABI comparison macOS vs iOS: lua_State, global_State, Proto offsets |
| [`docs/BYTECODE_AUTH.md`](docs/BYTECODE_AUTH.md) | Bytecode signature verification: same GF(2^128) as iOS, all addresses |
| [`docs/SYSTEM_IMPORTS.md`](docs/SYSTEM_IMPORTS.md) | Full system import audit: sysctl, dlopen, mprotect, getenv — all callers traced |
| [`docs/FFLAGS.md`](docs/FFLAGS.md) | All security and bytecode FFlags with global addresses |

## Binary info

| Field | Value |
|-------|-------|
| Binary | `RobloxPlayer` (arm64, Apple Silicon) |
| Size | ~124 MB |
| Functions | 667,990 total (39,379 named) |
| SHA256 | `7383c15ad300950dd5309dcc432651cb9ee01284eeb34bb515a6cb2f119f473e` |

## Credits

Research by [@leeksov](https://github.com/leeksov).

## Disclaimer

For educational and security-research purposes only.

## License

MIT
