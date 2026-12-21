# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `856f3a0`)
- Add SECURITY.md (2026-12-02, `7bd58d3`)
- Add docs directory (2026-12-02, `53770d2`)
- Add CHANGELOG.md (2026-12-02, `da96b6f`)
- Add dead_code and unused allows for kernel binary (2026-11-29, `5fa8f92`)
- Add clippy allow for kernel binary target (2026-11-29, `fff2ff9`)
- Add /proc virtual filesystem: FsKind::Proc, 6 generated files, EROFS writes (2026-11-27, `b9df60d`)
- Implement MOUNT/UMOUNT + MOUNTLIST(38): VFS mount table is now real (2026-11-27, `ebd75c4`)
- Add STATFS(37): Vfs::statfs longest-prefix mount lookup -> (kind, node_count) (2026-11-27, `ad5da19`)
- Implement fork(2): full address-space copy (2026-11-27, `965fe10`)
- Add auxv to the initial process stack (2026-11-26, `22118c7`)
- Implement STAT syscall (file metadata) (2026-11-26, `5326ddf`)
- Add PROCINFO syscall exposing the process table (2026-11-26, `e0813d9`)
- Add MEMINFO syscall for frame-allocator stats (2026-11-26, `3d45180`)

### Fixed

- Fix virtio_gpu transfer_to_host_2d wire format (2026-12-07, `983249b`)
- add shebang and exec bit to tools-sigmaos.sh (2026-11-29, `214bfa4`)
- add panic=abort profile and cfg(not(test)) to panic_handler for no_std kernel (2026-11-29, `fefbc2f`)
- resolve clippy warnings in kernel code (2026-11-29, `8eb7cd6`)
- Fix PS/2 keyboard input wedging the first fd0 read (2026-11-26, `0643701`)
- Fix user-process crashes: phys-contiguous alloc, zeroed page tables, load bias (2026-11-26, `64297b3`)
- silence rustc warnings in kernel test builds (2026-11-26, `6e945b8`)

### Changed

- allow static_mut_refs in kernel bin (deliberate no_std model) (2026-12-07, `b1e01ee`)
- fail fast instead of faking ISO build/install (2026-12-07, `cc90738`)
- Document --lib test target for no_std kernel crate (2026-12-01, `58f0746`)
- Set panic=abort for dev profile on no_std kernel crate (2026-11-29, `0706cac`)
- Apply cargo fmt (2026-11-29, `d9b1601`)
- Update AGENTS.md with standard format (2026-11-29, `14622d3`)
- sys_kill: full fatal-by-default signal table (HUP INT QUIT ABRT KILL USR1 USR2 ALRM TERM) (2026-11-27, `455f7d6`)
- correct stale ENOSYS comments on fork/exec svc stubs (2026-11-27, `2410b4d`)
- DMESG syscall + 16KiB log ring buffer (2026-11-27, `8b71c2c`)
- wait-any-child + fix resource leak on blocked wait (2026-11-27, `6f516ce`)
- implement exec(2) — process image replacement (2026-11-27, `ac1e848`)
- raise fd/pipe capacity for real workloads (2026-11-26, `55e10a7`)
- blocking pipes + launch pipeline fd plumbing (2026-11-26, `9522487`)
- stderr_fd redirect: SPAWN arg6 + fd2 write rerouting (2026-11-26, `9bd90f0`)
- stdin_fd redirect: SPAWN arg5 + fd0 read rerouting (2026-11-26, `f56cc10`)
