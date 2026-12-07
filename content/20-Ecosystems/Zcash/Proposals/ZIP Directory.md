---
type: directory
title: ZIP Directory
generated: 2026-10-09
source: github.com/zcash/zips @ 3af03aa (2026-10-08)
tags: [defi, improvement-proposals, directory]
---

🏠 [[index|Flight Deck]] · [[Zcash]] · curated guide: [[Zcash Improvement Proposals Guide]]

# 📜 ZIP Directory

> [!info] Complete directory: generated, not hand-written
> Every Zcash Improvement Proposal: consensus, network upgrades, wallet standards, process and governance.
> - **130 proposals**, grouped by status (most settled first), sorted by number.
> - **Summaries are the proposals' own words**: their `description` field or the first sentence of their Abstract or Summary. Nothing is paraphrased.
> - **Source:** github.com/zcash/zips at `3af03aa (2026-10-08)`, generated 2026-10-09 by `90-Telemetry/Tools/build_proposal_directories.py`. Re-run it to refresh.
> - For *which ones matter and why*, read the curated guide: **[[Zcash Improvement Proposals Guide]]**.

**Jump to:** [Final (34)](#final) · [Active (9)](#active) · [Proposed (5)](#proposed) · [Draft (38)](#draft) · [Obsolete (14)](#obsolete) · [Withdrawn (6)](#withdrawn) · [Reserved (24)](#reserved)

## Final

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 32](https://zips.z.cash/zip-0032) | Shielded Hierarchical Deterministic Wallets | Standards / Wallet | This proposal defines a mechanism for extending hierarchical deterministic wallets, as described in BIP 32 , to support Zcash's shielded addresses. |
| [ZIP 143](https://zips.z.cash/zip-0143) | Transaction Signature Validation for Overwinter | Consensus | This proposal defines a new transaction digest algorithm for signature validation from the Overwinter network upgrade, in order to minimize redundant data hashing in validation, and to cover the input value by the… |
| [ZIP 173](https://zips.z.cash/zip-0173) | Bech32 Format | Standards / Wallet | This document proposes a checksummed base32 format, "Bech32", and a standard for Sapling addresses and keys using it. |
| [ZIP 200](https://zips.z.cash/zip-0200) | Network Upgrade Mechanism | Consensus | This proposal defines a mechanism for coordinating upgrades of the Zcash network, in order to remove ambiguity about when network upgrades will activate, provide defined periods in which users should upgrade their… |
| [ZIP 201](https://zips.z.cash/zip-0201) | Network Peer Management for Overwinter | Network | This proposal defines an upgrade to the network handshake and peer management required for network upgrades following the Network Upgrade Mechanism . |
| [ZIP 202](https://zips.z.cash/zip-0202) | Version 3 Transaction Format for Overwinter | Consensus | This proposal defines a new transaction format required for Network Upgrade Mechanism and Transaction Expiry . |
| [ZIP 203](https://zips.z.cash/zip-0203) | Transaction Expiry | Consensus | This is a Standards ZIP describing a new consensus rule to set an expiration time after which a transaction cannot be mined. |
| [ZIP 205](https://zips.z.cash/zip-0205) | Deployment of the Sapling Network Upgrade | Consensus / Network | This proposal defines the deployment of the Sapling network upgrade. |
| [ZIP 206](https://zips.z.cash/zip-0206) | Deployment of the Blossom Network Upgrade | Consensus / Network | This proposal defines the deployment of the Blossom network upgrade. |
| [ZIP 207](https://zips.z.cash/zip-0207) | Funding Streams | Consensus | This proposal specifies a mechanism to support funding streams, distributed from a portion of the block subsidy for a specified range of block heights. |
| [ZIP 208](https://zips.z.cash/zip-0208) | Shorter Block Target Spacing | Consensus | This proposal specifies a change in the block target spacing, to take effect in the Blossom network upgrade . |
| [ZIP 209](https://zips.z.cash/zip-0209) | Prohibit Out-of-Range Chain Value Pool Balances | Consensus | This proposal defines how the consensus rules are altered such that blocks that produce negative shielded chain value pool balances, or that cause total supply to exceed $\mathsf{MAX\_MONEY}$ zatoshi, are prohibited. |
| [ZIP 211](https://zips.z.cash/zip-0211) | Disabling Addition of New Value to the Sprout Chain Value Pool | Consensus | This proposal disables the ability to add new value to the Sprout chain value pool balance. |
| [ZIP 212](https://zips.z.cash/zip-0212) | Allow Recipient to Derive Ephemeral Secret from Note Plaintext | Consensus | This ZIP proposes a new note plaintext format for Sapling Outputs (later extended to include Orchard Actions) in transactions. |
| [ZIP 213](https://zips.z.cash/zip-0213) | Shielded Coinbase | Consensus | This proposal defines modifications to the Zcash consensus rules that enable coinbase funds to be mined to Sapling (and later Orchard) addresses. |
| [ZIP 214](https://zips.z.cash/zip-0214) | Consensus rules for a Zcash Development Fund | Consensus | Revision 0_ of this ZIP describes consensus rule changes interpreting the proposed structure of the Zcash Development Fund, which is to be enacted in Network Upgrade 4 and last for 4 years. |
| [ZIP 215](https://zips.z.cash/zip-0215) | Explicitly Defining and Modifying Ed25519 Validation Rules | Consensus | Zcash uses Ed25519 signatures as part of Sprout transactions. |
| [ZIP 216](https://zips.z.cash/zip-0216) | Require Canonical Jubjub Point Encodings | Consensus | This ZIP fixes an oversight in the implementation of the Sapling consensus rules, by rejecting all non‑canonical representations of Jubjub points. |
| [ZIP 221](https://zips.z.cash/zip-0221) | FlyClient - Consensus-Layer Changes | Consensus | This ZIP specifies modifications to the Zcash block header semantics and consensus rules in order to support the probabilistic verification FlyClient protocol . |
| [ZIP 224](https://zips.z.cash/zip-0224) | Orchard Shielded Protocol | Consensus | This document proposes the Orchard shielded protocol, which defines a new shielded pool with spending keys and payment addresses that are amenable to future scalability improvements. |
| [ZIP 225](https://zips.z.cash/zip-0225) | Version 5 Transaction Format | Consensus | This proposal defines an update to the Zcash peer-to-peer transaction format to include support for data elements required to support the Orchard protocol . |
| [ZIP 236](https://zips.z.cash/zip-0236) | Blocks should balance exactly | Consensus | In the current Zcash protocol, the miner of a coinbase transaction is permitted to claim up to and including the total amount of miner subsidy plus fees from other transactions in the block, but is not required to… |
| [ZIP 239](https://zips.z.cash/zip-0239) | Relay of Version 5 Transactions | Network | This ZIP describes changes to the Zcash peer-to-peer protocol to support transaction relay based on a transaction's authorizing data commitment as well as its txid. |
| [ZIP 243](https://zips.z.cash/zip-0243) | Transaction Signature Validation for Sapling | Consensus | This proposal defines a new transaction digest algorithm for signature validation from the Sapling network upgrade, to account for the presence of Sapling shielded inputs and outputs in transactions. |
| [ZIP 244](https://zips.z.cash/zip-0244) | Transaction Identifier Non-Malleability | Consensus | This proposal defines a new transaction digest algorithm for the NU5 network upgrade onward, in order to introduce non-malleable transaction identifiers that commit to all transaction data except for attestations to… |
| [ZIP 250](https://zips.z.cash/zip-0250) | Deployment of the Heartwood Network Upgrade | Consensus / Network | This proposal defines the deployment of the Heartwood network upgrade. |
| [ZIP 251](https://zips.z.cash/zip-0251) | Deployment of the Canopy Network Upgrade | Consensus / Network | This proposal defines the deployment of the Canopy network upgrade. |
| [ZIP 252](https://zips.z.cash/zip-0252) | Deployment of the NU5 Network Upgrade | Consensus / Network | This proposal defines the deployment of the NU5 network upgrade. |
| [ZIP 253](https://zips.z.cash/zip-0253) | Deployment of the NU6 Network Upgrade | Consensus / Network | This proposal defines the deployment of the NU6 network upgrade. |
| [ZIP 255](https://zips.z.cash/zip-0255) | Deployment of the NU6.1 Network Upgrade | Consensus / Network | This proposal defines the deployment of the NU6.1 network upgrade. |
| [ZIP 256](https://zips.z.cash/zip-0256) | Deployment of Consensus Bug Fixes Between NU6.1 and NU6.2 | Consensus / Network | This ZIP retrospectively documents the deployment and specification of several consensus and denial-of-service bug fixes that were applied to the Zcash node implementations, after the activation of NU6.1 , up to but… |
| [ZIP 257](https://zips.z.cash/zip-0257) | Deployment of the Orchard Temporary Vulnerability Mitigation and NU6.2 Network Upgrade | Consensus / Network | This ZIP retrospectively documents the deployment of the Orchard temporary vulnerability mitigation, and the NU6.2 network upgrade. |
| [ZIP 1015](https://zips.z.cash/zip-1015) | Block Subsidy Allocation for Non-Direct Development Funding | Consensus | This ZIP proposes the allocation of a percentage of the Zcash block subsidy, post-November 2024 halving, split between Zcash Community Grants (ZCG) and an in-protocol "lockbox." The "lockbox" is a separate pool of… |
| [ZIP 2001](https://zips.z.cash/zip-2001) | Lockbox Funding Streams | Consensus | This ZIP specifies a change to the Zcash consensus protocol to define a pool of issued Zcash value to be used to fund future development efforts within the Zcash ecosystem. |

## Active

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 0](https://zips.z.cash/zip-0000) | ZIP Process | Process | A Zcash Improvement Proposal (ZIP) is a design document providing information to the Zcash community, or describing a new feature for Zcash or its processes or environment. |
| [ZIP 301](https://zips.z.cash/zip-0301) | Zcash Stratum Protocol | Standards / Ecosystem | This ZIP describes the Zcash variant of the Stratum protocol, used by miners to communicate with mining pool servers. |
| [ZIP 308](https://zips.z.cash/zip-0308) | Sprout to Sapling Migration | Standards / RPC / Wallet | This proposal describes privacy-preserving procedures to migrate funds from Sprout to Sapling z-addresses; and supporting RPC operations to enable, disable, and monitor the migration process. |
| [ZIP 316](https://zips.z.cash/zip-0316) | Unified Addresses and Unified Viewing Keys | Standards / RPC / Wallet | This proposal defines Unified Addresses, which bundle together Zcash Addresses of different types in a way that can be presented as a single Address Encoding. |
| [ZIP 317](https://zips.z.cash/zip-0317) | Proportional Transfer Fee Mechanism | Standards / Wallet | The goal of this ZIP is to change the conventional fees for transactions by making them dependent on the number of inputs and outputs in a transaction, and to get buy-in for this change from wallet developers, miners… |
| [ZIP 320](https://zips.z.cash/zip-0320) | Defining an Address Type to which funds can only be sent from Transparent Addresses | Standards / Wallet | This ZIP defines a new encoding for transparent Zcash addresses. |
| [ZIP 321](https://zips.z.cash/zip-0321) | Payment Request URIs | Standards / Wallet | This ZIP proposes a standard format for payment request URIs. |
| [ZIP 401](https://zips.z.cash/zip-0401) | Addressing Mempool Denial-of-Service | Network | This proposal specifies a change to the behaviour of zcashd nodes intended to mitigate denial-of-service from transaction flooding. |
| [ZIP 1014](https://zips.z.cash/zip-1014) | Establishing a Dev Fund for ECC, ZF, and Major Grants | Consensus Process | This proposal describes a structure for the Zcash Development Fund, to be enacted in Network Upgrade 4 and last for 4 years. |

## Proposed

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 155](https://zips.z.cash/zip-0155) | addrv2 message | Network | This document proposes a new P2P message to gossip longer node addresses over the P2P network. |
| [ZIP 271](https://zips.z.cash/zip-0271) | Dev Fund Extension and One-Time Disbursement | Consensus / Process | This ZIP proposes an extension of protocol-based development funding, in the context of multiple alternatives for distributing funds that have accrued to the Deferred Dev Fund Lockbox. |
| [ZIP 300](https://zips.z.cash/zip-0300) | Cross-chain Atomic Transactions | Informational | This is an Informational ZIP describing a proposed specification for a standardized protocol for performing cross-chain atomic transactions (XCAT) between Zcash and Bitcoin, or other Bitcoin-derived cryptocurrencies. |
| [ZIP 1016](https://zips.z.cash/zip-1016) | Community and Coinholder Funding Model | Consensus / Process | This proposal outlines a funding model that gives the community and coin holders distinct voices in determining what, if any, grants are provided to support Zcash’s development and community efforts. |
| [ZIP 2005](https://zips.z.cash/zip-2005) | Ironwood Quantum Recoverability | Consensus | This ZIP proposes a change to the construction of notes, to be deployed for the Ironwood pool , designed to improve Zcash's long-term resilience against a significant potential threat to its security from quantum… |

## Draft

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 48](https://zips.z.cash/zip-0048) | Transparent Multisig Wallets | Wallet | This ZIP defines how wallets should implement transparent multisignature addresses in the Zcash ecosystem. |
| [ZIP 68](https://zips.z.cash/zip-0068) | Relative lock-time using consensus-enforced sequence numbers | Consensus | This ZIP introduces relative lock-time (RLT) consensus-enforced semantics of the sequence number field, to enable a signed transaction input to remain invalid for a defined period of time after confirmation of its… |
| [ZIP 112](https://zips.z.cash/zip-0112) | CHECKSEQUENCEVERIFY | Consensus | This ZIP describes a new opcode (CHECKSEQUENCEVERIFY) for the Zcash scripting system, that in combination with ZIP 68 allows execution pathways of a script to be restricted based on the age of the output being spent. |
| [ZIP 113](https://zips.z.cash/zip-0113) | Median Time Past as endpoint for lock-time calculations | Consensus | This ZIP is a proposal to redefine the semantics used in determining a time-locked transaction's eligibility for inclusion in a block. |
| [ZIP 204](https://zips.z.cash/zip-0204) | Zcash P2P Network Protocol | Network | This ZIP specifies the Zcash peer-to-peer network protocol, including connection setup, message framing, message types, and relay behavior. |
| [ZIP 218](https://zips.z.cash/zip-0218) | 25-second Block Target Spacing | Consensus | This proposal specifies a change in the block target spacing from 75 seconds to 25 seconds in NU7, and introduces per-pool action limits for the Sapling, Orchard, and Ironwood shielded pools. |
| [ZIP 222](https://zips.z.cash/zip-0222) | Transparent Zcash Extensions | Consensus | This proposal defines a modification to the consensus rules that enables complex forms of transparent output preconditions to be deployed in network upgrades. |
| [ZIP 226](https://zips.z.cash/zip-0226) | Transfer and Burn of Zcash Shielded Assets | Consensus | This ZIP (ZIP 226) proposes the Orchard Zcash Shielded Assets (OrchardZSA) protocol, in conjunction with ZIP 227 . |
| [ZIP 227](https://zips.z.cash/zip-0227) | Issuance of Zcash Shielded Assets | Consensus | This ZIP (ZIP 227) proposes the Orchard Zcash Shielded Assets (OrchardZSA) protocol, in conjunction with ZIP 226 . |
| [ZIP 228](https://zips.z.cash/zip-0228) | Asset Swaps for Zcash Shielded Assets | Consensus | This ZIP introduces Asset Swaps for Zcash Shielded Assets (ZSA). |
| [ZIP 229](https://zips.z.cash/zip-0229) | Version 6 Transaction Format | Consensus | This ZIP defines version 6 of the Zcash transaction format, to be activated at NU6.3 . |
| [ZIP 231](https://zips.z.cash/zip-0231) | Memo Bundles | Consensus / Wallet | Currently, the memo associated with a shielded output is fixed to 512 bytes of data. |
| [ZIP 233](https://zips.z.cash/zip-0233) | Network Sustainability Mechanism: Removing Funds From Circulation | Consensus / Ecosystem | This ZIP proposes the introduction of a mechanism to voluntarily remove funds entirely from circulation on the network. |
| [ZIP 234](https://zips.z.cash/zip-0234) | Network Sustainability Mechanism: Issuance Smoothing | Consensus | This ZIP proposes a change to how nodes calculate the block subsidy. |
| [ZIP 235](https://zips.z.cash/zip-0235) | Remove 60% of Transaction Fees From Circulation | Consensus / Ecosystem | This ZIP proposes to remove 60% of transaction fees from circulation, while the remaining 40% is directed as before. |
| [ZIP 237](https://zips.z.cash/zip-0237) | Network Sustainability Mechanism: Halving-Preserving Issuance | Consensus | This ZIP proposes a change to how nodes calculate the block subsidy. |
| [ZIP 245](https://zips.z.cash/zip-0245) | Transaction Identifier Digests & Signature Validation for Transparent Zcash Extensions | Consensus | This proposal defines changes to ZIP 244 transaction id and signature digest algorithms to accommodate the inclusion of transparent Zcash extensions (TZEs) as defined in ZIP 222 . |
| [ZIP 248](https://zips.z.cash/zip-0248) | Extensible Transaction Format | Consensus / Wallet | This ZIP proposes an encoding for V7 Zcash transactions that is intended to reduce the impact of future changes to the Zcash transaction format on the Zcash ecosystem. |
| [ZIP 258](https://zips.z.cash/zip-0258) | Deployment of the NU6.3 Network Upgrade | Consensus / Network | This proposal defines the deployment of the NU6.3 network upgrade, which introduces the Ironwood shielded pool. |
| [ZIP 259](https://zips.z.cash/zip-0259) | Deployment of the NU7 Network Upgrade | Consensus / Network | This proposal defines the deployment of the NU7 network upgrade. |
| [ZIP 302](https://zips.z.cash/zip-0302) | Standardized Memo Field Format | Standards / RPC / Wallet | This ZIP describes a proposed specification for a standardized format for clients who wish to transmit or receive content within the encrypted memo field of shielded transactions. |
| [ZIP 304](https://zips.z.cash/zip-0304) | Sapling Address Signatures | Standards / RPC / Wallet | This proposal describes a mechanism for creating signatures with Sapling addresses, suitable for use by the signmessage and verifymessage RPC methods in zcashd. |
| [ZIP 307](https://zips.z.cash/zip-0307) | Light Client Protocol for Payment Detection | Standards / Ecosystem | This proposal defines a protocol for a Zcash light client supporting Sapling shielded transactions. |
| [ZIP 310](https://zips.z.cash/zip-0310) | Security Properties of Sapling Viewing Keys | Informational | This ZIP documents what information an entity learns when they are given one or more Sapling viewing keys, and what guarantees they have about this information. |
| [ZIP 311](https://zips.z.cash/zip-0311) | Zcash Payment Disclosures | Standards / RPC / Wallet | This ZIP describes a mechanism and format for disclosing information about shielded spends and outputs within a transaction. |
| [ZIP 312](https://zips.z.cash/zip-0312) | FROST for Spend Authorization Multisignatures | Wallet | This proposal adapts FROST , a threshold signature scheme, to make it unlinkable, which is a requirement for its use in the Zcash protocol. |
| [ZIP 315](https://zips.z.cash/zip-0315) | Best Practices for Wallet Implementations | Wallet | (no abstract) |
| [ZIP 318](https://zips.z.cash/zip-0318) | Orchard to Ironwood Migration | Wallet | This ZIP specifies best practices for wallets migrating funds from the Orchard pool to the Ironwood pool introduced by the NU6.3 network upgrade . |
| [ZIP 324](https://zips.z.cash/zip-0324) | URI-Encapsulated Payments | Standards / Wallet | This proposal specifies a mechanism for sending Zcash payments via any unmodified (secure) messaging service, e.g., Signal or WhatsApp. |
| [ZIP 325](https://zips.z.cash/zip-0325) | Account Metadata Keys | Standards / Wallet | This ZIP specifies the key tree for Account Metadata Keys. |
| [ZIP 326](https://zips.z.cash/zip-0326) | NU6.3 Consequences for Wallets | Wallet | The NU6.3 network upgrade introduces the Ironwood pool, an Orchard-protocol successor to the Orchard pool, that ensures quantum recoverability (ZIP 2005 ) and has supply integrity supported from the start by formal… |
| [ZIP 374](https://zips.z.cash/zip-0374) | Partially Created Zcash Transaction Format | Standards / Wallet | This ZIP proposes a binary format for transactions that are in the process of being created: it carries the information necessary for each participant in the process — constructing inputs and outputs, computing… |
| [ZIP 400](https://zips.z.cash/zip-0400) | Wallet.dat format | Wallet | This proposal defines the current format used in zcashd for wallet persistent storage, commonly known as wallet.dat. |
| [ZIP 2002](https://zips.z.cash/zip-2002) | Explicit Fees | Consensus | This proposal makes the transaction fee explicit in the V7 transaction format, as an entry in the transparent transaction value pool balance map defined in ZIP 248 . |
| [ZIP 2003](https://zips.z.cash/zip-2003) | Disallow version 4 transactions | Consensus | This proposal disallows v4 transactions. |
| [ZIP 2004](https://zips.z.cash/zip-2004) | Remove the dependency of consensus on note encryption | Consensus | ZIP 213 added the ability for coinbase outputs to be shielded. |
| [ZIP 2008](https://zips.z.cash/zip-2008) | Update to `FS_FPF_ZCG_H3` address list | Consensus | This ZIP updates the address list for the FS_FPF_ZCG_H3 funding stream, reflecting operational changes by the recipient. |
| [ZIP 2009](https://zips.z.cash/zip-2009) | Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10 | Standards / Wallet | This ZIP cuts ZIP 317's marginal_fee from 5,000 to 1,000 zatoshis per logical action, so the minimum conventional fee drops from 10,000 to 2,000 zatoshis. |

## Obsolete

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 313](https://zips.z.cash/zip-0313) | Reduce Conventional Transaction Fee to 1000 zatoshis | Wallet | The goal of this ZIP is to gather wallet developers, miners & Zcash users for social consensus on reducing the conventional transaction fees and to get the Zcash conventional transaction fee reduced from 10,000… |
| [ZIP 1001](https://zips.z.cash/zip-1001) | Keep the Block Distribution as Initially Defined — 90% to Miners | Consensus Process | The spirit of this ZIP is to is to ensure that the Founders’ Reward ends. |
| [ZIP 1002](https://zips.z.cash/zip-1002) | Opt-in Donation Feature | Consensus Process | The spirit of this ZIP is: |
| [ZIP 1003](https://zips.z.cash/zip-1003) | 20% Split Evenly Between the ECC and the Zcash Foundation, and a Voting System Mandate | Consensus Process | This proposal would allocate a 20% Dev Fund Percentage to be split evenly between the Electric Coin Company (ECC) and the Zcash Foundation during the 2nd Halvening period. |
| [ZIP 1004](https://zips.z.cash/zip-1004) | Miner-Directed Dev Fund | Consensus Process | This proposal reserves a portion (20%) of the newly minted coins in each block for the development fund. |
| [ZIP 1005](https://zips.z.cash/zip-1005) | Zcash Community Funding System | Consensus Process | This proposal introduces a new funding mechanism called the Zcash Community Funding System (ZCFS). |
| [ZIP 1006](https://zips.z.cash/zip-1006) | Development Fund of 10% to a 2-of-3 Multisig with Community-Involved Third Entity | Consensus Process | This proposal puts forward the financing mechanism and fundamental rules of governance for the creation of a Zcash Development Fund. |
| [ZIP 1007](https://zips.z.cash/zip-1007) | Enforce Development Fund Commitments with a Legal Charter | Consensus Process | A supplemental proposal to ensure feature selection and work is community-driven. |
| [ZIP 1008](https://zips.z.cash/zip-1008) | Fund ECC for Two More Years | Consensus Process | The spirit of this proposal is to keep to the current structure of the Electric Coin Company (ECC) receiving funding from the block distribution for two years' worth of blocks after the first halving in October 2020. |
| [ZIP 1009](https://zips.z.cash/zip-1009) | Five-Entity Strategic Council | Consensus Process | This proposal reserves 20% of newly minted coins in each block for a Developer Fund. |
| [ZIP 1010](https://zips.z.cash/zip-1010) | Compromise Dev Fund Proposal With Diverse Funding Streams | Consensus Process | I try to put the best pieces of various proposals together. |
| [ZIP 1011](https://zips.z.cash/zip-1011) | Decentralize the Dev Fee | Consensus Process | This proposal describes a structure for Zcash governance, including funding and managing new Zcash development, decentralizing those development efforts, and resolving governance hangups between the Zcash Foundation… |
| [ZIP 1012](https://zips.z.cash/zip-1012) | Dev Fund to ECC + ZF + Major Grants | Consensus Process | This proposal describes a structure for a the Zcash Development Fund, to be enacted in Network Upgrade 4 and last for 4 years. |
| [ZIP 1013](https://zips.z.cash/zip-1013) | Keep It Simple, Zcashers: 10% to ECC, 10% to ZF | Consensus Process | This ZIP proposes: |

## Withdrawn

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 210](https://zips.z.cash/zip-0210) | Sapling Anchor Deduplication within Transactions | Consensus | This proposal defines a modification to the transaction format whereby a single Sapling anchor is used for all Sapling spends. |
| [ZIP 220](https://zips.z.cash/zip-0220) | Zcash Shielded Assets | Consensus | (no abstract) |
| [ZIP 230](https://zips.z.cash/zip-0230) | Withdrawn Version 6 Transaction Format | Consensus | .. warning:: This ZIP has been obsoleted by ZIP 229 , and will not be deployed. Transaction version number 6 is now defined by ZIP 229. |
| [ZIP 246](https://zips.z.cash/zip-0246) | Digests for the Withdrawn Version 6 Transaction Format | Consensus | This ZIP defines the sighash algorithms associated with the v6 transaction format. |
| [ZIP 254](https://zips.z.cash/zip-0254) | Deployment of the NU7 Network Upgrade (Withdrawn) | Consensus / Network | (no abstract) |
| [ZIP 303](https://zips.z.cash/zip-0303) | Sprout Payment Disclosure | Standards / RPC / Wallet | (no abstract) |

## Reserved

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [ZIP 1](https://zips.z.cash/zip-0001) | Network Upgrade Policy and Scheduling | Consensus Process | (no abstract) |
| [ZIP 2](https://zips.z.cash/zip-0002) | Design Considerations for Network Upgrades | Informational | (no abstract) |
| [ZIP 76](https://zips.z.cash/zip-0076) | Transaction Signature Validation before Overwinter | Consensus | (no abstract) |
| [ZIP 129](https://zips.z.cash/zip-0129) | Zcash Transparent Multisig Setup | Wallet | (no abstract) |
| [ZIP 217](https://zips.z.cash/zip-0217) | Aggregate Signatures | Consensus | (no abstract) |
| [ZIP 219](https://zips.z.cash/zip-0219) | Disabling Addition of New Value to the Sapling Chain Value Pool | Consensus | (no abstract) |
| [ZIP 240](https://zips.z.cash/zip-0240) | Standard Transaction Rules | Consensus | (no abstract) |
| [ZIP 260](https://zips.z.cash/zip-0260) | Extending Block Messages with Additional Authentication Data | Network | (no abstract) |
| [ZIP 270](https://zips.z.cash/zip-0270) | Key Rotation for Tracked Signing Keys | Consensus | (no abstract) |
| [ZIP 305](https://zips.z.cash/zip-0305) | Best Practices for Hardware Wallets supporting Sapling | Wallet | (no abstract) |
| [ZIP 306](https://zips.z.cash/zip-0306) | Security Considerations for Anchor Selection | Informational | (no abstract) |
| [ZIP 309](https://zips.z.cash/zip-0309) | Blind Off-chain Lightweight Transactions (BOLT) | Standards / Ecosystem | (no abstract) |
| [ZIP 314](https://zips.z.cash/zip-0314) | Privacy upgrades to the Zcash light client protocol | Standards / Wallet | (no abstract) |
| [ZIP 319](https://zips.z.cash/zip-0319) | Options for Shielded Pool Retirement | Informational | (no abstract) |
| [ZIP 322](https://zips.z.cash/zip-0322) | Generic Signed Message Format | Standards / RPC / Wallet | (no abstract) |
| [ZIP 323](https://zips.z.cash/zip-0323) | Specification of getblocktemplate for Zcash | RPC / Mining | (no abstract) |
| [ZIP 332](https://zips.z.cash/zip-0332) | Wallet Recovery from zcashd HD Seeds | Wallet | (no abstract) |
| [ZIP 339](https://zips.z.cash/zip-0339) | Wallet Recovery Words | Wallet | (no abstract) |
| [ZIP 350](https://zips.z.cash/zip-0350) | Bech32m | Standards / Wallet | (no abstract) |
| [ZIP 402](https://zips.z.cash/zip-0402) | New Wallet Database Format | Wallet | (no abstract) |
| [ZIP 403](https://zips.z.cash/zip-0403) | Verification Behaviour of zcashd | Informational | (no abstract) |
| [ZIP 416](https://zips.z.cash/zip-0416) | Spending Key Derivation in the `zcashd` wallet | RPC / Wallet | (no abstract) |
| [ZIP 2006](https://zips.z.cash/zip-2006) | Restricting Transfers into the Orchard Pool | Consensus | (no abstract) |
| [ZIP 2007](https://zips.z.cash/zip-2007) | Quantum Recoverability for a Subset of Transparent Addresses | Consensus | (no abstract) |

