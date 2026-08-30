# Bytecode Signature Verification — macOS

Same GF(2^128) Galois hash architecture as iOS. The authentication pipeline
is structurally identical — same function sizes, same magic constants, same
obfuscation lookup tables.

## Call chain

```
luau_load (0x102C29870, 5916B)
  → bytecode_authenticate (0x1014FFE90, 520B)
      ├─ parse_signature_trailer (0x1015000E8, 668B)
      │    ├─ detect_sig_v1 / detect_sig_v2
      │    └─ verify_hash_galois (0x1015010A8)
      ├─ telemetry_report (0x101500418, 1200B)
      └─ stats_increment (0x101500958)
```

## bytecode_authenticate — `0x1014FFE90`

Same decompiled logic as iOS (magic constant `-991146299` = `0xC4EC4EC5`):

```c
v6 = parse_signature_trailer(&xmmword_1076E0720, bytecode, &trailer);
v8 = T_values[T_index2[T_index1[(int)v6]] % 10] / 7 - 157;

// Capability bit clear (different offset from iOS)
if (-991146299 * (v8 / 0xA9) >= 0x13B13B14)
    *(DWORD*)(*(QWORD*)(a1 + 40) + 1224) &= ~0x40000000u;
    //                     ^0x28    ^0x4C8
    // iOS:  *(a1 + 48) + 1232  = L+0x30, gs+0x4D0

// Build 8-bit flags and send telemetry
// ... identical to iOS ...

return (v8 / 0x895 - 13 * v14) != 0;
```

## Telemetry fields

Same `cr_*` fields as iOS:

| Field | macOS string addr |
|-------|------------------|
| `cr_env` | `0x10656E445` |
| `cr_err` | `0x10656E44C` |
| `cr_sigver` | `0x10656E453` |
| `cr_sigid` | `0x10656E45D` |
| `cr_sig` | `0x10656E466` |

## Signature format

Same as iOS:
- **Version 0:** 40-byte trailer, magic `0x94A9D232`
- **Version 1:** 24-byte trailer, magic `0xC432`/`0x6A`, signature ID `0x74110D70`
- **Version 2:** unsupported (returns 5)

## Bytecode FFlags

| FFlag | Global | Purpose |
|-------|--------|---------|
| `RbxmBytecodeDisablePrehash` | `byte_1071E92C8` | Disable pre-hashing |
| `LoadBytecodeWithSignatureAsHashKey` | `byte_1071E92E0` | Use sig as hash key |
| `RemoveBytecodeCopyOnLoad` | `byte_1071E92F8` | Skip bytecode copy |
| `GameLdrPerformanceCheckLimit` | `dword_1071E9208` | Performance threshold |
