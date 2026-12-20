# Solana Starter

The Turbin3 cohort starter kit, with my week-1 work filled in.

## `ts/` — TypeScript

```bash
cd ts
yarn install
yarn <script>
```

| Folder | Scripts | Notes |
|---|---|---|
| `cluster1/` | `spl_init`, `spl_mint`, `spl_metadata`, `spl_transfer` | Create an SPL mint (6 decimals), mint to an ATA, attach Token Metadata (`createMetadataAccountV3`), transfer between ATAs |
| `cluster1/` | `nft_image`, `nft_metadata`, `nft_mint` | Upload an image and JSON metadata with the Irys uploader, then mint an NFT with Metaplex Umi `createNft` |
| `cluster1/` | `vault_*` | Client templates for the cohort's `wba_vault` program (init, deposit/withdraw SOL, SPL and NFT, close). These are still unfinished scaffolds (`???` placeholders). |
| `prereqs/` | `keygen`, `airdrop`, `transfer`, `enroll` | Prerequisite scripts (same flow as [`../airdrop`](../airdrop)) |
| `tools/` | `airdrop_to_wallet`, `base58_to_wallet`, `wallet_to_base58` | Interactive wallet helpers |

The cluster1 scripts read keypairs from local wallet files (`cluster1/wallet/wba-wallet.json`, `ts/Turbin3-wallet.json`, `ts/wba-wallet.json`). All of them are git-ignored.

## `rs/` — Rust

Prerequisite tasks as `cargo test` cases (`src/prereqs.rs`): keygen, base58 conversion, airdrop, transfer, enroll and update against the prerequisite program.

```bash
cd rs
cargo test keygen -- --nocapture
```
