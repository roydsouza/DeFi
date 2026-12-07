---
type: topic-note
title: Polynomial Commitment Schemes
updated: 2026-12-01
tags: [cryptography, polynomial-commitments, kzg, fri, ipa, snarks]
---

# 📐 Polynomial Commitment Schemes (PCS)

> [!abstract] In brief
> Polynomial commitments are the engine inside modern zero-knowledge proofs: a way to lock in a polynomial with a short fingerprint and later prove its value at any point. The three families (**KZG**, **FRI** and **IPA**) trade proof size, setup ceremonies and quantum safety against each other; only the hash-based FRI survives quantum computers.

> **Core Role**: A polynomial commitment scheme allows a prover to commit to a polynomial $f(X) \in \mathbb{F}[X]$ with a short cryptographic string $C$, and subsequently prove that $f(z) = y$ for any evaluation point $z$, without revealing the rest of the polynomial.

---

## 1. Primary Commitment Families

| Scheme | Hardness Assumption | Setup Ceremony | Proof Size | Verification Time | Post-Quantum Safe? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **KZG (Kate-Zaverucha-Goldberg)** | $q$-Strong Diffie-Hellman (Pairings) | Trusted Setup (Powers-of-Tau) | $\mathcal{O}(1)$ (1 group element, 48 bytes) | $\mathcal{O}(1)$ (2 pairings) | ❌ No (broken by Shor's) |
| **FRI (Fast Reed-Solomon IOP)** | Collision-Resistant Hash Functions | **Transparent** (No setup) | $\mathcal{O}(\log^2 d)$ (~10–100 KB) | $\mathcal{O}(\log^2 d)$ hashes | ✅ **Yes** (Hash-based) |
| **IPA / Bulletproofs** | Discrete Logarithm | **Transparent** (No setup) | $\mathcal{O}(\log d)$ (~1–2 KB) | $\mathcal{O}(d)$ linear (can amortize) | ❌ No (broken by Shor's) |
| **Dory / Hyrax** | Discrete Logarithm / Pairings | **Transparent** | $\mathcal{O}(\sqrt{d})$ | $\mathcal{O}(\sqrt{d})$ | ❌ No |

---

## 2. Technical Dynamics

### KZG (Used in Ethereum EIP-4844 & PLONK)
1. **Commitment**: Given structured reference string $\text{SRS} = ([1]_1, [\tau]_1, [\tau^2]_1, \dots, [\tau^d]_1)$, commitment to $f(X) = \sum a_i X^i$ is:
   $$C = [f(\tau)]_1 = \sum a_i [\tau^i]_1$$
2. **Evaluation Proof**: To prove $f(z) = y$, define the quotient polynomial $q(X) = \frac{f(X) - y}{X - z}$. The proof is:
   $$\pi = [q(\tau)]_1$$
3. **Verification**: Uses bilinear pairings $e: \mathbb{G}_1 \times \mathbb{G}_2 \rightarrow \mathbb{G}_T$:
   $$e(C - [y]_1, [1]_2) = e(\pi, [\tau]_2 - [z]_2)$$

### FRI (Used in STARKs & Boojum)
- Tests whether a committed codeword is close to a valid Reed-Solomon codeword using iterative random linear folding (reducing degree $d \rightarrow d/2 \rightarrow d/4 \dots$).
- Relies solely on Merkle trees and cryptographic hash queries. Eliminates trusted setups and elliptic curve vulnerabilities, making it the primary post-quantum commitment primitive.
