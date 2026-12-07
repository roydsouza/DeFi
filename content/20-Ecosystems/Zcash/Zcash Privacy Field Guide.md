---
type: guide
title: Zcash Privacy Field Guide
subtitle: "Getting into ZEC, staying shielded, and getting out again — without leaving footprints on the way in or out"
tags: [defi, zcash, zec, privacy, opsec, shielded, near-intents, maya, wallets, field-guide]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Zcash]] · companion: [[The Zcash Story]] · see also: [[Cold Custody and OPSEC]]

# 🧭 Zcash Privacy Field Guide
### *Getting into ZEC, staying shielded, and getting out again, without leaving footprints on the way in or out*

> [!abstract] The one rule that matters
> **Zcash's privacy lives inside the shielded pool. The doors are where you get seen.**
>
> A payment from one shielded address to another reveals nothing on-chain: not who, not how much. Privacy is lost almost entirely **at the edges**:
> - when ZEC enters from a transparent address or an exchange;
> - when it leaves to one;
> - when the **amounts and timing** on the way in match the amounts and timing on the way out.
>
> Treat the shielded pool as a quiet room with two doors, and be careful at the doors.

> [!warning] Privacy is legal; evasion isn't
> - Financial privacy is a legitimate right and a sensible security practice: it protects you from thieves, stalkers, data brokers and competitors.
> - It doesn't change your **legal obligations**. Keep your own records and report taxes where you live.
> - Zcash's **viewing keys** let you prove your own transactions to an accountant or tax authority without exposing anything else (see "Selective disclosure" below).
> - This guide is about **not leaking your financial life to the whole internet**, not about hiding from lawful obligations.

![The Quiet Room with Two Doors](zcash-quiet-room.svg)
*Figure 5.4: The Quiet Room with Two Doors — Operational security rules: cryptographic shielding within the room, and OPSEC discipline at entrance and exit hallways.*

---

## 1 · The privacy model in plain English

| Transaction type | What the world sees |
|---|---|
| **Shielded → shielded** (z→z) | That *a* shielded transaction happened and its fee. **Nothing else**: no sender, recipient or amount |
| **Transparent → shielded** ("shielding") | The transparent address and the **amount entering**; the destination stays hidden |
| **Shielded → transparent** ("deshielding") | The **amount leaving** and the transparent destination; the source stays hidden |
| **Transparent → transparent** | Everything, exactly like Bitcoin |

The **anonymity set** (the crowd you hide in) is every note in the pool, currently about **4.9 million ZEC across the shielded pools** (Ironwood and the Orchard and Sapling remainders). The bigger and busier the pool, the better everyone's privacy, which is why using shielded ZEC is, in a small way, a public good.

---

## 2 · Choosing a wallet

| Wallet | Type | Notes |
|---|---|---|
| **Zodl** (formerly Zashi; by ZODL) | Mobile | Shielded by default; **auto-shields** incoming transparent funds; built-in private swaps via **NEAR Intents**; quantum-recoverable keys rolling out |
| **Zingo** | Mobile / desktop | Shielded-first, power-user friendly |
| **Ywallet** | Mobile / desktop | Fast sync, multi-account, advanced controls |
| **Keystone** | Hardware (air-gapped, QR) | **Signs shielded transactions offline**; pair it with a compatible wallet for cold storage |
| **Zebra + Zallet** | Full node + wallet | Maximum sovereignty: your own node, your own view of the chain |

**General hardware-wallet note:** check that a device supports *shielded* signing for the current pool (Ironwood). Some popular hardware wallets support only transparent ZEC.

---

## 3 · Getting IN with privacy

![Three Entrances](zcash-three-entrances.svg)
*Figure 5.5: Three Entrances — Privacy scorecards and metadata exposure comparison across primary on-ramps.*

### Route A · Exchange → transparent address → shield
The classic route.
1. Buy ZEC on a regulated exchange.
2. Withdraw to a transparent address in your wallet.
3. **Shield** it.

**What leaks:** the exchange knows you bought ZEC, and the chain shows that address shielding that amount at that time. Modern wallets like Zodl auto-shield, which helps, but the *link* between "this exchange account" and "this shielding event" is visible to anyone watching.

### Route B · Exchange → shielded (unified) address directly
Better. Some exchanges now support **withdrawals to shielded or unified addresses**; check yours, since support varies and changes. The exchange still knows you withdrew, but the chain shows no transparent hop, and the funds land in the pool at once.

### Route C · Swap another asset directly into shielded ZEC
Best for many people.
1. In **Zodl**, use **swap to ZEC**: it routes BTC, ETH, SOL or USDC through **NEAR Intents** and delivers **shielded ZEC**, with no exchange account.
2. **Maya Protocol** (and SwapKit-based wallets) offers a decentralised alternative.

**What leaks:** your **source-chain** transaction (the BTC or ETH you sent) is public on *that* chain, along with the swap's timing and amount. A Maya contributor has said it plainly: cross-chain shielded swaps **still leak metadata outside Zcash**. The shielded side is private; the other side isn't.

### Route D · Mining or being paid in shielded ZEC
If someone pays you directly to a shielded address, there's no entrance footprint at all. Ask to be paid shielded.

---

