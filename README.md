# mutable-globals

AST-based writable-global (`static`, `static mut`, `extern static`, interior-mutability macros, `global_asm!`) ownership inventory, lock-rank verifier, and CI drift gate for Rust kernels and embedded systems, extracted from [Cellos](https://github.com/dxsl-org/cellos).

## Usage

```bash
cargo install mutable-globals
mutable-globals --root . --config scripts/mutable-globals.toml --report docs/generated/mutable-globals.md --check
```

## License

Dual-licensed under Apache-2.0 or MIT.
