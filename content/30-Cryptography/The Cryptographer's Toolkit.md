---
type: chapter
title: The Cryptographer's Toolkit
subtitle: "Seven tools that hold up a trillion-dollar economy — what each one does, where each chain uses it, and which ones a quantum computer will break"
tags: [defi, cryptography, hashes, merkle, signatures, ecdsa, schnorr, eddsa, bls, commitments, kzg, fri, zk-snarks, zk-starks, encryption, post-quantum, ml-dsa, ml-kem, slh-dsa, falcon]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Cryptography Hub]] · companion: [[How Vaults Are Built]]

# 🔐 The Cryptographer's Toolkit
### *Seven tools that hold up a trillion-dollar economy: what each one does, where each chain uses it, and which ones a quantum computer will break*

> [!abstract] The chapter in one breath
> Strip away the logos and every blockchain is built from **seven cryptographic tools**:
> 1. **hashes**, which fingerprint data;
> 2. **Merkle trees**, which fingerprint *lots* of data;
> 3. **signatures**, which prove "I said this";
> 4. **commitments**, which say "I've decided, and I'll show you later";
> 5. **zero-knowledge proofs**, which say "this is true, and that's all you'll learn";
> 6. **encryption**, which keeps secrets secret;
> 7. **randomness**, which keeps everyone honest.
>
> Learn these seven and you can read any protocol's white paper the way a mechanic reads an engine. And you'll see clearly the single most important fact about crypto's next decade: **three of the seven, as used today, will fail against a large quantum computer, and every chain in this book is racing to replace them.**
>
> *This chapter is conceptual. Chain-specific details live in [[The Ethereum Stack]], [[The Solana Stack]], [[The Zcash Story]] and [[Bitcoin Quantum Roadmap]]. For deeper maths, see [[Cryptography and Zero Knowledge]], [[Polynomial Commitments]] and [[Post-Quantum Cryptographic Accumulators]].*

