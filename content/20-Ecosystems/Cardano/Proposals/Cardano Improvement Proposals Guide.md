---
type: guide
title: Cardano Improvement Proposals Guide
generated: 2026-10-09
tags: [defi, improvement-proposals, guide, curated]
---

🏠 [[index|Flight Deck]] · [[Cardano]] · complete list: [[CIP Directory]] · read with: [[Institutions on Public Chains]]

# 📜 Cardano Improvement Proposals Guide

> [!abstract] Cardano changes by **CIPs**, plus **CPSs** (Cardano Problem Statements) that define the problem before anyone proposes a solution. Since **CIP-1694** (2024–25), protocol changes also pass through **on-chain governance**: DReps, stake pools and a Constitutional Committee vote on them.
> *Commentary is Galena's; **titles, statuses and links come straight from the official repository** (regenerated 2026-10-09 by `90-Telemetry/Tools/build_proposal_guides.py`), so they can't drift.*

## 🧭 Process and governance

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**CIP-0001**](https://cips.cardano.org/cip/CIP-0001) · CIP Process | Active | The CIP process. |
| [**CIP-9999**](https://cips.cardano.org/cip/CIP-9999) · Cardano Problem Statements | Active | Cardano Problem Statements: problems first, solutions second. |
| [**CIP-1694**](https://cips.cardano.org/cip/CIP-1694) · A First Step Towards On-Chain Decentralized Governance | Active | **On-chain governance:** DReps, stake pools and a Constitutional Committee, with treasury withdrawals and protocol changes by vote. Cardano's Voltaire era. |
| [**CIP-0100**](https://cips.cardano.org/cip/CIP-0100) · Governance Metadata | Active | Governance metadata: how proposals and votes carry their rationale. |
| [**CIP-0120**](https://cips.cardano.org/cip/CIP-0120) · Constitution specification | Proposed | The constitution specification. |
| [**CIP-0135**](https://cips.cardano.org/cip/CIP-0135) · Disaster Recovery Plan for Cardano networks | Active | The disaster-recovery plan for Cardano networks. |

## 🧾 The EUTXO ledger: how Cardano contracts work

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**CIP-0031**](https://cips.cardano.org/cip/CIP-0031) · Reference inputs | Active | **Reference inputs:** read a UTXO's data without spending it. Shared state became cheap. |
| [**CIP-0032**](https://cips.cardano.org/cip/CIP-0032) · Inline datums | Active | **Inline datums:** state attached directly to outputs. |
| [**CIP-0033**](https://cips.cardano.org/cip/CIP-0033) · Reference scripts | Active | **Reference scripts:** publish a script once and reuse it, so transactions are much smaller. |
| [**CIP-0040**](https://cips.cardano.org/cip/CIP-0040) · Collateral Output | Active | Collateral output: if a script unexpectedly fails, you lose only the collateral, and change comes back. |
| [**CIP-0069**](https://cips.cardano.org/cip/CIP-0069) · Plutus Script Type Uniformization | Active | Plutus script-type uniformisation: one argument shape for all script purposes. |
| [**CIP-0118**](https://cips.cardano.org/cip/CIP-0118) · Nested Transactions | Proposed | Nested transactions: transactions containing sub-transactions, enabling batching and intents (Proposed). |

## 🔐 Plutus and cryptography

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**CIP-0035**](https://cips.cardano.org/cip/CIP-0035) · Plutus Core Evolution | Active | Plutus Core evolution: how the smart-contract language is upgraded. |
| [**CIP-0049**](https://cips.cardano.org/cip/CIP-0049) · ECDSA and Schnorr signatures in Plutus Core | Active | ECDSA and Schnorr (secp256k1) signatures in Plutus: Bitcoin- and Ethereum-compatible verification. |
| [**CIP-0381**](https://cips.cardano.org/cip/CIP-0381) · Plutus support for Pairings over BLS12-381 | Active | **BLS12-381 pairings** in Plutus: zk-SNARK verification and BLS signatures on-chain. |
| [**CIP-0133**](https://cips.cardano.org/cip/CIP-0133) · Plutus support for Multi-Scalar Multiplication over BLS12-381 | Proposed | Multi-scalar multiplication over BLS12-381: faster ZK verification (Proposed). |
| [**CIP-0085**](https://cips.cardano.org/cip/CIP-0085) · Sums-of-products in Plutus Core | Active | Sums-of-products in Plutus Core: more efficient data types, so cheaper scripts. |
| [**CIP-0101**](https://cips.cardano.org/cip/CIP-0101) · Integration of `keccak256` into Plutus | Proposed | keccak256 in Plutus, for Ethereum interoperability (Proposed). |

## 🔑 Wallets and tokens

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**CIP-0003**](https://cips.cardano.org/cip/CIP-0003) · Wallet Key Generation | Active | Wallet key generation. |
| [**CIP-1852**](https://cips.cardano.org/cip/CIP-1852) · HD (Hierarchy for Deterministic) Wallets for Cardano | Active | Cardano's HD wallet derivation. |
| [**CIP-1854**](https://cips.cardano.org/cip/CIP-1854) · Multi-signatures HD Wallets | Active | Multi-signature HD wallets. |
| [**CIP-0008**](https://cips.cardano.org/cip/CIP-0008) · Message Signing | Active | Message signing. |
| [**CIP-0019**](https://cips.cardano.org/cip/CIP-0019) · Cardano Addresses | Active | Cardano address formats. |
| [**CIP-0030**](https://cips.cardano.org/cip/CIP-0030) · Cardano dApp-Wallet Web Bridge | Active | The dApp–wallet web bridge: how browser dApps talk to Cardano wallets. |
| [**CIP-0025**](https://cips.cardano.org/cip/CIP-0025) · Media Token Metadata Standard | Active | Media token (NFT) metadata. |
| [**CIP-0068**](https://cips.cardano.org/cip/CIP-0068) · Datum Metadata Standard | Active | Datum metadata standard: richer, updatable token metadata. |
| [**CIP-0113**](https://cips.cardano.org/cip/CIP-0113) · Programmable token-like assets | Proposed | Programmable token-like assets: tokens with built-in rules, Cardano's path to compliant stablecoins and RWAs (Proposed). |

## 🚀 Consensus and scaling: what's next

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**CIP-0140**](https://cips.cardano.org/cip/CIP-0140) · Ouroboros Peras - Faster Settlement | Proposed | **Ouroboros Peras:** much faster settlement on top of Praos (Proposed). |
| [**CIP-0164**](https://cips.cardano.org/cip/CIP-0164) · Ouroboros Linear Leios - Greater transaction throughput | Proposed | **Ouroboros Leios:** greater transaction throughput via input and endorser blocks (Proposed). |
| [**CIP-0161**](https://cips.cardano.org/cip/CIP-0161) · Ouroboros Phalanx - Breaking Grinding Incentives | Proposed | Ouroboros Phalanx: breaking grinding incentives (Proposed). |
| [**CIP-0177**](https://cips.cardano.org/cip/CIP-0177) · Ouroboros Tachys - Faster Cardano partner chains | Proposed | Ouroboros Tachys: faster Cardano partner chains such as Midnight (Proposed). |

## 🔭 What to watch

- **Leios** (throughput) and **Peras** (fast settlement): Cardano's two big consensus upgrades.
- Programmable tokens (CIP-0113) for compliant stablecoins and RWAs.
- Governance in practice: treasury votes and constitutional amendments under CIP-1694.
- Partner chains (Midnight) and their consensus (Tachys).

---
**Related:** [[CIP Directory]] · [[Cardano]] · [[Institutions on Public Chains]]
