---
type: topic-note
title: Off-Grid Comms & Settlement
updated: 2026-10-09
tags: [resilience, off-grid, satellite, mesh, radio]
---

# 📡 Off-Grid Communications & Settlement

> **Core Problem**: If regional telecommunications, fiber optics, or the public internet are disrupted by natural disaster or kinetic conflict, how are blockchain state and transactions received and broadcast?

---

## 1. Asymmetric Communications Architecture

A common misconception is that full two-way high-bandwidth internet is needed to use Bitcoin. In reality:
- **Receiving Blocks**: Can be done purely passively (read-only) via satellite broadcast.
- **Broadcasting Transactions**: A signed Bitcoin transaction is tiny (~250–500 bytes). It can be transmitted over low-bandwidth high-frequency radio, SMS, or satellite relay.

---

## 2. Infrastructure Primitives

### A. Blockstream Satellite (Passive Block Reception)
- A network of geosynchronous satellites broadcasting the real-time Bitcoin blockchain globally.
- Requires only a basic satellite dish, RTL-SDR USB dongle, and a Raspberry Pi.
- Allows a local node to stay 100% in sync with the global ledger without any terrestrial internet connection.

### B. Off-Grid Mesh Networks (Meshtastic / LoRa)
- Decentralized, encrypted, license-free packet radio operating on 915 MHz (US).
- Enables peer-to-peer transmission of signed PSBT hex strings across 10–50 mile hops between battery/solar-powered nodes.
- At the edge of the mesh, any single node with an operational uplink (satellite internet, cellular, or long-distance ham radio) can push the transaction to the global mempool.

### C. Offline Transaction Signing
- Construct transactions using cached UTXO state.
- Sign offline on air-gapped device.
- Export raw hex string to portable media or radio packet.
