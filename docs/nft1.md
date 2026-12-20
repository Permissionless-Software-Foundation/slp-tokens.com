---
sidebar_position: 8
slug: /nft1
---

# NFT1: Group Tokens and Child NFTs

NFT1 is the Simple Ledger Protocol's answer to non-fungible tokens — and unlike ERC-721, there is no smart contract. Each token lives in an ordinary UTXO, and the **group/child relationship does the work** of both minting authority and collection cap.

## The two-step design

1. **Create an NFT1 *group* token.** This is a special fungible-style token that acts as the collection's minting authority. Its token ID becomes the **Group ID** that all of its child NFTs carry forever. Genesis decimals are recommended to be 0. Group tokens use **Token Type 0x81** in every GENESIS, MINT and SEND transaction.
2. **Create child NFTs by spending from the group.** Each child NFT is born in a GENESIS transaction whose input index 0 spends a quantity > 0 of the group token. The child carries its parent's Group ID. Children use **Token Type 0x41**, and their GENESIS:
   - *must* spend a valid NFT1 group token (quantity > 0) at input index 0,
   - *shall* have GENESIS quantity exactly 1,
   - *shall not* have a mint baton (baton vout `0x4c00`),
   - *shall* have 0 decimals.

Two properties make this powerful:

- **Finite by construction.** Every child permanently consumes one unit of the group token, so the number of children can never exceed the group's initial mint quantity. Wallets should present group quantity as "maximum number of NFTs that can exist."
- **Self-organizing collections.** Wallets group child NFTs under their Group ID, so a collection can be browsed, transferred and marketed as one object while each child keeps its own name, ticker and data URIs.

## Practical notes

- Wallets **must** use the correct Token Type in every transaction: 0x81 for group, 0x41 for child. **Sending an NFT1 token with the wrong Token Type burns it** — the indexer sees a different token type and the UTXO is consumed.
- Creating a whole collection is usually automated: the wallet splits the Genesis output into single-unit outputs so each child creation spends exactly one group unit.
- Group tokens can be **decentralized** (group units distributed to community members, any holder can mint children, supply is capped) or **centralized** (creator holds all group units, mints on demand, burns the baton when done).
- Children carry *Genesis Data* (document URL, hash) on-chain and can link to mutable/immutable data extensions: see [Data](/data).

## Tooling

- **[TokenTiger.com](https://tokentiger.com)** handles the group/child dance for you — see the hands-on guide and then [Token Data Management](/token-tiger-data-management).
- **[psf-slp-wallet](/simple-fungible-tokens)** (CLI) creates group tokens and children explicitly — see its NFT recipes.
- The [slp-mdm](https://www.npmjs.com/package/slp-mdm) message-builder constructs correctly-typed 0x81/0x41 OP_RETURN payloads.
