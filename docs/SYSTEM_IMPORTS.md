# System Import Audit — macOS RobloxPlayer

## Imports NOT found

| Import | Status |
|--------|--------|
| `ptrace` | **NOT IMPORTED** |
| `csops` | **NOT IMPORTED** |
| `sandbox_check` | **NOT IMPORTED** |
| `proc_listpids` | **NOT IMPORTED** |
| `vm_protect` / `mach_vm_protect` / `mach_vm_read` | **NOT IMPORTED** |
| `SecTrustEvaluate` / `SecCodeCheckValidity` | **NOT IMPORTED** |
| String `DYLD_INSERT_LIBRARIES` | **NOT PRESENT** |

## Imports found

| Import | Address | Callers | Purpose |
|--------|---------|---------|---------|
| `sysctl` | `0x107BCD380` | 13 | Hardware info, Crashpad, 1 dead P_TRACED check |
| `sysctlbyname` | `0x107BCD388` | 34 | CPU/memory queries, OpenSSL |
| `task_info` | `0x107BCD3A8` | 3 | TASK_VM_INFO, TASK_BASIC_INFO memory monitoring |
| `proc_pidinfo` | `0x107BCCE88` | 1 | FD count monitoring |
| `mprotect` | `0x107BCCDA0` | 23 | Luau JIT, libsodium, OpenSSL |
| `dlopen` | `0x107BCC9E8` | 13 | Framework loading, **1 AC use** |
| `dlsym` | `0x107BCC9F0` | 48 | Symbol resolution, **1 AC use** |
| `dladdr` | `0x107BCC9D0` | 1 | OpenSSL dlfcn_pathbyaddr |
| `getenv` | `0x107BCCB28` | 34 | TMPDIR/HOME/PATH, boost, OpenSSL |
| `_NSGetEnviron` | `0x107BCC6A8` | 6 | Chromium process spawning |
| `fork` | `0x107BCCA98` | 4 | Chromium process spawning, Crashpad |
| `_dyld_image_count` | `0x107BCC798` | 1 | **AC module** dylib scanner |
| `_dyld_get_image_name` | `0x107BCC790` | 1 | **AC module** dylib scanner |
| `access` | `0x107BCC448` | many | SQLite, boost::filesystem |
| `stat`/`lstat`/`fstat` | various | many | Filesystem infrastructure |

## Dead code: P_TRACED check

`sub_101932D50` uses `sysctl(CTL_KERN, KERN_PROC, KERN_PROC_PID, getpid())` to
check `kp_proc.p_flag & P_TRACED (0x800)`. Has **zero callers** and **zero data
references** — completely dead code.

## AC-related imports

Only `dlopen`, `dlsym`, `_dyld_image_count`, and `_dyld_get_image_name` are used
for anti-cheat purposes, all within the AC module at `0x10525BA44`–`0x10525DE34`.
