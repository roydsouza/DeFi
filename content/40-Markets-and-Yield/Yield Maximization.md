---
type: topic-note
title: Yield Maximization
tags: [defi, yield, staking, restaking, lending, lst, morpho, aave, kamino, babylon, risk-management]
updated: 2026-12-01
---

🏠 [[index|Flight Deck]] · [[Markets and Yield Hub]] · companions: [[How Vaults Are Built]] · [[Market Microstructure, Intents and MEV]] · [[Institutions on Public Chains]]

# 💰 Yield Maximization: The Mechanics, the Math & Where the Bodies Are Buried

> [!abstract] In brief
> Every bit of DeFi yield comes from a **specific mechanism with a specific risk**. Ranked from safest to spiciest: tokenised Treasury bills, staking, over-collateralised lending, restaking and basis trades. If you can't say who is paying you, you are the yield. Read [[DeFi in Plain English]]'s risk table first.

> **The First Law of DeFi Yield:** In traditional finance, yield is quoted as a tidy annual number (`4.65% APY`) and the plumbing is hidden behind FDIC insurance or a prospectus. In DeFi, **every basis point of yield comes from a specific mathematical mechanism—and pairs with a specific structural risk.** If you cannot point to the exact line of code or counterparty paying your yield, *you* are the yield.

---

## 📊 The 5 Genuine Sources of On-Chain Yield (Ranked from Safest to Spiciest)

| Tier | Yield Source | Typical Real APY | Who Is Actually Paying You? | Primary Risk Vector | Flagship Examples |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Tokenized T-Bills (RWAs)** | US Treasury Bills on-chain | **~4.2% – 5.0%** (Tracks Fed Funds) | The US Treasury (via regulated SPV custodian). | Off-chain legal/custodian counterparty & whitelist freeze risk. | **BlackRock `BUIDL`**, **Franklin `BENJI`**, **Ondo `USDY`/`OUSG`**, **Maker `sUSDS`** ([[Real World Assets]]). |
| **2. Native PoS Staking & LSTs** | Consensus issuance + priority fees + **MEV tips** | **ETH:** ~3.0% – 3.8%<br>**SOL:** ~6.5% – 8.2%<br>**ADA:** ~3.0% – 3.5% | Protocol inflation + users paying gas & MEV builders (`MEV-Boost` / `Jito`) bidding for block inclusion. | Validator slashing (ETH), LST secondary market de-peg during mass exits, smart-contract risk. | **Lido `stETH` / `wstETH`**, **Rocket Pool `rETH`**, **Jito `JitoSOL`**, **Native ADA delegation**. |
| **3. Overcollateralized Lending** | Floating-rate supply interest in money markets | **USDC/USDT:** ~4% – 12%<br>**ETH/SOL:** ~1% – 3% | Traders & institutions borrowing stablecoins against overcollateralized BTC/ETH/SOL (e.g., 75%–86% LLTV). | Bad debt if collateral crashes faster than liquidators can sell, or **oracle manipulation**. | **Aave v3**, **Morpho Blue / MetaMorpho** (ETH/Base), **Kamino** (Solana), **Spark**. |
| **4. Restaking & Shared Security** | Base staking yield + **AVS (Actively Validated Service)** security fees | Base LST + **0.5% – 3.0% extra** | Bridges, rollups, oracles, and DA layers renting economic security from staked ETH, SOL, or BTC. | **Correlated slashing** across multiple AVSs, long unbonding queues, complex LRT wrapper contracts. | **EigenLayer** (ETH), **Babylon `EOTS`** (Native BTC), **Jito Restaking** (SOL). |
| **5. Delta-Neutral Basis & AMM Vaults** | Perp funding rates (`Long Spot + Short Perp`) or AMM swap fees | **Basis:** ~5% – 25% (cyclical)<br>**LPing:** Variable | Leveraged long perp traders paying funding every 8 hrs; or DEX swappers paying LP fees. | **Negative funding inversions** (bear markets), CEX custodian failure, or **LVR (Loss-Versus-Rebalancing)** on AMMs! | **Ethena `sUSDe`** (basis), **Hyperliquid `HLP`**, **Uniswap v4 Hook vaults**. |

---

## 🔍 Deep Dive Into the Four Core Strategies

