# Zig is omni's only language

omni is written entirely in Zig, pinned to one version, because its explicit allocators and lack of hidden control flow expose exactly what this project exists to learn: page layout, the buffer pool and memory ownership.

## Considered Options

- **Rust**: mature tooling and many reference databases, but the borrow checker fights buffer pool and latch-crabbing code, pulling attention from database design to the language.
- **Zig with Rust in parts**: the C ABI between them means hand-marshalled boundaries, two toolchains and two half-learned languages; the from-scratch rule removes the crates that would justify it.
- **Go**: the first omni, dropped because the garbage collector hides memory management.
