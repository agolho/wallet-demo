# NFT-Gated WebGL Game Portal

A web portal for the Stray Cat Tribe NFT community. Players connect a Solana wallet,
the site checks whether the wallet holds a token from the collection, and holders
unlock a library of Unity WebGL games with a live high-score leaderboard.

The portal hosts four Unity WebGL games: **Speedy Paws**, **Kitty Kaboom**,
**Fly Kitty!** and **Cubic Tangle**.

## How it works

```
Wallet connect (Solana wallet adapter)
        │
        ▼
Read the wallet's token accounts over Solana RPC (getTokenAccountsByOwner)
        │
        ▼
Match token mints against the collection's mint list  ──►  no match: locked page + marketplace link
        │
        ▼ match (or wallet is on the allow-list)
Unity WebGL build loads in the page  ──►  scores posted to an online leaderboard
```

- **Gating** is done client-side in `src/pages/index.tsx`: the connected wallet's SPL
  token accounts are fetched and compared with `public/mintadresses.txt`.
  An allow-list (`ALLOWED_WALLETS`) covers team and test wallets.
- **Games** are Unity WebGL builds served from `public/Games/<game>/` and embedded per page
  (`src/pages/speedypaws.tsx`, `flykitty.tsx`, ...). Navigation waits for the running Unity
  instance to shut down before switching games.
- **Leaderboard** for Fly Kitty! is pulled from a hosted leaderboard service and shown as a
  top-10 table with server status.
- **Accounts**: Discord sign-in through NextAuth; Firebase/Firestore API routes store user records.

## Tech stack

| Area | Tools |
| --- | --- |
| Web | Next.js 13, React 18, TypeScript, React-Bootstrap |
| Web3 | Solana wallet adapter, SPL token queries, Metaplex |
| Games | Unity (C#), WebGL builds |
| Backend | Next.js API routes, Firebase / Firestore, NextAuth (Discord) |
| Deploy | Vercel, Docker |

## Run locally

```bash
cp .env.example .env.local   # fill in your own keys
yarn install
yarn dev
```

Then open http://localhost:3000.

### With Docker

```bash
docker compose up --build
```

## Project layout

| Path | What |
| --- | --- |
| `src/pages/index.tsx` | Shell, navigation, wallet connection and NFT check |
| `src/pages/<game>.tsx` | One page per game: locked/unlocked view, WebGL embed |
| `src/pages/api/` | Discord auth and Firestore routes |
| `src/components/ServerStatus.tsx` | Leaderboard server status indicator |
| `public/Games/` | Unity WebGL builds |

## Author

Yusuf Bektas · [Portfolio](https://agolho.github.io) · [LinkedIn](https://www.linkedin.com/in/yusufbektas/)
