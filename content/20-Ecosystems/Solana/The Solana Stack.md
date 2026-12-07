---
type: chapter
title: The Solana Stack
subtitle: "One very fast train: how a single, monolithic machine tries to run the world's finance at the speed of a stock exchange"
tags: [defi, solana, sol, stack, taxonomy, poh, alpenglow, firedancer, sealevel, token-2022, jupiter, kamino, liquid-staking, roadmap]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Ecosystems Hub|Ecosystems]] · [[Solana]] · companion chapter: [[The Ethereum Stack]]

# 🚄 The Solana Stack
### *One very fast train: how a single, monolithic machine tries to run the world's finance at the speed of a stock exchange*

> [!abstract] The chapter in one breath
> If Ethereum is a skyscraper that rents its upper floors to other buildings (rollups), **Solana is a bullet train**: one track, one timetable, every carriage coupled to every other, and an obsession with going faster.
> - There's no rollup layer to speak of and no separate data market. Everything happens on one chain that tries to be as fast as the hardware allows: blocks every **400 milliseconds**, and soon finality in about **150 milliseconds**.
> - The price of that design is that every validator needs a serious machine and a serious internet connection. The prize is that every app shares **one global state**, so a trade, a loan and a liquidation can all touch the same accounts in the same instant, with no bridge in between.
>
> We'll use the same ten floors as in [[The Ethereum Stack]], so you can hold the two buildings side by side and see where they agree, where they differ, and where Solana went "why not just go faster?"
>
> *Figures are as of 9 October 2026, from DefiLlama, solana.com and the clients' own announcements (sources at the end).*

![[solana-bullet-train.jpg]]

![[two-buildings-one-directory.svg]]

---

## 🌐 Floor 0 · The Network: data centres and fibre, not Raspberry Pis

Solana makes a different bargain with physics than Ethereum does. Ethereum wants your laptop to be able to verify everything. Solana wants **the fastest possible network made of professional machines**: multi-core servers with lots of RAM, NVMe drives and fat, low-latency links, mostly in data centres. Roughly 800 to 900 validators vote; trackers disagree on the exact count, and it has fallen from about 2,500 in 2023 as unprofitable small validators left.

Three pieces of plumbing make 400-millisecond blocks possible:
- **Turbine** (today) cuts each block into small *shreds*, adds erasure coding so a missing piece can be rebuilt, and fans them out through a tree of validators. It's BitTorrent with a stopwatch. **Rotor**, part of the Alpenglow upgrade, replaces it with a flatter, faster fan-out.
- **Gulf Stream** does away with a public mempool. Because the leader schedule is known in advance, transactions are forwarded straight to the next few leaders. That's fast, but it means "who sees my transaction first?" is a question about **the leader's machine**, which is where Solana's MEV story begins.
- **QUIC, stake-weighted quality of service and XDP.** Validators speak QUIC, and higher-stake connections get more bandwidth (a defence against spam floods). The big 2026 hardware milestone is **XDP kernel-bypass networking**. Packets skip most of the operating system on their way into the validator. It was required on more than 70% of stake before blocks could grow to 100M compute units (Floor 2).

### Client diversity: Solana finally has two engines
For most of its life, about 100% of Solana ran one codebase: Solana Labs' client, now **Agave**, maintained by Anza. That changed in two steps:
- **Frankendancer** (on mainnet since 2024) bolted Jump Crypto's ultra-fast networking and block-production code onto Agave's runtime.
- **Firedancer**, the full independent client written in C from scratch, went live on mainnet on **12 December 2025**.

By mid-2026, trackers put roughly **40% of stake on Jump's code** (Frankendancer plus full Firedancer). For the first time, a single bug can no longer stop the whole train. Solana's outages in 2022 and 2023 are exactly why that matters.

---

## ⚖️ Floor 1 · Consensus and Time: a clock that can't be argued with

### Proof of History: a verifiable stopwatch
Solana's original insight was that distributed systems spend much of their effort *agreeing on time*. So it built a clock. **Proof of History (PoH)** is a SHA-256 hash chain, each hash computed from the previous one, run continuously by the leader. Producing it can't be parallelised; checking it can, by splitting the chain and verifying the pieces on many cores at once. If event X is mixed into hash number 1,000,000 and event Y into hash number 1,000,500, then **X happened before Y**, and everyone can check that without trusting anyone's wall clock. It isn't consensus by itself. It's a metronome that makes consensus cheaper. **Enjoy it while it lasts:** Alpenglow, below, retires Proof of History from consensus altogether. Solana's founding idea is being honourably discharged.

