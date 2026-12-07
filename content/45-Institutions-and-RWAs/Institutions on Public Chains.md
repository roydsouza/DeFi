---
type: chapter
title: Institutions on Public Chains
subtitle: "The suits arrive at the bazaar: how banks, asset managers and payment giants are using Ethereum, Solana and Cardano — and who's winning"
tags: [defi, institutions, tradfi, etf, stablecoins, deposit-tokens, tokenization, ethereum, solana, cardano, genius-act, dtcc, jpmorgan, blackrock]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Institutions and RWAs Hub]] · companions: [[The Ethereum Stack]] · [[The Solana Stack]] · [[Real World Assets]]

# 🏛️ Institutions on Public Chains
### *The suits arrive at the bazaar: how banks, asset managers and payment giants are using Ethereum, Solana and Cardano, and who's winning*

> [!abstract] The chapter in one breath
> For a decade, banks said "blockchain, not Bitcoin". They built private ledgers that nobody used and wrote white papers that nobody read. Then, somewhere between 2024 and 2026, they quietly gave up and moved onto the **public chains**.
> - JPMorgan's dollar deposit token runs on **Base**.
> - BlackRock's money-market fund lives on **nine** networks.
> - The **DTCC**, the plumbing under nearly every US securities trade, ran live tokenised settlements in July 2026.
> - A $50 million commercial paper deal settled on **Solana**, in USDC.
>
> This chapter maps the five ways institutions use permissionless chains, names the top players on **Ethereum**, **Solana** and **Cardano**, and asks the awkward question underneath it all: *if the bank still controls the token, how "permissionless" is any of this?*
>
> *Figures are as of 9 October 2026. Tokenisation data comes from RWA.xyz's live league tables, DeFi data from DefiLlama, and corporate facts from the companies' own announcements (sources at the end).*

![[suits-at-the-bazaar.jpg]]

---

## 🎬 Opening scene: 11 December 2025

On a Thursday in December 2025, JPMorgan did something its own blockchain unit would once have called unthinkable.
- It arranged a **$50 million commercial paper issuance for Galaxy Digital**, issued as a token on **Solana**, a public chain best known for dog-themed memecoins.
- The buyers were **Coinbase** and **Franklin Templeton**.
- The issue and the redemption both settled in **USDC**.
- JPMorgan created the token and ran **delivery-versus-payment**: the paper and the cash swap atomically, or not at all.

It was small and it was an experiment. It was also a confession: the bank had concluded that **the public network was the better place to settle**.

That's the story of this chapter. Institutions didn't come to DeFi for the yield or the memes. They came for three things public chains do better than anything they could build themselves:
1. **One shared ledger that every counterparty already uses**, so nobody has to join a consortium;
2. **Atomic settlement**: asset and payment move together, around the clock, in seconds;
3. **Programmability**: money that carries its own rules, and collateral that works across venues without a back office reconciling it at 3 a.m.

---

## 🧭 The pattern: permissioned tokens on permissionless rails

Almost every institutional product in this chapter follows one design. Once you see it, you see it everywhere.

> [!important] The institutional pattern
> **The rails are public. The token is permissioned.**
> - The chain is public. Anyone can read it, and the bank doesn't have to trust a consortium operator.
> - The token isn't. Only KYC-verified wallets can hold it (an **allowlist**), the issuer can **freeze** or **claw back** (on Solana, a Token-2022 *permanent delegate*), and transfers may call compliance code (*transfer hooks*).
>
> JPMorgan's JPMD, BlackRock's BUIDL, SocGen's USDCV and most tokenised funds work this way. Think of it as a **private club with a public street address**: anyone can see the door, but only members get in.

The interesting tension, explored at the end of the chapter, is what happens where the club meets the bazaar: when a permissioned fund token is used as collateral in a permissionless lending market.

---

## 🗂️ The five ways institutions use public chains

![[five-doors-in.svg]]

### Door 1 · Hold the asset: ETFs and treasury companies

The simplest institutional exposure isn't on-chain at all: it's an exchange-traded fund that holds the coins for you. In 2026 the ETFs grew a new feature, **staking**, so ETF holders now earn the network's own yield.

