---
type: topic-note
title: Bitcoin
tags: [defi, token, bitcoin, btc, store-of-value, L2, bitvm, op-cat, babylon, quantum]
updated: 2026-10-21
---

🏠 [[index|Flight Deck]] · [[Ecosystems Hub]]

# ₿ Bitcoin (BTC) · The Sovereign Monetary Base
[[index|Flight Deck]] > [[Ecosystems Hub]] > Bitcoin (BTC)

> **One-Line Mandate:** The $1.5+ trillion Proof-of-Work monetary anchor of crypto—deliberately conservative at Layer 1, now gaining trust-minimized SNARK verification (**`BitVM2`**), native staking (**Babylon `EOTS`**), and covenant vaults (**`OP_CAT`**), while preparing for its most consequential upgrade ever: the post-quantum migration off `secp256k1`.

---

## 📖 Core Bitcoin Chapters in This Wing

| Dossier | What It Unpacks |
| :--- | :--- |
| ₿ **[[Bitcoin L2s, Covenants and Programmable BTC]]** | **Teaching the 2009 Stone Tablet New Tricks:** How **`BitVM2`** verifies Groth16 SNARKs on unmodified Bitcoin via pre-signed Taproot graphs and a $1\text{-of-}N$ honest challenger; why restoring Satoshi's **`OP_CAT` (`BIP-347`)** unlocks transaction introspection, clawback cold vaults, and STARK verifiers; and how **Babylon's Extractable One-Time Signatures (`EOTS`)** slash double-signers without ever bridging BTC off L1. |
| 🛡️ **[[Bitcoin Quantum Roadmap]]** | **Shor's Algorithm vs. `secp256k1`:** Why `SHA-256` mining is safe, why **~1.7M `P2PK` coins** (including Satoshi's 1.1M BTC) and **all `bc1p` Taproot outputs** expose raw public keys on-chain at rest, why you should keep cold storage in **un-reused `bc1q` Native SegWit**, and the `P2QRH` (`SPHINCS+` / `ML-DSA`) soft-fork paths. |
| 🏦 **[[How Vaults Are Built#Part IV · Bitcoin: keys, clocks and (maybe) covenants\|Bitcoin Vault Engineering]]** | **Inside the Iron Safe:** MuSig2 Schnorr multisigs, `Miniscript` policy compilation, timelock recovery trees (`OP_CSV` / `OP_CLTV`), and how Bitcoin vaults compare to EVM and Solana vaults. |
| 📜 **[[Bitcoin Improvement Proposals Guide]]** · 📇 **[[BIP Directory]]** | **The Specs That Built Bitcoin:** Curated guide to the landmark BIPs (`BIP-32` HD wallets, `BIP-39` seeds, `BIP-141` SegWit, `BIP-340/341/342` Schnorr/Taproot, `BIP-119` `OP_CTV`, `BIP-347` `OP_CAT`) plus the full 414-BIP directory. |

---

## 🧭 Capital & Custody Playbook for BTC

1. **Tier 1 — Sovereign Cold Storage (The Baseline):**
   - Air-gapped hardware or multisig (**[[Cold Custody and OPSEC|Sparrow + Coldcard / SeedSigner / Keystone]]**).
   - **Quantum Hygiene Rule:** Prefer **fresh, never-reused `P2WPKH` (`bc1q...`) or `P2WSH` (`bc1q...` 2-of-3 multisig)** over `P2TR` (`bc1p...` Taproot) for multi-year cold storage so your raw public key remains hidden behind `SHA-256` / `RIPEMD-160` until spent ([[Bitcoin Quantum Roadmap]]).
2. **Tier 2 — Native L1 Staking (`Babylon`):**
   - Earn PoS finality yield while your BTC stays locked inside a self-custodial Taproot timelock script on Bitcoin L1—zero multisig bridge risk ([[Bitcoin L2s, Covenants and Programmable BTC]]).
3. **Tier 3 — Wrapped BTC in EVM/Solana DeFi (`cbBTC`, `WBTC`, `tBTC`):**
   - Understand the exact custodial tradeoff: `cbBTC` (Coinbase single custodian) vs. `WBTC` (BitGo/BiT Global) vs. `tBTC` (Threshold MPC + optimistic guardians) vs. emerging **`BitVM2` bridges (`Citrea Clementine`)**.

---
**Related:** [[Ecosystems Hub]] · [[Bitcoin L2s, Covenants and Programmable BTC]] · [[Bitcoin Quantum Roadmap]] · [[Quantum Readiness and Migration Radar]] · [[How Vaults Are Built]] · [[Cold Custody and OPSEC]] · [[Watchtower and Canary Radar]]
