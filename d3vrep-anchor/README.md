# D3vRep — On-chain Program (Capstone)

The Anchor program behind **D3vRep**, an on-chain developer-reputation profile. Each wallet can register one profile that links it to a GitHub username, with space for a reputation score and a hash of the metrics behind that score. The frontend lives in [`../dev-rep`](../dev-rep).

The Anchor workspace is in [`d3vrep-onchain/`](./d3vrep-onchain).

## Account

`DeveloperProfile` — PDA with seeds `["developer", wallet]`

| Field | Type | Notes |
|---|---|---|
| `wallet` | `Pubkey` | Owner of the profile |
| `github_username` | `String` | Max 39 characters (GitHub's limit) |
| `metrics_hash` | `String` | Max 64 characters; reserved for off-chain metrics |
| `reputation_score` | `u64` | Starts at 0 |
| `registered_at` / `last_updated` | `i64` | Unix timestamps from `Clock` |
| `is_active` | `bool` | Set to `true` on registration |
| `bump` | `u8` | PDA bump |

## Instructions

| Instruction | Args | Accounts | Behaviour |
|---|---|---|---|
| `register_developer` | `github_username: String` | `developer_profile` (init), `user` (signer, payer), `system_program` | Creates the profile PDA and validates the username length. |
| `update_profile` | `new_github_username: Option<String>` | `developer_profile` (mut), `user` (signer) | Updates the username if one is given and refreshes `last_updated`. Requires `developer_profile.wallet == user`. |
| `deactivate_profile` | — | `developer_profile` (mut, `close = user`), `user` (signer) | Closes the profile account and refunds its rent to the owner. |

Custom errors: `InvalidGithubUsername`, plus `Overflow` / `InsufficientScore` (defined for future scoring logic). An `update_reputation_score` method exists on the `UpdateProfile` context but isn't exposed as an instruction yet.

## Build & test

```bash
cd d3vrep-onchain
yarn install
anchor build
anchor test
```

`Anchor.toml` currently targets **devnet** and expects a local `Turbin3-wallet.json`, which isn't committed. To run the tests on a local validator, set `[provider] cluster = "Localnet"` and `wallet = "~/.config/solana/id.json"`. The program ID in `Anchor.toml` (`zF1e…`) doesn't match `declare_id!` in `lib.rs` (`G8rm…`), so run `anchor keys sync` before deploying.

The tests in `tests/d3vrep-onchain.ts` cover registering, updating and deactivating a profile, each with a freshly funded keypair.