## 4 · Staying private inside the pool

- **Prefer shielded-to-shielded.** Every payment you make or receive inside the pool strengthens your privacy and everyone else's.
- **Use the current pool.** Move any old **Orchard** or Sapling balances to **Ironwood** (wallets prompt you). The migration through the turnstile is private in the sense that it stays shielded, but large, distinctive amounts are recognisable, so consider splitting them.
- **Use the encrypted memo** for invoices and notes; it's private to the recipient.
- **Network privacy:** your wallet talks to a light-wallet server, which can see your **IP address** and your query timing. Use your wallet's **Tor** option where available, a trusted VPN, or your own Zebra node.

---

## 5 · Getting OUT with privacy

The mirror image of section 3:
- **Deshield to a transparent address, then exchange:** the chain shows the amount leaving and the destination.
- **Swap out via NEAR Intents or Maya** to BTC, ETH or stablecoins: private on the Zcash side, public on the destination chain.
- **Pay merchants directly** from shielded ZEC: no exit at all.

---

## 6 · The five classic mistakes (and how to avoid them)

> [!danger] How people undo their own privacy
> 1. **Round-trip matching.** You shield 13.37 ZEC at 10:02 and deshield 13.37 ZEC at 10:05. Congratulations: you've linked them. **Fix:** different amounts, and **time** between entry and exit (days, not minutes).
> 2. **Address reuse.** Reusing a transparent address links every deposit and withdrawal through it. **Fix:** fresh addresses (wallets do this for you), and keep your activity shielded.
> 3. **Exchange-to-exchange "laundering" by ZEC.** Buying on one exchange, shielding briefly and depositing the same amount at another is trivially linkable by timing and amount, and it's exactly the pattern that gets accounts flagged. Don't.
> 4. **Leaking off-chain.** Posting your unified address on social media next to your name, or emailing a screenshot of your balance, undoes everything. **Fix:** treat addresses as you'd treat a bank account number.
> 5. **Ignoring the network layer.** Shielded transactions hide amounts, not your IP address. **Fix:** Tor, VPN or your own node.

---

## 7 · Selective disclosure: privacy with receipts

Zcash lets you share a **viewing key**:
- an **incoming viewing key** shows only payments *to* you;
- a **full viewing key** shows incoming and outgoing.

Either lets an accountant, auditor or tax authority see **your** transactions, and nobody else's, without the power to spend. It's how private money stays compatible with honest bookkeeping, and it's the argument regulators most need to hear (see the EU discussion in [[The Zcash Story]]).

---

## 8 · Quantum hygiene

- Use a wallet with **quantum-recoverable keys** (ZIP 2005; rolling out since mid-2026), so that if elliptic curves ever break, your funds can be recovered and moved to a safe pool.
- Expect a **post-quantum pool** around 2027 (target), and plan to migrate when it ships.
- For very long-term storage, remember that "harvest now, decrypt later" threatens **privacy** (old ciphertexts) before it threatens **funds**. Tachyon's ML-KEM upgrade addresses this.

---

## 9 · Regulatory map (October 2026)

| Region | Status for individuals | Status for platforms |
|---|---|---|
| **US** | Legal to hold and use; **spot ZEC ETF** (Grayscale ZCSH) listed; more filings pending | Major exchanges list ZEC (mostly transparent deposits) |
| **EU** | Legal to hold, self-custody and transact | **From 10 July 2027 (AMLR Art. 79)**, regulated exchanges and custodians may not list, trade or custody "anonymity-enhancing" coins. Expect EU delistings before then |
| **Elsewhere** | Varies: some jurisdictions have pressured exchanges to delist privacy coins | Check your local exchange's policy |

---

## 📚 Sources (checked 9 October 2026)
- [CoinDesk: Zashi taps NEAR Intents for private swaps](https://www.coindesk.com/markets/2025/10/09/near-intents-activity-spikes-as-zcash-s-zashi-wallet-taps-it-for-private-swaps) · [ECC: Zashi swaps, a decentralised on-ramp](https://electriccoin.co/blog/zashi-swaps-decentralized-on-ramp-is-live/) · [ECC: Zcash + Maya](https://electriccoin.co/blog/zcash-maya-privacy-self-sovereignty-and-decentralization/)
- [Crypto Adventure: Maya contributor on cross-chain metadata leakage](https://cryptoadventure.com/maya-contributor-cross-chain-shielded-zec-swaps-still-leak-metadata-outside-zcash/)
- [crypto.news: about 30% of supply shielded](https://crypto.news/why-30-of-zcash-supply-is-now-in-the-shielded-pool/) · [CryptoTicker: is your ZEC still in Orchard?](https://cryptoticker.io/en/zcash-orchard-pool-migrate-zec-balance/)
- [didit: EU AMLR requirements for CASPs](https://didit.me/blog/amlr-crypto-casp-requirements/)
- [CoinDesk: quantum-recoverable wallets](https://www.coindesk.com/tech/2026/05/08/zcash-to-roll-out-quantum-recoverable-wallets-within-a-month-go-quantum-proof-by-2027)

---
**Related:** [[The Zcash Story]] · [[Zcash]] · [[Cold Custody and OPSEC]] · [[Off-Grid Comms and Settlement]]
