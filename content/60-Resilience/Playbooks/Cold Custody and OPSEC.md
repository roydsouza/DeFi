---
type: topic-note
title: Cold Custody & OPSEC Guidelines
updated: 2026-10-09
tags: [resilience, custody, opsec, multisig, hardware]
---

# 🔐 Cold Custody & Operational Security (OPSEC)

> **Boundary Invariant**: This document records operational and architectural principles only. Specific seed words, private keys, xpubs, and account balances must **never** be stored in markdown notes or git repositories.

---

## 1. Storage Architecture: Air-Gapped Multisig

For capital preservation across severe crises:
- **Multisig Quorum (e.g., 2-of-3 or 3-of-5)**:
  - Eliminates single points of failure (theft, physical destruction, or hardware vendor compromise).
  - Use distinct hardware vendors running open-source firmware (e.g., SeedSigner, Coldcard, Blockstream Jade).
- **Fully Air-Gapped Signing**:
  - The signing device never connects to an internet-enabled computer via USB, Bluetooth, or Wi-Fi.
  - Transactions are transferred strictly via **Partially Signed Bitcoin Transactions (PSBT)** over micro-SD cards or animated QR codes.

---

## 2. Physical & Backup Redundancy

1. **Metal Seed Storage**:
   - Seed words must be stamped or center-punched into stainless steel / titanium plates resistant to fire (>1200°C), acid, and structural collapse.
2. **Geographic Distribution**:
   - Multisig keys and seed plates must be stored in distinct, geographically separated, tamper-evident locations.
   - Ensure possession of one compromised location cannot compromise the quorum.
3. **Duress Mitigation**:
   - Maintain decoy wallets with nominal balances to satisfy immediate physical coercion without exposing the primary cold vault.
