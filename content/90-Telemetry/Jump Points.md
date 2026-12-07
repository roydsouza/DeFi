---
type: topic-note
title: DeFi Jump Points
tags: [defi, dashboard, links, analytics, explorers, zk, mev, rwa]
updated: 2026-10-21
---

🏠 [[index|Flight Deck]] · companions: [[Watchtower and Canary Radar]] · [[Markets and Yield Hub]] · [[Cryptography Hub]]

# 🎛️ DeFi Jump Points & Live Telemetry Launchpad
[[index|Flight Deck]] > Telemetry > Jump Points

> **One-Line Mandate:** Your curated bookmarks bar for inspecting live on-chain state, rollup security models, real-time zkVM proving benchmarks, RWA flows, and MEV-protected execution—zero noise, straight to the raw data.

---

## 🔬 1. Cryptography, Rollup Security & ZK Proving Telemetry

| Tool | What It Tracks | Why a Cryptographer Cares |
| :--- | :--- | :--- |
| **[Ethproofs.org](https://ethproofs.org)** | Real-time Ethereum L1 block proving benchmarks (`SP1`, `RISC Zero`, `Zisk`, `OpenVM`). | Watch proving latency drop toward **<10 seconds per block** and cost drop to pennies ([[Next-Gen Cryptographic Frontiers]]). |
| **[L2Beat](https://l2beat.com)** | Stage 0 / Stage 1 / Stage 2 decentralization, proof systems, DA layers, and upgrade timelocks across all Ethereum & Bitcoin L2s. | **Never trust an L2's marketing.** L2Beat tells you immediately whether a "ZK rollup" actually has a live verifier or if a 3-of-5 multisig can drain the bridge with zero timelock! |
| **[NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)** | Official NIST FIPS 203 (`ML-KEM`), FIPS 204 (`ML-DSA`), FIPS 205 (`SLH-DSA` / `SPHINCS+`), and draft FIPS 206 (`FN-DSA` / `Falcon`) specs. | Primary source for post-quantum parameter sets and signature sizes ([[Quantum Readiness and Migration Radar]]). |

---

## 📊 2. Protocol TVL, Institutional RWAs & On-Chain Analytics

| Tool | What It Tracks | Best Used For |
| :--- | :--- | :--- |
| **[RWA.xyz](https://app.rwa.xyz)** | Institutional Real World Assets on public chains: tokenized US Treasuries (`BUIDL`, `BENJI`, `USDY`), private credit, stablecoins, and commodities by chain. | Live companion to **[[Real World Assets]]** and **[[Institutions on Public Chains]]**. |
| **[DeFiLlama](https://defillama.com)** | Total Value Locked (`TVL`), real protocol fee revenue (`Fees/Revenue`), stablecoin market caps, and risk-adjusted yield tables across 250+ chains. | Checking whether a chain or protocol has genuine fee-paying usage vs. wash-traded incentives ([[Yield Maximization]]). |
| **[Dune Analytics](https://dune.com)** | SQL-queried visual dashboards over raw decoded blockchain tables (DEX solver share, LST pegs, ETF flows, Zcash shielded pool metrics). | Custom empirical verification of any market thesis. |
| **[Token Terminal](https://tokenterminal.com)** | Standardized financial statements (P/S ratios, core developer counts, earnings) for blockchains and DeFi protocols. | Treating protocols like cash-flow software businesses. |

---

## 🛡️ 3. MEV Telemetry & Sandwich-Proof Execution

| Tool | What It Does | Why You Use It |
| :--- | :--- | :--- |
| **[CoW Swap](https://swap.cow.fi)** & **[CoW Explorer](https://explorer.cow.fi)** | Batch intent auctions & Coincidence-of-Wants solver competition on Ethereum, Arbitrum, and Base. | Default venue for EVM swaps—zero sandwich risk, gasless failed trades, and price surplus ([[Market Microstructure, Intents and MEV]]). |
| **[MEV Blocker](https://mevblocker.io)** & **[Flashbots Protect](https://protect.flashbots.net)** | Free private RPC endpoints (`rpc.mevblocker.io` / `rpc.flashbots.net`) you add to your wallet. | Hides your Ethereum transactions from public mempool front-runners and **refunds you 90% of any back-run MEV** your transaction creates! |
| **[mevboost.pics](https://mevboost.pics)** | Live dashboard of Ethereum Proposer-Builder Separation (`PBS`) relays and block-builder market share (`Titan`, `Beaverbuild`, `Rsync`). | Monitoring builder concentration and censorship resistance ([[Watchtower and Canary Radar]]). |
| **[Jito Explorer](https://explorer.jito.wtf)** | Real-time Solana MEV bundles, tip distribution, and `JitoSOL` validator yield metrics. | Inspecting Solana's block-engine auction ([[The Solana Stack]]). |

---

## 🔍 4. Raw Block & Mempool Explorers

- **₿ Bitcoin:** **[Mempool.space](https://mempool.space)** (Visual mempool, vByte fee tiers, mining pools, Lightning capacity) · **[Clark Moody Bitcoin Dashboard](https://bitcoin.clarkmoody.com/dashboard/)** (Macro & chain telemetry).
- **🏙️ Ethereum:** **[Etherscan](https://etherscan.io)** · **[Blobscan](https://blobscan.com)** (Inspecting `EIP-4844` rollup data blobs!).
- **🚄 Solana:** **[Solscan](https://solscan.io)** · **[Solana FM](https://solana.fm)** · **[Validators.app](https://www.validators.app)** (Client diversity: `Agave` vs. `Jito` vs. `Firedancer`).
- **🛡️ Zcash:** **[ZecHub Dashboard](https://zechub.wiki/dashboard)** (Live Sapling vs. Orchard/Ironwood shielded pool supply & privacy set size) · **[3xpl Zcash](https://3xpl.com/zcash)**.
- **🔵 Cardano:** **[Cardanoscan](https://cardanoscan.io)** · **[Cexplorer](https://cexplorer.io)** (`EUTXO` script inspections, stake pool saturation, and `CIP-1694` governance votes).

---
**Related:** [[index|Flight Deck]] · [[Watchtower and Canary Radar]] · [[Markets and Yield Hub]] · [[Cryptography Hub]]