### Leaders, slots and epochs
- A **slot** is about **400 ms**. Each leader gets **four consecutive slots**.
- The **leader schedule** is fixed in advance for each **epoch** (432,000 slots, roughly two days), with leaders chosen in proportion to stake.
- About **two-thirds of all SOL is staked**, roughly 420 million SOL, with a Nakamoto coefficient around **19**. That means about 19 validators acting together could halt the chain: better than many proof-of-stake networks, and well short of where Solana's fans would like it.

### Tower BFT today, Alpenglow tomorrow
Today, **Tower BFT** (a PoH-flavoured version of the classic PBFT protocol) gives *optimistic confirmation* in about a second and full **finality in about 12.8 seconds**. The coming replacement is **Alpenglow**:
- **Votor** is a new voting protocol that finalises in one round when at least 80% of stake responds, or two rounds when at least 60% does. The target is **about 100–150 ms finality**, a hundredfold improvement.
- **Rotor** replaces Turbine for block propagation (Floor 0).
- Validator votes move **off-chain**, which removes the vote transactions that make up a large share of all transactions today.
- **Proof of History and Tower BFT both retire.** The new voting protocol keeps time and finalises without them.

Validators approved Alpenglow (SIMD-0326) on **2 September 2025**, with **98.27%** voting yes, a near-unanimity Solana's governance rarely sees. It's been in **community validator testing since May 2026**, and it **hasn't activated on mainnet** as of early October. A widely reported 28 September date came and went. Anza's feature tracker still lists it as pending, and the base case is late 2026.

> [!tip] The cryptography on this floor
> - Validators and users sign with **Ed25519**, an Edwards-curve signature scheme over Curve25519: fast, deterministic and pleasant to implement. It's an elliptic-curve scheme like Ethereum's, so it's on the quantum menu too (see the Roof).
> - **PoH** is plain **SHA-256**, used as a sequential delay. That's the one part of Solana that shrugs at quantum computers, which give only a modest square-root speed-up against hash functions.

### MEV on a train with no platform
With no public mempool, MEV on Solana concentrates wherever transactions reach the leader.
- **Jito** built the dominant answer: a modified validator client plus a **block engine** where searchers submit **bundles** with tips. Most stake ran Jito's client for years.
- 2026 is the year of the **block-building wars**:
  - **Jito BAM** (Block Assembly Marketplace) uses **trusted execution environments** to keep transactions encrypted until they're executed, which makes sandwich attacks much harder;
  - **Harmonic** runs an open aggregation layer where several builders (Jito, Temporal, Paladin and others) compete for each block;
  - **Paladin** and **Rakurai** push their own validator-side designs.
- The longer-term fix is **Multiple Concurrent Proposers (MCP)**. Several validators build in parallel each slot, so no single leader can censor you or reorder you for profit. Alpenglow has to land first.

---

## ⚙️ Floor 2 · Execution: Sealevel, or how to run ten thousand programs at once

This is where Solana differs most deeply from Ethereum.

**Programs are stateless, and data lives in accounts.** On Ethereum, a contract holds its own storage. On Solana, a **program** (Solana's word for a smart contract) holds only code. Every piece of data, from your token balance to a lending market's state, lives in separate **accounts** that the program is allowed to edit. Every transaction must **declare up front** every account it will read or write.

That one rule makes **Sealevel**, Solana's parallel runtime, possible. If two transactions touch different accounts, they run **at the same time** on different cores. Only transactions that fight over the same writable account wait in line. (Ethereum's Glamsterdam is just now adding block-level access lists to get some of the same parallelism. Solana had it from day one, because it made developers declare their accounts.)

**The meters:**
- **Compute units (CUs)** are Solana's gas. A block's limit rose from 50M to 60M CUs in July 2025, then to **100M CUs on 29 July 2026** (SIMD-0286, a 66% increase, authored by Jito Labs).
- A single **writable account is capped at 12M CUs** per block, so one hot account, a popular memecoin pool say, can't hog the whole block.
- **Local fee markets.** Because conflicts are per account, so are the queues. A memecoin frenzy makes *that pool* expensive, not the whole chain. Users add **priority fees** to jump the line inside a hot account. Half the base fee is burned; priority fees go to the validator.
- **Rent.** Every account must hold a small SOL deposit proportional to its size (the "rent-exempt minimum"), which is refunded when the account is closed. Solana charges for storing data, which keeps its state, held in RAM, from growing without limit.

