---
type: guide
title: Solana Improvement Documents Guide
generated: 2026-10-09
tags: [defi, improvement-proposals, guide, curated]
---

🏠 [[index|Flight Deck]] · [[Solana]] · complete list: [[SIMD Directory]] · read with: [[The Solana Stack]]

# 📜 Solana Improvement Documents Guide

> [!abstract] Solana changes by **SIMDs** (Solana Improvement Documents), activated by **feature gates** across the validator clients (Agave and Firedancer), with the biggest changes put to **stake-weighted validator votes**. The cadence is fast: block limits, fee rules and the runtime change several times a year. **Note: the SIMD repository's status field often lags mainnet.** SIMD-0256 (60M) and SIMD-0286 (100M CUs), for example, are live on mainnet while the repository still says *Review*. The status column shows the repository's value; the commentary says what's actually live.
> *Commentary is Galena's; **titles, statuses and links come straight from the official repository** (regenerated 2026-10-09 by `90-Telemetry/Tools/build_proposal_guides.py`), so they can't drift.*

## 🧭 Process

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**SIMD-0001**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0001-simd-process.md) · Solana Proposal Process | Living | How SIMDs are proposed, reviewed and accepted. |

## ⚖️ Consensus: the Alpenglow era

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**SIMD-0326**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0326-alpenglow.md) · Alpenglow | Review | **Alpenglow:** replaces Proof of History and TowerBFT with Votor (finality in about 100–150 ms) and Rotor propagation. Approved by 98.27% of voting stake in Sept 2025; mainnet activation pending. |
| [**SIMD-0337**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0337-parent-ready-update-marker.md) · Markers for Alpenglow Fast Leader Handover | Review | Markers for Alpenglow's fast leader handover. |
| [**SIMD-0357**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0357-alpenglow_validator_admission_ticket.md) · Alpenglow Validator Admission Ticket | Review | The Alpenglow validator admission ticket: how validators join the new voting set. |
| [**SIMD-0384**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0384-alpenglow-migration.md) · Alpenglow migration | Review | The migration path from TowerBFT to Alpenglow. |
| [**SIMD-0387**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0387-bls-pubkey-management-in-vote-account.md) · BLS Pubkey management in vote account | Review | BLS public keys in vote accounts, for Alpenglow's aggregated votes. |
| [**SIMD-0525**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0525-reduce-slot-times.md) · Reduce Slot Times | Draft | **Reduce slot times:** shorter than 400 ms. Solana's next speed step after Alpenglow. |
| [**SIMD-0033**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0033-timely-vote-credits.md) · Timely Vote Credits | Activated | Timely vote credits: rewards validators for voting *promptly*, not just eventually. |

## 📈 Capacity: how big a block can be

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**SIMD-0207**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0207-raise-block-limits-to-50M.md) · Raise Block Limits to 50M CUs | Accepted | Block limit to 50M compute units. |
| [**SIMD-0256**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0256-raise-block-limits-to-60M.md) · Increase Block Limits to 60M CUs | Review | Block limit to **60M** CUs (July 2025). |
| [**SIMD-0286**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0286-raise-block-limits-to-100M.md) · Increase Block Limits to 100M CUs | Review | Block limit to **100M** CUs (29 July 2026; authored by Jito Labs). It needed more than 70% of stake on XDP networking first. |
| [**SIMD-0306**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0306-raise-account-cu-limits.md) · Increase writeable account limit to 20M CUs | Review | Raise the per-writable-account cap to 20M CUs, giving hot accounts (popular pools) more room. |
| [**SIMD-0296**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0296-larger-transactions.md) · Larger Transaction Size | Review | Larger transaction size: more complex transactions in one go. |
| [**SIMD-0385**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md) · Transaction V1 Format | Review | Transaction V1 format: a new, more efficient transaction layout. |

## 💸 Fees, rewards and economics

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**SIMD-0096**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0096-reward-collected-priority-fee-in-entirety.md) · Reward full priority fee to validator | Activated | **Priority fees go 100% to the validator** (previously half burned). It aligned incentives and reduced off-protocol side deals. |
| [**SIMD-0123**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0123-block-revenue-distribution.md) · Block Revenue Sharing | Review | Block revenue sharing: lets validators share block revenue with their stakers in-protocol. |
| [**SIMD-0118**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0118-partitioned-epoch-reward-distribution.md) · Partitioned Epoch Rewards Distribution | Activated | Partitioned epoch rewards: spreads reward payouts across blocks so epoch boundaries don't stall. |
| [**SIMD-0553**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0553-resource-fee-burn.md) · Base Inclusion and Resource-based Fee | Draft | Base inclusion and resource-based fees: rethinking how Solana prices block space. |
| [**SIMD-0550**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0550-double-disinflation.md) · Double Disinflation Rate | Review | **Double the disinflation rate:** a faster decline in SOL inflation. The kind of monetary change validators vote on. |
| [**SIMD-0084**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0084-disable-rent-fees-collection.md) · Disable rent fees collection | Implemented | Disable rent-fee collection: accounts must be rent-exempt; no more slow "rent tax". |
| [**SIMD-0436**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0436-reduce-rent-exempt-minimum-by-2x.md) · Reduce lamports_per_byte to 3480 | Idea | Lower the rent rate (lamports per byte) so account storage gets cheaper. |

## 🔐 Cryptography in the runtime

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**SIMD-0075**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0075-precompile-for-secp256r1-sigverify.md) · Precompile for verifying secp256r1 sig. | Implemented | A secp256r1 (P-256) precompile: passkeys and secure enclaves as Solana signers. |
| [**SIMD-0153**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0153-elgamal-proof-program.md) · ZK ElGamal Proof Program | Activated | The **ZK ElGamal proof program** behind confidential transfers. Disabled in June 2025 after a bug, re-enabled in June 2026. |
| [**SIMD-0388**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0388-bls12-381-syscalls.md) · BLS12-381 Elliptic Curve Syscalls | Review | BLS12-381 elliptic-curve syscalls: pairing-based cryptography for programs. |
| [**SIMD-0302**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0302-bn254-g2-syscalls.md) · BN254 G2 Arithmetic Syscalls | Review | BN254 G2 arithmetic syscalls, for Groth16 and other proof verification. |
| [**SIMD-0215**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0215-accounts-lattice-hash.md) · Homomorphic Hashing of Account State | Activated | Homomorphic hashing of account state (the "lattice hash"): cheap, incremental state commitments. |
| [**SIMD-0220**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0220-snapshots-use-accounts-lattice-hash.md) · Snapshots use Accounts Lattice Hash | Activated | Snapshots use the accounts lattice hash, so snapshots can be verified quickly. |

## 🧰 Programs and tokens

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**SIMD-0266**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0266-efficient-token-program.md) · p-token: Efficient Token program | Review | **p-token:** a far more efficient token program, cutting the compute cost of every token transfer on Solana. |
| [**SIMD-0088**](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0088-enable-core-bpf-programs.md) · Enable Core BPF Programs | Activated | Core BPF programs: built-in programs reimplemented as ordinary on-chain programs, easier for multiple clients to share. |

## 🔭 What to watch

- **Alpenglow** mainnet (SIMD-0326 and its companions), then **Multiple Concurrent Proposers**.
- Slot-time reductions (SIMD-0525) and block limits beyond 100M CUs.
- Fee-market redesign (SIMD-0553) and monetary policy (SIMD-0550).
- **Post-quantum:** Falcon-based signature proposals as the April 2026 roadmap turns into SIMDs.

---
**Related:** [[SIMD Directory]] · [[Solana]] · [[The Solana Stack]]
