---
type: guide
title: Zcash Improvement Proposals Guide
generated: 2026-10-09
tags: [defi, improvement-proposals, guide, curated]
---

🏠 [[index|Flight Deck]] · [[Zcash]] · complete list: [[ZIP Directory]] · read with: [[The Zcash Story]]

# 📜 Zcash Improvement Proposals Guide

> [!abstract] Zcash changes by **ZIPs**, bundled into network upgrades (Overwinter, Sapling, Blossom, Heartwood, Canopy, NU5, NU6, NU6.1–6.3, NU7). Its ZIPs are unusual in two ways: they include **governance and funding** decisions (the dev-fund debates are all here), and they specify cryptography to the level of a textbook.
> *Commentary is Galena's; **titles, statuses and links come straight from the official repository** (regenerated 2026-10-09 by `90-Telemetry/Tools/build_proposal_guides.py`), so they can't drift.*

## 🧭 Process and upgrades

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**ZIP 0**](https://zips.z.cash/zip-0000) · ZIP Process | Active | The ZIP process itself. |
| [**ZIP 200**](https://zips.z.cash/zip-0200) · Network Upgrade Mechanism | Final | The network-upgrade mechanism (branch IDs, activation heights), how Zcash upgrades safely. |
| [**ZIP 252**](https://zips.z.cash/zip-0252) · Deployment of the NU5 Network Upgrade | Final | Deployment of **NU5** (2022): Orchard and Halo 2, the end of trusted setups for new shielded funds. |
| [**ZIP 253**](https://zips.z.cash/zip-0253) · Deployment of the NU6 Network Upgrade | Final | Deployment of **NU6** (Nov 2024): the post-halving funding model (community grants and the lockbox). |
| [**ZIP 258**](https://zips.z.cash/zip-0258) · Deployment of the NU6.3 Network Upgrade | Draft | Deployment of **NU6.3** (28 July 2026, block 3,428,143): **Ironwood**, after the Orchard flaw. |
| [**ZIP 259**](https://zips.z.cash/zip-0259) · Deployment of the NU7 Network Upgrade | Draft | Deployment of **NU7**: activation height not yet set as of October 2026. |

## 🛡️ The shielded protocol

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**ZIP 32**](https://zips.z.cash/zip-0032) · Shielded Hierarchical Deterministic Wallets | Final | Shielded hierarchical-deterministic wallets: one seed, many shielded addresses. |
| [**ZIP 209**](https://zips.z.cash/zip-0209) · Prohibit Out-of-Range Chain Value Pool Balances | Final | **Turnstiles:** chain value pools can never go negative, so counterfeiting inside a pool can't escape it. The safety net that held in 2026. |
| [**ZIP 211**](https://zips.z.cash/zip-0211) · Disabling Addition of New Value to the Sprout Chain Value Pool | Final | Disabling new value into the Sprout pool: retiring the oldest shielded generation. |
| [**ZIP 213**](https://zips.z.cash/zip-0213) · Shielded Coinbase | Final | Shielded coinbase: miners can receive rewards directly into shielded addresses. |
| [**ZIP 224**](https://zips.z.cash/zip-0224) · Orchard Shielded Protocol | Final | **Orchard:** the Halo 2-based shielded protocol (2022), sealed in 2026 after a soundness flaw. |
| [**ZIP 225**](https://zips.z.cash/zip-0225) · Version 5 Transaction Format | Final | Version 5 transactions, the format that carried Orchard. |
| [**ZIP 244**](https://zips.z.cash/zip-0244) · Transaction Identifier Non-Malleability | Final | Transaction-identifier non-malleability: IDs that can't be tweaked by third parties. |
| [**ZIP 316**](https://zips.z.cash/zip-0316) · Unified Addresses and Unified Viewing Keys | Active | **Unified addresses and viewing keys:** one address bundling several pools; the sender picks the most private. |
| [**ZIP 318**](https://zips.z.cash/zip-0318) · Orchard to Ironwood Migration | Draft | **Orchard → Ironwood migration:** how funds move through the turnstile into the new pool. |
| [**ZIP 2005**](https://zips.z.cash/zip-2005) · Ironwood Quantum Recoverability | Proposed | **Ironwood quantum recoverability:** notes built so funds can be recovered and moved to a safe pool if elliptic curves break. Step one of the quantum roadmap. |

## 🚀 What's next: NU7 and beyond

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**ZIP 218**](https://zips.z.cash/zip-0218) · 25-second Block Target Spacing | Draft | **25-second blocks**, three times faster (an NU7 candidate). |
| [**ZIP 235**](https://zips.z.cash/zip-0235) · Remove 60% of Transaction Fees From Circulation | Draft | **Network Sustainability Mechanism:** remove 60% of transaction fees from circulation (NU7 candidate). |
| [**ZIP 237**](https://zips.z.cash/zip-0237) · Network Sustainability Mechanism: Halving-Preserving Issuance | Draft | Halving-preserving issuance (NU7 candidate). |
| [**ZIP 233**](https://zips.z.cash/zip-0233) · Network Sustainability Mechanism: Removing Funds From Circulation | Draft | Removing funds from circulation: the general mechanism behind the fee burn. |
| [**ZIP 234**](https://zips.z.cash/zip-0234) · Network Sustainability Mechanism: Issuance Smoothing | Draft | Issuance smoothing: a gentler, continuous version of the halving schedule. |
| [**ZIP 2003**](https://zips.z.cash/zip-2003) · Disallow version 4 transactions | Draft | Disallow version 4 transactions, retiring legacy formats (NU7 candidate). |
| [**ZIP 226**](https://zips.z.cash/zip-0226) · Transfer and Burn of Zcash Shielded Assets | Draft | **Zcash Shielded Assets:** transfer and burn of user-issued tokens *inside* the shielded pool. |
| [**ZIP 227**](https://zips.z.cash/zip-0227) · Issuance of Zcash Shielded Assets | Draft | **ZSA issuance:** how private stablecoins and assets would be created. |
| [**ZIP 228**](https://zips.z.cash/zip-0228) · Asset Swaps for Zcash Shielded Assets | Draft | Asset swaps for ZSAs: private, atomic trades between shielded assets. |
| [**ZIP 229**](https://zips.z.cash/zip-0229) · Version 6 Transaction Format | Draft | Version 6 transactions, the format for ZSAs and future features. |
| [**ZIP 231**](https://zips.z.cash/zip-0231) · Memo Bundles | Draft | Memo bundles: bigger, more flexible encrypted memos. |
| [**ZIP 312**](https://zips.z.cash/zip-0312) · FROST for Spend Authorization Multisignatures | Draft | **FROST** threshold signatures for shielded spends: multi-party custody of shielded funds. |

## 💰 Fees, payments and wallets

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**ZIP 317**](https://zips.z.cash/zip-0317) · Proportional Transfer Fee Mechanism | Active | Proportional transfer fees: the conventional fee mechanism that ended dust spam. |
| [**ZIP 320**](https://zips.z.cash/zip-0320) · Defining an Address Type to which funds can only be sent from Transparent Addresses | Active | TEX addresses: an address type that only accepts funds from transparent sources, for exchanges' compliance needs. |
| [**ZIP 321**](https://zips.z.cash/zip-0321) · Payment Request URIs | Active | Payment request URIs (zcash: links and QR codes). |
| [**ZIP 311**](https://zips.z.cash/zip-0311) · Zcash Payment Disclosures | Draft | Payment disclosures: prove a specific shielded payment to a third party. |

## 🏛️ Funding and governance

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**ZIP 1014**](https://zips.z.cash/zip-1014) · Establishing a Dev Fund for ECC, ZF, and Major Grants | Active | The 2020–24 Dev Fund: 20% of block rewards to ECC, ZF and Major Grants. |
| [**ZIP 1015**](https://zips.z.cash/zip-1015) · Block Subsidy Allocation for Non-Direct Development Funding | Final | Block-subsidy allocation after the 2024 halving (non-direct development funding). |
| [**ZIP 2001**](https://zips.z.cash/zip-2001) · Lockbox Funding Streams | Final | Lockbox funding streams: part of the subsidy accumulates in a protocol-held lockbox. |
| [**ZIP 271**](https://zips.z.cash/zip-0271) · Dev Fund Extension and One-Time Disbursement | Proposed | Dev Fund extension and one-time disbursement (Proposed). |
| [**ZIP 1016**](https://zips.z.cash/zip-1016) · Community and Coinholder Funding Model | Proposed | Community and coinholder funding model (Proposed): coinholders' voice in allocation. |

## 🔭 What to watch

- **NU7** activation height (ZIPs 218, 235, 237, 2003 and 2008).
- Completion of the Orchard → Ironwood migration (ZIP 318).
- The quantum path: ZIP 2005 → ML-KEM note encryption (Tachyon) → a post-quantum pool (target 2027).
- **ZSAs** (ZIPs 226–229): private stablecoins and assets, Zcash's route to private finance.

---
**Related:** [[ZIP Directory]] · [[Zcash]] · [[The Zcash Story]]
