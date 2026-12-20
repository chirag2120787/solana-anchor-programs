# Solana Anchor Programs

On-chain programs and client scripts I wrote during the Turbin3 Solana builders cohort (Q4 2024). The repo has Rust smart contracts built with the [Anchor](https://www.anchor-lang.com/) framework: a SOL vault, a token escrow, an NFT staking program with reward points, and **D3vRep**, my capstone, an on-chain developer-reputation profile. It also has the TypeScript and Rust scripts from the cohort prerequisites and from week 1 (keypairs, airdrops, SOL/SPL transfers, token metadata and NFT minting with Metaplex Umi). Every program uses PDAs and cross-program invocations (CPIs), and each one has an Anchor TypeScript test suite.

## Programs

| Program | What it does | Accounts / PDAs | Instructions | Key concepts |
|---|---|---|---|---|
| [**Vault**](./anchor-vault-2024) | A per-user SOL vault. Users deposit lamports into a PDA and withdraw them again. | `vault` — system account PDA, seeds `[signer]` | `deposit(lamports)`, `withdraw(lamports)` | PDA derivation, System Program `transfer` CPI, PDA signing with `CpiContext::new_with_signer` |
| [**Escrow**](./anchor-escrow-q4-2024-main) *(work in progress)* | A trustless token swap. The maker locks `mint_a` tokens in a vault, and the trade settles when a taker sends `receive` units of `mint_b`. | `Escrow` state PDA, seeds `["escrow", maker, seed]`. `vault` ATA owned by the escrow PDA | `Make` (init escrow + deposit) and `Refund` (return tokens + close vault) account contexts are written; `Take` is still a draft. The `#[program]` module only exposes a placeholder `initialize` so far | SPL Token Interface (`transfer_checked`, `close_account`), associated token accounts, `has_one` / `close` constraints |
| [**NFT Staking**](./NFT-staking-main) | Stake NFTs from a verified collection, earn points per day staked, and claim the points as SPL reward tokens. | `StakeConfig` PDA `["config"]`; rewards mint PDA `["rewards", config]`; `UserAccount` PDA `["user", user]`; `StakeAccount` PDA `["stake", mint, config]` | `initialize_config`, `initialize_user`, `stake`, `unstake`, `claim` | Metaplex Token Metadata (collection verification, `FreezeDelegatedAccount` / `ThawDelegatedAccount` CPIs), token `approve`/`revoke`, PDA mint authority + `mint_to`, freeze period with `Clock`, custom errors |
| [**D3vRep**](./d3vrep-anchor) *(capstone)* | An on-chain developer profile that links a wallet to a GitHub username and holds a reputation score. | `DeveloperProfile` PDA, seeds `["developer", user]` | `register_developer(github_username)`, `update_profile(Option<username>)`, `deactivate_profile` (closes the account and returns the rent) | `InitSpace` / `max_len` sizing, owner constraints, input validation with custom errors, account closing |

### Scripts & exercises

| Folder | Contents |
|---|---|
| [`airdrop/`](./airdrop) | TypeScript prerequisite tasks: generate a keypair, request a devnet airdrop, transfer SOL, empty a wallet (a transfer that subtracts the fee), and call the Turbin3 prerequisite program (`complete`) through its IDL with Anchor. |
| [`rust_task/`](./rust_task) | The same prerequisite flow in Rust (`solana-sdk`, `solana-client`): keygen, base58 ⇄ byte-array wallet conversion, airdrop, transfer, empty wallet and enrollment, written as `cargo test` cases. |
| [`solana-starter-master/`](./solana-starter-master) | The cohort starter kit. `ts/cluster1` has the week-1 SPL token scripts (create mint, mint, metadata, transfer) and the NFT scripts (upload the image and metadata with Irys, mint with Umi), plus vault client templates. `ts/tools` has wallet helpers. `rs/` has the Rust prerequisites. |
| [`dev-rep/`](./dev-rep) | The Next.js frontend for the D3vRep capstone (see below). |

## Tech stack

- **On-chain:** Rust, Anchor 0.30.1 (`anchor-lang`, `anchor-spl` with Token Interface and Metadata), Metaplex Token Metadata
- **Clients & tests:** TypeScript, `@coral-xyz/anchor`, `@solana/web3.js`, `@solana/spl-token`, Metaplex Umi, Mocha/Chai via `ts-mocha`
- **Rust clients:** `solana-sdk`, `solana-client`, `borsh`, `solana-idlgen`
- **Frontend:** Next.js 15 (App Router), React 19 RC, Tailwind CSS, Solana Wallet Adapter, `tweetnacl`
- **Networks:** localnet (`solana-test-validator`) and devnet

## Repository layout

```
.
├── anchor-vault-2024/            # Anchor: SOL vault (deposit / withdraw)
├── anchor-escrow-q4-2024-main/   # Anchor: SPL token escrow (WIP)
├── NFT-staking-main/             # Anchor: NFT staking + reward token
├── d3vrep-anchor/
│   └── d3vrep-onchain/           # Anchor: capstone developer-profile program
├── dev-rep/                      # Next.js: capstone frontend
├── airdrop/                      # TS: prerequisite scripts
├── rust_task/                    # Rust: prerequisite scripts as tests
└── solana-starter-master/
    ├── ts/                       # TS: SPL / NFT / vault scripts + tools
    └── rs/                       # Rust: prerequisite scripts
```

Each Anchor project follows the standard layout: `programs/<name>/src` (with `instructions/`, `state/` and `errors.rs` in the larger programs), `tests/*.ts` and `Anchor.toml`.

## Building & testing

**Prerequisites:** Rust, the [Solana CLI](https://docs.solanalabs.com/cli/install), [Anchor CLI 0.30.x](https://www.anchor-lang.com/docs/installation) (via `avm`), Node.js and Yarn, and a local keypair at `~/.config/solana/id.json` (`solana-keygen new`).

### Anchor programs

```bash
cd anchor-vault-2024          # or NFT-staking-main, d3vrep-anchor/d3vrep-onchain, ...
yarn install
anchor build                  # compile the program and generate the IDL + TS types
anchor test                   # start a local validator, deploy, run tests/*.ts
```

Notes:
- `NFT-staking-main` clones the Metaplex Token Metadata program from mainnet into the test validator (see `[test.validator]` in `Anchor.toml`), so its tests need network access.
- In `d3vrep-onchain`, `Anchor.toml` targets **devnet** with a local wallet file (`./Turbin3-wallet.json`, not committed). To test on localnet, set `cluster = "Localnet"` and point `wallet` at your own keypair. The program ID in `Anchor.toml` also differs from `declare_id!`, so run `anchor keys sync` before deploying.
- The escrow test file is commented out while the program is still in progress.

### TypeScript scripts

The scripts read a keypair from a local, git-ignored file (for example `dev-wallet.json`, `Turbin3-wallet.json` or `wba-wallet.json`). Generate one with the `keygen` script first, then fund it on devnet.

```bash
cd airdrop
yarn install
yarn keygen        # print a new keypair; save the byte array to dev-wallet.json
yarn airdrop       # 2 devnet SOL
yarn transfer      # send 0.01 SOL
yarn enroll        # call the Turbin3 prerequisite program

cd ../solana-starter-master/ts
yarn install
yarn spl_init && yarn spl_mint && yarn spl_transfer
yarn nft_image && yarn nft_metadata && yarn nft_mint
```

### Rust exercises

```bash
cd rust_task                    # or solana-starter-master/rs
cargo test keygen -- --nocapture
cargo test airdop -- --nocapture
```

## Capstone: D3vRep

**D3vRep** is an on-chain reputation layer for developers: a wallet-owned profile, tied to a GitHub identity, that will eventually carry a reputation score computed from open-source contributions.

**On-chain program** ([`d3vrep-anchor/d3vrep-onchain`](./d3vrep-anchor)):
- One `DeveloperProfile` PDA per wallet (`["developer", wallet]`), storing the wallet, GitHub username (max 39 characters, GitHub's limit), `metrics_hash`, `reputation_score`, `registered_at` / `last_updated` timestamps and an `is_active` flag.
- `register_developer` creates the profile, `update_profile` changes the GitHub username, and `deactivate_profile` closes the PDA and returns the rent to the owner. Only the owning wallet can update or close its profile.
- An `update_reputation_score` helper is written but not exposed as an instruction yet.
- Mocha tests cover register, update and deactivate.

**Frontend** ([`dev-rep`](./dev-rep)):
- Next.js app with Solana Wallet Adapter (devnet) and **Sign-In With Solana**-style auth: the wallet signs a message, an API route verifies the ed25519 signature with `tweetnacl` and sets an HTTP-only session cookie, and middleware protects `/profile`.
- A GitHub OAuth callback route exchanges the code for an access token and fetches the GitHub user.
- Profile and achievements pages show repositories, scores, recent activity and achievement badges. These currently use **mock data**; the frontend doesn't call the Anchor program yet.

## Author

Chirag Bansal — [@chirag2120787](https://github.com/chirag2120787)
