# Airdrop — TypeScript Prerequisites

TypeScript scripts from the Turbin3 cohort prerequisites. They use `@solana/web3.js` against **devnet**.

| Script | Command | What it does |
|---|---|---|
| `keygen.ts` | `yarn keygen` | Generates a new keypair and prints the public key and secret-key byte array |
| `airdrop.ts` | `yarn airdrop` | Requests 2 devnet SOL for `dev-wallet.json` |
| `transfer.ts` | `yarn transfer` | Sends 0.01 SOL to the Turbin3 address |
| `transfer2.ts` | `yarn transfer2` | Empties the wallet: estimates the fee with `getFeeForMessage` and transfers `balance - fee` |
| `enroll.ts` | `yarn enroll` | Derives the `["prereq", wallet]` PDA and calls `complete(github)` on the Turbin3 prerequisite program through its IDL (`programs/Turbin3_prereq.ts`) with Anchor |

## Run

```bash
yarn install
yarn keygen   # save the printed byte array as dev-wallet.json (git-ignored)
yarn airdrop
yarn transfer
```

`enroll.ts` reads its signer from `Turbin3-wallet.json`. Wallet files match `*wallet.json` in the root `.gitignore` and must never be committed.