> [!example] What an exchange trade looks like on Solana
> A swap on Raydium declares, among others: your wallet; your two token accounts; the pool's state account; the pool's two vault accounts; and the token program. The runtime locks those accounts, runs the AMM program, and edits balances in the vault and token accounts.
>
> A million swaps on *different* pools can run in parallel. A million swaps on *one* pool queue up behind that pool's 12M-CU cap, and the people paying the highest priority fees go first. That's Solana's trading floor in one paragraph.

---

## 🧺 Floor 3 · State and Data: everything in RAM, and the cost of that

Ethereum built a separate data market (blobs) so rollups could post data cheaply. Solana has no such floor, because there's nobody to rent it to: all execution happens on L1. Its data problem is different. **Live state has to fit in validators' memory** for the speed to hold. Hundreds of millions of accounts and billions of dollars of activity all sit in RAM.

Solana's answers:
- **Rent**, which charges for state (Floor 2).
- **Snapshots and archival history.** Validators don't keep all history; specialised providers and projects like *Old Faithful* archive it.
- **ZK Compression.** This is the clever one. Instead of a full account, an app stores only a **hash** of the account in a Merkle tree on-chain, keeps the data off-chain, and proves each update with a **zero-knowledge proof** verified on-chain. State gets up to **about 1,000 times cheaper**, at some cost in latency and composability. Light Protocol built it with Helius. **Helius bought Light in June 2026**, calling it the start of a "canonical privacy layer" for Solana. Tens of millions of compressed accounts already exist, many of them tokens airdropped to large audiences.

> [!tip] The cryptography on this floor
> Compressed state uses **concurrent Merkle trees**, which allow many updates per slot without collisions, and **Groth16 SNARKs** checked by Solana's on-chain verification syscalls for the BN254 curve (alt_bn128) and the Poseidon hash. These were added specifically so programs could verify zero-knowledge proofs cheaply.

---

## 🏗️ Floor 4 · Extensions: the side carriages

Solana's official line is "one chain, no rollups needed", and for DeFi that's largely true. Still, a family of **SVM-based extensions** has grown up for workloads that want their own track:
- **Network extensions** on Solana: **Sonic** (games and apps, using an optimistic-rollup framework called HyperGrid) and **Termina** (modular "network extension" building blocks). Their pitch is to run your own SVM environment while settling to Solana and staying close to its liquidity.
- **SVM elsewhere:** **Eclipse** is an *Ethereum* L2 that uses Solana's virtual machine, a hybrid most people find either brilliant or baffling. **Solayer's InfiniSVM** (alpha since January 2026) is a hardware-accelerated SVM chain with very large throughput claims.

None of these is remotely as big as Ethereum's rollups. On Solana, the action is on the main line.

---

## 🔑 Floor 5 · Accounts and Wallets

- **Keys are Ed25519.** Your address *is* your public key, written in base58.
- **Program-derived addresses (PDAs)** are addresses with no private key at all, controlled by a program's logic. They're how vaults, pools and escrow accounts are owned safely: no key exists to steal.
- **Wallets:** **Phantom** is the default, alongside **Solflare** and **Backpack**. For institutions and treasuries, **Squads**, Solana's standard multisig and smart-account platform, holds a large share of serious funds.
- **Blinks / Actions** turn a transaction into a shareable link that renders as a button in a post or a chat, so you can swap, tip or mint without leaving the page. They're very Solana: wonderful, slightly dangerous, and best treated like any link from a stranger.

> [!warning] The approval trap is different here, and still a trap
> Solana has no ERC-20-style `approve` allowances. Its classic drainers instead get you to **sign a transaction** that quietly includes an extra instruction: transfer this, or hand over that account's authority. Phantom and others now *simulate* transactions and warn you. **Read the simulation**, and never sign a "verify your wallet" transaction.

---

## 🪙 Floor 6 · Token Standards: SPL, and the Swiss-army knife called Token-2022

On Solana, tokens aren't separate contracts. **One shared program**, the *SPL Token* program, runs every token: each token is a **mint** account, and each holding a **token account**. That's simpler and safer than having thousands of hand-written ERC-20s, though it means features must be built into that one shared program rather than invented token by token.

