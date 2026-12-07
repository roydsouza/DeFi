---
type: topic-note
title: Capital Exodus Runbook
updated: 2026-10-09
tags: [resilience, playbook, capital-exodus, tradfi-to-defi]
---

# 🚨 Capital Exodus Runbook: TradFi to DeFi

> **Scope**: Step-by-step procedures to systematically de-risk and transfer capital from vulnerable commercial banking or custodial systems into sovereign bearer assets during macro stress.

---

## 1. Trigger Conditions (Reference: [[Threat Matrix]])

Activate this runbook only when predetermined canary thresholds are crossed:
- **Canary A**: Legislative or emergency decrees establishing banking withdrawal restrictions, mandatory deposit haircut proposals, or arbitrary transaction halts.
- **Canary B**: Rapid widening of interbank repo spreads, emergency central bank liquidity windows invoked by prime brokers, or sudden suspension of domestic wire settlements.

---

## 2. Liquidation & Transfer Sequence

### Phase 1: Pre-Emptive Liquidity Marshalling
1. **Consolidate Fiat Balances**: Move cash out of regional and secondary institutions into primary clearing accounts with high liquidity coverage ratios.
2. **Non-Custodial On-Ramp Channels**:
   - Utilize verified direct peer-to-peer settlement channels or regulated institutional on-ramps where daily limits are pre-cleared.
   - Convert fiat into liquid sovereign assets: **Bitcoin (BTC)** and verifiable, decentralized non-custodial assets.

### Phase 2: Route-to-Custody (Zero Counterparty Delay)
1. **Never Park on Centralized Exchanges (CEXs)**:
   - During a bank run, CEX banking rails are the first to experience regulatory freezes or withdrawal queuing.
   - Sweep funds directly from the acquisition point to pre-generated, air-gapped cold storage addresses.
2. **Stablecoin Prudence**:
   - If holding digital dollar liquidity, prioritize transparent, decentralized over-collateralized stablecoins (e.g., LUSD) rather than centralized tokens that contain blacklist/freeze smart contract functions.

---

## 3. Operational Invariants

- **Always Verify Addresses Out-of-Band**: Use hardware device screens (QR code or display) to verify addresses; never rely on clipboard contents on an internet-connected host.
- **Batching & UTXO Hygiene**: In Bitcoin, avoid creating a single massive UTXO or excessive micro-UTXOs; maintain balanced denominations for future discrete spending.
