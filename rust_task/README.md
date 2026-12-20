# Rust Task — Rust Prerequisites

The Turbin3 prerequisite flow in Rust, built on `solana-sdk`, `solana-client` and `borsh`. Each step is a `#[test]` in `src/lib.rs`, so you run them one at a time with `cargo test`. The prerequisite program client in `src/programs/Turbin3_prereq.rs` is generated from its IDL with `solana-idlgen`.

| Test | What it does |
|---|---|
| `keygen` | Generates a new keypair and prints its bytes |
| `base58_to_wallet` / `wallet_to_base58` | Converts a private key between base58 (Phantom format) and a JSON byte array (Solana CLI format) |
| `airdop` | Requests 2 devnet SOL for `dev-wallet.json` |
| `transfer_sol` | Sends SOL to the Turbin3 address |
| `empty_wallet` | Transfers the full balance minus the fee |
| `enroll` | Calls `complete` on the prerequisite program with a GitHub handle |

## Run

```bash
cargo test keygen -- --nocapture
cargo test airdop -- --nocapture
```

The tests read keypairs from local `dev-wallet.json` / `Turbin3-wallet.json` files, which are git-ignored.
