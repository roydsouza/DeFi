---
type: primer
title: DeFi in Plain English
aliases: [Start Here, DeFi 101, Primer]
updated: 2026-12-01
checked: 2026-12-01
tags: [defi, primer, start-here]
---

🏠 [[index|Flight Deck]] › Foundations › DeFi in Plain English

# 🧭 DeFi in Plain English: Start Here

> [!abstract] In brief
> **DeFi ("decentralised finance") is financial plumbing built from public software instead of banks.** Programs called *smart contracts* run on public blockchains and do what banks and brokers do (swap, lend, borrow, earn interest), around the clock, for anyone with a wallet. As of 1 December 2026, about **$67 billion** sits in DeFi apps across all chains[1] and about **$282 billion** of dollar-pegged *stablecoins* circulate.[2] The catch: there's no bank to call when things go wrong, and theft is a real, recurring risk. This page gives you the five building blocks, the honest risks, and a reading path through the rest of the vault.

---

## 🧱 The five building blocks

```mermaid
flowchart LR
    W["👛 Wallet<br/>your keys,<br/>your identity"] --> S["💵 Stablecoins<br/>digital dollars"]
    S --> X["🔁 Exchanges (DEXs)<br/>swap one token<br/>for another"]
    S --> L["🏦 Lending<br/>deposit to earn,<br/>borrow against collateral"]
    W --> K["🥩 Staking<br/>help secure a chain,<br/>earn a reward"]
```

