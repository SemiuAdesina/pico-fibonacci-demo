# Pico zkVM Fibonacci Demo

A working demonstration of [Pico zkVM](https://docs.brevis.network/writing-apps/programs) by Brevis Network - a modular, performant zero-knowledge virtual machine.

## What This Demo Shows

- Complete zkVM workflow: From source code to verified proof
- Pico's modular architecture: RISCV → RECURSION → EVM pipeline
- Real performance metrics: Actual proof generation times and cycle counts
- Working ELF binary: Ready-to-run RISC-V executable

## Results

```
Build: riscv32im-pico-zkvm-elf (140KB)
Proof: 2 chunks, 5,962 cycles, ~13 seconds
Verification: SUCCESS
Fibonacci(100) = (3314859971, 2425370821)
```

## Setup & Run

### Prerequisites
- Rust nightly-2025-08-04
- pico-cli

### Installation
```bash
# Install Rust toolchain
rustup install nightly-2025-08-04
rustup component add rust-src --toolchain nightly-2025-08-04

# Install pico-cli
cargo +nightly-2025-08-04 install --git https://github.com/brevis-network/pico pico-cli
```

### Build & Prove
```bash
# Build the RISC-V ELF
cd app
cargo pico build

# Generate proof
cd ../prover
RUST_LOG=info cargo run --release
```

## Project Structure

```
Fibonacci/
├── app/                    # RISC-V program source
│   ├── src/main.rs        # Fibonacci implementation
│   └── elf/               # Built ELF binary
├── lib/                   # Shared utilities
├── prover/                # Proof generation
└── Cargo.toml            # Workspace configuration
```

## Technical Details

- Target: riscv32im-risc0-zkvm-elf
- Proving backend: KoalaBear (STARK)
- Chunk size: 131,072 cycles
- Memory: Efficient allocation without leaks

## Why Pico

- Modularity: Interchangeable proving backends
- Performance: Industry-leading proof generation speeds
- Flexibility: Custom proving pipelines
- Extensibility: App-specific circuits/coprocessors

## Learn More

- [Pico Documentation](https://docs.brevis.network/writing-apps/programs)
- [Brevis Network](https://brevis.network)
- [GitHub Repository](https://github.com/brevis-network/pico)

---

Built using Pico zkVM
