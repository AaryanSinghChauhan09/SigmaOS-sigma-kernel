# AGENTS — SigmaOS-sigma-kernel

SigmaOS no_std bare-metal kernel with MM, VFS, and virtio drivers.

Automated agents working on this component must:
- Maintain `#![forbid(unsafe_code)]` where applicable (except low-level kernel/MM/driver modules).
- Keep all code and documentation SigmaOS-native (no foreign distro references).
- Run `cargo test --offline --lib` before committing (the `no_std` binary target cannot compile with tests).
- Keep `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date.
- Use `panic = "abort"` profile for release builds (no_std kernel requirement).
