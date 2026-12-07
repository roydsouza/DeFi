---
type: topic-hub
title: Cryptography & Zero-Knowledge Hub
updated: 2026-10-21
tags: [cryptography, zero-knowledge, snarks, starks, zkvm, fhe, mpc, post-quantum]
---

🏠 [[index|Flight Deck]]

# 🔬 Cryptography, Zero-Knowledge & Post-Quantum Hub

> **One-Line Mandate:** The mathematical engine room of the vault—unpacking the seven classical primitives holding up public ledgers, the **RISC-V zkVM** and **Programmable Privacy (`FHE`/`MPC`/`TEE`)** revolutions, **verifiable AI (`zkML`)**, and the race to replace elliptic curves before **Shor's algorithm** arrives.

---

## 📖 Start With the Core Chapters

| Chapter | What It Covers |
| :--- | :--- |
| 🔐 **[[The Cryptographer's Toolkit]]** | **The 7 Foundational Primitives:** Hashes, Merkle trees, signatures (`ECDSA`, `Schnorr`, `Ed25519`, `BLS`), commitments (`KZG`, `FRI`, `IPA`), ZK proofs, encryption, and VRF randomness—chain by chain. |
| 🏦 **[[How Vaults Are Built]]** | **Inside the Safe (and How Vaults Get Robbed):** `ERC-4626` rounding rules, the first-depositor inflation attack, **Morpho & Aave** architecture, Solana `PDAs`, Cardano `EUTXO` datums, and the 10-question audit checklist. |
| 🧙‍♂️ **[[Next-Gen Cryptographic Frontiers]]** | **Beyond Hand-Wired Circuits:** How RISC-V **zkVMs (`SP1`, `RISC Zero`, `Jolt`, Circle STARKs)** let developers prove ordinary Rust code; why **ZK + FHE + MPC + TEEs** form the privacy quartet; and how **Passkeys (`RIP-7212`) + `EIP-7702`** kill the 24-word seed phrase. |
| ⚛️ **[[Quantum Readiness and Migration Radar]]** | **Shor's Algorithm vs. Public Ledgers:** Which coins are exposed at rest (`P2PK`, `P2TR`, reused `0x` & `Ed25519`), why quantum breaks ZK *soundness* (silent inflation) rather than *hiding*, and the NIST PQC replacements (`Falcon`, `ML-DSA`, `SLH-DSA`, `Winternitz`). |
| 🤖 **[[AI x Crypto and Verifiable Compute]]** | **Agentic Wallets & `zkML`:** Giving autonomous AI agents on-chain session keys with policy guardrails, plus proving neural network matrix multiplications via GKR sumcheck (`EZKL`, `Lagrange`), `opML`, and GPU TEEs. |

---

## 🧮 Deep Mathematical Dossiers

### 1. Zero-Knowledge Arithmetization & Proving Systems
- **[[Cryptography and Zero Knowledge]]** — How computer programs turn into polynomials:
  - **Arithmetization:** `R1CS` (Rank-1 Constraint Systems), `Plonkish` (custom gates + lookup tables like `PLOOKUP`/`Lasso`), and `AIR` (Algebraic Intermediate Representation for STARK execution traces).
  - **Elliptic-Curve SNARKs (`Groth16`, `PLONK`, `Halo 2`):** Tiny constant-size proofs (~128–800 bytes) and sub-millisecond verification, but broken by quantum computers (`Shor's algorithm` on pairings/discrete log).
  - **Hash-Based STARKs (`FRI`, `Plonky3`, `Circle STARKs`, `Binius`):** Transparent (zero trusted setup), **100% post-quantum safe**, blazingly fast proving over 31-bit primes (`BabyBear`, `Mersenne-31`) or binary towers (`Binius`), with larger proofs (~30–100 KB).
  - **Folding Schemes (`Nova`, `SuperNova`, `HyperNova`, `Protostar`):** Incrementally Verifiable Computation (`IVC`) that folds two proof instances into one without verifying a full SNARK at every step.

### 2. Polynomial Commitments & Post-Quantum Accumulators
- **[[Polynomial Commitments]]** — How a prover commits to a degree-$d$ polynomial $f(X)$ in a tiny digest and proves $f(z) = y$:
  - **`KZG` (Kate-Zaverucha-Goldberg):** 48-byte commitment, 48-byte opening proof via `BLS12-381` pairings (powers Ethereum's `EIP-4844` blobs). Requires a Powers-of-Tau ceremony; broken by quantum.
  - **`IPA` (Inner Product Arguments):** Transparent discrete-log commitment (`Bulletproofs`, Zcash `Halo 2`); logarithmic proof size, linear verifier (amortized via halo accumulation); broken by quantum.
  - **`FRI` / `STIR` / `WHIR` (Reed-Solomon Proximity Testing):** Purely hash-based, transparent, and quantum-resistant.
- **[[Post-Quantum Cryptographic Accumulators]]** — Dynamic set-membership witnesses built on SIS/LWE algebraic lattices and Merkle forest constructions.
- **[[Hybrid Public Key Encryption]]** — Transitional `X25519 + ML-KEM-768` (`NIST FIPS 203`) key encapsulation wrappers that stay secure as long as *either* classical ECC or module lattices hold.

---

## 🔭 Active Cryptographic Watchtower
Track live checkpoints in **[[Watchtower and Canary Radar]]** and open mathematical investigations in **[[Research Queue]]**.