| Block | What it is, plainly | The bank equivalent | Deep dive |
|---|---|---|---|
| 👛 **Wallet** | A pair of keys: a public address (like an account number) and a private key (like a signature that can never be reset) | Your account plus your signature | [[Cold Custody and OPSEC]] · [[The Cryptographer's Toolkit]] |
| 💵 **Stablecoins** | Tokens that track the US dollar. Tether's USDT (about $173 billion) and Circle's USDC (about $69 billion) dominate[2] | Cash in a money-market account | [[Real World Assets]] |
| 🔁 **Decentralised exchanges** | Software pools of two tokens that price trades by formula, with no order book or broker | A currency exchange counter | [[Market Microstructure, Intents and MEV]] |
| 🏦 **Lending** | Deposit tokens to earn interest; borrow by locking up *more* value as collateral, which is sold automatically if prices fall | A savings account and a margin loan | [[How Vaults Are Built]] · [[Yield Maximization]] |
| 🥩 **Staking** | Lock a chain's token to help validate it, and earn a share of fees and new issuance | Interest for helping run the payment network | [[Yield Maximization]] |

**Where the money sits (✅, DeFiLlama, 2026-12-01):** Ethereum holds by far the most, about **$36 billion** of the roughly $67 billion total,[1] followed at a distance by Solana, Base (an Ethereum layer-2), BNB Chain and Tron. → [[Ecosystems Hub]]

---

## ⚠️ The honest risks

DeFi removes the middleman, and with it the safety net. The main ways people lose money:

| Risk | What happens | How people protect themselves |
|---|---|---|
| 🕳️ **Smart-contract bugs** | A flaw in the code lets someone drain the pool | Use old, audited, battle-tested protocols; keep amounts small |
| 🥷 **Hacks and stolen keys** | Attackers steal keys or trick signers | Hardware wallets, multisig, never blind-sign → [[Cold Custody and OPSEC]] |
| 📉 **Liquidation** | Collateral falls in price and is sold automatically | Borrow far below the limit, or don't borrow |
| 🪝 **Stablecoin de-peg** | A "dollar" token stops being worth a dollar | Prefer fully reserved, audited stablecoins |
| 🥪 **Front-running (MEV)** | Bots see your trade and squeeze it | Use intent-based or private-orderflow routes → [[Market Microstructure, Intents and MEV]] |
| ⚖️ **Regulation** | Rules change; apps block regions | Watch the [[Threat Matrix]] |

**How big is the theft problem? (🟡, Chainalysis)**
- In 2025, North Korea-linked hackers alone stole **$2 billion**, led by the February **Bybit** exploit at nearly $1.5 billion.[3]
- Then, on **29 October 2026**, about **$6.4 billion** left Binance hot wallets: "the largest theft in crypto history".[4] Chainalysis reports the attacker used "valid signed authorizations that allowed a Binance hot wallet to run attacker-deployed code"[4] That looks like an abuse of the new wallet-delegation features (EIP-7702) covered in [[Next-Gen Cryptographic Frontiers]] (🔮 our read; Chainalysis doesn't name the mechanism). About $2.8 billion had been frozen by 3 November.[4]
- **For perspective:** illicit activity is still under 1% of all crypto transaction volume.[3] But when it hits you, there's no refund desk.

> [!warning] Not financial advice
> This vault explains how the systems work. It doesn't recommend buying anything. Never put in money you can't afford to lose, and never type a seed phrase into a website.

---

## 🗺️ Three ways to read this vault

| If you are… | Read in this order |
|---|---|
| 🌱 **Curious, new to crypto** | this page → [[Decentralized Finance]] (the big picture) → [[The Ethereum Stack]] → [[Real World Assets]] → [[Cold Custody and OPSEC]] |
| 🔐 **A cryptographer** | [[The Cryptographer's Toolkit]] → [[Cryptography and Zero Knowledge]] → [[Polynomial Commitments]] → [[Next-Gen Cryptographic Frontiers]] → [[Quantum Readiness and Migration Radar]] |
| 🛡️ **Careful with money** | this page's risks → [[How Vaults Are Built]] → [[Yield Maximization]] → [[Threat Matrix]] → [[Watchtower and Canary Radar]] |

---

## 📖 Ten words that unlock everything
- **Blockchain:** a shared ledger many computers keep in sync; nobody can quietly edit it.
- **Smart contract:** a program on the blockchain that runs exactly as written.
- **Gas:** the fee to run a transaction.
- **Layer 2 (L2):** a faster, cheaper chain that settles back to a main chain like Ethereum.
- **Seed phrase:** 12 or 24 words that *are* your wallet. Anyone who has them owns your funds.
- **TVL (total value locked):** how much money sits in DeFi apps.
- **Liquidity pool:** a pot of two tokens that traders swap against.
- **Oracle:** a service that feeds real-world prices onto the chain.
- **Zero-knowledge proof:** proving something is true without revealing the details. → [[Cryptography and Zero Knowledge]]
- **Post-quantum:** cryptography designed to survive future quantum computers. → [[Quantum Readiness and Migration Radar]]

## 🔗 See also
[[index|Flight Deck]] · [[Decentralized Finance]] · [[Ecosystems Hub]] · [[Cryptography Hub]] · [[Markets and Yield Hub]] · [[Resilience Hub]] · [[Jump Points]]

## Sources

[1] https://api.llama.fi/v2/chains — DeFiLlama API: TVL by chain, fetched 2026-12-01 \(total of $67.4B summed by us across all chains\)
    > ""tvl": 36330406516.10833, "tokenSymbol": "ETH""
[2] https://stablecoins.llama.fi/stablecoins?includePrices=true — DeFiLlama stablecoins API, fetched 2026-12-01 \(total of $281.9B summed by us\)
    > ""symbol": "USDT", "circulating": {"peggedUSD": 173165975592.6592}"
    > ""symbol": "USDC", "circulating": {"peggedUSD": 68780378754.11858}"
[3] https://www.chainalysis.com/blog/2026-crypto-crime-report-introduction — Chainalysis: 2026 Crypto Crime Report introduction \(2025 data\)
    > "Stolen funds remained a major threat to the ecosystem in 2025, with DPRK‑linked hackers alone stealing $2 billion."
    > "most notably the February Bybit exploit, the largest digital heist in crypto history, at nearly $1.5 billion"
    > "illicit transactions still account for less than 1% of all overall crypto transaction volume"
[4] https://www.chainalysis.com/blog/binance-exploit-latest-findings-and-response — Chainalysis \(2026-10-30\): The $6.4 billion Binance hack
    > "Around 4:20 p.m. ET on October 29, 2026, funds began leaving Binance hot wallets across multiple blockchains. Unauthorized transfers totaled approximately $6.4 billion, the largest theft in crypto history."
    > "the attacker used an operational wallet funded through Tornado Cash to submit valid signed authorizations that allowed a Binance hot wallet to run attacker-deployed code"
    > "About $2.8 billion has been frozen as of 11:30 a.m. ET on November 3, 2026."