| Chain | What exists (October 2026) |
|---|---|
| **Ethereum** | **BlackRock's iShares Ethereum Trust (ETHA)**, about **$8.7B** in net assets, the largest. In March 2026 BlackRock added the **iShares Staked Ethereum Trust (ETHB)**, its first crypto fund that stakes and passes the rewards on. **Grayscale's** Ethereum Staking Mini ETF and others followed after 2026's regulatory change. |
| **Solana** | **Bitwise BSOL**, the first US spot Solana ETP, opened on **28 October 2025** with **staking built in** (managed with Helius) and had the strongest ETF debut of 2025. Several issuers followed. |
| **Cardano** | **No US spot ADA ETF yet.** ADA's CME futures completed their six-month seasoning in August 2026, which opened the door. Grayscale withdrew its filing, but Bitwise, Canary, VanEck, 21Shares and others still have active applications, with the earliest SEC decision window around **late October 2026**. |

**Treasury companies** are the other way to hold: public companies whose main business has become owning a crypto asset, often staking it and sometimes lending it out.
- On **Ethereum**, **BitMine** and **SharpLink** are the giants, with roughly **4 million ETH** between them by recent counts, well over 3% of all ETH.
- On **Solana**, **Forward Industries** and **DeFi Development Corp** run so much staked SOL that DefiLlama lists their staking as liquid-staking protocols in their own right.
- It's the MicroStrategy playbook applied to proof-of-stake assets, with the twist that the treasury *earns* its own yield.

### Door 2 · Issue money: stablecoins and deposit tokens

Money is the killer app, and every kind of institution wants to be its issuer. About **$294–305 billion** of stablecoins exist (RWA.xyz and DefiLlama differ slightly). Here's the institutional cast:

| Issuer | Token | Chains (main) | What's notable |
|---|---|---|---|
| **Tether** | USDT | Tron, Ethereum, Solana, many more | The largest by far, at about $184B; increasingly dominant in emerging markets |
| **Circle** | USDC, EURC | Ethereum, Solana, Base, and its own L1 **Arc** | The "regulated" dollar of DeFi. **CCTP** burns on one chain and mints on another. Arc is Circle's own chain for stablecoin finance |
| **PayPal / Paxos** | PYUSD | Ethereum, Solana | A consumer payments brand on public rails |
| **Paxos / Global Dollar consortium** | USDG | Solana, Ethereum | Backed by a consortium including Robinhood and Kraken |
| **Société Générale-FORGE** | **EURCV**, **USDCV** | Ethereum, Solana, XRPL, Stellar | A G-SIB issuing on public chains. USDCV launched in June 2025 with **BNY** as custodian |
| **JPMorgan (Kinexys)** | **JPMD** deposit token | **Base** | Not a stablecoin but a **tokenised bank deposit**: a claim on JPMorgan itself, live for institutional clients on a *public* L2 |
| **Bank consortia** | e.g. *Hazel Network* (Custodia and Vantage Bank) | Ethereum | An FDIC-insured tokenised deposit *inside* the consortium that becomes a GENIUS-compliant stablecoin when it leaves |

> [!tip] Stablecoin vs. deposit token: the distinction that will matter
> - A **stablecoin** is a claim on a *reserve* (T-bills and cash held by the issuer).
> - A **deposit token** is a claim on a *bank*, so it's covered by the bank's balance sheet, regulation and, in principle, deposit insurance.
>
> Deposit tokens can pay interest and plug into bank systems; stablecoins move more freely. Expect both to coexist: deposit tokens for institutions' own money, stablecoins for money leaving the bank's walls.

**The rulebook (US).** The **GENIUS Act** (signed July 2025) is the first federal stablecoin law. It requires 1:1 reserves in cash and short T-bills, a federal licence above $10B, and state regimes below that if they're certified equivalent. Regulators spent 2026 writing the rules (OCC, FDIC, Treasury; a major final rule appeared in the Federal Register in August 2026). The law takes effect by **18 January 2027** at the latest. Its sibling, the **CLARITY Act** on market structure, passed the House in 2025 but is **still stuck in the Senate**. Europe's **MiCA** has been fully in force since end-2024.

### Door 3 · Tokenise: funds, stocks and bonds

This is the busiest door, and it gets its own chapter, [[Real World Assets]]. The headline numbers from **RWA.xyz**:
- **$39.0 billion** of real-world assets are *distributed* on-chain, held by about **5.2 million** holders.
- Another **$352 billion** is *represented*: recorded on chains (mostly private ones) but not freely transferable.
- **Tokenised US Treasuries** lead at **$14.95 billion**.

