---
type: topic-note
title: Cross-Chain Architectural Tradeoffs
updated: 2026-12-01
tags: [defi, ecosystems, architecture, consensus, tradeoffs]
---

# ⚖️ Cross-Chain Architectural Tradeoffs

> [!abstract] In brief
> Bitcoin, Ethereum, Solana and Cardano side by side: how each stores state, reaches agreement, executes code, and trades speed against decentralisation. Use it to see *why* each chain makes the choices it does.

This comparative dossier benchmarks the primary networks held and monitored in the portfolio (Bitcoin, Ethereum, Solana, Cardano).

---

## 1. Architectural Matrix

| Dimension | Bitcoin (BTC) | Ethereum (ETH) | Solana (SOL) | Cardano (ADA) |
| :--- | :--- | :--- | :--- | :--- |
| **State Model** | UTXO (Script) | Account-based (EVM) | Account-based (SVM) | EUTXO (Plutus) |
| **Consensus** | Proof-of-Work (Nakamoto) | Proof-of-Stake (Gasper) | Proof-of-Stake + PoH (Tower BFT) | Proof-of-Stake (Ouroboros) |
| **Execution** | Non-Turing complete stack | Sequential EVM (Rollups offload) | Parallel Sealevel (Tx read/write sets) | Deterministic off-chain validation |
| **Block Time / Finality** | 10 min / ~60 min finality | 12s / ~12.8 min (2 epochs) | 400ms / ~400ms–1.2s | 20s / ~2 min |
| **Validator Hardware** | Commodity ASIC (miners) / Low PC (nodes) | Consumer PC (16GB RAM, SSD) | Data-center server (128GB+ RAM, NVMe) | Consumer PC / Raspberry Pi capable |
| **L2 / Scaling Spine** | Lightning, BitVM, Babylon | Arbitrum, Optimism, Base, ZK-rollups | L1 hardware scaling, Firedancer client | Hydra heads, Mithril light-client |
| **Quantum Threat Level** | High on P2PK/Taproot (secp256k1) | High on ECDSA secp256k1 (BLS on consensus) | High on Ed25519 signatures | High on Ed25519 signatures |

---

## 2. Core Tradeoff Axes

### A. State Model: Account vs. EUTXO
- **Account Model (ETH, SOL)**: Enables intuitive shared state for AMM pools and smart contracts, but suffers from state contention, global state bloat, and race conditions leading to toxic MEV (frontrunning/sandwich attacks).
- **EUTXO Model (BTC, ADA)**: Transactions are fully deterministic and can be verified locally before broadcast. No state contention fees, but requires different application architectures (concurrency patterns, off-chain batchers).

### B. Scalability Philosophy: Modular vs. Integrated
- **Modular (Ethereum)**: The base L1 prioritizes high decentralization and economic security, serving strictly as a settlement and data-availability layer (`4844 blobs`), delegating user execution to Layer-2 rollups.
- **Integrated (Solana)**: Rejects execution fragmentation. Prioritizes global atomic composability and extreme single-state throughput via parallel compute and dedicated multi-core hardware pipelines.
