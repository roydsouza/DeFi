---
type: topic-note
title: Threat Matrix & Systemic Canaries
updated: 2026-12-01
tags: [resilience, threat-matrix, canaries, risk]
---

# ⚠️ Threat Matrix & Systemic Canaries

> [!abstract] In brief
> Severe-but-possible disruptions (capital controls, bank freezes, grid and internet failures, conflict) ranked by tier, each with **observable warning signs** and a **graduated response** rather than a panic button. It feeds the playbooks in [[Resilience Hub]].

This matrix categorizes severe macro disruptions, identifying **observable canaries** and **graduated responses** rather than relying on an all-or-nothing panic toggle.

---

## 1. Scenario Categories

| Scenario Tier | Core Vulnerability | Key Indicators / Canaries | Operational Posture | Reversibility |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Domestic Financial Repression** | TradFi capital controls, daily withdrawal caps, digital surveillance (programmable CBDCs). | Legislative draftings, sudden banking holidays, yield caps, emergency executive orders. | Rotate non-essential fiat into non-custodial Bitcoin & stablecoins via decentralized liquidity pools. | High (assets can be reconverted or held). |
| **Tier 2: Banking / Credit System Freezes** | Systemic insolvency, clearinghouse failure, bank bail-ins under Dodd-Frank / FDIC resolution regimes. | CDS spreads on major prime brokers spiking, interbank repo market rate freezes. | Move liquid funds off exchange custody; verify self-custody multisig quorum. | High. |
| **Tier 3: Grid / Telecommunications Severance** | Widespread electrical grid failure, subsea internet cable cutting, regional ISP partitioning. | BGP routing collapses, widespread telecommunication blackouts, DNS hijacks. | Rely on Blockstream Satellite receivers; prepare local radio mesh nodes (Meshtastic); deploy physical cash/barter reserves. | Moderate (involves physical operational shifts). |
| **Tier 4: Kinetic / Geopolitical Escalation** | Major military conflict, nuclear exchange, severe civil disruption. | Strategic petroleum reserve depletion, DEFCON elevation, embassy evacuations, martial law declarations. | Enact emergency evacuation protocols; secure air-gapped seed plates; activate offline emergency runbooks. | Low (relocation and survival posture). |

---

## 2. Canary Evaluation Protocol

Before taking irreversible financial actions:
1. **Corroborate Sources**: Never trigger capital relocation based on a single news source or social media alert. Confirm through verifiable raw signals (bond spreads, mempool spikes, satellite telemetries).
2. **Execute Graduated Tranches**: Move capital in measured percentages (e.g., 20% $\rightarrow$ 50% $\rightarrow$ 100%) rather than binary all-in conversions.
3. **Avoid Counterparty Traps**: Do not "flee" to centralized exchanges (CEXs) during a banking run; exchanges are subject to the same emergency freezing orders as commercial banks.