The institutional league table for tokenised Treasuries, by manager:

| Manager | Value | Flagship |
|---|---|---|
| **Franklin Templeton** | $2.61B | BENJI / iBENJI (the first US fund recorded on a public chain, back in 2021) |
| **Circle** | $2.40B | USYC |
| **BlackRock** | $2.25B | **BUIDL**, on 9 networks including Ethereum, Solana, BNB, Arbitrum, Optimism, Polygon, Avalanche, Aptos and Tempo |
| **WisdomTree** | $1.23B | WTGXX |
| **J.P. Morgan Asset Management** | $0.84B | **JLTXX**, the *OnChain Liquidity-Token* money-market fund, moving $50–250M blocks on Ethereum this autumn |
| **Invesco** | $0.60B | USTB |
| **China Asset Management** | $0.57B | CUMIU (Hong Kong) |
| **BNY Mellon** | $0.29B | |
| **State Street** (with Galaxy) | $0.18B | SWEEP |

By **platform** (who tokenises), the leaders are **Securitize** (BlackRock's partner, $4.5B across all asset classes), **Ondo** ($3.9B), Spiko, Franklin's Benji platform, Circle, Paxos and Centrifuge.

**And the plumbing itself is tokenising.** In **July 2026 the DTCC**, which settles nearly every US securities trade, converted DTC-held securities into tokens and used them in live production trades. More than 30 firms took part, including BlackRock, Goldman Sachs, JPMorgan, Nasdaq, Circle and Chainlink, and the full service is opening in **October 2026**. When the DTCC tokenises, tokenisation stops being an experiment.

### Door 4 · Settle and pay
- **Visa** settles with partners in **USDC on Ethereum and Solana**. Stablecoins have become plumbing inside the world's largest card network.
- **JPMorgan's DvP on Solana**, the opening scene, is the template for securities settling against stablecoins. The **Solana Foundation** has since launched a DvP settlement programme with JPMorgan's input.
- **Purpose-built payment chains** have arrived from the payments giants themselves:
  - **Circle's Arc** is live, and Aave V4 deployed a market there in September 2026;
  - **Stripe**, having bought the stablecoin platform Bridge, incubated **Tempo**, a payments-first L1 that BUIDL and Ondo's USDY have already expanded to.
  
  These aren't the public chains of this book's title, but they settle into and bridge out to Ethereum and Solana constantly.

### Door 5 · Use DeFi directly
The boldest door: institutions using permissionless protocols themselves.
- **Aave Horizon** (August 2025) is a permissioned market *inside* Aave where institutions borrow stablecoins against tokenised Treasuries and credit funds. Aave V4's hub-and-spoke design makes such permissioned spokes routine.
- **Morpho** powers **Coinbase's** bitcoin-backed loans on Base: a public company's retail lending product running on a permissionless DeFi protocol.
- **Maple** ($2.8B on Ethereum) has rebuilt institutional credit on-chain; **Spark** allocates Sky's billions across DeFi and RWAs.
- **BUIDL as collateral.** Ethena's **USDtb** ($470M) is backed largely by BUIDL; fund tokens increasingly serve as collateral and reserves for DeFi stablecoins. Where the club meets the bazaar, this is the bridge.

---

## 🗺️ The chain-by-chain atlas

![[where-the-money-lives.svg]]

### Ethereum: the institutional default
- **Market share:** **43.2%** of all distributed RWAs ($16.9B, RWA.xyz), about **half of all stablecoins** (DefiLlama), and the deepest DeFi ($51B TVL).
- **Top players:**
  - BlackRock (BUIDL, ETHA, ETHB), Franklin Templeton, JPMorgan (JLTXX on mainnet, **JPMD on Base**), WisdomTree, Invesco, SocGen-FORGE;
  - Securitize, Ondo and Superstate as platforms;
  - Maple, Aave Horizon and Spark as DeFi venues;
  - BitMine and SharpLink as treasuries;
  - Coinbase across the board, via Base.
- **Why it wins:** neutrality, the deepest liquidity, the longest record and the biggest audit industry. For a compliance officer, "nobody got fired for choosing Ethereum".

### Solana: the challenger with speed
- **Market share:** **11.2%** of distributed RWAs ($4.4B across 1,833 tokenised assets; by *count*, Arbitrum leads with more than 5,000, mostly tokenised stocks) and about 5% of stablecoins.
- **Top players:**
  - JPMorgan (the Galaxy commercial paper, DvP);
  - BlackRock (BUIDL, about $0.9B here);
  - Franklin Templeton;
  - PayPal (PYUSD), Paxos and Global Dollar (USDG), SocGen (USDCV/EURCV);
  - Visa (USDC settlement);
  - Bitwise and other ETF issuers (staking ETFs);
  - Forward Industries and DeFi Development Corp (treasuries);
  - OnRe and Huma (RWA credit protocols, $0.3B each on DefiLlama).
- **Why it wins:** speed and cost for payments and settlement, and Token-2022's compliance features: transfer hooks, permanent delegates and confidential transfers (see [[The Solana Stack]]).

### Cardano: the honest assessment
Cardano has many devoted fans and a careful, research-first engineering culture, but **institutional DeFi on Cardano is small**. DefiLlama puts all of Cardano's DeFi at about **$66 million** (Minswap, Liqwid, Indigo, the Djed stablecoin and others). Cardano doesn't appear in RWA.xyz's top twelve networks for tokenised assets. Its institutional story runs through three other threads:
1. **Midnight**, Cardano's privacy-focused partner chain. It uses zero-knowledge proofs for **"rational privacy"**: confidential by default, with selective disclosure for regulators. It launched in 2026 with a dual-token model and a set of **institutional validators**. It's Cardano's clearest pitch to institutions that need confidentiality *and* compliance.
2. **Stablecoins and connectivity.** **USDCx** brought a Circle-backed dollar to Cardano in 2026, and **LayerZero** integrated in March 2026, connecting Cardano to the omnichain liquidity where institutional money already sits.
3. **ETFs.** ADA became ETF-eligible after futures seasoning in August 2026, and several issuers are waiting on the SEC.

> [!quote] Galena's read on Cardano
> Cardano's institutional bet is **privacy with compliance** (Midnight) and **formal methods** (the culture that produced Ouroboros and Plutus). Both are things institutions say they want. The test of the next two years is whether that turns into the dull, essential stuff: a tokenised fund, a bank stablecoin, a settlement programme. Until then, Cardano is a well-designed pavilion that the suits admire on their way to the Ethereum stalls.

---

## ⚖️ Frictions and fault lines

1. **The freeze button.** Every permissioned token can be frozen, so institutional DeFi carries **issuer risk** that pure DeFi doesn't. A lending market holding BUIDL collateral depends on BlackRock's transfer agent as much as on its smart contracts.
2. **Privacy.** Public ledgers show positions to competitors. The answers are Solana's confidential transfers (re-enabled in June 2026 but not yet switched on by major issuers), Cardano's Midnight, Ethereum privacy L2s and zero-knowledge compliance proofs. Each is promising and none is mainstream yet.
3. **Legal finality versus chain finality.** A token transfer is final after 13 minutes on Ethereum or about 150 ms on Solana (after Alpenglow). Whether it's *legally* final is a question for lawyers in each jurisdiction. The DTCC and SocGen work matters precisely because it fits tokens into existing legal frameworks.
4. **Oracles and NAV.** Tokenised funds need trustworthy on-chain prices and net asset values; Chainlink and the funds' own administrators provide them. A mispriced NAV inside a lending market is the institutional version of DeFi's oracle exploit.
5. **Liquidity on weekends.** The chain never sleeps, but the fund's redemption desk does. That's why **asynchronous vaults (ERC-7540)** matter: they let DeFi wait politely for Monday.

---

## 🔭 Where this is going

| Horizon | Expect | Why |
|---|---|---|
| **Late 2026** | DTCC's tokenisation service opens fully; the GENIUS Act's final rules land; ADA ETF decisions | The plumbing and the rulebook catch up with the experiments |
| **2027** | GENIUS takes effect (by 18 January 2027); **bank-issued stablecoins and deposit tokens** proliferate on Base, Ethereum and Solana; staking ETFs become standard | Banks stop piloting and start competing with Circle and Tether |
| **2027–28** | **Tokenised collateral everywhere**: BUIDL-type funds as margin at exchanges, in DeFi lending and in repo; DvP against stablecoins becomes normal for commercial paper and bonds | Collateral mobility is the real prize, worth more than any yield |
| **Ongoing** | **Privacy layers** (confidential transfers, Midnight, ZK compliance) move from pilots to production | Institutions won't move serious size onto ledgers that show their positions to rivals |
| **The big unknown** | Do permissioned spokes and allowlisted tokens stay *guests* in a permissionless system, or slowly fence it in? | That's the political question of the decade, and it'll be settled in governance votes and rule-making, not in white papers |

> [!quote] Where this is all going: Galena's read
> The institutions didn't conquer crypto, and crypto didn't overthrow the institutions. They **converged on a hybrid**: public settlement, permissioned assets, programmable compliance. Ethereum (and its L2s, Base above all) has become the default address. Solana is the fast lane for payments and settlement. Cardano is a promising boutique still looking for its anchor tenant. The prize is no longer "will banks use blockchains?" but **who becomes the Visa and the DTCC of the on-chain economy**, and it's entirely possible the answer is Visa and the DTCC.

---

## 📚 Sources (fetched 9 October 2026)
- **Tokenisation league tables:** [RWA.xyz](https://app.rwa.xyz/) and [RWA.xyz Treasuries](https://app.rwa.xyz/treasuries) (distributed $39.0B; by network, manager and platform; Treasuries $14.95B; read from the live page data)
- **DeFi and stablecoins:** [DefiLlama](https://defillama.com/) (Cardano, Ethereum and Solana TVL; stablecoins by chain; via API)
- **JPMorgan JPMD on Base:** [J.P. Morgan: JPM Coin (JPMD) for institutional clients](https://www.jpmorgan.com/payments/newsroom/jpm-coin-usd-deposit-token-institutional-clients)
- **Galaxy commercial paper on Solana:** [Ledger Insights](https://www.ledgerinsights.com/jp-morgan-facilitates-galaxy-commercial-paper-issuance-on-solana-public-blockchain/) (11 Dec 2025; buyers Coinbase and Franklin Templeton; USDC settlement)
- **DTCC tokenisation:** [DTCC: "Tokenization into reality"](https://www.dtcc.com/news/2026/july/15/dtcc-turns-tokenization-into-reality) (July 2026)
- **ETFs:** [CoinDesk: BlackRock staked-ether ETF](https://www.coindesk.com/markets/2026/03/12/blackrock-debuts-staked-ether-etf-as-demand-grows-for-yield-in-crypto-funds) · [iShares ETHA](https://www.ishares.com/us/products/337614/ishares-ethereum-trust-etf) · [Bitwise BSOL launch](https://bitwiseinvestments.com/newsroom/bitwise-launches-bsol-first-spot-solana-etp-in-us)
- **SocGen-FORGE USDCV:** [The Block](https://www.theblock.co/news/markets/2025-06-10-societe-generale-stablecoin-ethereum-solana-357577)
- **GENIUS Act:** [Federal Register: GENIUS Act regulations (Aug 2026)](https://www.federalregister.gov/documents/2026/08/18/2026-16796/genius-act-regulations-on-payment-stablecoin-issuance-offer-and-sale) · [CSBS: one year of GENIUS implementation](https://www.csbs.org/look-back-one-year-genius-implementation)
- **Cardano:** [crypto.news on Grayscale's ADA withdrawal](https://crypto.news/grayscale-killed-three-altcoin-etfs-cardano-eligible/) · [Cardano: USDCx and Midnight, Q1 2026](https://www.kucoin.com/news/flash/cardano-launches-usdcx-midnight-and-first-onchain-audit-in-q1-2026)
- **ETH treasuries:** [Yahoo Finance: the ETH treasury race](https://finance.yahoo.com/news/eth-treasury-race-heats-bitmine-142407618.html)
- **Tokenised deposits:** [Cointegrity: tokenised deposits or bank stablecoins](https://cointegrity.substack.com/p/tokenised-deposits-or-bank-stablecoins)

---
**Related:** [[Institutions and RWAs Hub]] · [[Real World Assets]] · [[The Ethereum Stack]] · [[The Solana Stack]] · [[Cardano]] · [[Markets and Yield Hub]]