![The Cryptographer's Toolbox](crypto-toolbox.jpg)
*Figure 6.0: The Cryptographer's Toolbox — Seven classical mechanisms in the master craftsman's tray, and post-quantum lattice and hash replacements below.*

---

## 1 · 🌀 Hashes: the meat grinder

A **hash function** takes any input (a word, a block, a movie) and produces a fixed-size fingerprint, typically 32 bytes. Three properties make it useful:
- **one-way:** you can't turn the hamburger back into the cow;
- **collision-resistant:** you can't find two inputs with the same fingerprint;
- **avalanche:** change one bit of input and half the output bits flip.

| Hash | Where it lives | Why that one |
|---|---|---|
| **SHA-256** | Bitcoin (mining, addresses, everything), Solana's Proof of History, much of the internet | The NIST workhorse, battle-tested since 2001 |
| **Keccak-256** (an early variant of SHA-3) | Ethereum (addresses, state trie, function selectors) | Picked before SHA-3 was finalised. Ethereum's "SHA-3" is *not quite* the NIST one, a classic bug source for newcomers |
| **BLAKE2 / BLAKE3** | Zcash (BLAKE2b), Cardano (BLAKE2b-256), many modern systems | Faster than SHA-2 in software, equally strong |
| **Poseidon, Rescue, Sinsemilla, Pedersen hash** | Inside zero-knowledge circuits: Zcash, Starknet, many rollups | **"ZK-friendly"**: built from field arithmetic, so they're cheap to prove. Ethereum's L1 post-quantum work is moving *away* from Poseidon toward SHA-2/BLAKE-class hashes with binary-field proof systems, preferring old, well-studied hashes for the base layer |

**Quantum outlook: ✅ safe.** Grover's algorithm gives quantum computers only a square-root speed-up against hashes, so a 256-bit hash still offers about 128-bit quantum security. **Hashes are the bedrock the post-quantum world is rebuilt on.**

---

## 2 · 🌳 Merkle trees: fingerprints of fingerprints

Hash pairs of items, then hash pairs of those hashes, and keep going until one **root** remains. That 32-byte root commits to *everything* below it, and you can prove any single item is included with a **Merkle proof**: the handful of sibling hashes on the path to the root, which is logarithmic in size.

| Variant | Used by | Purpose |
|---|---|---|
| **Binary Merkle tree** | Bitcoin (transactions in a block) | Light wallets check payments without downloading blocks (SPV) |
| **Merkle-Patricia trie** | Ethereum's state, storage, receipts | A key-value map with a single root in every block header |
| **Verkle / binary trees** (planned) | Ethereum, future | Smaller proofs for **stateless clients** and real-time ZK proving. Ethereum's research has shifted toward binary trees with ZK-friendly or post-quantum-friendly hashing |
| **Concurrent Merkle trees** | Solana (compressed NFTs, ZK compression) | Many updates per block without collisions |
| **Note commitment trees** | Zcash | Every shielded note ever created; a spend proves "my note is somewhere in here" in zero knowledge |
| **Sparse Merkle trees** | Many rollups and bridges | Prove *absence* as well as presence |

**Quantum outlook: ✅ safe** (as safe as the hash inside).

---

## 3 · ✍️ Signatures: the signet ring

A **digital signature** proves that the holder of a private key approved a message, and that the message wasn't altered. Every transaction on every chain is a signed message. Signatures are the **single most quantum-exposed tool in crypto**.

| Scheme | Curve / maths | Used by | Superpower |
|---|---|---|---|
| **ECDSA** | secp256k1 elliptic curve | Bitcoin (legacy), **Ethereum accounts** | The 2009 default; widely supported |
| **Schnorr (BIP-340)** | secp256k1 | Bitcoin **Taproot** (since 2021) | Linear, so signatures **aggregate**: **MuSig2** makes a 3-of-3 multisig look like one ordinary signature on-chain |
| **EdDSA / Ed25519** | Curve25519 (Edwards form) | **Solana**, **Cardano**, Zcash (some keys) | Fast, deterministic (no random-nonce disasters), easy to implement safely |
| **BLS** | BLS12-381 *pairing-friendly* curve | **Ethereum consensus**, many proof-of-stake chains | **Non-interactive aggregation**: 10,000 validators' signatures on one message compress to one. Ethereum's 863,000 validators depend on it |
| **RedJubjub / RedPallas** | Jubjub, Pallas curves | **Zcash** shielded spends | Re-randomisable keys, so spends can't be linked to your identity |
| **P-256 (secp256r1) ECDSA** | NIST P-256 | Passkeys, phone secure enclaves; **Ethereum precompile since Fusaka (Dec 2025)** | Face ID instead of seed phrases |
| **Threshold signatures / MPC** | Any of the above, split across parties | Institutional custody (Fireblocks-style), bridges, distributed validators | One key, many holders, and no single machine ever holds it whole |

> [!danger] ⚛️ Quantum outlook: ❌ BROKEN (every scheme above)
> **Shor's algorithm** solves the elliptic-curve discrete-log problem efficiently, so a large enough quantum computer derives your **private key from your public key**. Every scheme in the table falls.
> - Funds are exposed wherever the **public key is visible on-chain**: reused Bitcoin addresses, early P2PK outputs (including Satoshi's coins), and every Ethereum account that has ever sent a transaction.
>
> **The replacements (NIST-standardised):**
> - **ML-DSA** (FIPS 204, formerly *CRYSTALS-Dilithium*), lattice-based. The general-purpose choice; signatures are about 2.4 KB.
> - **FN-DSA** (*Falcon*, being standardised), lattice-based. Smaller signatures (about 0.7 KB) but trickier to implement. **Solana's** chosen research direction.
> - **SLH-DSA** (FIPS 205, formerly *SPHINCS+*), **hash-based**. The most conservative choice, since its security rests only on hashes, but signatures are large (about 8–50 KB).
> - **XMSS / Winternitz one-time signatures**, stateful and hash-based. Ethereum's validator plan (**leanXMSS**) and Solana's **Winternitz Vault**.
>
> **The catch:** post-quantum signatures are **10–50 times larger**. Blockchains must aggregate them (Ethereum's leanVM), use them sparingly, or pay in block space.

---

## 4 · ✉️ Commitments: the sealed envelope

A **commitment** lets you lock in a value now and reveal it later, with two guarantees:
- **hiding:** nobody can read the envelope;
- **binding:** you can't swap the contents afterwards.

Commitments are the quiet workhorses of modern protocols.

| Scheme | Maths | Used for | Quantum? |
|---|---|---|---|
| **Hash commitment** | H(value ‖ random) | Simple commit-reveal schemes, auctions | ✅ safe |
| **Pedersen commitment** | Elliptic-curve points: v·G + r·H | Zcash value commitments, Monero, confidential amounts. It's **homomorphic**: commitments add, so hidden amounts can be checked to balance | ❌ binding breaks under Shor |
| **KZG polynomial commitment** | Pairings on BLS12-381, plus a trusted setup | **Ethereum blobs** (EIP-4844, PeerDAS), PLONK-style SNARKs | ❌ breaks; needs a setup |
| **IPA (inner-product argument)** | Elliptic curves, no setup | **Halo 2** (Zcash), Bulletproofs | ❌ breaks |
| **FRI (Fast Reed-Solomon IOP)** | **Hashes and error-correcting codes**, no setup | **STARKs** (Starknet), most zkVMs, Ethereum's post-quantum plans | ✅ **post-quantum** (hash-based) |

> [!tip] The polynomial commitment is the hidden engine of zero knowledge
> Almost every modern proof system turns "this computation was done correctly" into "these **polynomials** satisfy these equations", and a **polynomial commitment** lets the verifier check that at a few random points instead of the whole thing. Swap the commitment scheme and you swap the proof system's personality:
> - **KZG** gives tiny proofs but needs a trusted setup;
> - **IPA** gives no setup but slower verification;
> - **FRI** gives post-quantum security but bigger proofs.
>
> More in [[Polynomial Commitments]].

---

## 5 · 🪞 Zero-knowledge proofs: the magic mirror

A **zero-knowledge proof** convinces a verifier that a statement is true ("I know a secret key", "this transaction balances", "these 10,000 transactions were executed correctly") **while revealing nothing beyond its truth**. In crypto, ZK proofs do two very different jobs:
1. **Privacy** (Zcash, Midnight, Aztec, private payments): hide *what* happened while proving it was valid.
2. **Scalability** (ZK rollups, Solana's ZK compression, Ethereum's real-time proving): prove *a lot* happened, correctly, with a proof that's cheap to check. Here the "zero-knowledge" part is often unused; what matters is **succinctness**.

| Family | Proof size | Trusted setup? | Post-quantum? | Examples |
|---|---|---|---|---|
| **Groth16** (pairing SNARK) | Tiny (about 200 bytes) | Yes, per circuit | ❌ | Zcash Sapling, many on-chain verifiers (cheapest to verify on Ethereum) |
| **PLONK family** (KZG-based) | Small | Yes, but *universal*: one setup for all circuits | ❌ | Many ZK rollups and apps |
| **Halo 2** (IPA plus recursion) | Small to medium | **No** | ❌ | Zcash Orchard, Scroll-era circuits |
| **STARKs** (FRI-based) | Larger (tens to hundreds of KB) | **No** | ✅ | Starknet, many zkVMs, Ethereum's post-quantum direction |
| **zkVMs** (SP1, RISC Zero, Jolt and others) | Varies; often STARK inside, SNARK outside | Varies | Partly | "Prove any Rust program": the engine behind real-time L1 proving, ZK bridges and ZK coprocessors |

**The trend:** **proof recursion and aggregation**, proofs of proofs, so thousands of transactions, or thousands of post-quantum signatures, collapse into one small proof that Ethereum or Solana can verify cheaply. It's how the industry plans to afford post-quantum cryptography.

> [!warning] Zero-knowledge, not zero-bugs
> A proof system is only as sound as its **circuit**: the program that encodes the rules. In May 2026, an auditor found a **soundness bug in Zcash's Orchard circuit** that had sat unnoticed for four years (see [[The Zcash Story]]). The maths was fine; the encoding wasn't. That's why the industry is moving to **formally verified circuits** (Zcash's Ironwood) and **multiple independent provers** (Ethereum's planned multi-proof rollups).

---

## 6 · 🔒 Encryption: the padlocked box

Blockchains are mostly about *public* verification, so encryption plays a smaller but growing role:
- **Note encryption in privacy coins.** Zcash encrypts each shielded note to the recipient using a **Diffie–Hellman key agreement** on elliptic curves plus **ChaCha20-Poly1305**.
- **Homomorphic encryption for confidential amounts.** Solana's **confidential transfers** use **twisted ElGamal** over Curve25519, so encrypted balances can be **added without decrypting** (see [[The Solana Stack]]).
- **Encrypted mempools.** Solana's Jito BAM uses **trusted execution environments**; research designs use **threshold encryption**, where transactions stay sealed until the block is ordered, which defeats sandwich attacks.
- **Fully homomorphic encryption (FHE)** computes on encrypted data. Still slow, but FHE co-processors and "confidential smart contract" chains are an active frontier.

> [!danger] ⚛️ Quantum outlook: "harvest now, decrypt later"
> Elliptic-curve key agreement breaks under Shor's algorithm. Worse, ciphertexts stored on a blockchain **stay there forever**, so an adversary can record them today and decrypt them once a quantum computer exists. For transparent chains this barely matters; **for privacy chains it's existential**.
>
> **The replacement is ML-KEM** (FIPS 203, formerly Kyber), a lattice-based key encapsulation. Zcash plans to adopt it with Project Tachyon, and it already protects much of the web's TLS traffic as a **hybrid** alongside classical X25519 (see [[Hybrid Public Key Encryption]]).

---

## 7 · 🎲 Randomness: the dice nobody can load

Protocols need randomness that **nobody can predict or bias**: to pick block proposers, assign committees, run lotteries and seed games.
- **RANDAO** (Ethereum): every proposer mixes a value (a BLS signature) into a running seed. Cheap, but the last proposer in a sequence can withhold a block to bias it slightly.
- **VRFs** (verifiable random functions): Cardano's Ouroboros Praos uses them for leader election, and **Chainlink VRF** serves randomness to smart contracts.
- **VDFs** (verifiable delay functions): randomness that *takes* time to compute, so nobody can grind it in advance. Solana's Proof of History is VDF-like; Ethereum researched a VDF upgrade for RANDAO.
- **Threshold randomness** (drand, the League of Entropy): many parties jointly produce public random beacons.

**Quantum outlook:** VRFs built on elliptic curves need post-quantum replacements; hash- and VDF-based designs fare better.

---

## 🧮 The scorecard: what each chain uses, and what must change

![The Quantum Weather Map](crypto-quantum-weather-map.svg)
*Figure 6.1: The Quantum Weather Map — Primitives across Bitcoin, Ethereum, Solana, Cardano, and Zcash evaluated against quantum vulnerability, with active migration milestones.*

| Chain | Signatures | Commitments / proofs | Quantum plan (Oct 2026) |
|---|---|---|---|
| **Bitcoin** | ECDSA and Schnorr on secp256k1 | SHA-256 Merkle trees | Under debate: proposals to add post-quantum output types and possibly sunset vulnerable coins (see [[Bitcoin Quantum Roadmap]]) |
| **Ethereum** | ECDSA (users), BLS (validators), P-256 precompile | Keccak MPT, **KZG** (blobs) | **Lean Ethereum**: leanXMSS validator signatures, STARK-based aggregation (leanVM about 2027), post-quantum by about **2029**; users migrate through smart accounts |
| **Solana** | Ed25519 | SHA-256 (PoH), concurrent Merkle trees, Groth16 for ZK compression | **Falcon** research, post-quantum wallets first, then migration; **Winternitz Vault** available today |
| **Cardano** | Ed25519, VRFs (Ouroboros) | BLAKE2b; Plutus with BLS12-381 built-ins | Research-stage; formal-methods culture favours a careful, specified migration |
| **Zcash** | RedPallas and RedJubjub, Ed25519 (some) | Pedersen and Sinsemilla, Halo 2 / Groth16, note encryption | **Most concrete:** ZIP 2005 recoverability → **ML-KEM** via Tachyon → a **post-quantum pool, target 2027** |

---

## 🔭 Where cryptography is going

| Trend | What it means |
|---|---|
| **The great post-quantum migration (2026–2030)** | The largest coordinated cryptographic upgrade ever attempted on live financial systems. Expect **hybrid** schemes first (classical plus post-quantum together), then post-quantum only. **Account abstraction** is what lets users change their own key type without a hard fork |
| **Hash-based everything** | Hashes are the only primitive that survives quantum *and* has decades of scrutiny. STARKs, XMSS and SLH-DSA all rest on them, and the base layers are converging on them |
| **Proofs everywhere** | Real-time ZK proving of whole blocks (Ethereum), ZK compression (Solana), ZK light clients and bridges: verification is getting cheaper than execution |
| **Formal verification** | After Zcash's Orchard bug and years of DeFi exploits, **mathematically proved** circuits and contracts move from luxury to requirement |
| **Privacy goes mainstream** | Confidential transfers (Solana), Midnight (Cardano), private L2s (Ethereum), shielded assets (Zcash ZSAs): institutions want privacy, and cryptography is finally ready to give it to them with **selective disclosure** |

> [!quote] Galena's read
> Most of crypto's history has been the story of **one curve (secp256k1) and one hash (SHA-256)** holding up everything. The next decade is the story of replacing the curve while keeping the hash, and doing it without dropping a trillion dollars on the floor. The chains that planned early (Zcash, Ethereum) will do it calmly. The ones that didn't will do it in a hurry. Watch the migration plans, not the price charts.

---

## 📚 Sources and further reading
- NIST post-quantum standards: [FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) · [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final) · [FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- Ethereum post-quantum roadmap: [pq.ethereum.org](https://pq.ethereum.org/) · [ethereum.org: quantum resistance](https://ethereum.org/roadmap/future-proofing/quantum-resistance/)
- Zcash: [zips.z.cash](https://zips.z.cash/) (ZIP 2005 quantum recoverability; ZIP 209 turnstiles) · [Zcash protocol specification](https://zips.z.cash/protocol/protocol.pdf)
- Solana: [CoinDesk: Solana's quantum plan (Apr 2026)](https://www.coindesk.com/tech/2026/04/27/solana-developers-outline-plan-to-protect-network-from-quantum-threats)
- Bitcoin: [BIP-340 (Schnorr)](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) · see [[Bitcoin Quantum Roadmap]]
- Proof systems: [Halo 2 book](https://zcash.github.io/halo2/) · [StarkWare: STARKs](https://starkware.co/stark/)

---
**Related:** [[How Vaults Are Built]] · [[Cryptography Hub]] · [[Cryptography and Zero Knowledge]] · [[Polynomial Commitments]] · [[Post-Quantum Cryptographic Accumulators]] · [[Hybrid Public Key Encryption]]
