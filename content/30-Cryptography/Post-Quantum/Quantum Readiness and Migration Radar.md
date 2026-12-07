---
type: chapter
title: Quantum Readiness and Migration Radar
subtitle: "A cryptographer's chain-by-chain audit of Shor's algorithm vs. public ledgers: what breaks, when it breaks, which coins are sitting ducks, and how BTC, ETH, SOL, ZEC, and ADA plan to survive Q-Day"
tags: [defi, post-quantum, pqc, shor, grover, ml-dsa, fn-dsa, falcon, slh-dsa, sphincs, xmss, winternitz, bitcoin, ethereum, solana, zcash, cardano]
as_of: 2026-10-21
updated: 2026-10-21
author: serenity
---

🏠 [[index|Flight Deck]] · [[Cryptography Hub]] · companions: [[The Cryptographer's Toolkit]] · [[Bitcoin Quantum Roadmap]] · [[Post-Quantum Cryptographic Accumulators]] · [[Hybrid Public Key Encryption]] · [[Watchtower and Canary Radar]]

# ⚛️ The Quantum Readiness & Migration Radar
### *A cryptographer's chain-by-chain audit of Shor's algorithm vs. public ledgers: what breaks, which coins are sitting ducks, and how BTC, ETH, SOL, ZEC, and ADA plan to survive Q-Day*

> [!abstract] The Executive Verdict (No Hype, Just Math)
> A **Cryptanalytically Relevant Quantum Computer (`CRQC`)**—roughly **2,000 to 4,000 fault-tolerant logical qubits** (requiring ~1M–4M physical qubits with surface-code or LDPC error correction)—does **not** break blockchains uniformly. It conducts a surgical strike:
> 1. **Hashes & Merkle Trees (`SHA-256`, `Keccak-256`, `BLAKE2b`, `Poseidon`):** **🟢 SURVIVE.** Grover's algorithm only gives a quadratic speedup ($\mathcal{O}(\sqrt{N})$), reducing 256-bit hashes to 128-bit security. Proof-of-Work mining and Merkle state roots are safe.
> 2. **Hash-Based ZK Proofs (`STARKs` / `FRI` / `Plonky3`):** **🟢 SURVIVE.** Purely symmetric/hash-based.
> 3. **Elliptic-Curve Signatures (`ECDSA`, `Schnorr`, `Ed25519`, `BLS12-381`):** **🔴 FATALLY BROKEN.** Shor's algorithm solves the Elliptic Curve Discrete Logarithm Problem (`ECDLP`) in polynomial time $\mathcal{O}((\log N)^3)$. Given any on-chain public key $P = k \cdot G$, a CRQC computes the private key $k$ in hours or minutes.
> 4. **Elliptic-Curve ZK Proofs & Commitments (`Groth16`, `KZG`, `IPA` / `Halo 2`, `Pedersen`):** **🔴 SOUNDNESS BROKEN.** A quantum attacker cannot retroactively decrypt old zero-knowledge proofs (they remain *zero-knowledge*), **but they can forge fake proofs and mint counterfeit shielded coins** by breaking the binding property of discrete-log commitments!

---

## 1 · 🎯 The Cross-Chain Quantum Scorecard (As of Late 2026)

How ready are our five core chains right now? Here is the brutal, unvarnished leaderboard:

| Chain | Current Signatures | Current ZK / Consensus Crypto | Exposed Supply Today ("Sitting Ducks") | Target PQC Replacement | Readiness Grade & Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 🛡️ **[[Zcash]]** | `RedPallas` / `RedJubjub` (shielded), `ECDSA` (t-addrs) | `Halo 2` (IPA over Pasta curves; `Sinsemilla` pedersen hash) | Transparent reused t-addrs + **Orchard/Sapling pools vulnerable to silent quantum inflation** if Pedersen commitments break before migration! | **Quantum Recoverability (ZIP draft)** now; hash-based STARK/PCD shielded pool by ~2027. | **🥇 A- (Best Prepared)**<br>Explicit quantum-recovery design baked into the Ironwood/NU7 roadmap so users can recover funds via seed phrase even if curves break. |
| 🏙️ **[[Ethereum]]** | `ECDSA` (`secp256k1` accounts), `BLS12-381` (validator consensus) | `KZG` (`BLS12-381` pairings for EIP-4844 blobs) | **~65%+ of all ETH** lives in addresses that have sent ≥1 outgoing tx (exposing their raw `secp256k1` public key on-chain!). | **`EIP-7702` / `ERC-4337`** account rotation + **`leanConsensus` (`leanXMSS` + STARKs)** replacing BLS & KZG. | **🥈 B+ (Strong R&D, Big Migration)**<br>Account Abstraction makes user wallet rotation easy, and Justin Drake's `Beam Chain / leanConsensus` targets hash-based consensus. |
| 🚄 **[[Solana]]** | `Ed25519` (`Curve25519`) | `SHA-256` PoH; Alpenglow `BLS` certificates | **100% of Solana addresses!** On Solana, your wallet address *is literally your raw 32-byte `Ed25519` public key*—not a hash of it! | **Winternitz Vaults** (live optional hash-based custody today!) + **`FN-DSA` (`Falcon`)** lattice signatures (700B). | **🥈 B (Fastest Tactical Fix)**<br>Raw addresses are exposed, *but* Solana already has working **Winternitz one-time hash vaults** and is actively benchmarking `Falcon` because its 666-byte signature fits inside a single 1,232-byte UDP packet! |
| ₿ **[[Bitcoin]]** | `ECDSA` & `BIP-340 Schnorr` (`secp256k1`) | `SHA-256` (PoW & Merkle trees) | **~4M to 6M BTC (~25% of supply!)** sits in exposed `P2PK` (Satoshi's 1.1M BTC), reused `P2PKH`, and **all `P2TR` (Taproot)** outputs! | Soft-fork to `SLH-DSA` (`SPHINCS+`), `ML-DSA`, or STARK-aggregated `Lamport/WOTS+` + `OP_CAT` covenants. | **🥉 C+ (Technologically Simple, Politically Hard)**<br>See [[Bitcoin Quantum Roadmap]]: technical fixes exist, but deciding whether to *freeze/burn* Satoshi's dormant P2PK coins before a quantum thief steals them will trigger a historic governance war. |
| 🔵 **[[Cardano]]** | `Ed25519` (txs), `KES` + `Praos VRF` (consensus) | `Mithril` (BLS-like stake certs), `Midnight` (Plonk ZK) | Reused UTXO addresses; `VRF` leader election relies on elliptic curves. | Lattice-based VRF + post-quantum Mithril aggregation + EUTXO script guards. | **🥉 B- (Clean EUTXO Advantage)**<br>Because EUTXO naturally encourages fresh single-use hashed addresses per transaction, unspent Cardano UTXOs hide their public keys better than account-based chains. |

---

## 2 · 🔍 Deep Cryptographic Mechanics: The Three Quantum Attack Vectors

### Vector 1: The "At-Rest" Public Key Heist (Long-Range Shor Attack)
When is your money vulnerable *while you're sleeping*? Whenever your **raw public key $P$** is already visible on the blockchain ledger:
- **Safe at rest (until you spend):** Fresh, never-reused Bitcoin `P2PKH` (`1...`), `P2SH` (`3...`), and `P2WPKH` (`bc1q...`) addresses store $\text{RIPEMD160}(\text{SHA256}(P))$ or $\text{SHA256}(P)$. To steal from an unspent `bc1q` address at rest, a quantum computer would have to invert `SHA-256` AND `RIPEMD-160` (impossible under Grover's algorithm) *before* running Shor's algorithm.
- **Exposed at rest right now:**
  1. **Bitcoin `P2PK` (2009–2010 coinbases, ~1.7M BTC):** Raw public key sits naked in the locking script.
  2. **Bitcoin `P2TR` (Taproot `bc1p...`):** Taproot commits directly to a tweaked 32-byte Schnorr public key $Q = P + H(P\|m)G$ right in the output! Why did Bitcoin core devs do that in 2021? To save 12 bytes of witness space and enable scriptless multisigs—assuming a soft-fork would replace key-path spends before a CRQC arrives.
  3. **Every Ethereum `0x...` address that has ever sent 1 transaction:** While an Ethereum address is the last 20 bytes of $\text{Keccak256}(P)$, the very first time you send a transaction (or sign an `ERC-20 Permit`), your `v, r, s` signature sits in the public block history forever, allowing anyone to run `ecrecover` and extract your full 64-byte public key $P$.
  4. **Every Solana address:** A Solana base58 address is not a hash at all—it is the raw 32-byte `Ed25519` public key.

### Vector 2: The "In-Flight Mempool Snipe" (Short-Range Shor Attack)
Even if you keep your funds in a fresh, never-reused hashed `bc1q` Bitcoin address, what happens the moment you broadcast a transaction to spend it?
- Your transaction reveals your raw public key $P$ in the witness field while sitting in the **public mempool**.
- **The race:** If a quantum attacker's CRQC can run Shor's algorithm in **faster than 10 minutes** (for Bitcoin) or **faster than 12 seconds** (for Ethereum), they can derive your private key from your mempool transaction, sign a replacement transaction (`RBF`) with a 10x higher miner fee sending your funds to *their* address, and beat your transaction into the block!
- *Good news:* Current physics estimates suggest the first generation of fault-tolerant quantum computers (circa 2030s) will take **hours to days** to factor a single `secp256k1` key—meaning **At-Rest keys are in danger years before Mempool Sniping becomes fast enough.**

### Vector 3: The "Infinite Money Glitch" in Elliptic-Curve ZK Proofs (`Commitments`)
This is the subtle distinction that trips up 99% of non-cryptographers:
- **Confidentiality vs. Soundness:** Suppose a privacy chain uses **Pedersen commitments** ($C = v \cdot G + r \cdot H$, where $v$ is the coin value and $r$ is a random blinding factor) and **Groth16 / KZG / IPA SNARKs**.
  - **Information-Theoretic Hiding (`Safe!`):** Because for *every* possible dollar amount $v'$, there exists a blinding factor $r'$ that produces the exact same point $C$ on the curve, **not even an infinitely powerful quantum computer can decrypt your historical shielded transactions** in Zcash Sapling/Orchard! They are unconditionally hiding.
  - **Computational Binding (`Broken!`):** However, a quantum computer *can* use Shor's algorithm to compute the discrete logarithm $\log_G(H)$. Once an attacker knows the secret scalar $k$ such that $H = k \cdot G$, they can open a single commitment $C$ to **any value $v'$ they want**—allowing them to **forge a valid ZK proof and print billions of counterfeit coins inside the shielded pool without anyone noticing!**
- **The Cure:** Migrate ZK proving systems from elliptic-curve commitments (`KZG`, `IPA`, `Pedersen`) to **purely hash-based commitments (`FRI` / `STARKs` / `WHIR` / `Binius`)**, where binding relies solely on collision resistance of `SHA-256` or `BLAKE3`.

---

## 3 · 🛠️ The Post-Quantum Replacement Arsenal (NIST FIPS 203, 204, 205, 206)

Why haven't blockchains simply swapped `ECDSA` (64-byte signature, 33-byte pubkey) for a NIST post-quantum signature tomorrow morning? **Look at the byte sizes:**

| Algorithm | NIST Standard | Hard Math Problem | PubKey Size | Signature Size | Verify Speed | Blockchain Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *Classical `ECDSA` / `Schnorr` / `Ed25519`* | *(Pre-Quantum Baseline)* | *Elliptic Curve Discrete Log* | *32–33 B* | *64 B* | *Fast (~50 µs)* | *🔴 Broken by Shor's algorithm* |
| **`FN-DSA` (`Falcon-512`)** | Draft FIPS 206 | **NTRU Lattices** (Short Integer Solution over NTRU) | **897 B** | **666 B** | **Blazing fast** (~25 µs) | 🏆 **Best size for L1 txs (Solana's pick!).** Fits in 1 UDP packet, *but* signing requires delicate 64-bit floating-point Gaussian sampling (hard to implement on hardware wallets without side-channels). |
| **`ML-DSA-44` (`Dilithium2`)** | **FIPS 204** (Aug 2024) | **Module-LWE / MSIS Lattices** | **1,312 B** | **2,420 B** | **Very fast** (~30 µs) | 🥈 **The NIST Workhorse.** Easy, constant-time integer signing (great for Ledger/Trezor hardware wallets), but **38x larger** than Schnorr—requires witness compression or STARK aggregation at L1. |
| **`SLH-DSA-128s` (`SPHINCS+`)** | **FIPS 205** (Aug 2024) | **Pure Hash Functions** (`SHA-256` / `SHAKE256`) | **32 B!** | **7,856 B** (~8 KB) | Moderate (~1–2 ms) | 🛡️ **The Nuclear Bunker Choice.** Zero lattice assumptions—if `SHA-256` lives, `SPHINCS+` lives! Tiny 32B pubkey, huge 8 KB signature. Great for cold-storage vaults or STARK-wrapped spends. |
| **`XMSS` / `Winternitz (WOTS+)`** | NIST SP 800-208 | **Stateful Hash Trees** (Merkle tree of one-time hash chains) | **32–64 B** | **~2.5 KB** | Fast | ⚡ **Already live on Solana (`Winternitz Vault`) & Ethereum's validator plan (`leanXMSS`).** Catch: *stateful*—if you ever sign two different messages with the same index, an attacker can forge your signature! |

> [!tip] The Ultimate Blockchain Scaling Trick: **STARK-Aggregated Post-Quantum Signatures**
> Instead of jamming 3,000 separate 2,420-byte `ML-DSA` or 7,856-byte `SPHINCS+` signatures into every block (which would bloat a block by 20 megabytes!), a block builder or rollup sequencer takes 3,000 post-quantum signatures off-chain, feeds them into a **[[Next-Gen Cryptographic Frontiers|hash-based zkVM / STARK prover]]**, and posts a **single 50 KB quantum-safe STARK proof** on-chain that says: *"I verified all 3,000 lattice/hash signatures, and every single one was valid."*

---

## 🛡️ Personal Quantum Hygiene Checklist (What You Can Do Today)

You don't need to wait for 2030 consensus forks to harden your own holdings:
1. **Bitcoin:** Keep cold storage in **fresh, never-reused `P2WPKH` (`bc1q...` Native SegWit)** addresses rather than `P2TR` (`bc1p...` Taproot) or reused addresses. When you spend from an address, sweep the *entire* UTXO balance to a brand-new `bc1q` change address so zero funds remain behind an exposed public key!
2. **Solana:** For long-term cold vaults on Solana, watch or use the **Solana Winternitz Vault** program (which locks lamports behind a 32-byte Keccak/SHA-256 Merkle root of Winternitz one-time hash keys instead of a naked `Ed25519` key).
3. **Ethereum:** Avoid leaving huge long-term cold reserves in a heavily reused `0x...` hot EOA; use an upgradable **Smart Account (`Safe` multisig or `ERC-4337`)** or fresh cold addresses with zero outgoing transactions until needed.
4. **Zcash:** Keep long-term holdings in the latest **Orchard / Ironwood shielded pool** with your 24-word ZIP-32 recovery phrase safely stored offline (which anchors Zcash's Quantum Recoverability mechanism).

---

## 🔭 Watchtower Flags: Quantum Canaries to Monitor

- [ ] **Logical Qubit & Error-Correction Milestones:** Watch **IBM (`Starling` / `Blue Jay` LDPC codes)**, **Google Quantum AI (`Willow`)**, **Quantinuum**, and **QuEra**—specifically when anyone demonstrates **>100 fault-tolerant logical qubits with logical gate error rates below $10^{-6}$** (the halfway engineering point to a 2,000-logical-qubit CRQC).
- [ ] **Bitcoin Post-Quantum BIP Traction (`P2QRH` / `OP_CAT`):** Track Bitcoin-Dev mailing list proposals for a **Pay-to-Quantum-Resistant-Hash (`P2QRH`)** witness version and whether the community reaches social consensus on a sunset date for dormant `P2PK` coins.
- [ ] **Ethereum `leanConsensus` (`Beam Chain`) Specs:** Monitor the Ethereum Foundation's benchmarks on `leanXMSS` + `STARK` validator signature aggregation (replacing `BLS12-381`).
- [ ] **Hardware Wallet PQC Support:** Watch when **Ledger, Trezor, Coldcard, and Keystone** ship firmware updates supporting **`ML-DSA` (FIPS 204)** and **`SLH-DSA` (FIPS 205)** signing inside their secure elements.

---
**Related:** [[Cryptography Hub]] · [[The Cryptographer's Toolkit]] · [[Bitcoin Quantum Roadmap]] · [[Post-Quantum Cryptographic Accumulators]] · [[Hybrid Public Key Encryption]] · [[The Zcash Story]] · [[Watchtower and Canary Radar]]
