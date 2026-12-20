# Anchor Vault

A small Anchor program that gives every wallet its own SOL vault. The vault is a system-owned PDA derived from the user's public key. The user deposits lamports into it, and the program signs for the PDA to send them back on withdraw.

## Accounts

| Account | Type | Description |
|---|---|---|
| `signer` | `Signer` (mut) | The vault owner. Pays on deposit and receives funds on withdraw. |
| `vault` | `SystemAccount` PDA (mut) | Seeds `[signer.key()]`. Holds the deposited lamports. |
| `system_program` | `Program<System>` | Target of the transfer CPI. |

Both instructions share a single `Vault` accounts context.

## Instructions

| Instruction | Args | Behaviour |
|---|---|---|
| `deposit` | `lamports: u64` | CPI to `system_program::transfer` from `signer` to `vault`. |
| `withdraw` | `lamports: u64` | CPI to `system_program::transfer` from `vault` to `signer`, signed with the vault PDA seeds and bump (`CpiContext::new_with_signer`). |

**Concepts:** PDA derivation, canonical bumps (`ctx.bumps.vault`), CPIs into the System Program, and PDA signing.

Program ID (localnet): `7iBanAfVMtxVLDgPecuoDB3yqaCeTLNfq5ad23VnSmUh`

## Build & test

```bash
yarn install
anchor build
anchor test   # runs tests/vault.ts: deposit 0.001 SOL, then withdraw it
```
