---
type: guide
title: Bitcoin Improvement Proposals Guide
generated: 2026-10-09
tags: [defi, improvement-proposals, guide, curated]
---

🏠 [[index|Flight Deck]] · [[Bitcoin]] · complete list: [[BIP Directory]] · read with: [[Bitcoin Quantum Roadmap]]

# 📜 Bitcoin Improvement Proposals Guide

> [!abstract] Bitcoin changes slowly on purpose. Its **BIPs** fall into three kinds: **consensus soft forks** (rare, contentious, years in the making), **peer-to-peer** improvements, and **wallet standards** (the quiet reason your seed phrase works in any wallet). The 2025 process revision (BIP-3) renamed the statuses to *Draft*, *Complete*, *Deployed* and *Closed*.
> *Commentary is Galena's; **titles, statuses and links come straight from the official repository** (regenerated 2026-10-09 by `90-Telemetry/Tools/build_proposal_guides.py`), so they can't drift.*

## 🧭 Process and activation

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**BIP-3**](https://github.com/bitcoin/bips/blob/master/bip-0003.md) · Updated BIP Process | Deployed | The current BIP process (2025), which replaced BIP-2. Statuses: Draft, Complete, Deployed, Closed. |
| [**BIP-9**](https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki) · Version bits with timeout and delay | Deployed | Version-bits signalling: how miners signal readiness for soft forks. |
| [**BIP-8**](https://github.com/bitcoin/bips/blob/master/bip-0008.mediawiki) · Version bits with lock-in by height | Complete | Activation with a lock-in height, the "we activate at height N regardless" option at the heart of the 2017 and 2021 activation debates. |

## 🧱 The great soft forks

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**BIP-16**](https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki) · Pay to Script Hash | Deployed | **P2SH (2012):** pay to a script hash, which made multisig practical. |
| [**BIP-65**](https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki) · OP_CHECKLOCKTIMEVERIFY | Deployed | **CHECKLOCKTIMEVERIFY:** absolute timelocks, a building block of vaults, escrow and Lightning. |
| [**BIP-68**](https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki) · Relative lock-time using consensus-enforced sequence numbers | Deployed | Relative timelocks via sequence numbers (with BIP-112 and BIP-113). |
| [**BIP-112**](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki) · CHECKSEQUENCEVERIFY | Deployed | **CHECKSEQUENCEVERIFY:** "not until N blocks after this coin was created". It made Lightning channels and recovery paths possible. |
| [**BIP-141**](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki) · Segregated Witness (Consensus layer) | Deployed | **SegWit (2017):** fixed transaction malleability, effectively raised capacity, and enabled Lightning. The block-size war's peace treaty. |
| [**BIP-340**](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) · Schnorr Signatures for secp256k1 | Deployed | **Schnorr signatures:** linear, so they aggregate, cleaner and provably secure. Part of Taproot. |
| [**BIP-341**](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) · Taproot: SegWit version 1 spending rules | Deployed | **Taproot (2021):** key-path spends that look like single signatures, script trees revealed only when used. Privacy and flexibility in one. |
| [**BIP-342**](https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki) · Validation of Taproot Scripts | Deployed | Tapscript: the scripting rules inside Taproot, designed to make future upgrades (new opcodes) easier. |
| [**BIP-54**](https://github.com/bitcoin/bips/blob/master/bip-0054.md) · Consensus Cleanup | Complete | **Consensus Cleanup:** fixes long-known edge cases (the timewarp attack, slow-to-validate blocks, duplicate transactions). Marked Complete and awaiting activation. |

## 🔑 Wallet standards: why your seed works anywhere

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**BIP-32**](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) · Hierarchical Deterministic Wallets | Deployed | Hierarchical deterministic wallets: one seed, infinite keys. |
| [**BIP-39**](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) · Mnemonic code for generating deterministic keys | Deployed | Mnemonic seed phrases: the 12 or 24 words. |
| [**BIP-44**](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) · Multi-Account Hierarchy for Deterministic Wallets | Deployed | The account-path structure most wallets follow. |
| [**BIP-84**](https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki) · Derivation scheme for P2WPKH based accounts | Deployed | Native SegWit (bc1q…) derivation paths. |
| [**BIP-86**](https://github.com/bitcoin/bips/blob/master/bip-0086.mediawiki) · Key Derivation for Single Key P2TR Outputs | Deployed | Single-key Taproot (bc1p…) derivation paths. |
| [**BIP-173**](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki) · Base32 address format for native v0-16 witness outputs | Deployed | **Bech32** addresses for SegWit v0. |
| [**BIP-350**](https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki) · Bech32m format for v1+ witness addresses | Deployed | **Bech32m** for Taproot and later witness versions. |
| [**BIP-174**](https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki) · Partially Signed Bitcoin Transaction Format | Deployed | **PSBT:** partially signed transactions. The lingua franca of hardware wallets and multisig coordination. |
| [**BIP-370**](https://github.com/bitcoin/bips/blob/master/bip-0370.mediawiki) · PSBT Version 2 | Deployed | PSBT version 2. |
| [**BIP-380**](https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki) · Output Script Descriptors General Operation | Deployed | **Output script descriptors:** describe exactly which scripts a wallet controls. The foundation of modern multisig backups. |
| [**BIP-379**](https://github.com/bitcoin/bips/blob/master/bip-0379.md) · Miniscript | Draft | **Miniscript:** a structured, analysable way to write spending policies ("A and B, or C after 90 days"). |
| [**BIP-327**](https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki) · MuSig2 for BIP340-compatible Multi-Signatures | Deployed | **MuSig2:** n-of-n Schnorr multisignatures that look like one signature on-chain. |

## 📡 Network and privacy

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**BIP-152**](https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki) · Compact Block Relay | Deployed | Compact block relay: blocks propagate fast because peers already have most transactions. |
| [**BIP-157**](https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki) · Client Side Block Filtering | Deployed | Client-side block filtering: private light clients. |
| [**BIP-158**](https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki) · Compact Block Filters for Light Clients | Deployed | Compact block filters, the data behind BIP-157. |
| [**BIP-324**](https://github.com/bitcoin/bips/blob/master/bip-0324.mediawiki) · Version 2 P2P Encrypted Transport Protocol | Deployed | **Encrypted P2P transport (v2):** your node's traffic is no longer plaintext to network observers. |
| [**BIP-125**](https://github.com/bitcoin/bips/blob/master/bip-0125.mediawiki) · Opt-in Full Replace-by-Fee Signaling | Deployed | Replace-by-fee signalling: bump a stuck transaction's fee. |
| [**BIP-431**](https://github.com/bitcoin/bips/blob/master/bip-0431.mediawiki) · Topology Restrictions for Pinning | Draft | TRUC ("topologically restricted until confirmation") transactions: rules against transaction pinning, important for Lightning safety. |
| [**BIP-433**](https://github.com/bitcoin/bips/blob/master/bip-0433.mediawiki) · Pay to Anchor (P2A) | Draft | Pay-to-Anchor: a tiny output anyone can spend to bump fees (child-pays-for-parent made easy). |

## 🧪 The covenant debate: what Bitcoin might do next

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**BIP-119**](https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki) · CHECKTEMPLATEVERIFY | Draft | **CHECKTEMPLATEVERIFY (CTV):** commit to exactly how a coin may be spent next. Vaults, congestion control, channel factories. The longest-running covenant proposal. |
| [**BIP-118**](https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki) · SIGHASH_ANYPREVOUT for Taproot Scripts | Draft | **SIGHASH_ANYPREVOUT:** signatures not tied to a specific input, enabling Eltoo-style Lightning. |
| [**BIP-345**](https://github.com/bitcoin/bips/blob/master/bip-0345.mediawiki) · OP_VAULT | Closed | **OP_VAULT:** purpose-built vault covenants with a recovery path (see [[How Vaults Are Built]]). **Now marked Closed** in the BIP repository; its ideas live on in the broader covenant designs below. |
| [**BIP-348**](https://github.com/bitcoin/bips/blob/master/bip-0348.md) · CHECKSIGFROMSTACK | Draft | **CHECKSIGFROMSTACK:** verify a signature on arbitrary data, a powerful building block often paired with CTV. |
| [**BIP-346**](https://github.com/bitcoin/bips/blob/master/bip-0346.md) · OP_TXHASH | Draft | **OP_TXHASH:** flexible transaction-introspection hashing, a more general covenant primitive. |
| [**BIP-443**](https://github.com/bitcoin/bips/blob/master/bip-0443.mediawiki) · OP_CHECKCONTRACTVERIFY | Draft | **OP_CHECKCONTRACTVERIFY:** contract-state covenants (MATT-style). |
| [**BIP-300**](https://github.com/bitcoin/bips/blob/master/bip-0300.mediawiki) · Hashrate Escrows (Consensus layer) | Draft | **Drivechains (hashrate escrows):** sidechains secured by miners. Long debated, perennially controversial. |

## ⚛️ The quantum question

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**BIP-360**](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki) · Pay-to-Merkle-Root (P2MR) | Draft | **Pay-to-Merkle-Root (P2MR)**, formerly "P2QRH": a Taproot-like output type **without a key-path spend**, so coins can be protected by script-path conditions that need not expose a quantum-vulnerable public key. The first concrete step toward post-quantum Bitcoin. |
| [**BIP-361**](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) · Post Quantum Migration and Legacy Signature Sunset | Draft | **Post Quantum Migration and Legacy Signature Sunset:** a phased plan to move coins to quantum-safe outputs and eventually **restrict spends from legacy (quantum-vulnerable) outputs**. Bitcoin's most consequential and contentious open debate (see [[Bitcoin Quantum Roadmap]]). |

## 🔭 What to watch

- Whether **Consensus Cleanup** (BIP-54) gets an activation.
- Covenants: which, if any, of CTV, CSFS, TXHASH and OP_VAULT reaches consensus.
- **Post-quantum:** BIP-360 adoption and the BIP-361 sunset debate. The question of Satoshi's coins lives here.

---
**Related:** [[BIP Directory]] · [[Bitcoin]] · [[Bitcoin Quantum Roadmap]]
