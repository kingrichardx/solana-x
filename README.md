# On-Chain Twitter (Solana)

<div align="center">
<img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" />
<img src="https://img.shields.io/badge/Solana-4E44CE?style=for-the-badge&logo=solana&logoColor=white" />
</div>

## Overview

A decentralized, censorship-resistant Twitter-like application built entirely on Solana. Users can post tweets, follow others, and view timelines—all stored and processed on-chain.

- Rust-based Solana smart contract defines core logic: tweeting, deleting, and following.
- Front-end built with Vue&nbsp;3 + TypeScript using Solana wallet adapters for seamless wallet authentication.
- Program state includes tweet content, timestamps, authors, and follower relationships.
- Gas-efficient data structures ensure practical usage even at scale.
- Includes anchor-based client SDK and deployment scripts.

## Features

- ✅ Post, edit, and delete tweets (on-chain)
- ✅ Follow/unfollow other users
- ✅ Public timelines and user feeds
- ✅ Wallet-based authentication
- ✅ Full test coverage for contract logic

## Project Structure

- `programs/` – Solana smart contract written in Rust using Anchor
- `app/` – Vue&nbsp;3 SPA with Solana wallet integration

## Setup & Usage

### Prerequisites

- Rust & `cargo` (via `rustup`)
- Anchor CLI (`cargo install --git https://github.com/coral-xyz/anchor anchor-cli --locked`)
- Solana CLI (`sh -c "$(curl -sSfL https://release.solana.com/stable/install)"`)
- Node.js ≥ 16 & Yarn

### 1. Build & deploy the on-chain program

```bash
cd programs/solana-twitter
anchor build
anchor deploy --provider.cluster devnet   # use devnet/localnet/mainnet as needed
```

### 2. Install dependencies & run the front-end

```bash
cd ../../app
yarn install
# available modes: default (localnet), devnet, mainnet
yarn serve            # or yarn serve:devnet / yarn serve:mainnet
```

### 3. Run tests

```bash
anchor test           # executes tests/solana-twitter.ts against a local validator
```

---

> Need help? Open an issue or a pull-request. Contributions are welcome!

## License

MIT © 2025
