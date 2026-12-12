# RedoxFS ARMv7 integration plan

**Status:** integration planning. The maintained RedoxFS 0.9.1 codebase already compiles for ARMv7; this document does not propose a new filesystem port or claim that the complete Redox userspace/runtime integration is finished.

**Planning baseline:** 2026-12-12. Reviewed source baseline: RedoxFS 0.9.1.

## Objective

Integrate the existing RedoxFS 0.9.1 ARMv7 build into the Rdux ARMv7 operating-system stack. The remaining work is not to make the filesystem compile for ARMv7, but to validate the bootloader-facing API, Redox userspace mount process, disk backend, command-line tools, dependencies, and persistent filesystem behavior on the target.

Do not rewrite the filesystem or its on-disk structures merely to add ARMv7. Prefer the existing generic filesystem core and disk abstraction, with target-specific work isolated to adapters and dependencies.

## Keep the current boot milestone separate

The current ARMv7 bootloader bring-up uses RedoxFS 0.8 and aims to reach the real kernel entry (`startup::kmain`). This plan does not require changes to this repository for that milestone.

Only investigate or modify the current filesystem source if a reproducible defect or target limitation in RedoxFS 0.8 is isolated. The planned RedoxFS 0.9.1 async-API integration belongs after the current boot milestone and the broader ARMv7 system bring-up have established the interfaces it needs.

## Separate the two ARMv7 environments

### 1. Bootloader / bare-metal core

The bootloader needs the filesystem core in a no_std environment to open the boot filesystem and load the kernel.

Validate:

- ARMv7-A/AArch32 target configuration, endianness, pointer width, and alignment;
- `no_std` compilation of the RedoxFS library and its complete transitive dependency graph;
- allocator and cryptography code on the selected target;
- the bootloader's disk adapter against the exact RedoxFS API;
- bounded memory use and stack requirements during filesystem open and kernel loading;
- read-only boot behavior and fail-closed handling of unsupported writes.

The Rust bare-metal target (for example, `armv7a-none-eabi`) is a compiler target, not proof of a complete Redox ARMv7 userspace target. Verify target properties and generated artifacts with the pinned toolchain.

### 2. Redox ARMv7 userspace

The mounted filesystem process and its tools use `std` and Redox system interfaces. A successful no_std library build does not validate these binaries.

Validate the Redox ARMv7 target and all required dependencies for:

- the mount process and Redox scheme adapter;
- `redox_syscall`, `libredox`, `redox-scheme`, `redox-rings`, and buffer-pool interfaces used by this revision;
- the synchronous scheme path and ring-based I/O path, or a clearly documented fallback where ring support is not yet available;
- filesystem utilities needed to create, populate, inspect, clone, resize, and repair images;
- compiler runtime, libc/Relibc, signals, mappings, file-descriptor operations, and other target-specific dependencies.

Audit dependencies that are currently unconditional but may be host/tool-only for this target, including `libc` and `pollster`. Make dependencies optional or target-specific only when the actual source usage and feature graph prove that doing so is correct. Do not remove a dependency merely because it looks host-specific.

## Async disk API and adapter requirements

The existing 0.9.1 `Disk` trait is async and uses `trait-variant` to generate a `Send`-capable variant. This API may require an integration change in the bootloader, but it does not imply a RedoxFS version upgrade.

The ARMv7 integration must:

- implement async block reads and writes with correct block addressing and byte-count results;
- implement batched writes or explicitly validate the default sequential implementation;
- return disk size in bytes;
- correctly handle short I/O, partial final blocks, zero-length buffers, and out-of-range access;
- preserve buffer and device ownership until each async operation completes;
- avoid blocking executors or polling loops that cannot make progress;
- prove any `Send` requirement for MMIO-backed state without an unjustified `unsafe impl Send`.

The current bootloader's VirtIO-MMIO adapter is a bootloader concern, not a RedoxFS filesystem implementation. If the adapter must satisfy the future generated Send trait, redesign its ownership representation and synchronization deliberately; do not hide the issue with an unsafe marker implementation.

## Dependency compatibility

The reviewed manifest declares `redox_syscall = 0.9.5`, while the kernel repository's local syscall package is version 0.10.0. Compare the actual public APIs and ABI behavior used by RedoxFS with the kernel revision before changing either version.

Check AArch32 support in the exact versions of every target dependency. Do not invent or approximate syscall assembly, register conventions, or target cfg support. If an upstream dependency lacks the required ARM target support, isolate a justified patch or alternative and add tests for the affected behavior.

The crate version (0.9.1) is separate from the on-disk filesystem format constant (currently `VERSION = 8`). ARMv7 support must preserve the existing format unless a separately reviewed format migration is explicitly designed, versioned, and tested.

## Suggested implementation sequence

1. Pin the existing 0.9.1 source revision and document the toolchain/target used for the already-working ARMv7 compilation.
2. Preserve a reproducible no_std ARMv7 build as a regression check; do not treat it as an uncompleted port.
3. Add or run focused integration tests for disk-unit conversions, unaligned/partial I/O, and error propagation where the bootloader adapter needs them.
4. Build the Redox userspace mount process and each required tool for the ARMv7 Redox target, recording any missing target dependency separately from core-library compilation.
5. Validate the mount process against a kernel-provided storage scheme.
6. Exercise filesystem creation, open, read, write, unmount, remount, and reboot on QEMU.
7. Repeat on the physical ARMv7 board when its storage driver and userspace are ready.
8. Record the exact supported integration targets and known limitations. Do not bump the crate version for ARMv7 support alone; publish a new version only for an actual code change or fix that independently justifies a release.

## Acceptance criteria

Distinguish the existing ARMv7 compilation capability from full-system integration. The core already compiles for ARMv7; do not describe that work as a pending filesystem port. Claim complete Redox ARMv7 integration only after the bootloader-facing API and Redox userspace/tooling are validated.

Required evidence includes target triple/toolchain, dependency lockfile, no_std build logs, userspace build logs, disk-adapter tests, filesystem image tests, QEMU serial/runtime evidence, and physical-board results where claimed.

A compiled library is not a mounted filesystem. A mounted image under Linux/FUSE is not evidence of Redox ARMv7 support. Keep each level of support explicit.
