---
type: directory
title: CIP Directory
generated: 2026-10-09
source: github.com/cardano-foundation/CIPs @ b4a593c (2026-10-03)
tags: [defi, improvement-proposals, directory]
---

🏠 [[index|Flight Deck]] · [[Cardano]] · curated guide: [[Cardano Improvement Proposals Guide]]

# 📜 CIP Directory

> [!info] Complete directory: generated, not hand-written
> Every Cardano Improvement Proposal: core ledger and consensus, Plutus, wallets, metadata, tokens and process.
> - **149 proposals**, grouped by status (most settled first), sorted by number.
> - **Summaries are the proposals' own words**: their `description` field or the first sentence of their Abstract or Summary. Nothing is paraphrased.
> - **Source:** github.com/cardano-foundation/CIPs at `b4a593c (2026-10-03)`, generated 2026-10-09 by `90-Telemetry/Tools/build_proposal_directories.py`. Re-run it to refresh.
> - For *which ones matter and why*, read the curated guide: **[[Cardano Improvement Proposals Guide]]**.

**Jump to:** [Active (62)](#active) · [Proposed (84)](#proposed) · [Superseded (1)](#superseded) · [Inactive (2)](#inactive)

## Active

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [CIP-0001](https://cips.cardano.org/cip/CIP-0001) | CIP Process | Meta | A Cardano Improvement Proposal (CIP) is a formalised design document for the Cardano community and the name of the process by which such documents are produced and listed. |
| [CIP-0002](https://cips.cardano.org/cip/CIP-0002) | Coin Selection Algorithms for Cardano | Wallets | This article describes, in human-readable terms, the coin selection algorithms used by Cardano Wallet and other parts of the Cardano ecosystem. |
| [CIP-0003](https://cips.cardano.org/cip/CIP-0003) | Wallet Key Generation | Wallets | Many wallets utilize some way of mapping a sentence of words (easy to read and write for humans) uniquely back and forth to a sized binary data (harder to remember). |
| [CIP-0005](https://cips.cardano.org/cip/CIP-0005) | Common Bech32 Prefixes | Tools | This CIP defines a set of common prefixes (or so-called human-readable part in the bech32) encoding format) for various bech32-encoded binary data across the Cardano eco-system. |
| [CIP-0006](https://cips.cardano.org/cip/CIP-0006) | Stake Pool Extended Metadata | Tools | This CIP defines the concept of extended metadata for pools that is referenced from the pool registration data stored on chain. |
| [CIP-0008](https://cips.cardano.org/cip/CIP-0008) | Message Signing | Tools | Private keys can be used to sign arbitrary data. |
| [CIP-0009](https://cips.cardano.org/cip/CIP-0009) | Protocol Parameters (Shelley Era) | Ledger | This CIP is an informational CIP that describes the initial protocol parameter settings for the Shelley era of the Cardano blockchain, plus the changes that have been made. |
| [CIP-0010](https://cips.cardano.org/cip/CIP-0010) | Transaction Metadata Label Registry | Metadata | Cardano transaction metadata forces metadata entries to namespace their content using an unsigned integer key. |
| [CIP-0011](https://cips.cardano.org/cip/CIP-0011) | Staking key chain for HD wallets | Wallets | Starting with the Shelley hardfork, Cardano makes use of both the UTXO model and the account model. |
| [CIP-0014](https://cips.cardano.org/cip/CIP-0014) | User-Facing Asset Fingerprint | Tokens | This specification defines a user-facing asset fingerprint as a bech32-encoded blake2b-160 digest of the concatenation of the policy id and the asset name. |
| [CIP-0015](https://cips.cardano.org/cip/CIP-0015) | Catalyst Registration Transaction Metadata Format | Metadata | This CIP details a transaction metadata format, used by Cardano's Project Catalyst for voter registrations. |
| [CIP-0016](https://cips.cardano.org/cip/CIP-0016) | Cryptographic Key Serialisation Formats | Tools | This CIP defines serialisation formats for the following types of cryptographic keys across the Cardano eco-system: |
| [CIP-0019](https://cips.cardano.org/cip/CIP-0019) | Cardano Addresses | Ledger | This specification describes the structure of addresses in Cardano, covering both addresses introduced in the Shelley era and the legacy format from the Byron era. |
| [CIP-0020](https://cips.cardano.org/cip/CIP-0020) | Transaction message/comment metadata | Metadata | This describes a basic JSON schema to add messages/comments/memos as transaction metadata by using the metadatum label 674: allowing informational, commerical, or any other text to be included in a transaction on the… |
| [CIP-0021](https://cips.cardano.org/cip/CIP-0021) | Transaction requirements for interoperability with hardware wallets | Wallets | This CIP describes all the restrictions applicable to Cardano transactions which need to be signed by hardware wallets. |
| [CIP-0022](https://cips.cardano.org/cip/CIP-0022) | Pool operator verification | Tools | This proposal describes a method allowing a stakepool operator to provide credentials to verify that they are the rightful manager for their stakepool. |
| [CIP-0025](https://cips.cardano.org/cip/CIP-0025) | Media Token Metadata Standard | Tokens | This proposal defines an Media Token Metadata Standard for Native Tokens. |
| [CIP-0026](https://cips.cardano.org/cip/CIP-0026) | Cardano Off-Chain Metadata | Metadata | We introduce a standard for off-chain metadata that can map opaque on-chain identifiers to metadata suitable for human consumption. |
| [CIP-0027](https://cips.cardano.org/cip/CIP-0027) | CNFT Community Royalties Standard | Tokens | This proposed standard will allow for uniform royalties' distributions across the secondary market space. |
| [CIP-0028](https://cips.cardano.org/cip/CIP-0028) | Protocol Parameters (Alonzo Era) | Ledger | This CIP extends CIP-0009 to include the new protocol parameters that have been introduced for Alonzo, specifically those relating to the costing of Plutus scripts. |
| [CIP-0029](https://cips.cardano.org/cip/CIP-0029) | Phase-1 Monetary Scripts Serialization Formats | Tools | This specification describes how to serialize Phase-1 monetary scripts (a.k.a. |
| [CIP-0030](https://cips.cardano.org/cip/CIP-0030) | Cardano dApp-Wallet Web Bridge | Wallets | This documents describes a webpage-based communication bridge allowing webpages (i.e. |
| [CIP-0031](https://cips.cardano.org/cip/CIP-0031) | Reference inputs | Plutus | We introduce a new kind of input, a reference input, which allows looking at an output without spending it. |
| [CIP-0032](https://cips.cardano.org/cip/CIP-0032) | Inline datums | Plutus | We propose to allow datums themselves to be attached to outputs instead of datum hashes. |
| [CIP-0033](https://cips.cardano.org/cip/CIP-0033) | Reference scripts | Plutus | We propose to allow scripts ("reference scripts") to be attached to outputs, and to allow reference scripts to be used to satisfy script requirements during validation, rather than requiring the spending transaction to… |
| [CIP-0035](https://cips.cardano.org/cip/CIP-0035) | Plutus Core Evolution | Meta | This CIP specifies a process for proposing changes to Plutus Core, its builtins, and its interface to the Cardano ledger. |
| [CIP-0040](https://cips.cardano.org/cip/CIP-0040) | Collateral Output | Ledger | This document describes adding a new output type to transactions called Collateral Outputs. |
| [CIP-0042](https://cips.cardano.org/cip/CIP-0042) | New Plutus Builtin `serialiseData` | Plutus | This document describes the addition of a new Plutus builtin for serialising BuiltinData to BuiltinByteString. |
| [CIP-0045](https://cips.cardano.org/cip/CIP-0045) | Decentralized WebRTC dApp-Wallet Communication | Wallets | We want to introduce a decentralized communication method between dApps and wallets based on WebTorrent trackers and WebRTC. |
| [CIP-0049](https://cips.cardano.org/cip/CIP-0049) | ECDSA and Schnorr signatures in Plutus Core | Plutus | Support ECDSA and Schnorr signatures over the SECP256k1 curve in Plutus Core; specifically, allow validation of such signatures as builtins. |
| [CIP-0055](https://cips.cardano.org/cip/CIP-0055) | Protocol Parameters (Babbage Era) | Ledger | This CIP extends CIP-0028 to introduce a change to one of the Alonzo protocol parameters in the Babbage era, namely lovelacePerUTxOWord. |
| [CIP-0057](https://cips.cardano.org/cip/CIP-0057) | Plutus Contract Blueprint | Tools | This document specifies a language for documenting Plutus contracts in a machine-readable manner. |
| [CIP-0059](https://cips.cardano.org/cip/CIP-0059) | Terminology Surrounding Core Features | Meta | This CIP seeks to clarify the language around groups of features. |
| [CIP-0060](https://cips.cardano.org/cip/CIP-0060) | Music Token Metadata | Metadata | This proposal defines an extension to CIP-25 and CIP-68 for token metadata specific to music tokens. |
| [CIP-0068](https://cips.cardano.org/cip/CIP-0068) | Datum Metadata Standard | Tokens | This proposal defines a metadata standard for native assets making use of output datums not only for NFTs but any asset class. |
| [CIP-0069](https://cips.cardano.org/cip/CIP-0069) | Plutus Script Type Uniformization | Plutus | This CIP unifies the arguments given to all types of Plutus scripts currently available (spending, certifying, rewarding, minting) by removing the argument of a datum. |
| [CIP-0080](https://cips.cardano.org/cip/CIP-0080) | Transaction Serialization Deprecation Cycle | Ledger | This CIP specifies a policy for the backwards compatibility of the serialization scheme of Cardano transactions. |
| [CIP-0083](https://cips.cardano.org/cip/CIP-0083) | Encrypted Transaction message/comment metadata (Addendum to CIP-0020) | Metadata | This CIP is an addendum to the original CIP-0020, which is active since mid 2021 and widely used across many entities. |
| [CIP-0084](https://cips.cardano.org/cip/CIP-0084) | Cardano Ledger Evolution | Meta | This CIP provides guidance for future CIPs concerning the Cardano ledger. |
| [CIP-0085](https://cips.cardano.org/cip/CIP-0085) | Sums-of-products in Plutus Core | Plutus | Plutus Core does not contain any native support for datatypes. |
| [CIP-0088](https://cips.cardano.org/cip/CIP-0088) | Token Policy Registration | Tokens | Currently, token projects (NFT or FT) have no mechanism to register the intent, details, or feature set of their minting policy on-chain. |
| [CIP-0089](https://cips.cardano.org/cip/CIP-0089) | Distributed DApps & Beacon Tokens | Tools | This CIP describes a general design pattern for creating DApps where all users are given their own personal DApp addresses. |
| [CIP-0094](https://cips.cardano.org/cip/CIP-0094) | On-chain SPO polls | Tools | The Cardano Foundation proposes a mechanism for polling Cardano stake pool operators on specific topics. |
| [CIP-0095](https://cips.cardano.org/cip/CIP-0095) | Web-Wallet Bridge - Conway ledger era | Wallets | This document describes an interface between webpage/web-based stacks and Cardano wallets. |
| [CIP-0099](https://cips.cardano.org/cip/CIP-0099) | Proof of Onboarding | Wallets | Since at least 2021 when Cardano entered the Mary Era and implemented Native Assets, projects and creators building on the network have sought a means to distribute their tokens efficiently to users. |
| [CIP-0100](https://cips.cardano.org/cip/CIP-0100) | Governance Metadata | Metadata | This Cardano Improvement Proposal (CIP) introduces a standardized and flexible metadata format for governance events in the Cardano ecosystem. |
| [CIP-0103](https://cips.cardano.org/cip/CIP-0103) | Web-Wallet Bridge - Bulk transaction signing | Wallets | This CIP extends CIP-30 (Cardano dApp-Wallet Web Bridge) to provide an additional endpoint for dApp to sign multiple transactions in bulk. |
| [CIP-0105](https://cips.cardano.org/cip/CIP-0105) | Conway era Key Chains for HD Wallets | Wallets | The Conway Ledger era introduces many new features to Cardano, notably features to support community governance via CIP-1694. |
| [CIP-0110](https://cips.cardano.org/cip/CIP-0110) | Plutus v1 Script References | Plutus | Despite making up less than half the transactions on Cardano, Plutus v1 scripts occupy around 40% of the total block space since chain inception, and sometimes higher during periods of peak activity. |
| [CIP-0117](https://cips.cardano.org/cip/CIP-0117) | Explicit script return values | Plutus | Today, Plutus Core scripts signal success or failure exclusively by whether the script terminates normally or abnormally (with an error). |
| [CIP-0121](https://cips.cardano.org/cip/CIP-0121) | Integer-ByteString conversions | Plutus | Plutus Core primitive operations to convert BuiltinInteger to BuiltinByteString, and vice-versa. |
| [CIP-0122](https://cips.cardano.org/cip/CIP-0122) | Logical operations over `BuiltinByteString` | Plutus | We describe the semantics of a set of logical operations for Plutus BuiltinByteStrings. |
| [CIP-0123](https://cips.cardano.org/cip/CIP-0123) | Bitwise operations over `BuiltinByteString` | Plutus | We describe the semantics of a set of bitwise operations for Plutus BuiltinByteStrings. |
| [CIP-0127](https://cips.cardano.org/cip/CIP-0127) | Integration of `ripemd_160` into Plutus | Plutus | This CIP follows closely the (CIP-0101) and proposes an extension of the current Plutus functions with another hashing primitive RIPEMD-160. |
| [CIP-0135](https://cips.cardano.org/cip/CIP-0135) | Disaster Recovery Plan for Cardano networks | Tools | While the Cardano mainnet and other networks have proven to be highly resilient, it is necessary to proactively consider the possible recovery mechanisms and procedures that may be required in the unlikely event of a… |
| [CIP-0151](https://cips.cardano.org/cip/CIP-0151) | On-Chain Registration - Stake Pools | Metadata | [CIP-0088] defined a standard to submit on-chain registration certificates with a specific initial focus on Cardano's Native Scripts specifically related to NFT and FT minting policies. |
| [CIP-0158](https://cips.cardano.org/cip/CIP-0158) | Cardano URIs - Browse Application | Wallets | This CIP proposes a new URI scheme authority, browse, under web+cardano to enable Cardano wallets to launch external or embedded applications and dApps with the full path and context, using a standardized,… |
| [CIP-0381](https://cips.cardano.org/cip/CIP-0381) | Plutus support for Pairings over BLS12-381 | Plutus | This CIP proposes an extension of the current plutus functions to provide support for basic operations over BLS12-381 curve to the plutus language. |
| [CIP-1694](https://cips.cardano.org/cip/CIP-1694) | A First Step Towards On-Chain Decentralized Governance | Ledger | We propose a revision of Cardano's on-chain governance system to support the new requirements for Voltaire. |
| [CIP-1852](https://cips.cardano.org/cip/CIP-1852) | HD (Hierarchy for Deterministic) Wallets for Cardano | Wallets | Cardano extends the BIP44 by adding new chains used for different purposes. |
| [CIP-1854](https://cips.cardano.org/cip/CIP-1854) | Multi-signatures HD Wallets | Wallets | This document describes how to realize multi-parties transactions in Cardano. |
| [CIP-9999](https://cips.cardano.org/cip/CIP-9999) | Cardano Problem Statements | Meta | A Cardano Problem Statement (CPS) is a formalized document for the Cardano ecosystem and the name of the process by which such documents are produced and listed. |

## Proposed

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [CIP-0004](https://cips.cardano.org/cip/CIP-0004) | Wallet Checksums | Wallets | We introduce a checksum algorithm to help users verify they are restoring the right wallet before the restoration actually takes place. |
| [CIP-0007](https://cips.cardano.org/cip/CIP-0007) | Curve Pledge Benefit | Ledger | Modifying the current rewards calculation equation by substituting a n-root curved relationship between pledge and pledge benefit rewards for the current linear relationship will better achieve the original design goal… |
| [CIP-0012](https://cips.cardano.org/cip/CIP-0012) | On-chain stake pool operator to delegates communication | Metadata | Standard format for metadata used in an on-chain communication of stake pool owner towards their delegates. |
| [CIP-0013](https://cips.cardano.org/cip/CIP-0013) | Cardano URI Scheme | Wallets | This describes a general standard URI scheme with two specific protocols to handle Ada transfers and links to weighted lists of stake pools. |
| [CIP-0018](https://cips.cardano.org/cip/CIP-0018) | Multi-Stake-Keys Wallets | Wallets | This document describes how to evolve sequential wallets from Cardano to support multiple stake keys. |
| [CIP-0023](https://cips.cardano.org/cip/CIP-0023) | Fair Min Fees | Ledger | This CIP introduces a new protocol parameter, minPoolMargin, which specifies a lower bound on the variable fee (margin) a stake pool may set. |
| [CIP-0024](https://cips.cardano.org/cip/CIP-0024) | Non-Centralizing Rankings | Wallets | Modify the current Daedalus ranking system by removing the centralizing Nash Equilibrium goal of the ranking methodology in order to give more fair rankings and improve the viability of the stake pool operator… |
| [CIP-0034](https://cips.cardano.org/cip/CIP-0034) | Chain ID Registry | Tools | Currently Cardano has two easily-usable networks: "mainnet" and "testnet". |
| [CIP-0036](https://cips.cardano.org/cip/CIP-0036) | Catalyst Registration Transaction Metadata Format (Updated) | Tools | Cardano uses a sidechain for its treasury system. |
| [CIP-0037](https://cips.cardano.org/cip/CIP-0037) | Dynamic Saturation Based on Pledge | Ledger | The pledge should be used to calculate the saturation point of a pool: setting a maximum delegation proportional to pledge. |
| [CIP-0050](https://cips.cardano.org/cip/CIP-0050) | Pledge Leverage-Based Staking Rewards | Ledger | Improving decentralization is critical for Cardano’s long-term health and growth. |
| [CIP-0052](https://cips.cardano.org/cip/CIP-0052) | Cardano audit best practice guidelines | Meta | These guidelines describe the audit process in general before setting out for DApp developers what information they will need to supply to auditors as part of the process. |
| [CIP-0054](https://cips.cardano.org/cip/CIP-0054) | Cardano Smart NFTs | Tokens | This CIP specifies a standard for an API which should be provided to Javascript NFTs, it also defines some additions to the 721 metadata standard defined in CIP-0025 which allow an NFT to specify it would like to… |
| [CIP-0067](https://cips.cardano.org/cip/CIP-0067) | Asset Name Label Registry | Tokens | This proposal defines a standard to identify Cardano native assets by the asset name to put them in an asset class, as intended by their issuer. |
| [CIP-0071](https://cips.cardano.org/cip/CIP-0071) | Non-Fungible Token (NFT) Proxy Voting Standard | Tools | This proposal uses plutus minting policies to create valid "ballots" that are sent alongside datum "votes" to a centralized smart contract "ballot box" in order to perform verifiable on-chain voting in NFT projects… |
| [CIP-0072](https://cips.cardano.org/cip/CIP-0072) | dApp Registration & Verification | Metadata | dApp developers do not have a standardised method to record immutable, persistent claims about their dApp(s) that their users can verify. |
| [CIP-0074](https://cips.cardano.org/cip/CIP-0074) | Set `minPoolCost` to 0 | Ledger | A minPoolCost of 340 ADA/epoch makes popularity the basis for pool desirability, causing preferred traits like pledge and performance to be overshadowed. |
| [CIP-0075](https://cips.cardano.org/cip/CIP-0075) | Fair Stake Pool Rewards | Ledger | The current reward sharing scheme of Cardano is unfair and anticompetitive. |
| [CIP-0082](https://cips.cardano.org/cip/CIP-0082) | Improved Rewards Scheme Parameters | Ledger | The current parameter settings of Cardano's rewards sharing scheme leave much to be desired in terms of fairness and promoting decentralization. |
| [CIP-0086](https://cips.cardano.org/cip/CIP-0086) | NFT Metadata Update Oracles | Metadata | This proposal extends the CIP-25 standard for defining and updating token metadata via transaction metadata, by providing a new mechanism to update token metadata without having to mint or burn tokens, while… |
| [CIP-0091](https://cips.cardano.org/cip/CIP-0091) | Don't force Built-In functions | Plutus | The Untyped Plutus Language Core (UPLC) has established itself as the target language for a host of emerging Smart Contract Languages. |
| [CIP-0093](https://cips.cardano.org/cip/CIP-0093) | Authenticated Web3 HTTP requests | Tools | The proposed Cardano Improvement Proposal (CIP) outlines a conventional structure for data payloads that are signed by wallets, which can be used by decentralized application (dApp) servers to authenticate user requests. |
| [CIP-0101](https://cips.cardano.org/cip/CIP-0101) | Integration of `keccak256` into Plutus | Plutus | This CIP proposes an extension of the current Plutus functions to provide support for the keccak256 hashing algorithm, primarily to ensure compatibility with Ethereum's cryptographic infrastructure. |
| [CIP-0102](https://cips.cardano.org/cip/CIP-0102) | Royalty Datum Metadata | Tokens | This proposal makes use of the onchain metadata pattern established in [CIP-0068][] to provide a way to store royalties with greater assurance and customizability. |
| [CIP-0104](https://cips.cardano.org/cip/CIP-0104) | Web-Wallet Bridge - Account public key | Wallets | This CIP extends CIP-30 (Cardano dApp-Wallet Web Bridge) to provide an additional endpoint for dApp to get the extended account public key from a connected wallet. |
| [CIP-0106](https://cips.cardano.org/cip/CIP-0106) | Web-Wallet Bridge - Multisig wallets | Wallets | This document describes a CIP-30 extension allowing webpages (i.e. |
| [CIP-0107](https://cips.cardano.org/cip/CIP-0107) | URI Scheme - Block and transaction objects | Tools | This extends CIP-13, which describes a Cardano URI scheme, with several more objects that would be useful to be able to assign addresses to, in particular blocks, transactions, transaction metadata, and transaction… |
| [CIP-0108](https://cips.cardano.org/cip/CIP-0108) | Governance Metadata - Governance Actions | Metadata | The Conway ledger era ushers in on-chain governance for Cardano via CIP-1694 \| A First Step Towards On-Chain Decentralized Governance, with the addition of many new on-chain governance artifacts. |
| [CIP-0109](https://cips.cardano.org/cip/CIP-0109) | Modular Exponentiation Built-in for Plutus Core | Plutus | This CIP proposes an extension of the current plutus functions to provide support for the efficient calculation of modular exponentiation with inverses. |
| [CIP-0112](https://cips.cardano.org/cip/CIP-0112) | Observe Script Type | Plutus | We propose to introduce a new Plutus scripts type Observe in addition to those currently available (spending, certifying, rewarding, minting, drep). |
| [CIP-0113](https://cips.cardano.org/cip/CIP-0113) | Programmable token-like assets | Tokens | This CIP proposes a standard for programmable tokens. |
| [CIP-0114](https://cips.cardano.org/cip/CIP-0114) | CBOR Tags Registry | Tools | Cardano typically uses CBOR to encode structured data. |
| [CIP-0115](https://cips.cardano.org/cip/CIP-0115) | CBOR tag definition - ED25519-BIP32 Keys | Tools | [CIP-0003] defines [ED25519-BIP32] Keys, Key derivation and a signature scheme. |
| [CIP-0116](https://cips.cardano.org/cip/CIP-0116) | Canonical JSON Encoding for Domain Types | Tools | Canonical JSON encoding for Cardano domain types lets the ecosystem converge on a single way of serializing data to JSON, thus freeing the developers from repeating roughly the same, but slightly different… |
| [CIP-0118](https://cips.cardano.org/cip/CIP-0118) | Nested Transactions | Ledger | We propose a set of changes that revolve around nested transactions, a construct for composing certain kinds of partially valid transactions, such as unbalanced transactions, or transactions with missing fees. |
| [CIP-0119](https://cips.cardano.org/cip/CIP-0119) | Governance metadata - DReps | Metadata | The Conway ledger era ushers in on-chain governance for Cardano via CIP-1694 \| A First Step Towards On-Chain Decentralized Governance, with the addition of many new on-chain governance artefacts. |
| [CIP-0120](https://cips.cardano.org/cip/CIP-0120) | Constitution specification | Metadata | Cardano's minimum viable governance model as described within CIP-1694 \| A First Step Towards On-Chain Decentralized Governance introduces the concept of a Cardano constitution. |
| [CIP-0124](https://cips.cardano.org/cip/CIP-0124) | Extend token metadata for translations | Metadata | This proposal defines an additional property to the metadata standard for tokens (NFTs and FTs) to support text localization. |
| [CIP-0128](https://cips.cardano.org/cip/CIP-0128) | Preserving Order of Transaction Inputs | Ledger | We propose the introduction of a new structure for transaction inputs aimed at enhancing the execution efficiency of Plutus contracts. |
| [CIP-0129](https://cips.cardano.org/cip/CIP-0129) | Governance Identifiers | Tools | This Cardano Improvement Proposal (CIP) defines a standardized structure for encoding and representing various governance and credential identifiers, specifically designed for DRep, Constitutional Committee (CC) keys,… |
| [CIP-0132](https://cips.cardano.org/cip/CIP-0132) | New Plutus Builtin `dropList` | Plutus | This document describes the addition of a new Plutus builtin dropList with the signature Integer -> List a -> List a that drops a given number of elements the list. |
| [CIP-0133](https://cips.cardano.org/cip/CIP-0133) | Plutus support for Multi-Scalar Multiplication over BLS12-381 | Plutus | The CIP proposes an extension of the current Plutus functions to provide support for the efficient computation of the multi-scalar multiplication over the BLS12-381 curve. |
| [CIP-0134](https://cips.cardano.org/cip/CIP-0134) | Cardano URIs - Address Representation | Wallets | This CIP proposes an extension to [CIP-0013] to allow easy and unambiguous encoding of [CIP-0019]/[CIP-0105] Addresses into URL's. |
| [CIP-0136](https://cips.cardano.org/cip/CIP-0136) | Governance metadata - Constitutional Committee votes | Metadata | The Conway ledger era ushers in on-chain governance for Cardano via CIP-1694 \| A First Step Towards On-Chain Decentralized Governance, with the addition of many new on-chain governance artifacts. |
| [CIP-0137](https://cips.cardano.org/cip/CIP-0137) | Decentralized Message Queue | Network | We propose to create a decentralized message diffusion protocol leveraging the Cardano network layer. |
| [CIP-0138](https://cips.cardano.org/cip/CIP-0138) | Plutus Core Builtin Type - Array | Plutus | We propose an array builtin type for Plutus Core. |
| [CIP-0139](https://cips.cardano.org/cip/CIP-0139) | Universal Query Layer | Tools | A transport-agnostic query layer specification for use in dApps and wallets. |
| [CIP-0140](https://cips.cardano.org/cip/CIP-0140) | Ouroboros Peras - Faster Settlement | Consensus | We propose Ouroboros Peras, an enhancement to the Ouroboros Praos protocol that introduces a voting layer for fast settlement. |
| [CIP-0141](https://cips.cardano.org/cip/CIP-0141) | Web-Wallet Bridge - Plutus wallets | Wallets | This document describes a CIP-30 extension allowing webpages (i.e., DApps) to interface with Cardano Plutus wallets. |
| [CIP-0142](https://cips.cardano.org/cip/CIP-0142) | Web-Wallet Bridge - Network Determination | Wallets | This CIP extends CIP-0030 to provide functionality for dApps to determine the specific network magic number of the connected Cardano network. |
| [CIP-0146](https://cips.cardano.org/cip/CIP-0146) | Multi-signature wallet registration and discovery | Wallets | This document describes how to format and register a multi-signature wallet registration on the blockchain. |
| [CIP-0149](https://cips.cardano.org/cip/CIP-0149) | Optional DRep Compensation | Metadata | We propose an opt-in standard for DRep compensation that does not require any changes to the ledger. |
| [CIP-0150](https://cips.cardano.org/cip/CIP-0150) | Block Data Compression | Network | This proposal presents a lightweight extension to the Cardano Network protocol that: - Establishes a technical foundation for significantly increasing the max_block_size and active_slot_coefficient protocol parameters,… |
| [CIP-0152](https://cips.cardano.org/cip/CIP-0152) | Modules in UPLC | Plutus | Cardano scripts are limited in complexity by the fact that each script must be supplied in one transaction, whether the script is supplied in the same transaction in which it is used, or pre-loaded onto the chain for… |
| [CIP-0153](https://cips.cardano.org/cip/CIP-0153) | Plutus Core Builtin Type - MaryEraValue | Plutus | We propose to extend the Data type in Plutus Core with a new constructor Value BuiltinValue, introducing native, first-class support for multi-asset values that adhere to the invariants of multi-asset values in the… |
| [CIP-0155](https://cips.cardano.org/cip/CIP-0155) | SRV registry | Network | This CIP defines the procedure for assigning Service Record (SRV) prefixes for Cardano applications (like cardano-node, mithril, etc.). |
| [CIP-0156](https://cips.cardano.org/cip/CIP-0156) | Plutus Core Builtin Function - `multiIndexArray` | Plutus | We propose adding a new builtin function, multiIndexArray, to Plutus Core. |
| [CIP-0159](https://cips.cardano.org/cip/CIP-0159) | Account Address Enhancement | Ledger | Currently, Cardano's account addresses (a.k.a. |
| [CIP-0160](https://cips.cardano.org/cip/CIP-0160) | Receiving Script Purpose and Addresses | Ledger | This CIP proposes the introduction of a new Address type, ProtectedAddress, and a corresponding Receiving script purpose. |
| [CIP-0161](https://cips.cardano.org/cip/CIP-0161) | Ouroboros Phalanx - Breaking Grinding Incentives | Consensus | We propose an extension to Ouroboros, called Ouroboros Phalanx. |
| [CIP-0162](https://cips.cardano.org/cip/CIP-0162) | URI Scheme - DRep Links | Wallets | This CIP proposes a new CIP-0013 extension: A new URI scheme authority named drep under web+cardano to enable Cardano mobile wallets and wallet extensions to create and submit a DRep delegation transaction for a given… |
| [CIP-0163](https://cips.cardano.org/cip/CIP-0163) | Time-Bound Delegation with Dynamic Rewards | Ledger | Cardano’s staking and on‑chain voting have drifted toward passivity. |
| [CIP-0164](https://cips.cardano.org/cip/CIP-0164) | Ouroboros Linear Leios - Greater transaction throughput | Consensus | The anticipated growth of the Cardano ecosystem necessitates a fundamental enhancement of network throughput to accommodate increasing transaction volumes and support complex decentralized applications. |
| [CIP-0165](https://cips.cardano.org/cip/CIP-0165) | Canonical Ledger State | Ledger | This proposal defines the Standard Canonical Ledger State (SCLS), a stable, versioned, and verifiable file format for representing the Cardano ledger state. |
| [CIP-0167](https://cips.cardano.org/cip/CIP-0167) | Remove isValid from transactions | Ledger | We propose removing the isValid boolean from the CBOR encoding of standalone transactions (e.g. |
| [CIP-0168](https://cips.cardano.org/cip/CIP-0168) | More `BuiltinValue` Functions | Plutus | [CIP-0153][1] added a new BuiltinValue type to make working with on-chain values more efficient. |
| [CIP-0169](https://cips.cardano.org/cip/CIP-0169) | Governance Metadata - On-Chain Binding | Metadata | This CIP extends [CIP-0100 \| Governance Metadata][CIP-0100] to introduce a standardized onChain property. |
| [CIP-0170](https://cips.cardano.org/cip/CIP-0170) | KERI-backed metadata attestations | Metadata | Accountability is essential for legal entities, organizations, and authorities operating in regulated environments. |
| [CIP-0171](https://cips.cardano.org/cip/CIP-0171) | On-chain Smart Contract Bytecode Verification | Metadata | This CIP defines a decentralized, on-chain metadata standard for linking Cardano script hashes to their published source code. |
| [CIP-0172](https://cips.cardano.org/cip/CIP-0172) | Self-Usable Transaction Outputs | Ledger | We propose to allow transactions to reference scripts and data present on their own outputs during validation. |
| [CIP-0173](https://cips.cardano.org/cip/CIP-0173) | Net Change Limit Parameter | Ledger | The Cardano Constitution requires treasury withdrawals to respect a net change limit (NCL). |
| [CIP-0175](https://cips.cardano.org/cip/CIP-0175) | Stake Pool Hot Credentials | Ledger | Stake Pool Operators (SPOs) currently sign on-chain governance votes with pool cold keys. |
| [CIP-0176](https://cips.cardano.org/cip/CIP-0176) | Non-segregated Block Body Serialization | Ledger | We propose changing the CBOR encoding of a block body from a segregated layout to a plain sequence of transactions. |
| [CIP-0177](https://cips.cardano.org/cip/CIP-0177) | Ouroboros Tachys - Faster Cardano partner chains | Consensus | This CIP proposes a specification for Ouroboros Tachýs: a variant of the Ouroboros protocol that uses a public slot leader schedule. |
| [CIP-0178](https://cips.cardano.org/cip/CIP-0178) | Merkle Root of Transactions in Block Header | Ledger | This CIP introduces a Merkle Patricia Trie (MPT) root committing to the transactions of each block header for the upcoming Dijkstra ledger era. |
| [CIP-0179](https://cips.cardano.org/cip/CIP-0179) | On-Chain Surveys and Polls | Metadata | This proposal defines a standardized transaction metadata format for creating, responding to, and cancelling on-chain surveys and polls under metadata label 17. |
| [CIP-0181](https://cips.cardano.org/cip/CIP-0181) | Remove DRep Requirement for Reward Withdrawals | Ledger | This CIP removes the requirement that a reward withdrawal be conditioned on governance voting delegation. |
| [CIP-0183](https://cips.cardano.org/cip/CIP-0183) | Conflict-Based Fee Priority in Mempool | Network | The eUTxO model gives Cardano a capability no account-based blockchain possesses: because transactions explicitly declare their inputs, contention can be attributed to specific UTxOs rather than to the network as a… |
| [CIP-0186](https://cips.cardano.org/cip/CIP-0186) | Cardano Wallet Deep-Link Signing | Wallets | This proposal defines a deep-link wire protocol that lets a native mobile application (the dApp) ask an installed Cardano wallet (the wallet) to perform CIP-30 operations &mdash; chiefly signTx and signData &mdash;… |
| [CIP-0187](https://cips.cardano.org/cip/CIP-0187) | Utilization-Scaled Pledge Bonus | Ledger | Cardano's reward formula contains a potential weakness in the pledge bonus term A: under the current specification, A = r · a₀ · P / (1 + a₀) depends on the operator's pledge P but not on the pool's total stake S. |
| [CIP-0188](https://cips.cardano.org/cip/CIP-0188) | Token-Owned Addresses | Tokens | Token-Owned Addresses (TOA) define a deterministic Cardano enterprise script address for a controlling asset class intended to represent a unique non-fungible token. |
| [CIP-0190](https://cips.cardano.org/cip/CIP-0190) | Proof of Existence Transaction Metadata | Metadata | This CIP specifies the schema, algorithm registries, canonical encoding rules, and verification procedure for a Proof of Existence (PoE) record embedded in Cardano transaction metadata under metadata label 309 ("Proof… |
| [CIP-1853](https://cips.cardano.org/cip/CIP-1853) | HD (Hierarchy for Deterministic) Stake Pool Cold Keys for Cardano | Wallets | [CIP-1852] establishes how Shelley-era hierarchical deterministic (HD) wallets should derive their keys. |
| [CIP-1855](https://cips.cardano.org/cip/CIP-1855) | Forging policy keys for HD Wallets | Wallets | This document describes how to derive forging policy keys used for minting/burning tokens. |

## Superseded

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [CIP-0058](https://cips.cardano.org/cip/CIP-0058) | Plutus Bitwise Primitives | Plutus | Add primitives for bitwise operations, based on BuiltinByteString, without requiring new data types. |

## Inactive

| # | Title | Type | One-line summary (the proposal's own words) |
|---|---|---|---|
| [CIP-0017](https://cips.cardano.org/cip/CIP-0017) | Cardano Delegation Portfolio | Tools | This document details a common format for sharing Cardano delegation portfolio across various tools and wallets. |
| [CIP-0143](https://cips.cardano.org/cip/CIP-0143) | Interoperable Programmable Tokens | Tokens | This CIP proposes a robust framework for the issuance of interoperable programmable tokens on Cardano. |

