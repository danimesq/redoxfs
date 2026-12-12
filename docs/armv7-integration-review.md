# 🌈 RedoxFS architecture and ARMv7 integration review

**Review date:** 2026-12-12  
**Reviewed revision:** `581378a4d6f4e2750478c1d010a65cdaca24cf03` (`main`)  
**Purpose:** document the current architecture and the integration work implied by bringing RedoxOS userspace up on ARMv7. This is a source review, not a code change.

## 🌈 Repository and scope

RedoxFS is the Redox OS filesystem implementation. Its README describes it as the default Redox filesystem, inspired by ZFS and adapted to a microkernel architecture. It advertises Linux/FUSE compatibility, copy-on-write, data/metadata checksums, transparent encryption and Unix file attributes. Those are project claims; this review did not independently benchmark or revalidate every advertised feature. The maintained 0.9.1 codebase already compiles for ARMv7; the remaining ARMv7 work discussed here concerns integration with the bootloader and Redox userspace, not adding architecture support to the filesystem crate.

This review inspected the source at the revision above. No build or test command was run.

## 🌈 On-disk model and core library

- `src/lib.rs` defines a 4 KiB `BLOCK_SIZE`, `RECORD_LEVEL = 5`, a 128 KiB record size, the `RedoxFS\0` signature and on-disk `VERSION = 8`.
- `src/header.rs` defines a 4 KiB header and `HEADER_RING = 256`. The header stores the filesystem UUID, size, generation, tree/allocator/release pointers and key slots.
- `src/block.rs` encodes block index and metadata in a 64-bit `BlockAddr`; `BlockPtr` stores the address and a 64-bit SeaHash checksum.
- `src/filesystem.rs` exposes `FileSystem<D: Disk>`. Opening scans for a valid header, selects the newest valid generation in the header ring, configures encryption and rebuilds allocator state.
- `src/transaction.rs` contains transaction and allocation/update machinery. Filesystem mutations use transactions, with commit and cleanup handling.
- The library is conditionally `no_std` when `std` is disabled. Mount adapters and command-line tools require `std`.

## 🌈 Disk abstraction and caching

- `src/disk/mod.rs` defines the async `Disk` trait: block reads, writes, batched writes and disk-size queries.
- Available backends include file, memory, sparse and, on RedoxOS, ring-based I/O.
- `src/disk/cache.rs` implements a 16 MiB block cache with FIFO eviction.
- `src/bin/mount.rs` constructs `FileSystem<DiskCache<DynDisk>>`, so the mount process uses this cache.
- Cache writes are write-through: the inner disk is written before cache entries are updated. TODO comments mention avoiding writes for unchanged blocks. This is not a write-back/delayed-commit cache.
- On RedoxOS, the mount binary attempts to open a `uring` handle and construct `DiskRing`; if unavailable, it falls back to `DiskFile`.

**Integration boundary:** `Disk` is the natural abstraction for a block-device backend. `DiskRing` is an I/O backend, not a VirtIO transport driver. The OS must first expose a usable block device/scheme; the filesystem process then opens it through the Redox path.

## 🌈 RedoxOS mount adapter

- `src/mount/mod.rs` selects the Redox adapter for `target_os = "redox"`; non-Redox builds select FUSE when enabled.
- `src/mount/redox/mod.rs` creates a Redox scheme socket, registers a synchronous scheme and services requests through `handle_sync`.
- The adapter handles send-fd, close and detach requests, and runs filesystem cleanup on unmount.
- The source explicitly notes that asynchronous file I/O is not yet supported by this scheme loop.
- `src/mount/redox/scheme.rs` implements filesystem scheme operations and handle/resource management.
- `src/mount/redox/resource.rs` implements file/directory resources, including reads, writes, mappings, metadata and directory enumeration.

