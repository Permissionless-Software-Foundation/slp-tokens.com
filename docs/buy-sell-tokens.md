---
sidebar_position: 4
slug: /buy-and-sell-tokens
---

# Buy & Sell Tokens

SLP tokens trade on a decentralized exchange that works nothing like the liquidity-pool DEXes familiar from Ethereum: there is **no pool**. A seller posts an Offer; a buyer takes it. Two parties, atomic settlement — if both sides are online, the swap completes in one transaction: BCH moves one way, tokens move the other, and neither side can take the money and run. The protocol is *trustless* and *atomic*.

The actively developed SLP DEX is **[slpdex.com](https://slpdex.com)**.

## Buying tokens

Anyone can buy — no account, no permission. All you need is some BCH and a wallet:

1. Browse the listings on [slpdex.com](https://slpdex.com).
2. Fund any BCH wallet with a few cents of BCH (the free [web wallet](https://wallet.psfoundation.info) works).
3. Take the Offer you want; the tokens land in your wallet as part of the same transaction that pays the seller.

A buyer is called a *taker* — you take an existing Offer.

## Selling tokens

Selling is called *making* an Offer. The seller's software must be online to finalize a sale when a taker appears, so selling needs one of:

- a **free account on [slpdex.com](https://slpdex.com)** — the site runs the seller software for you, or
- **your own instance of the DEX software** if you want to self-host (see below).

Watch the walkthrough on creating an account and listing your first token:

<iframe width="639" height="359" src="https://www.youtube.com/embed/0ewHPlb57KM" title="Selling NFTs (simple)" frameborder="0" allow="accelerator; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share; fullscreen" allowfullscreen></iframe>

## How the DEX differs from liquidity-pool exchanges

- **No impermanent loss, no pooled custody.** Offers are direct from maker to taker; nothing sits in a shared contract.
- **Price discovery is orderbook-style.** Makers set prices; takers decide.
- **Atomic swaps.** The trade is one BCH transaction (or an on-chain offer Accept transaction) — settlement is instant or not at all.

## For developers

The DEX is open source: **[bch-dex](https://github.com/Permissionless-Software-Foundation/bch-dex)** plus its documentation at [dex-docs.psfoundation.info](https://dex-docs.psfoundation.info). Offers are discovered through Nostr relays, which makes the market censorship-resistant: any Taker or Seller instance sees the same global feed.
