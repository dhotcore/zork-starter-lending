# CrossChainLending (Zork Starter Template)

**Live dApp (GitHub Pages):** https://dhotnetworks.github.io/zork-starter-lending/

1-click starter template for Cross-Chain Lending protocols in Zork (collateralized borrow/repay, liquidation branching, note resources, Chainlink automation, String/Bytes market tags).

Compiles from a single `.zork` source file to:
- **EVM**: native bytecode (`.bin`), strict Yul (`.yul`), and Keccak-256 ABI (`.abi.json`) — Shanghai / Cancun / Osaka
- **Solana**: LLVM IR (`.ll`), Anchor-style IDL (`.idl.json`), and zero-dependency `no_std` Rust SBF crate (`.rs`)
- **Formal Verification**: Z3 SMT invariant proofs via `zorkc verify`

## Quick Start

```bash
cargo install zorkc

# Type-check & verify invariants with Z3
zorkc check lending.zork
zorkc verify lending.zork

# Build for both EVM and Solana
zorkc build lending.zork --target all -o out

# Run live local Anvil EVM tests (requires Foundry anvil/cast + solc)
python3 test_live_anvil.py
```

## Verified Coverage
- **Live EVM (Anvil)**: 140/140 PASS (35 × 4 variants) (Shanghai native `.bin`, Cancun native `.bin`, `solc` Yul Shanghai, `solc` Yul Cancun)
- **Live Solana (Agave 4.4.2)**: 66/66 PASS (33 .ll + 33 .rs) (both `.ll` SBPF v3 and `.rs` SBF)

Built with [Zork](https://github.com/DHOTNetworks/zork).