**Integration implication:** RedoxFS already has a RedoxOS userspace filesystem adapter. ARMv7 support is not primarily a new filesystem protocol problem. It depends on the Redox kernel/userspace ABI, a working storage scheme, correct device/DMA support below it, and a RedoxFS binary built for the target.

## 🌈 Bootloader and encrypted-root relationship

- `src/bin/mkfs.rs` accepts `redoxfs-mkfs [--encrypt] DISK [BOOTLOADER]`.
- When a bootloader path is supplied, the tool reads it and passes its bytes to `FileSystem::create_reserved`.
- `create_reserved` writes reserved bytes at the start of the disk, padded to a block boundary, before creating filesystem structures.
- On RedoxOS, `src/bin/mount.rs` can read `REDOXFS_PASSWORD_ADDR` and `REDOXFS_PASSWORD_SIZE`, map the corresponding physical-memory range and retrieve the bootloader-provided password.

The README states that disk encryption is supported by the Redox bootloader, including loading the kernel from an encrypted partition. The code paths above show reserved bootloader data and password handoff mechanisms, but this review does not validate a complete encrypted ARMv7 boot.

## 🌈 Branch note: `write-caching`

The `write-caching` branch points to `219a77c27f561ad56a81a18a631c4ffe4762c528`. Compared with the reviewed `main`, GitHub reports it as diverged, one commit ahead and 85 commits behind, with a single commit titled **Write caching for mount handlers** (2026-05-07).

That commit introduces a `TxWrapper` with a one-second sync interval and a 64-block write-cache limit, and changes FUSE/Redox mount handlers to use it. The implementation has a TODO to make timeout synchronization automatic. Treat this branch as historical experimental work, not as a branch to merge wholesale into current `main`. Evaluate its transaction-wrapper idea separately against the current transaction API and synchronous Redox scheme loop.

## 🌈 Build and test surface

- `Cargo.toml` declares package version `0.9.1`, Rust edition 2024, and binaries for mount, archive, clone, mkfs and resize.
- Default features include `std`, logging and FUSE.
- The Redox target dependency set includes Redox-specific scheme and buffer-pool crates; FUSE is configured for non-Redox targets.
- `.gitlab-ci.yml` contains Linux and Redox build/test jobs. Linux tests run serially, with a comment noting possible FUSE races. The Redox job uses `redoxer`.
- `test.sh` exercises Redox tests, no-default-features library tests, default library tests, image creation, mounting and basic file operations.

CI configuration and test scripts were inspected, not executed.

## 🌈 Suggested ARMv7 integration sequence

1. Freeze the bootloader-to-kernel ARMv7 handoff contract, including FDT, memory map and MMU/cache state.
2. Bring up the ARMv7 Redox kernel and confirm the userspace syscall/scheme ABI used by RedoxFS.
3. Implement the platform storage transport and expose a block-device scheme. For QEMU ARM `virt`, account for VirtIO-MMIO rather than assuming the existing PCI path is sufficient.
4. Confirm the RedoxFS mount binary can open the resulting disk scheme. Its Redox path already supports `DiskRing` with a `DiskFile` fallback, subject to kernel interfaces being available.
5. Build the RedoxFS binary and dependencies for the ARMv7 Redox target. The `no_std` core helps library portability but does not replace the `std`-based mount process.
6. Validate unencrypted create/mount/read/write/unmount first. Test bootloader-reserved data and encrypted-root password handoff separately after basic storage is stable.

## 🌈 Conclusion

RedoxFS is an existing filesystem with a Redox-specific scheme adapter and a generic async block-device abstraction. Integrate the existing 0.9.1 build after the ARMv7 kernel exposes a stable storage scheme; do not rewrite the filesystem or bump its crate version merely for ARMv7.

`ARMv7 boot handoff → Redox kernel/userspace ABI → DT/device discovery → storage transport/driver → block scheme → RedoxFS mount process → root filesystem`

This document records source inspection only. No RedoxFS source files, branches or runtime behavior were changed.
