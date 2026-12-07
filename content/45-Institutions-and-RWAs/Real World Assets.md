---
type: chapter
title: Real World Assets
subtitle: "The iceberg: $39 billion of the real world floats on public chains — and $352 billion more sits below the waterline"
tags: [defi, rwa, tokenization, treasuries, money-market-funds, gold, tokenized-stocks, private-credit, repo, canton, ethereum, solana, securitize, ondo, blackrock]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Institutions and RWAs Hub]] · companions: [[Institutions on Public Chains]] · [[The Ethereum Stack]] · [[The Solana Stack]]

# 🧊 Real World Assets
### *The iceberg: $39 billion of the real world floats on public chains, and $352 billion more sits below the waterline*

> [!abstract] The chapter in one breath
> "Tokenise everything!" has been crypto's most-repeated promise since about 2017: buildings, paintings, racehorses, your neighbour's lawnmower. In 2026 the promise is finally coming true, just not where anyone expected.
> - **The real-world assets actually getting traction are boring**: US Treasury funds, gold, dollar money-market funds and short-term credit. Tokenised real estate, the poster child of every 2018 conference, is a rounding error.
> - **Most "tokenised" value isn't on public chains at all.** The largest single pool, $309 billion of repo agreements, runs on **Canton**, a network built for banks.
> - **On the public chains, Ethereum dominates** with 43% of distributed RWAs. BNB Chain and Solana follow, and Stellar punches well above its weight.
>
> This chapter maps the iceberg: what's above water, what's below, which chains carry it, who the players are, and how a fund share actually becomes a token.
>
> *All numbers are from RWA.xyz's live data on 9 October 2026 unless noted.*

![The RWA Iceberg](rwa-iceberg.jpg)
*Figure 4.0: The RWA Iceberg — $39.0B distributed across public chains versus $352B represented on private bank plumbing (Canton & Provenance).*

---

## 🌊 Two numbers, two worlds: "distributed" vs "represented"

RWA.xyz, the industry's de facto scorekeeper, splits tokenised assets in two. It's the most useful distinction in the whole field:

| | **Distributed** | **Represented** |
|---|---|---|
| What it means | The token *is* how you hold and transfer the asset; anyone eligible can hold it in a wallet and move it on a public chain | The chain is a **record** of an asset whose ownership really lives elsewhere; transfers happen inside one institution's system |
| Size (Oct 2026) | **$39.0 billion**, about 5.2 million holders | **$352.0 billion** |
| Where | Ethereum, BNB Chain, Solana, Stellar, Avalanche, L2s… | **Canton** ($309B), **Provenance** ($24B), Avalanche, XRP Ledger |
| Examples | BlackRock BUIDL, Ondo USDY, Tether Gold, xStocks | Broadridge's repo platform, Figure's home-equity loans |
| DeFi-usable? | Often: as collateral, in vaults and pools | Rarely or never |

> [!tip] Why the distinction matters
> A $309-billion repo book on Canton is a big deal for the banks running it: faster, cheaper intraday repo. But you can't borrow against it on Aave, hold it in your wallet or swap it on Uniswap. **For anyone interested in DeFi, the $39 billion above the waterline is the real market.** The $352 billion below is a sign of where the banks' plumbing is heading.

---

## 🏆 What's actually getting traction (ranked)

![RWA Asset-Class Atlas](rwa-asset-class-atlas.svg)
*Figure 4.1: The Asset-Class Atlas — Proportional treemap of distributed RWAs by asset category as of October 2026.*

### 1. 🇺🇸 Tokenised Treasuries and money-market funds: **$14.95 billion** (38% of distributed)
The undisputed champion, for one reason: **on-chain cash needs a yield**. Stablecoins pay holders nothing, but a tokenised money-market fund pays the T-bill rate (about **3.4–3.9%** on 7-day yields this autumn) while staying on-chain, 24/7 transferable and usable as collateral.

