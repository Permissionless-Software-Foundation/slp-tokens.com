---
sidebar_position: 1
slug: /
---

# Introduction

The Simple Ledger Protocol (SLP) is a way to create and move digital tokens on Bitcoin Cash (BCH). A token can be a simple currency, a collectible, a digital download, a game item, a supply-chain tracker, or almost anything else you can describe with data. Tokens live in ordinary BCH transactions, so anyone with a few cents of BCH can create or move them — no account, no permission, no gas auction.

This documentation starts simple and gets more technical as it goes. Start with the *what you can do* below — every item links to a tool you can use right now. Developers will find the protocol mechanics, libraries and specifications further down.

## What you can do with SLP tokens

**Hold and send tokens.** Open the free web wallet at [wallet.psfoundation.info](https://wallet.psfoundation.info) — it creates a wallet in your browser, and toggling it into "SLP mode" shows your tokens and SLP addresses. Nothing to install.

**Create an NFT in about a minute.** [TokenTiger.com](https://tokentiger.com) walks you through tokenizing an image, a PDF or a zip file: upload, claim free credit, click create. The result is a real SLP NFT you own in your own wallet. See the [Token Tiger guide](/token-tiger-simple-nfts).

**Buy and sell tokens.** [slpdex.com](https://slpdex.com) is a decentralized exchange for SLP tokens — buy with BCH, no account required to take an offer; sell with a free account. See [Buy & Sell Tokens](/buy-and-sell-tokens).

**Attach data to tokens.** SLP tokens can carry three kinds of data: data written at creation (immutable), files pinned to IPFS (immutable), and data that *changes over time* — game characters that level up, products moving through a supply chain, artwork whose license terms update. This is SLP's signature feature. See [Data](/data).

**Build applications.** Token creation, transfers and data are all scriptable: the [psf-slp-wallet](/simple-fungible-tokens) command-line wallet and JavaScript libraries like [minimal-slp-wallet](https://www.npmjs.com/package/minimal-slp-wallet) cover everything from your first token to production systems. See [Creating Tokens](/creating-tokens) and [Specifications](/specifications).

## Fungible and non-fungible tokens

- **Fungible tokens** are interchangeable: every unit of a token is like every other unit — 100 units of a token is 100. SLP creates fungible tokens with [Type 1 Genesis, MINT and SEND transactions](/specifications). A *mint baton* controls whether supply can grow.
- **Non-fungible tokens (NFTs)** are unique: each one is a distinct asset. SLP's [NFT1 specification](/nft1) handles this elegantly — a *group token* acts as a minting authority, and each child NFT is created by spending from it, so the group provably caps the collection's size.

## Why SLP looks the way it does

SLP borrows one page from the history of token protocols: keep the protocol **simple, permissionless and loosely coupled to the chain it runs on**. Tokens are OP_RETURN messages in ordinary transactions; a full node neither knows nor cares that tokens exist. Indexers — specialized servers — apply the token rules. That loose coupling is why SLP runs on Bitcoin Cash, eCash (XEC) and other UTXO chains, and why no single node implementation can break it.

It also means SLP is *not* miner-validated: a wallet or indexer that mishandles tokens can burn them. Mature tooling ([minimal-slp-wallet](https://www.npmjs.com/package/minimal-slp-wallet), [wallet.psfoundation.info](https://wallet.psfoundation.info)) has handled SLP tokens for years without incident, and the distinct `simpleledger:` address prefix keeps token UTXOs away from BCH-only wallets. If you are comparing token systems, see [SLP vs Cash Tokens](/slp-vs-cashtokens).

## Where to go next

- Non-technical? [Creating Tokens](/creating-tokens) → [Use Cases](/use-cases) → [Buy & Sell](/buy-and-sell-tokens).
- Building software? [Specifications](/specifications) → [Data](/data) → [NFT1](/nft1).

## Community

Questions? The SLP community hangs out on [Telegram (t.me/slp_dex)](https://t.me/slp_dex) and in the chat on [slpdex.com](https://slpdex.com).
