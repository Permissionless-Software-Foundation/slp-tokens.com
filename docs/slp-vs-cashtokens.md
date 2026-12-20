---
sidebar_position: 7
slug: /slp-vs-cashtokens
---

# SLP vs Cash Tokens

Bitcoin Cash carries two token systems today: **SLP** (this site) and **Cash Tokens** (also written CashTokens). Both let you create fungible tokens and NFTs on BCH, and both are live and in production. They make different trade-offs, and each is the better choice for a different job. This page compares them honestly — mention of Cash Tokens elsewhere on this site is incidental on purpose.

## The one-paragraph summary

Our position, from years of operating both systems: **Cash Tokens are the better choice for *fungible* tokens; SLP is the better choice for *NFTs*** — because of the mutable-data and immutable-data extensions PSF has built for SLP, which give NFTs living, upgradeable personalities.

## The mechanics

| | SLP | Cash Tokens |
|---|---|---|
| **Validation** | Off-chain indexers apply token rules; full nodes treat token transactions as ordinary BCH | Miner-validated: token rules live in the consensus layer (Script VM primitives) |
| **Accidental burns** | Possible if a token UTXO is spent by a non-token-aware wallet (mitigated by the `simpleledger:` address prefix + mature wallets) | Practically impossible — malformed spends are rejected by consensus |
| **Fungible tokens** | Type 1 GENESIS/MINT/SEND; mint baton | Native fungible token primitives (FT) |
| **NFTs** | NFT1 group/child tokens (see [NFT1](/nft1)) | Native NFT primitives (NFT categories/commitments) |
| **Mutable data** | **Yes** — [PS002/PS007/PS011](/data): token data that changes over time, tracked on-chain with a full update history | No equivalent built in |
| **Immutable data extensions** | **Yes** — IPFS-pinned data linked from the token ([PSFFPP](https://psffpp.com) storage economy pays for it) | Data lives on-chain only (compact commitments) |
| **Portability** | Portable to any UTXO chain with an OP_RETURN: mature ecosystems on BCH and XEC | BCH-only (tightly coupled to BCH consensus) |
| **Fee profile** | Ordinary BCH transaction fees; indexers absorb the token-computation cost | Same BCH fees; full nodes absorb the computation cost |
| **Maturity** | Operating since 2018 (SLP, then NFT1 in 2020) | Added to BCH in 2023 (May 2023 network upgrade) |

## Choosing between them

**Choose Cash Tokens for fungible tokens when:** you want miner-validated safety by consensus — no indexer dependency, no accidental-burn class of risk, and you are happy being BCH-only. The primitives are clean and the burn-resistance is real.

**Choose SLP for NFTs when:** your NFT carries *data with a life of its own* — collections whose metadata updates (artwork editions with evolving license terms, game items that level up, tickets whose status changes, supply-chain objects moving through checkpoints). The combination of mutable data (tracked on-chain with a complete public history), IPFS-pinned immutable files, and a paid storage economy ([PSFFPP](https://psffpp.com)) gives SLP NFTs a dynamic dimension that on-chain-only token data cannot express. NFT1's group/child design also makes collection supply provable and auditable in a way that composes well with wallets and marketplaces.

**Both are fine for:** plain collections where the NFT is a static certificate, and simple minting.

## How they coexist

The two systems share one chain and do not interfere: an SLP token UTXO is identified by its `simpleledger:`-prefixed addresses and OP_RETURN messages; a Cash Token is identified by its Script primitives. Nothing in using one forces adoption of the other, and several PSF tools (wallets, indexers, the [DEX](/buy-and-sell-tokens)) treat them as separate, parallel ecosystems. If a project needs both a miner-validated fungible token *and* data-rich SLP NFTs, it can have both — they are just different ledger systems riding the same transactions.