| Token | Manager / platform | Value | Chains |
|---|---|---|---|
| **USYC** | Circle (Hashnote) | $2.40B | 3 |
| **USDY** | Ondo | $2.32B | 13, from Ethereum and Solana to Stellar, Sui, Aptos and Tempo |
| **BUIDL** | BlackRock / Securitize | $2.20B | 9 |
| **iBENJI** / **BENJI** | Franklin Templeton | $1.71B + $0.77B | Stellar, Ethereum, Solana, Arbitrum… |
| **WTGXX** | WisdomTree | $1.23B | 8 |
| **JLTXX** | J.P. Morgan Asset Management (Kinexys) | $0.74B | 2 |
| **USTB** | Invesco / Superstate | $0.60B | 3 |
| **CUMIU** | China Asset Management (Hong Kong) | $0.55B | 1 |
| **JTRSY**, **OUSG**, **TBILL**, **SWEEP** (State Street / Galaxy), **USTBL** (Spiko) | | $0.15–0.34B each | |

**Who uses them?**
- **Stablecoin issuers and DeFi protocols** park reserves in them. Ethena's USDtb is backed by BUIDL; Sky allocates billions to tokenised T-bills.
- **Exchanges and prime brokers** accept them as **margin collateral**.
- **DAOs and crypto treasuries** use them for cash management.
- **Institutions** use them for overnight and weekend liquidity.

They're the on-chain economy's savings account.

### 2. 💳 Credit: **$8.0 billion** distributed (+$37.6 billion represented)
Credit is the second-biggest above the waterline and the biggest below it.
- **Above water:**
  - **Maple's syrupUSDC** ($1.03B), an over-collateralised institutional lending pool;
  - **Janus Henderson's AAA CLO fund** (JAAA, $0.59B, about 6% yield, via Centrifuge);
  - **Blockstream's mining notes** (on Liquid, Bitcoin's sidechain);
  - Huma (payment-financing credit, mostly on Solana);
  - Securitize credit funds.