So Solana built **Token-2022** (*token extensions*), and by 2026 it's the standard for institutional issuance. Every major new institutional stablecoin on Solana uses it. The extensions:

| Extension | What it does | Who wants it |
|---|---|---|
| **Transfer hooks** | Run a custom program on every transfer (KYC checks, royalties) | RWAs, regulated assets |
| **Confidential transfers** | Hide amounts using homomorphic encryption and ZK proofs | Payroll, B2B payments, privacy |
| **Permanent delegate** | An authority that can always move or burn tokens | Issuers that must be able to claw back (compliance) |
| **Interest-bearing / scaled UI amount** | Balances that display accrued interest | Yield-bearing stablecoins, tokenised funds |
| **Metadata, pointers, groups** | Name, symbol and collections inside the mint | Everyone |
| **Default account state / freeze** | Accounts start frozen until approved | Permissioned assets |

> [!tip] The cryptography: confidential transfers
> Balances are encrypted with **twisted ElGamal over Curve25519**, which is *additively homomorphic*: you can add encrypted amounts without decrypting them. Each transfer carries **zero-knowledge proofs**, checked by the native *ZK ElGamal proof program*, showing the amounts are in range and the balance doesn't go negative.
>
> **History matters here.** A bug in that proof program was found in **June 2025**, and the program was **switched off** while five independent reviews ran. It was **re-enabled in June 2026** (epoch 982), and confidential instructions returned to Token-2022 two weeks later. The major stablecoins have the extension *initialised* but, as of this writing, not turned on: PYUSD transfers, for example, are still public.

**NFTs:** Metaplex standards, plus **compressed NFTs** (Bubblegum, built on concurrent Merkle trees), which made minting a million NFTs cost about as much as a dinner out.

---

## 🧱 Floor 7 · Money Legos: the dining car

Solana's DeFi TVL is about **$6.2 billion** (DefiLlama, 9 Oct 2026), roughly one-eighth of Ethereum mainnet's $51 billion. But TVL undersells Solana. It's a **high-turnover economy**: lots of trading on relatively little parked capital, much like a busy exchange compared with a bank vault.

### 1. Stablecoins
About **$16 billion** of stablecoins live on Solana (DefiLlama), around 5% of the global supply:

| Stablecoin | On Solana |
|---|---|
| **USDC** (Circle) | $6.8B |
| **USDT** (Tether) | $2.9B |
| **USD1** (World Liberty Financial) | $1.4B |
| **BlackRock BUIDL** (a tokenised fund, counted here) | $0.9B |
| **PYUSD** (PayPal / Paxos) | $0.7B |
| **USDG** (Global Dollar / Paxos) | $0.6B |
| **USDe** (Ethena) | $0.5B |

### 2. Exchanges
- **Raydium** ($1.2B), the original Solana AMM, is also the graduation venue for many launchpad tokens.
- **Orca** ($0.3B) runs concentrated-liquidity "Whirlpools".
- **Meteora** ($0.2B) runs **DLMM**, *dynamic liquidity market making*, where liquidity sits in discrete price bins whose fees rise with volatility.
- **PumpSwap** ($0.4B) is pump.fun's own exchange, where memecoins go after the bonding curve (Floor 8).
- On-chain **order books**, practical on Solana because block space is cheap enough to post and cancel orders all day, have come back with **Phoenix** and **OpenBook**.

### 3. Lending
- **Kamino Lend** ($1.3B) is the largest, with curated vaults on top.
- **Jupiter Lend** ($1.1B), built with the Fluid team, plugs straight into Jupiter's swap and perps super-app.
- Others include **MarginFi**, **Solend's** successors and smaller isolated-market designs.

### 4. Staking and liquid staking
Two-thirds of SOL is staked, and **liquid staking tokens (LSTs)** are a big, oddly crowded business:
- **Sanctum Validator LSTs** ($1.8B). Sanctum's insight was to let *any validator* issue its own LST and make them all swappable through one shared pool, **Infinity**.
- **Jito** ($1.1B), the LST that also pays out MEV tips.
- **Binance staked SOL** ($1.1B), **Jupiter staked SOL** ($0.6B), **Marinade** (native and liquid), **Drift**, Phantom, Helius and Bybit LSTs.
- Even **public companies** run them. Forward Industries and DeFi Development Corp, two of the 2025 crop of SOL-treasury companies, show up as liquid-staking protocols on DefiLlama. That's the penthouse leaking down the stairs.

