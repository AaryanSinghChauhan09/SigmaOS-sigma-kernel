# SigmaOS-sigma-kernel

SigmaOS sigma-kernel - modular Rust crate for the SigmaOS system

- **Category:** Kernel
- **Engine:** kernel_core
- **Language:** Rust

## Build & Test

```sh
cargo build
cargo test --offline --lib   # no_std crate: use --lib, not the bin target
```

Part of the SigmaOS multi-repository component ecosystem.

## See Also

Related SigmaOS **Core System** repositories:

- [SigmaOS-sigma-sh](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-sh) — SigmaOS interactive userspace shell
- [SigmaOS-sigma-sys](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-sys) — SigmaOS syscall ABI & userspace interface
- [SigmaOS-initramfs](https://github.com/AaryanSinghChauhan09/SigmaOS-initramfs) — SigmaOS initramfs builder & hook planner
- [SigmaOS-sigma-bootloader](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-bootloader) — SigmaOS bootloader
- [SigmaOS-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-installer) — SigmaOS system installer
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — SigmaOS live & installable ISO builder
