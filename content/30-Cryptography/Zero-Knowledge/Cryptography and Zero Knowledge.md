---
type: topic-note
title: Cryptography and Zero Knowledge
tags: [defi, cryptography, zero-knowledge, zkps, PQC, SNARKs]
updated: 2026-07-26
---

🏠 [[index|Flight Deck]]

# 🔬 Cryptography & Zero Knowledge
[[index|Flight Deck]] > [[Decentralized Finance]] > Cryptography & Zero Knowledge

> **One line:** The mathematical foundations securing modern blockchains, enabling privacy-preserving execution, and preparing for post-quantum threat models.

## Core Focus Areas

### 1. Zero-Knowledge Proofs (ZKPs)
* **Mechanics:** Enabling a prover to prove to a verifier that a statement is true without revealing any information beyond the statement's validity.
* **Primitives:**
  - **zk-SNARKs:** Succinct Non-Interactive Arguments of Knowledge. Highly compact, fast verification, historically required a trusted setup (now mostly bypassed via PLONK/Halo).
  - **zk-STARKs:** Scalable Transparent Arguments of Knowledge. No trusted setup, post-quantum secure (relies on hash functions), but yields larger proof sizes.
* **Applications:**
  - zk-Rollups (L2 scaling for Ethereum).
  - Privacy-preserving transactions and decentralized identity (DID).

### 2. Post-Quantum Cryptography (PQC) in Blockchains
* **The Quantum Threat:** Cryptographic algorithms like ECDSA (secp256k1 used by BTC/ETH) and Ed25519 (used by Solana/Cardano) can be broken in polynomial time by Shor's algorithm running on a sufficiently powerful Cryptanalytically Relevant Quantum Computer (CRQC).
* **The HNDL Invariant:** Any public key exposed on-chain (including historical spent outputs or address reuse) can be back-derived to compute the private key.
* **Mitigation Roadmaps:**
  - **NIST Standard Primitives:** Transitioning signature schemes to ML-DSA (Dilithium) or hash-based alternatives (XMSS, LMS).
  - **Account Abstraction:** Transitioning user keys without a hard fork by moving verification logic to smart contracts (e.g., ERC-4337).
  - **Post-Quantum Accumulators:** Transitioning from pairing-based (BN254) and RSA-based set-membership systems to lattice and hash-based structures. See [[Post-Quantum Cryptographic Accumulators]].
  - **Hybrid Encryption Standards:** Transitioning to unified hybrid encryption frameworks (RFC 9180) for modular KEM/KDF/AEAD key schedule management. See [[Hybrid Public Key Encryption]].

## Related
[[Hybrid Public Key Encryption]] · [[Post-Quantum Cryptographic Accumulators]] · [[Ethereum]] · [[Solana]] · [[Bitcoin]] · [[Yield Maximization]]
