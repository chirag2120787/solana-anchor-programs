# D3vRep — Frontend (Capstone)

The Next.js frontend for **D3vRep**, an on-chain developer-reputation platform. The Anchor program is in [`../d3vrep-anchor`](../d3vrep-anchor).

## Features

- **Wallet connection** with Solana Wallet Adapter, on devnet.
- **Wallet sign-in:** the wallet signs a timestamped message. `POST /api/auth/login` checks the ed25519 signature with `tweetnacl` and sets an HTTP-only `session` cookie that lasts 24 hours. `GET /api/auth/check` and `POST /api/auth/logout` manage the session.
- **Protected routes:** `src/middleware.ts` sends visitors without a valid session from `/profile` back to the home page.
- **GitHub OAuth:** `auth/github/callback` exchanges the OAuth code for an access token and fetches the GitHub user, and `auth/refresh` refreshes the token.
- **Pages:** landing page, `/profile` (connected GitHub account, repositories, scores, recent activity) and `/achievements` (badges with rarity tiers).

> **Status:** the profile, achievements and GitHub-connect services (`src/app/services/`) return **mock data**, and the app doesn't call the on-chain program yet.

## Tech

Next.js 15 (App Router), React 19 RC, TypeScript, Tailwind CSS, `@solana/wallet-adapter-*`, `@solana/web3.js` and `tweetnacl`.

## Run locally

Create `.env.local` (never commit it) with your GitHub OAuth app settings:

```bash
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
NEXT_PUBLIC_GITHUB_CALLBACK_URL=http://localhost:3000/auth/github/callback
```

Then run:

```bash
npm install
npm run dev     # http://localhost:3000
```
