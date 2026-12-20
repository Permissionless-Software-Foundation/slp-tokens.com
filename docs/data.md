---
sidebar_position: 5
slug: /data
---

# Data

The ability to attach data to a token is what makes the technology really valuable. Start with three terms:

- **Mutable Data** — data that can change over time.
- **Immutable Data** — data fixed once and never changed.
- **Genesis Data** — data written directly to the blockchain at token creation (immutable by nature).

Mutable data is the most interesting: because a token can track data that changes over time, it can represent items that change over time — a video game character as it levels up, a product moving through a supply chain, a website evolving, a license renegotiating. The mutable data can even contain software that interacts with other software.

Crucially, **the creator can retain update authority even after the token leaves their wallet** — which lets artists enforce royalties and purchase contracts while collectors still provably own the token itself.

See a live token with all three data types on the [Token Tiger explorer](https://explorer.tokentiger.com/?tokenid=5e9f1eca58a85aec9878728c14a31394828449ae101bed272a9218d3236700ff), and the hands-on walkthrough in [Token Data Management](/token-tiger-data-management).

## Specifications

Mutable data is defined by three PSF specifications:

- **[PS002](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps002-slp-mutable-data.md)** — core specification for attaching data to a token.
- **[PS007](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps007-token-data-schema.md)** — a common schema for reading token data.
- **[PS011](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps011-user-data-schema-harmonization.md)** — a schema for the `userData` property, harmonizing cross-compatibility between applications.

JavaScript libraries for working with token data:

- [slp-mutable-data](https://www.npmjs.com/package/slp-mutable-data) — core library for working with token data.
- [minimal-slp-wallet](https://www.npmjs.com/package/minimal-slp-wallet) — high-level functions for reading token data.

## How the data is hosted

*Genesis Data* is the only data written to the blockchain. Keeping the on-chain footprint minimal prevents blockchain bloat and keeps the protocol light. *Mutable* and *Immutable* data are hosted anywhere — in practice on [IPFS](https://ipfs.io), the decentralized content network. The [PSF File Pinning Protocol](https://psffpp.com) was built specifically to host this data: token files pinned redundantly by a network of independent computers, paid in small BCH payments, with verification anyone can run.

## How mutable data works

Mutable data is tracked by a *Mutable Data Address* (**MDA**), a standard Bitcoin Cash address. The transaction history of that address records the data over time: the address acts as a *pointer* to the latest version, while **every historical update remains on-chain and cannot be deleted**. An indexer (or any observer) replays that history to reconstruct the data at any past moment — audits come free.
