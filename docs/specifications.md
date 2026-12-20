---
sidebar_position: 6
slug: /specifications
---

# Specifications

## Overview of Simple Ledger Protocol

Simple Ledger Protocol (SLP) is a system designed to enable both *fungible* and *non-fungible* (NFT) tokens. SLP offers a solution that is both simple in terms of its implementation. Because the protocol is so simple, it can be ported to almost any blockchain, preventing lock-in and platform risk to businesses using these tokens.

SLP achieves token functionality by leveraging the existing features of Bitcoin Cash transactions. It utilizes the metadata stored within the **OP_RETURN** field of standard Bitcoin Cash transactions for the issuance and transfer of tokens. Any blockchain that provides an arbitrary data field in transactions (similar to OP_RETURN), can implement the Simple Ledger Protocol for tokens.

Consensus on the interpretation of the OP_RETURN data is achieved through token users and market participants adhering to a prescribed set of simple rules. The protocol defines **four types of token transactions** contained within the OP_RETURN metadata:
1.  **GENESIS:** Defines and issues a new token type.
2.  **MINT:** Allows for the creation of additional tokens for an existing token type, provided the holder controls the minting baton.
3.  **SEND:** Facilitates the transfer of tokens between users. This is the most common transaction type.

It is important to note that you **cannot send multiple types of SLP tokens in the same transaction**. Also, tokens can be lost if a token-containing output is improperly spent.

## Getting Started with SLP Development

A robust ecosystem of software supports SLP token development and usage on Bitcoin Cash.

**Wallets.** Token-aware wallets parse SLP OP_RETURN messages, apply consensus rules, and track token balances alongside BCH balances. Users can filter by token ID — and should verify a token ID hash against a trusted source before adding it, to avoid counterfeits. Example: the open-source web wallet at [wallet.psfoundation.info](https://wallet.psfoundation.info) (toggle to SLP mode for tokens and `simpleledger:` addresses).

**Cold storage.** SLP tokens can be stored on paper wallets generated at [paperwallet.fullstack.cash](https://paperwallet.fullstack.cash); see the [Cold Storage](/cold-storage) walkthrough. Sweeping stored tokens still requires a little BCH for fees.

**Explorers.** [simpleledger.info](https://simpleledger.info) and the [Token Tiger explorer](https://explorer.tokentiger.com) show token metadata, holders and data; BlockChair shows only the raw transactions.

**Libraries and tools:**

*   **[bch-js](https://github.com/Permissionless-Software-Foundation/bch-js)** — JavaScript library for crafting custom transactions and speaking to the blockchain.
*   **[minimal-slp-wallet](https://www.npmjs.com/package/minimal-slp-wallet)** — browser + Node.js wallet engine with token support, embeds bch-js.
*   **[slp-mdm](https://www.npmjs.com/package/slp-mdm)** — builds SLP OP_RETURN messages (all token types).
*   **[slpjs](https://www.npmjs.com/package/slpjs)** — additional SLP transaction functionality.
*   **[slp-mutable-data](https://www.npmjs.com/package/slp-mutable-data)** — reads and updates token data ([Data](/data)).
*   **[psf-slp-wallet](https://github.com/Permissionless-Software-Foundation/psf-slp-wallet)** — CLI wallet for creating and managing all token types ([Creating Tokens](/creating-tokens)).
*   **[psf-slp-indexer](https://github.com/Permissionless-Software-Foundation/psf-slp-indexer)** — indexer software for tracking tokens at scale, with per-operator token blacklists for horizontal scaling.

These tools are the foundation for building applications on the SLP token ecosystem.

## SLP Address Format

To reduce the risk of a token-holding UTXO being spent accidentally from a non-token-aware wallet, SLP uses a distinct address format: the same encoding as Bitcoin Cash CashAddr, but with the **`simpleledger:`** prefix instead of `bitcoincash:`. The prefix is part of the checksum, so an SLP address is invalid to BCH-only software and vice versa. Wallets cope with the two formats via converters such as [address.fullstack.cash](https://address.fullstack.cash).

Example SLP address: `simpleledger:qqmtw4c35mpv5rcjnnsrskpxvzajyq3f9ygldn8fj0`.

## Related pages

- NFT1 group/child mechanics: [NFT1](/nft1)
- Token data (mutable/immutable): [Data](/data)
- How SLP compares with Cash Tokens: [SLP vs Cash Tokens](/slp-vs-cashtokens)