### 1. Liquid Staking Tokens (`LSTs`): Why `wstETH` and `JitoSOL` Dominate
When you stake ETH or SOL natively, your capital is locked in consensus. A **Liquid Staking Token (`LST`)** gives you a transferable receipt token that accrues staking + MEV rewards automatically:
- **Rebasing vs. Value-Accruing (`stETH` vs. `wstETH` / `JitoSOL`):**
  - `stETH` *rebases* daily (your wallet balance of tokens increases every 24 hours)—which can be a tax-accounting headache and breaks some DeFi contracts.
  - **`wstETH` (Wrapped stETH)**, **`rETH`**, and **`JitoSOL`** use **[[How Vaults Are Built|ERC-4626 style share accounting]]**: your token count stays constant while the **exchange rate** of 1 `JitoSOL` to `SOL` climbs every epoch as staking rewards and **Jito MEV bundle tips** pour into the pool!
- **Cardano's Built-In Superpower:** On [[Cardano]], you don't even need an LST smart contract! Consensus staking is baked natively into the `EUTXO` address structure with **zero lockup period and zero slashing**—your ADA never leaves your cold wallet while earning ~3% staking rewards.

### 2. Curated Lending Markets: **Aave v3 vs. Morpho Blue**
Why has **Morpho** grown into a multi-billion-dollar lending juggernaut alongside **Aave**? (Full engineering teardown in **[[How Vaults Are Built]]**):
- **Aave v3** pools dozens of assets into one giant shared risk pool governed by the Aave DAO.
- **Morpho Blue** strips lending down to tiny, **100% immutable, governance-free isolated pairs** (e.g., `wstETH / USDC` with a hardcoded oracle and 86% LLTV). Then, professional risk curators (`Steakhouse Financial`, `Gauntlet`, `Re7`) run **`ERC-4626` MetaMorpho Vaults** on top—allocating your USDC only into blue-chip collateral markets, protected by a mandatory **timelock** so you can always exit if a curator proposes adding a sketchy collateral token!

### 3. Restaking & Loop Leverage: How Math Multiplies Yield (and Tail Risk)
How do institutional DeFi funds earn **12%–18% APY on ETH or SOL** without betting on meme coins? **The Correlated LST Loop:**
1. Deposit `100 wstETH` (earning 3.5% staking yield) as collateral into **Morpho** or **Aave** (or `JitoSOL` into **Kamino Multiply** on Solana).
2. Borrow `80 WETH` at a 2.2% borrow rate.
3. Swap the `80 WETH` for `wstETH` and deposit it back into the vault (or do the entire loop atomically in **one single flash-loan transaction!**).
- **The Math:** At $3\times$ leverage, you earn $3 \times 3.5\% = 10.5\%$ on the `wstETH` and pay $2 \times 2.2\% = 4.4\%$ on the borrowed `WETH`, netting **~6.1%–8.5% pure ETH-denominated yield**!
- **The Trap to Watch:** Because both your collateral (`wstETH`) and your debt (`WETH`) are ETH, a drop in the USD price of ETH won't liquidate you. **What *can* liquidate you?**
  1. **An `LST/ETH` Secondary Market De-Peg:** If a panic causes `wstETH` to trade at `0.94 ETH` on DEXs (like in June 2022) and the vault uses a **market-price oracle** instead of a **fundamental exchange-rate oracle**, you get liquidated!
  2. **Borrow Rate Spikes:** If `WETH` utilization hits 98% on Aave/Morpho, the variable borrow rate jumps from 2.2% to 18% overnight, eating your yield backward until you unwind.

---

## 🛡️ The Cryptographer's 6-Point Pre-Deployment Audit Checklist
*(Expanded from [[How Vaults Are Built]] — check every box before depositing!)*

- [ ] **1. Where does the yield come from?** (Consensus + MEV? Overcollateralized borrowers? US Treasury bills? Or temporary ponzi token emissions?)
- [ ] **2. Is the core contract immutable, or is there an upgradable proxy?** If upgradable, who holds the multisig keys and **how long is the timelock** (`48h`–`7d` minimum)?
- [ ] **3. Which Oracle prices the collateral?** Does it use a hardcoded fundamental redemption rate or a manipulable spot AMM price?
- [ ] **4. Is ERC-4626 share rounding & inflation-attack protection present?** (Virtual shares / dead deposit verified by Trail of Bits, Spearbit, or Cantina?)
- [ ] **5. What is the atomic exit liquidity?** If 30% of depositors rush for the exit during a market crash, is 90% of the USDC borrowed out at 100% utilization (locking withdrawals until borrowers repay), or is there an aggressive interest-rate kink at 90% utilization that forces instant repayments?
- [ ] **6. Am I verifying the transaction on a hardware screen?** Never blind-sign an approval (`unlimited ERC-20 approve`) on a hot browser wallet!

---
**Related:** [[Markets and Yield Hub]] · [[How Vaults Are Built]] · [[Market Microstructure, Intents and MEV]] · [[Institutions on Public Chains]] · [[Real World Assets]] · [[Watchtower and Canary Radar]]