- **Top platforms:** STOKR ($1.54B), Maple ($1.0B), Centrifuge ($0.64B), Huma ($0.41B).
- **Below water:** **Figure's HELOC tokens** ($23.7B on Provenance), home-equity loans originated and financed on Figure's own chain. It's the largest live use of blockchain in US consumer lending.
- **Chains:** Ethereum $2.9B, Liquid $1.5B, **Solana $1.4B** (Solana's strongest RWA category), Avalanche $0.7B, Stellar $0.55B.

> [!warning] Read credit labels with a lawyer's eye
> Credit is where the tokenisation numbers get creative. A $11-billion "copper-gold project" token sits in the *represented* column. Valuing an unmined mine is an exercise in optimism, and a token doesn't make the ore more real. **The rule:** a token's value is only as good as the legal claim, the servicer and the valuation behind it.

### 3. 🥇 Commodities: **$5.2 billion**, and it's basically gold
- **Tether Gold (XAUT)**: $3.0B
- **Paxos Gold (PAXG)**: $1.8B
- then a long tail: Matrixdock, regional gold tokens and a couple of tokenised diamond collections.

Gold is the perfect RWA: fungible, vaulted, easy to audit, and loved by exactly the people who also love bearer assets. It lives almost entirely on **Ethereum** ($4.97B of the $5.2B). *(Represented commodities, mostly soy and oil receipts on the XRP Ledger, add another $3.2B.)*

### 4. 🎛️ Active strategies: **$4.1 billion**
These are funds that *do* something rather than just hold T-bills:
- **Spiko's euro overnight swap fund with Amundi** ($1.6B), Europe's tokenised cash product;
- **Ethena's staked USDe** ($1.2B), a basis trade in a token;
- **Bitwise's crypto carry fund** (about 13.5% 7-day yield);
- assorted delta-neutral vaults.

This is where TradFi fund wrappers and DeFi strategies meet in the middle.

### 5. 📈 Tokenised stocks: **$3.2 billion**, and the most *people*
Small in dollars, huge in reach: **4.3 million holders** and **$11 billion of monthly transfer volume**.

| Platform | Value |
|---|---|
| **Ondo Global Markets** | $0.91B |
| **bStocks** | $0.88B |
| **xStocks** (Backed / Kraken) | $0.59B |
| **Securitize** | $0.40B |
| **Robinhood** (stock tokens for EU users on its own L2) | $0.14B |

**Chains:** BNB Chain $1.17B, Ethereum $0.76B, Solana $0.49B, Avalanche $0.33B. Most tokens wrap US equities (Circle, Strategy, SpaceX via a feeder, S&P 500 ETFs) for **non-US investors** who can't easily buy them directly. Tokenised stocks are tokenisation's **distribution** story more than its efficiency story: they reach wallets that brokers don't.

### 6. 🏢 The disappointments: real estate, art and collectibles
- **Real estate**: **$0.23 billion** distributed.
- Private equity $1.3B and venture $1.0B are modest, mostly tokenised feeder funds.

Tokenising a building doesn't make it more liquid; it just makes its illiquidity visible on-chain. **Tokenisation adds liquidity only where a liquid market already wants to exist.** That's why T-bills and gold flourish, and duplexes don't.

### 7. 🧊 Below the waterline: repo on Canton, **$309 billion**
**Broadridge's Distributed Ledger Repo (DLR)** platform runs intraday repurchase agreements, banks lending cash against Treasuries, on **Canton**, the network built by Digital Asset for regulated institutions.
- It's by far the largest tokenised market in the world.
- It's permissioned, privacy-preserving by design, and invisible to DeFi.
- It's also where much of Wall Street's "real" blockchain volume lives.

Canton's pitch, privacy and atomic settlement among regulated parties, is the **direct competitor** to the "permissioned tokens on public chains" model of [[Institutions on Public Chains]]. Which model wins the next trillion is the biggest open question in this field.

---

## 🗺️ Which chains carry the RWAs?

![RWA Shipping Lanes](rwa-shipping-lanes.svg)
*Figure 4.2: RWA Shipping Lanes — Ports of public chains carrying distributed RWAs versus the private, walled harbor of Canton.*

**Distributed RWAs by network (RWA.xyz, 9 Oct 2026):**

| Network | Value | Share | # assets | What it's good for |
|---|---|---|---|---|
| **Ethereum** | $16.9B | **43.2%** | 2,848 | Everything. Treasuries, gold and credit live here; it's the institutional default and the deepest DeFi collateral market |
| **BNB Chain** | $5.8B | 14.9% | 2,719 | Tokenised stocks (the leader there) and Binance-adjacent distribution |
| **Solana** | $4.4B | 11.2% | 1,833 | Credit (Huma, OnRe), BUIDL, payments-adjacent RWAs, stock tokens |
| **Stellar** | $3.6B | 9.2% | 59 | **Franklin Templeton's** home chain since 2021: few assets, very large ones |
| **Avalanche** | $1.7B | 4.4% | 803 | Institutional subnets, credit, Aave V4 spokes |
| **Liquid** | $1.55B | 4.0% | 9 | Bitcoin sidechain; Blockstream mining notes (STOKR) |
| **Arbitrum** | $0.93B | 2.4% | **5,382** | The *most* assets by count, mostly tokenised stocks; Robinhood's chain is built on its stack |
| ZKsync Era, Polygon, XRP Ledger, Monad, Base | $0.36–0.95B each | | | Specialised issuers and new entrants |

**And Cardano?** It doesn't appear in RWA.xyz's top tables. Cardano's RWA story is an aspiration so far, built on **Midnight's** privacy-with-compliance pitch and its newer stablecoin and bridge connections (see [[Institutions on Public Chains]]).

---

## 👥 The key players

| Role | Leaders |
|---|---|
| **Asset managers** (whose funds are tokenised) | Franklin Templeton, Circle, BlackRock, WisdomTree, J.P. Morgan AM, Invesco, China AMC, BNY, State Street, Janus Henderson, Amundi (with Spiko) |
| **Tokenisation platforms** (who make the tokens) | **Securitize** ($4.5B, BlackRock's partner), **Ondo** ($3.9B, 460 assets), Spiko, Franklin's Benji, Paxos, STOKR, Centrifuge, Maple, Superstate, Libeara, Backed (xStocks), Figure (Provenance) |
| **Infrastructure** | **Chainlink** (NAV and price oracles, CCIP), **Canton / Digital Asset**, **Broadridge**, **DTCC**, LayerZero (omnichain tokens), Plume (an RWA-focused chain) |
| **DeFi venues that accept RWAs** | **Aave Horizon** and V4 spokes, **Morpho**, **Sky / Spark**, **Ethena** (USDtb), Pendle (yield-splitting RWA tokens), Maple |

---

## ⚙️ How a fund share becomes a token: the mechanics

![Life of a Tokenised Fund Share](rwa-lifecycle-fund-share.svg)
*Figure 4.3: Life of a Tokenised Fund Share — The 6-step lifecycle from KYC and allowlisting to mint, DeFi secondary use, and redemption.*

1. **The legal wrapper is still a normal fund.** BUIDL is a BVI fund, BENJI a US-registered money fund, USDY a note issued by an Ondo entity. Tokenisation doesn't change the asset; it changes **the register and the rails**.
2. **The token is permissioned.** On Ethereum, many use **ERC-3643 (T-REX)**, a standard for tokens that check identity on every transfer; others use custom allowlists. On Solana, **Token-2022** transfer hooks and permanent delegates do the same job. *Some* yield tokens, Ondo's USDY among them, are freely transferable after a holding period, which is what makes them DeFi-friendly.
3. **The register can be the chain itself.** For funds like BENJI, the blockchain record is the **official shareholder register**. The token is the asset, not a receipt.
4. **NAV and oracles.** Funds publish their net asset value on-chain, usually through Chainlink. Lending markets price RWA collateral with those feeds, so a bad NAV is an oracle exploit with a pinstripe suit on.
5. **Asynchronous redemption.** Real T-bills settle on business days, so redemptions are **requests** settled later (ERC-7540), while instant liquidity comes from secondary markets or from issuers' own instant-redemption buffers.
6. **The freeze button.** The transfer agent can freeze or reassign tokens for compliance and court orders. That's a feature to regulators and a risk to DeFi protocols holding them as collateral.

---

## 🔭 Where this is going

| Horizon | Expect | Why |
|---|---|---|
| **Now–2027** | Tokenised Treasuries keep growing as **stablecoin reserves and collateral**; GENIUS-regulated stablecoins hold T-bills, increasingly in tokenised form | The on-chain dollar wants a yield-bearing twin, and regulators want both to be boring |
| **2026–27** | **DTCC tokenisation** in full production; tokenised **equities** grow for non-US access; US-regulated on-chain equity trading pilots | When the central securities depository tokenises, stocks follow |
| **2027+** | **Collateral mobility**: one tokenised fund share used as margin at an exchange, collateral in DeFi and repo with a bank, without moving through three back offices | The real economic prize of tokenisation: tens of billions in capital efficiency |
| **The contest** | **Canton-style permissioned networks** versus **public chains with permissioned tokens** | Banks like Canton's privacy; asset managers like Ethereum's reach. Expect bridges between the two, and a long fight over which is the "home" |
| **Wildcards** | Private credit's first serious on-chain default; a NAV oracle failure; real estate finding a model that actually works (likely debt, not deeds) | Every asset class gets its stress test eventually. Credit's will be the most instructive |

> [!quote] Where this is all going: Galena's read
> The RWA revolution arrived disguised as a **money-market fund**. That isn't a disappointment; it's how infrastructure always wins: first the boring, liquid, high-trust assets, then everything else. Treasuries and gold proved the rails. Stocks are proving the distribution. Credit will prove (or disprove) the risk management.
>
> On the public chains, **Ethereum is the harbour** and will stay so for anything that needs DeFi collateral depth. **Solana** is carving out credit and payments-adjacent assets. **Stellar** quietly hosts Franklin's giants. And below the waterline, **Canton** is building the private road the banks would rather use. The next five years decide whether those roads connect, or whether the real world ends up with two internets of value.

---

## 📚 Sources (fetched 9 October 2026)
- **RWA.xyz** (live page data): [Overview](https://app.rwa.xyz/) (distributed $39.0B; represented $352.0B; networks, managers and platforms; asset classes) · [Treasuries](https://app.rwa.xyz/treasuries) ($14.95B; top funds and yields) · [Credit](https://app.rwa.xyz/credit) · [Commodities](https://app.rwa.xyz/commodities) · [Stocks](https://app.rwa.xyz/stocks) · [Active strategies](https://app.rwa.xyz/active-strategies) · [Distributed vs represented framework](https://rwa.xyz/blog/a-new-framework-for-tokenized-assets-distributed-and-repres)
- **DefiLlama** (RWA-category protocols by chain, via API): [defillama.com](https://defillama.com/)
- **DTCC tokenisation:** [DTCC news, July 2026](https://www.dtcc.com/news/2026/july/15/dtcc-turns-tokenization-into-reality)
- **Institutional context:** see [[Institutions on Public Chains]]

---
**Related:** [[Institutions and RWAs Hub]] · [[Institutions on Public Chains]] · [[The Ethereum Stack]] · [[The Solana Stack]] · [[Markets and Yield Hub]] · [[Yield Maximization]]
