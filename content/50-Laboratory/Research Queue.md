---
type: topic-note
title: Research Queue & Open Questions
updated: 2026-12-01
tags: [lab, research, open-questions, queue, quantum, zkvm, mev]
---

🏠 [[index|Flight Deck]] · [[Laboratory Hub]] · companion: [[Watchtower and Canary Radar]]

# 🔬 Research Queue & Deep Cryptographic Inquiries

> [!abstract] In brief
> The open questions the vault is working on: post-quantum signature aggregation costs, BitVM2 dispute costs, restaking slashing, zkVM formal verification and more, each tied to the chapter it would change.

A prioritized backlog of architectural, mathematical, and economic questions under active analysis across the vault.

---

## 🟢 Tier 1: Active Cryptographic & Systems Inquiries

1. **STARK-Aggregated Post-Quantum Signatures on Bitcoin & Ethereum**
   - *The Math Question:* Given that stateless hash-based signatures (**`SLH-DSA` / `SPHINCS+`**, FIPS 205) are ~7,856 bytes and lattice signatures (**`ML-DSA`**, FIPS 204) are ~2,420 bytes (vs. 64 bytes for Schnorr), what is the exact prover time and verifier byte overhead of aggregating 2,000 `ML-DSA` or `SPHINCS+` signatures inside a single **[[Next-Gen Cryptographic Frontiers|Plonky3 / Circle STARK / Binius]]** proof?
   - *Reference Dossier:* [[Quantum Readiness and Migration Radar]] · [[Bitcoin Quantum Roadmap]].
2. **`BitVM2` Tapscript Chunking & Dishonest Operator Bisection Costs**
   - *The Systems Question:* In a live **`BitVM2`** Groth16 verifier over `BN254` (split into ~1,000 Taproot script leaves), what is the worst-case Bitcoin L1 transaction weight (in vBytes) for an honest challenger to execute a `Disprove` transaction during a high-fee mempool spike?
   - *Reference Dossier:* [[Bitcoin L2s, Covenants and Programmable BTC]].
3. **Small-Field STARKs (`BabyBear` / `Mersenne-31` / `Binius`) vs. Classical `Poseidon` Security Margins**
   - *The Cryptanalysis Question:* As Ethereum L1 and zkVMs (`SP1`, `RISC Zero`, `Stwo`) migrate to 31-bit prime fields and binary extension towers, how do algebraic attacks (Gröbner basis / interpolation attacks) against algebraic hashes (`Poseidon2`, `Monolith`) compare to using standard `BLAKE3` or `Keccak-256` inside binary-field lookup tables (`Binius` / `Jolt`)?
   - *Reference Dossier:* [[Next-Gen Cryptographic Frontiers]] · [[The Cryptographer's Toolkit]].
4. **Correlated Slashing & Liquidity Cascade Modeling in Restaking (`EigenLayer` / `Babylon`)**
   - *The Game-Theory Question:* If an operator running 15 Actively Validated Services (`AVSs`) suffers a key-management or client bug that triggers slashing on 2 AVSs simultaneously, how do Liquid Restaking Token (`LRT`) redemption queues interact with `ERC-4626` lending market liquidations on Aave and Morpho?
   - *Reference Dossier:* [[How Vaults Are Built]] · [[Yield Maximization]].

---

## 🟡 Tier 2: Next-Up Investigations

- [ ] **FHE Bootstrapping Latency on Consumer GPUs vs. FPGAs:** Benchmark Zama's `TFHE-rs` programmable bootstrapping throughput for 64-bit encrypted integers (`euint64`) in a confidential AMM swap ([[Next-Gen Cryptographic Frontiers]]).
- [ ] **`zkML` Sumcheck Overhead (`EZKL` vs. `Lagrange DeepProve`):** Measure proof generation time and memory footprint for a quantized 8-bit risk-scoring MLP used as a dynamic fee hook in **[[Market Microstructure, Intents and MEV|Uniswap v4]]** ([[AI x Crypto and Verifiable Compute]]).
- [ ] **Solana `Alpenglow` (`Votor` + `Rotor`) vs. Ethereum Single-Slot Finality (`Orbit SSF`):** Compare validator bandwidth and BLS signature aggregation limits at 150ms finality vs. 12s slots ([[The Solana Stack]] · [[The Ethereum Stack]]).
- [ ] **Cardano `Midnight` Kachina Protocol:** Analyze how `Midnight` synchronizes private ZK state transitions with public Cardano `EUTXO` script validators ([[Cardano]]).

---
**Related:** [[index|Flight Deck]] · [[Laboratory Hub]] · [[Watchtower and Canary Radar]] · [[Cryptography Hub]]
