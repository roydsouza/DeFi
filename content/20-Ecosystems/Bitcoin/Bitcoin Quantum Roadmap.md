---
type: topic-note
title: Bitcoin Quantum Readiness Roadmap
updated: 2026-12-01
tags: [bitcoin, quantum, cryptography, post-quantum, signatures, p2pk, taproot, sphincs, ml-dsa]
---

🏠 [[index|Flight Deck]] · [[Ecosystems Hub]] · [[Bitcoin]] · companions: [[Quantum Readiness and Migration Radar]] · [[Bitcoin L2s, Covenants and Programmable BTC]] · [[The Cryptographer's Toolkit]]

# 🛡️ Bitcoin Quantum Readiness Roadmap
### *Why Bitcoin's proof-of-work is quantum-proof, why 25% of all mined BTC is exposed at the signature layer, and the great governance war over Satoshi's 1.1 million coins*

> [!abstract] In brief
> Bitcoin's mining (SHA-256) is safe from quantum computers; its **signatures are not**. Coins whose public keys are already visible on-chain (old P2PK outputs, including Satoshi's, and all Taproot outputs) could one day be stolen by a large quantum computer. This page maps which coins are exposed, the safe storage habit today (un-reused `bc1q` addresses), and the soft-fork proposals to migrate.

> **Core Objective**: Map the exact mathematical threat posed by Cryptanalytically Relevant Quantum Computers (`CRQCs`) to Bitcoin's `secp256k1` signature layer, audit which UTXO types are vulnerable at rest vs. in transit, and evaluate Bitcoin's post-quantum soft-fork paths. (For the 5-chain comparative scorecard across BTC, ETH, SOL, ZEC, and ADA, see **[[Quantum Readiness and Migration Radar]]**.)

---

## 1. The Core Threat: Shor's Algorithm vs. `secp256k1` (While `SHA-256` Laughs)

Bitcoin relies on two completely different mathematical families:
1. **Hash Functions (`SHA-256` & `RIPEMD-160`) for Mining & Address Hashing — 🟢 QUANTUM SAFE:**
   - **Grover's Algorithm** gives a quantum computer only a quadratic speedup ($\mathcal{O}(\sqrt{N})$) when searching an unsorted hash space.
   - Against 256-bit `SHA-256`, Grover reduces collision/preimage security to $2^{128}$ quantum operations—which would still take a galaxy-sized quantum computer billions of years.
   - Better yet: even if quantum ASICs eventually speed up Proof-of-Work hash puzzles, Bitcoin's **difficulty adjustment** simply ratchets up the target threshold every 2,016 blocks!
2. **Elliptic Curve Cryptography (`secp256k1` ECDSA & BIP-340 Schnorr) for Signatures — 🔴 BROKEN BY SHOR'S ALGORITHM:**
   - **Shor's Algorithm** solves the Elliptic Curve Discrete Logarithm Problem (`ECDLP`) in polynomial time $\mathcal{O}((\log N)^3)$.
   - A fault-tolerant quantum computer with roughly **2,000 to 4,000 logical qubits** (and ~1–4 million physical qubits under surface or LDPC error correction) can take any publicly visible point $P = k \cdot G$ on the `secp256k1` curve and compute the 256-bit private key $k$ in hours or minutes.

---

## 2. Bitcoin UTXO Attack Surface: Who Is a Sitting Duck Right Now?

Not all Bitcoin addresses are created equal! Whether your BTC is vulnerable *while sitting in cold storage* depends on one question: **Does the blockchain ledger already know your raw 33-byte public key $P$, or only a hash of it?**

| Address Format | Prefix | What Sits On-Chain Before You Spend | Quantum Vulnerability Status | Estimated Supply at Risk |
| :--- | :--- | :--- | :--- | :--- |
| **`P2PK` (Pay-to-Public-Key, 2009–2010)** | *(Raw script)* | **Raw unhashed 65-byte or 33-byte public key `P`.** | 🔴 **Sitting Duck at Rest!** Exposed 24/7 since the day it was mined. | **~1.7M – 1.9M BTC** (Including Satoshi's ~1.1M BTC!) |
| **`P2TR` (Taproot, BIP-341, 2021+)** | `bc1p...` | **Raw tweaked 32-byte Schnorr public key `Q = P + tG`.** | 🔴 **Sitting Duck at Rest!** Taproot skips pubkey hashing to save 12 bytes—so every `bc1p` address exposes a curve point on-chain immediately! | **~150k+ BTC** (and any Ordinals/Runes/Babylon UTXOs using key-path spends) |
| **Reused `P2PKH` / `P2WPKH` (Spent $\ge 1$ time)** | `1...` / `3...` / `bc1q...` | Hash `RIPEMD160(SHA256(P))`, **plus `P` revealed in your earlier spend tx!** | 🔴 **Sitting Duck at Rest!** Once you spend *out* of an address even once, its public key is in the permanent block history forever. | **~2.5M – 4M BTC** (Exchange cold wallets & users who reuse addresses) |
| **Fresh, Un-Reused `P2WPKH` / `P2PKH` (Spent $0$ times)** | `bc1q...` / `1...` | **Only the 160-bit / 256-bit hash of `P`.** Raw key `P` has *never* touched the internet! | 🟢 **Safe at Rest!** Only vulnerable during the **10-minute mempool transit window** when you finally broadcast a spend (and only if a CRQC can crack a key in <10 minutes). | **Your Target Cold Storage Format Today!** |

> [!tip] Your Personal Bitcoin Cold-Storage Rule Right Now
> Keep long-term cold storage in **fresh, never-reused Native SegWit `P2WPKH` (`bc1q...`) or `P2WSH` multisig addresses**—not `bc1p...` Taproot—and make sure your wallet (Sparrow / Ledger / Coldcard) automatically sweeps change to a brand-new `bc1q` address on every spend!

---

## 3. The Post-Quantum Soft-Fork Menu: How Bitcoin Upgrades Its Locks

Because Bitcoin uses versioned SegWit outputs (`v0` = `bc1q`, `v1` = `bc1p` Taproot), Bitcoin can introduce a quantum-resistant signature scheme via a backward-compatible **soft fork** (`SegWit v2` / **Pay-to-Quantum-Resistant-Hash `P2QRH`**):

### Option A: Pure Hash-Based Signatures (`SLH-DSA` / `SPHINCS+`, `Lamport`, `WOTS+`)
- **Why Bitcoiners love it:** **Zero new math assumptions!** `SPHINCS+` (`NIST FIPS 205`) and Winternitz/Lamport one-time signatures rely *exclusively* on `SHA-256`. If `SHA-256` is safe for Bitcoin mining, it is 100% safe for Bitcoin signatures.
- **The catch:** A stateless `SPHINCS+` signature is **~7,856 bytes** (122x larger than a 64-byte Schnorr signature!). Even with SegWit's 4x witness discount, a single input costs ~2,000 vBytes, cutting Bitcoin's transaction throughput by 90% unless paired with **[[Bitcoin L2s, Covenants and Programmable BTC|OP_CAT Covenants]]** or **STARK witness aggregation**.

### Option B: Lattice-Based Signatures (`ML-DSA` / FIPS 204 or `FN-DSA` / `Falcon`)
- **Why engineers like it:** Much smaller signatures (`Falcon-512` is **666 bytes**; `ML-DSA-44` is **2,420 bytes**) and microsecond verification times.
- **The catch:** Relies on structured module/NTRU lattice hardness assumptions rather than pure `SHA-256`, which conservative Bitcoin cypherpunks view with suspicion compared to hash-based schemes.

### Option C: The Emergency "Commit-and-Delay" Lifeboat (`Guy Swann / Tadge Dryja / Commit-Reveal`)
- What if a surprise quantum breakthrough happens *before* all wallets upgrade to `SPHINCS+` or `Falcon`?
- For any unspent hashed `bc1q` address, a soft fork can require a **two-step spend** using **`OP_CAT` / covenants**:
  1. **Tx 1 (Commit):** Broadcast a hash commitment $\text{SHA256}(\text{Destination} \| \text{Salt})$ *without* revealing your public key $P$. Wait 6 blocks.
  2. **Tx 2 (Reveal):** Reveal your public key $P$, signature, and $\text{Salt}$. Even if a quantum miner instantly cracks your private key from Tx 2 in the mempool, **they cannot change the destination address** because Tx 1 already locked the destination hash 6 blocks ago!

---

## 4. The Trillion-Dollar Political Bomb: What Happens to Satoshi's 1.1M `P2PK` Coins?

Here is the hardest question in all of cryptocurrency—and it is 100% social/political, not mathematical:
- Roughly **1.7M to 1.9M BTC** (worth >$150B+, including Satoshi Nakamoto's untouched ~1.1M BTC from 2009) sits in raw **`P2PK` outputs** where the public key is *already* exposed on-chain and the owners are either dead, lost their keys, or will never move them.
- If Bitcoin adds a new post-quantum address type (`P2QRH`) for active users, **what happens to those dormant `P2PK` coins when the first 3,000-logical-qubit quantum computer turns on?**
  - **Choice 1 (Do Nothing):** The first state-sponsored lab or rogue physicist with a CRQC steals 1.7 million BTC in a single weekend and dumps them on the market.
  - **Choice 2 (The "Flag-Day Sunset" Soft Fork):** The Bitcoin community agrees on a block height (say, 24 months after a PQC soft-fork activates) after which **spending from legacy `P2PK` / exposed `ECDSA` scripts is disabled by consensus** unless accompanied by a zero-knowledge proof of knowledge of the original BIP-39 / hash seed!

---

## 🔭 Watchtower Checkboxes
Tracked live on **[[Watchtower and Canary Radar#1 · ⚛️ Radar 1: Quantum Computing vs. Public Ledgers|The DeFi Watchtower]]**.