### 5. Perps (derivatives)
- **Jupiter Perpetuals** ($0.8B) is pool-based: traders trade against a liquidity pool, as on GMX.
- **Drift** runs a hybrid order book and AMM.
- The giant in the room, **Hyperliquid**, runs on its own chain, and Solana's perps venues compete with it daily.

### 6. Oracles and bridges
- **Pyth** was born here: pull-based prices updated about every 400 ms, now on dozens of chains. **Switchboard** is the other main oracle.
- **Bridges:** Wormhole, Chainlink **CCIP** ($0.25B), **deBridge** and others. Solana's native USDC moves cross-chain via Circle's **CCTP**, which burns on one chain and mints on the other, with no wrapped tokens and no honeypot.

![[solana-dining-car.svg]]

---

## 🛠️ Floor 8 · Composed Protocols: the super-app and the casino

- **Jupiter, the super-app.** Jupiter began as a swap aggregator and now routes most of Solana's swaps. It has grown perps, lending, an LST, a launchpad and a mobile app. On Solana, "DeFi" increasingly means "a Jupiter screen".
- **Curated vaults.** As on Ethereum, a curator layer has appeared: **Sentora** ($0.5B on Solana) and **RockawayX** ($0.1B) run vaults across Kamino and other lenders.
- **LST plumbing.** **Sanctum Infinity** ($0.2B) is a multi-LST pool that makes hundreds of tiny validator LSTs liquid against each other, the kind of thing only cheap, parallel block space makes practical.
- **The memecoin factories.** **pump.fun** made launching a token a one-click affair: a bonding curve sets the price, and once a token "graduates" it moves to a real pool (now PumpSwap). It's DeFi's most joyful and most destructive innovation. It has created millions of tokens, a handful of fortunes and a great deal of what economists call "a learning experience".
- **Basis trades on Solana:** **Solstice** ($0.2B) packages delta-neutral yield, much as Ethena does on Ethereum.

> [!danger] Speed amplifies everything
> Cheap, instant transactions are wonderful for trading and terrible for restraint. The same properties that make Solana a great exchange (parallelism, low fees, Blinks, launchpads) also make it efficient at **rug pulls, drainer campaigns and reflexive manias**. On Solana you're never more than one signature from either a great trade or a lesson.

---

## 🏛️ Floor 9 · Governance and the First-Class Carriage

**Governance** happens through **SIMDs** (Solana Improvement Documents) and, for the big changes, **stake-weighted validator votes**. Alpenglow and the inflation-schedule debates went through those votes. It's closer to a shareholder meeting of validators than to a token-holder DAO. Protocols such as Jupiter, Marinade and others run their own DAOs.

**Institutions** have moved into the first-class carriage too:
- tokenised funds: **BlackRock BUIDL** ($0.9B on Solana) and Franklin Templeton's;
- RWA credit protocols: **OnRe** ($0.3B) and **Huma** ($0.3B) on DefiLlama's RWA list;
- **PayPal's PYUSD** and Paxos's **USDG**;
- **SOL-treasury public companies**;
- US **spot SOL ETFs**: Bitwise's **BSOL** opened on 28 October 2025 with **staking built in**.

That's the subject of the next two chapters: [[Institutions on Public Chains]] and [[Real World Assets]].

---

## 🔭 The Roof: what's coming down the track

| Horizon | What | Why you'd care |
|---|---|---|
| **Next (testing; mainnet date TBD)** | **Alpenglow**: Votor about 150 ms finality, Rotor propagation, off-chain votes; PoH and Tower BFT retired | Finality a hundred times faster, a large share of the network's transactions (votes) gone, and the foundation for what follows |
| **After Alpenglow** | **Multiple Concurrent Proposers (MCP)** | Censorship resistance and fairer ordering: the structural answer to Solana's MEV problem |
| **2026–27** | More **Firedancer** stake; more **compute per block** beyond 100M CUs; more XDP | Throughput that scales with hardware, the original Solana thesis, with two independent engines |
| **2026+** | **ZK compression** as standard plumbing; **confidential transfers** switched on by issuers | Cheap state for consumer apps; a usable privacy option for institutions (Helius plans to build on Light) |
| **Contingency, quantum** | The **Solana Foundation's quantum-readiness roadmap** (April 2026, with Anza and Firedancer): research **Falcon** (a NIST-selected lattice signature) and alternatives, offer **post-quantum wallets** first, then migrate existing accounts. Today you can already use **Blueshift's Winternitz Vault**, a hash-based one-time-signature vault | Ed25519 falls to a large quantum computer. Solana's position is that the migration is *ready to run* when the threat is real, not that it's urgent today |

