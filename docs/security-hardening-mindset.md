# RedoxFS security hardening mindset

**Status:** Engineering policy and review checklist. This document is not a security audit and does not certify the filesystem.

## Threat model and trust boundaries

RedoxFS parses persistent on-disk structures and exposes their contents through userspace filesystem interfaces. Disk images may be truncated, corrupted, maliciously crafted, replayed from older states, or modified concurrently. Assume every byte from a disk, image, FUSE endpoint, Redox scheme, or async backend is untrusted.

The boundary includes the Disk trait and backends, filesystem headers and trees, block pointers, checksums, allocator state, transactions, compression, encryption/key slots, caches, mount adapters, directory entries, file handles, and command-line tools.

## Core rules

1. **Parse, do not trust.** Validate signatures, format versions, lengths, offsets, block levels, pointer encodings, checksums, generations, and relationships before use.
2. **Use checked arithmetic.** Block conversions, byte offsets, record sizes, allocation counts, file sizes, and directory lengths must not wrap. Return defined errors for invalid values.
3. **Bound resource consumption.** Bound header scans, tree depth, record expansion, decompression output, directory enumeration, allocation, retries, and cache growth.
4. **Fail closed.** Do not expose partially validated data, silently reinterpret unknown formats, or continue after integrity failure.
5. **Keep transactions crash-safe.** Define write ordering, durability, commit points, cleanup, and recovery. Test interruption at every persistence boundary.
6. **Separate integrity from authenticity.** Checksums detect corruption but do not authenticate an image or prevent rollback. State precisely what each checksum and encryption mode guarantees.
7. **Treat async backends as adversarial.** Validate short reads/writes, completion ordering, buffer lifetime, cancellation, concurrent access, and error propagation.
8. **Minimize secret exposure.** Never log passwords, keys, plaintext blocks, or key-slot contents. Minimize copies and lifetime; document zeroization and ownership.
9. **Keep adapters narrow.** The filesystem core must not assume a particular kernel driver, VirtIO transport, FUSE behavior, or Redox scheme implementation.

## Filesystem-specific attack surfaces

### On-disk format and metadata
- Validate the RedoxFS signature and supported on-disk VERSION independently of the Rust crate version. Crate 0.9.1 and format version 8 are distinct values.
- Validate the 4 KiB header, header-ring location, generation ordering, filesystem size, UUID, key slots, tree pointers, allocator/release pointers, and reserved fields.
- Validate BlockAddr level/index encoding and ensure every referenced block lies within the declared filesystem extent.
- Verify checksums before trusting metadata or returning data. Treat mismatch as an integrity failure, not a reason to follow another unchecked pointer.
- Treat generation rollback and replay as separate threats. A valid older header is not necessarily the latest trusted state.

### Transactions and allocator
- Document persistence ordering for data, metadata, allocation logs, header-ring updates, and release lists.
- Inject I/O failures before and after every write/flush/commit boundary. Reopening must yield the previous committed state or the new committed state, never a mixed allocator/tree state.
- Check allocator arithmetic and node block counters. Avoid panic-based handling for values derived from disk metadata.
- Ensure deallocated blocks cannot be reused before release metadata is durably committed.
- Exercise full-disk, fragmentation, repeated cleanup, interrupted commit, and corrupted allocator cases.

### Compression, encryption, and keys
- Bound decompression output before allocating or writing. Reject impossible compressed lengths, expansion sizes, and record sizes.
- Treat encryption as confidentiality, not metadata authenticity unless the selected construction explicitly authenticates data. Document AES-XTS guarantees and limitations accurately.
- Validate key-slot parameters before expensive cryptographic work and apply reasonable work limits to password derivation.
- Never log passwords, derived keys, plaintext, or decrypted metadata.
- Review bootloader/mount handoff, including REDOXFS_PASSWORD_ADDR and REDOXFS_PASSWORD_SIZE. Validate size, alignment, ownership, and lifetime before mapping.

### Disk abstraction, cache, and async I/O
- Define whether offsets are filesystem block indices, byte offsets, or device sectors for every backend, and whether results are byte or block counts.
- Require exact or explicitly short-I/O semantics. A partial read must never be mistaken for a complete metadata block.
- For DiskCache, test stale reads, write-through failure, coherence, eviction, concurrent operations, and underlying-disk failure.
- For async Disk, verify completion ordering, cancellation, wakeups, buffer ownership, and device lifetime.
- Keep Redox DiskRing and DiskFile fallback behavior explicit. A fallback is not evidence that ring semantics were validated.

### Mount adapters and tools
- Validate scheme request sizes, file handles, offsets, flags, path components, directory-entry lengths, mapping requests, and resource lifetime.
- Prevent path traversal, stale-handle reuse, cross-resource confusion, and use-after-close.
- Ensure unmount cleanup is idempotent and does not free resources still referenced by active requests.
- Treat archive extraction, clone, resize, mkfs, and mount images as untrusted. Prevent traversal and symlink escapes; define safe overwrite behavior.
- Prefer least privilege. Rootless operation should be normal where supported; document when raw block access requires elevation.

## ARMv7 and cross-platform discipline

A no_std ARMv7 library build does not prove Redox userspace tools, mount adapters, syscall interfaces, or persistent storage work on ARMv7. Keep bare-metal bootloader integration separate from std userspace integration. Validate AArch32 pointer widths, alignment, 64-bit file offsets, syscall structures, target dependencies, and storage semantics.

The current bootloader bring-up on RedoxFS 0.8 and planned 0.9.1 async adapter migration are separate milestones. Do not change the active 0.8 path unless a reproducible defect is isolated. Do not change the on-disk format merely to resolve an API mismatch.

## Review checklist

- [ ] On-disk lengths, pointers, offsets, levels, and sizes are validated.
- [ ] Arithmetic is checked and malformed metadata returns errors rather than panics.
- [ ] Corruption, truncation, invalid checksums, unsupported versions, and hostile pointers have regression tests.
- [ ] Transaction crash consistency is tested with injected failures.
- [ ] Decompression and metadata traversal have resource limits.
- [ ] Encryption/checksum guarantees are accurate; authenticity and rollback are not overstated.
- [ ] Secrets are excluded from logs and have a defined lifetime/zeroization policy.
- [ ] Every disk backend tests partial I/O, boundaries, errors, and cancellation where applicable.
- [ ] Cache coherence and write-through failure behavior are tested.
- [ ] Mount and archive tools test traversal, invalid paths, stale handles, and cleanup.
- [ ] Host/FUSE, QEMU, and physical-board evidence are reported separately.

## Evidence discipline

Label claims as **implemented**, **unit-tested**, **integration-tested**, **QEMU-tested**, **physical-hardware-tested**, or **not yet validated**. A Linux/FUSE mount is not proof of Redox kernel integration. A compiled ARMv7 library is not proof of a working Redox ARMv7 filesystem. Checksums are not signatures, and encryption is not a substitute for safe parsing or transaction correctness.

For each finding, record malicious input or failure injection, violated invariant, impact, reproduction, mitigation, regression test, and remaining limitations.
