---
type: topic-hub
title: Markets and Yield Hub
updated: 2026-10-21
tags: [defi, yield, staking, lending, dexs, liquidity, mev, intents]
---

🏠 [[index|Flight Deck]]

# ⚡ Markets, Microstructure & Yield Hub

> **One-Line Mandate:** How on-chain capital actually trades, lends, and compounds—from **`ERC-4626` vault accounting** and **Uniswap v4 Hooks** to **Intent solver auctions**, **MEV supply chains (`PBS` / `Jito`)**, and **risk-adjusted yield strategies**.

---

## 📖 Core Dossiers in This Wing

| Dossier | What It Unpacks |
| :--- | :--- |
| ⚡ **[[Market Microstructure, Intents and MEV]]** | **How Trades Actually Execute:** Why passive LPs bleed **`LVR` (Loss-Versus-Rebalancing)**, how **Uniswap v4 Hooks** & dynamic fees fight back, why declarative **Intents (`CoW Swap`, `UniswapX`, `Jupiter Z`)** eliminate sandwich attacks, how **PBS (`MEV-Boost`)** and **Jito** auction blockspace, and why on-chain **CLOBs (`Hyperliquid`, `Phoenix`)** are booming. |
| 🏦 **[[How Vaults Are Built]]** | **Inside the Safe:** `ERC-4626` share math, rounding attacks, first-depositor inflation exploits, **Morpho Blue + Curated MetaMorpho Vaults**, **Aave v3/v4** scaled balances, Solana `PDAs`, and the **10-Question Vault Audit Checklist**. |
| 💰 **[[Yield Maximization]]** | **The Yield Playbook (and Where the Risk Hides):** Native & Liquid Staking (`stETH`, `JitoSOL`), Restaking (`EigenLayer`, `Babylon`), Overcollateralized Lending (`Aave`, `Morpho`, `Kamino`), Delta-Neutral Basis Trades (`Ethena`), and our pre-deployment risk matrix. |
| 📡 **[[DeFi Innovations and News]]** | **The Modular & Cross-Chain Frontier:** Data Availability layers (`EIP-4844`, `PeerDAS`, `Celestia`, `EigenDA`), Chain Abstraction (`ERC-7683`), Shared Sequencers, and chronological market pulse notes. |
| 🎛️ **[[Jump Points]]** | **Live Telemetry Launchpad:** Direct links to `DeFiLlama`, `L2Beat`, `Ethproofs`, `Dune`, `MEV Blocker`, and chain explorers. |

---

## 🧭 Golden Rules of On-Chain Execution & Yield
1. **Always Know Where the Yield Comes From:** If you can't explain in one sentence *who* is paying the yield and *why* (e.g., PoS consensus issuance + MEV tips, overcollateralized borrower interest, T-bill coupon, or perpetual funding rates), **you are the yield.**
2. **Never Swap in the Public Mempool:** Use **Intent platforms (`CoW Swap`, `UniswapX`, `Jupiter Z`)** or private MEV-protected RPCs (`Flashbots Protect`, `MEV Blocker`).
3. **Audit the Timelock Before the APY:** As shown in **[[How Vaults Are Built]]**, a 12% APY vault with an instant-upgrade multisig is a custodial IOU; a 7% APY immutable **Morpho Blue** market with a 7-day curator timelock gives you time to exit before any rule change lands.