> [!quote] Where this is all going: Galena's read
> 1. **Solana is becoming an exchange.** Alpenglow, MCP, BAM's encrypted ordering and per-account fee markets all point to one destination: the world's busiest public order flow, settled in a fraction of a second. If Ethereum is becoming the settlement layer for regulated money, Solana wants to be the matching engine.
> 2. **Two clients change the risk story.** Solana's outages were its biggest reputational wound. With Firedancer at scale, the "will it halt?" question shifts from software to the economics of a few hundred professional validators.
> 3. **The Swiss-army token is the quiet winner.** Token-2022's hooks, permanent delegates and confidential transfers are exactly what issuers of regulated assets want. Combined with speed, that's why stablecoin and fund issuers keep choosing Solana as their *second* chain, and sometimes their first.
> 4. **The casino and the bank share a train.** Memecoins pay much of the network's fees; institutions bring legitimacy. The interesting question for the next few years is whether one subsidises the other, or scares it off.

---

## 📚 Sources (fetched 9 October 2026)
- **Block limit:** [solana.com: 100M CU blocks](https://solana.com/upgrades/100m-cu-blocks) (SIMD-0286, epoch 1009, 29 July 2026; 12M per-account cap; XDP precondition)
- **Firedancer:** [The Block: Firedancer hits mainnet](https://www.theblock.co/post/382411/jump-cryptos-firedancer-hits-solana-mainnet-as-the-network-aims-to-unlock-1-million-tps) (12 Dec 2025) · [RPC Fast: what is Firedancer (stake shares)](https://rpcfast.com/blog/what-is-firedancer-solana-validator-client)
- **Alpenglow:** [Unchained: community testing, mainnet target moves](https://unchainedcrypto.com/solanas-alpenglow-goes-live-for-community-testing-as-mainnet-target-moves-to-next-quarter/) · [CryptoTicker: no mainnet on 28 September](https://cryptoticker.io/en/solana-alpenglow-mainnet-date-missed/)
- **Alpenglow vote:** [Blockworks: Solana governance passes Alpenglow](https://blockworks.com/news/solana-governance-passes-alpenglow) (98.27% yes, 2 Sept 2025)
- **SOL ETF:** [Bitwise: BSOL launches](https://bitwiseinvestments.com/newsroom/bitwise-launches-bsol-first-spot-solana-etp-in-us) (28 Oct 2025)
- **Staking and validators:** [Coinbase: Q2 2026 Solana validator performance report](https://www.coinbase.com/blog/q2-2026-solana-validator-performance-report) · [Datawallet: Solana staking statistics](https://www.datawallet.com/crypto/solana-staking-statistics-and-trends)
- **MEV / block building:** [Helius: Constellation (MCP)](https://www.helius.dev/blog/constellation) · [BlockRazor: Paladin, BAM and Harmonic](https://blockrazor.io/blog/20260206solanaBlockConstruction/)
- **Confidential transfers:** [Solana post-mortem, June 2025](https://solana.com/news/post-mortem-june-25-2025) · [token-2022 issue #657 (re-enabling)](https://github.com/solana-program/token-2022/issues/657)
- **ZK Compression:** [Helius: Light Protocol acquisition](https://www.helius.dev/blog/light-protocol-acquisition)
- **Quantum:** [CoinDesk: Solana developers' quantum plan (27 Apr 2026)](https://www.coindesk.com/tech/2026/04/27/solana-developers-outline-plan-to-protect-network-from-quantum-threats)
- **TVL and stablecoins:** [DefiLlama](https://defillama.com/chain/solana) (protocols, chains and stablecoins, fetched live via API)

---
**Related:** [[The Ethereum Stack]] · [[Solana]] · [[Ethereum]] · [[Cross-Chain Tradeoffs]] · [[Cryptography and Zero Knowledge]] · [[Yield Maximization]]
