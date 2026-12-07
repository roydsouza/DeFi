---
type: topic-note
title: Active Learning Tracks
updated: 2026-12-01
tags: [lab, learning, tracks, rust, zk, eutxo]
---

# 📚 Active Learning Tracks

> [!abstract] In brief
> Self-paced, hands-on curricula: **zero-knowledge proofs from scratch** (finite fields to working provers), **Solana programs in Rust**, and **Cardano's EUTXO model with Aiken**. Each builds from first principles to something you can run.

Structured self-directed learning paths designed to bridge conceptual understanding with hands-on development and auditing.

---

## Track 1: Zero-Knowledge Proofs from Scratch
*Objective: Build an end-to-end mental and computational model of modern ZK proving systems.*
1. **Module 1: Finite Fields & Polynomial Arithmetic**
   - Field operations ($\mathbb{F}_p$), roots of unity, Lagrange interpolation.
2. **Module 2: Arithmetization**
   - Arithmetic circuits to Rank-1 Constraint Systems (R1CS).
   - Quadratic Arithmetic Programs (QAP) and Plonkish arithmetization.
3. **Module 3: Polynomial Commitments**
   - KZG pairing mechanics and Fast Reed-Solomon IOP (FRI).
4. **Module 4: Practical Circuit Authoring**
   - Writing first circuits in Circom (snarkjs) and Halo 2 (Rust).

---

## Track 2: High-Performance Solana Engineering (Rust)
*Objective: Master the Solana Virtual Machine (SVM) and parallel execution model.*
1. **Module 1: Sealevel Architecture**
   - Account model, stateless programs, rent exemption, and transaction account keys.
2. **Module 2: Anchor Framework**
   - IDL generation, cross-program invocations (CPI), Program Derived Addresses (PDAs).
3. **Module 3: Local Validator & Fuzzing**
   - Setting up `solana-test-validator`, simulating slot latency, and fuzzing programs with Trident.

---

## Track 3: Deterministic Smart Contracts (Cardano EUTXO)
*Objective: Master deterministic state machines without global execution contention.*
1. **Module 1: EUTXO Ledger Mechanics**
   - Datums, redeemers, script contexts, and collateral inputs.
2. **Module 2: Aiken Development**
   - Modern pure functional language for Cardano on-chain scripts.
3. **Module 3: Off-Chain Orchestration**
   - Lucid / MeshJS transaction building and transaction balancing.
