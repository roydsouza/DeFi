---
type: chapter
title: The Ethereum Stack
subtitle: "From gossiping laptops to Goldman's balance sheet: a guided tour of the world computer, one floor at a time"
tags: [defi, ethereum, eth, stack, taxonomy, consensus, evm, rollups, lending, dex, staking, restaking, intents, roadmap]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Ecosystems Hub|Ecosystems]] · [[Ethereum]]

# 🏙️ The Ethereum Stack
### *From gossiping laptops to Goldman's balance sheet: a guided tour of the world computer, one floor at a time*

> [!abstract] The chapter in one breath
> Ethereum is best understood as a **skyscraper**. In the basement, a few thousand computers gossip. On the ground floor, nearly 900,000 validators vote on what happened. Above them, a peculiar machine (the EVM) runs everyone's programs in lockstep. Higher still, rollups rent floor space in bulk. Then come accounts, token standards, the money legos (stablecoins, exchanges, lending, staking), the contraptions people build *out of* the legos, and finally, in the penthouse, institutions quietly moving real dollars through all of it. We'll take the elevator from the bottom, stop at every floor, look at the plumbing, and end on the roof, squinting at the cranes building what comes next.
>
> *Every number here is as of 9 October 2026 and comes from a primary source: DefiLlama, L2BEAT or the Ethereum Foundation. They're listed at the end. Numbers in crypto age like milk; the architecture ages like wine.*

---

## 🗺️ The building directory

Before we ride the elevator, here is the directory you'd find in the lobby. Every floor depends on every floor beneath it, and almost nothing depends on anything above it. That one-way dependency is the most useful single fact in this chapter. When a floor falls in, it's everything *above* it that comes down.

![[ethereum-skyscraper.jpg]]

![[ethereum-building-directory.svg]]

---

## 🌐 Floor 0 · The Network: a few thousand computers, gossiping

Down in the basement there's no blockchain yet, only **gossip**. Ethereum is a peer-to-peer network of nodes, ordinary computers run by hobbyists, staking companies, exchanges, universities and at least one person who swears it's running on a Raspberry Pi in a closet. They find each other with a discovery protocol (*discv5*, a distributed hash table where nodes look each other up), then pass messages along with *gossipsub*: each node tells a few neighbours, who tell a few more, until the whole network has heard. It's the village grapevine, with cryptographic signatures.

Since the Merge in September 2022, every full node runs **two programs that talk to each other** like a pilot and a navigator:

| | **Execution client** (runs the EVM, holds the state) | **Consensus client** (runs proof-of-stake) |
|---|---|---|
| The big names | Geth, Nethermind, Besu, Erigon, Reth | Prysm, Lighthouse, Teku, Nimbus, Lodestar, Grandine |
| Written in | Go, C#, Java, Go, Rust | Go, Rust, Java, Nim, TypeScript, Zig/Rust |

Why so many? **Client diversity** is Ethereum's main defence against its own bugs. If one client holding two-thirds of the network had a consensus bug, it could finalise a wrong chain, and the people running it would be in serious trouble. With half a dozen independent implementations, a bug in one is an embarrassing afternoon rather than an extinction event. Ethereum chose to run a quorum of competing implementations of one specification; it's an expensive habit, and it has saved the network more than once.

**Why it matters for DeFi:** none of the floors above can be safer than this one. A DeFi protocol's "decentralisation" is bounded by how many independent machines, run by how many independent people, are checking the work.

---

## ⚖️ Floor 1 · Consensus: 863,000 validators and a very strict clock

The ground floor is where the network decides **what happened, and in what order**. Ethereum uses proof-of-stake. To get a vote you lock up ETH as a **validator**, and if you cheat, your stake is *slashed*: the protocol burns part of it in front of everyone.

**The numbers (early October 2026):** about **43.7 million ETH** is staked, roughly 36% of supply, spread across about **863,000 active validators**. The validator count has been *falling* even as the stake grows. That isn't an exodus. The Pectra upgrade (May 2025) raised the maximum balance per validator from 32 to **2,048 ETH** (EIP-7251), so big operators have been merging thousands of 32-ETH validators into fewer, fatter ones. Fewer validators, the same security, and a lot less signature traffic.

**How a block happens: the metronome.** Time is cut into **slots** of 12 seconds and **epochs** of 32 slots (6.4 minutes).
1. In each slot, one validator is chosen at random to **propose** a block.
2. A committee of others **attests**: they sign "I saw this block, and here's what I think the chain's head is."
3. Ethereum's fork-choice rule, **LMD-GHOST**, follows the branch with the most attestation weight.
4. Its finality gadget, **Casper FFG**, finalises a checkpoint once two-thirds of all stake has voted for it, two epochs in a row. Together they're called *Gasper*. After **about 13 minutes** a block is *final*: undoing it would require burning at least a third of all staked ETH, which at today's prices is a sum with eleven digits.

> [!tip] The cryptography on this floor
> Validators sign with **BLS signatures over the BLS12-381 curve**. Their party trick is *aggregation*: thousands of signatures on the same message can be squashed into one, which is what keeps 863,000 voters from drowning the network. Ordinary user transactions, by contrast, use **ECDSA over secp256k1**, the same curve as Bitcoin. Both are elliptic-curve schemes, so both are on the quantum computer's menu (see the Roof).

### The awkward relative: MEV
Whoever orders transactions in a block can profit from the ordering: buying before your big buy, selling right after it (a "sandwich"), or snapping up a liquidation. That profit is **MEV** (maximal extractable value), and by now it's a whole industry. Today almost every block is built by a specialised **builder** and passed to the proposer through **MEV-Boost relays**, trusted middlemen outside the protocol. The next upgrade, **Glamsterdam**, brings this inside the protocol with **enshrined proposer-builder separation (ePBS, EIP-7732)**, so honest proposers no longer have to trust a relay. Glamsterdam went live on the Sepolia testnet on **6 October 2026**. **No mainnet date had been set** as of this writing.

---

## ⚙️ Floor 2 · Execution: the strangest computer ever built

This floor holds the **Ethereum Virtual Machine (EVM)**, a deliberately limited computer that every node runs in exact lockstep. Every node executes every transaction and must reach the identical result, down to the last bit. It's spectacularly inefficient and that's the point: a computation that the whole world re-executes is a computation nobody can fake.

**The essentials:**
- **State** is a giant key-value map: every account's balance, nonce and code, plus every contract's storage. It's committed to by a **Merkle-Patricia trie** hashed with **Keccak-256**. One 32-byte "state root" in each block header fingerprints the entire world, which is how a phone wallet can verify a balance without downloading everything.
- **Gas** is the meter. Every opcode has a price: an addition is cheap, writing to storage is dear. A block can hold **60 million gas** today, doubled from 30 million during 2025. The Ethereum Foundation's stated goal is to push "toward and beyond" 100 million in 2026. Glamsterdam testnets are already trying out much larger limits.
- **EIP-1559** (2021) splits the fee in two. The **base fee** is *burned* and rises and falls with demand; the **tip** goes to the proposer. When the network is busy, ETH supply shrinks.

**Glamsterdam's execution half** is **Block-Level Access Lists (EIP-7928)**. Each block will declare up front every account and storage slot it touches, plus the values afterwards, so clients can execute transactions **in parallel** and sync faster. It's a bit like a restaurant ticket listing every ingredient before the kitchen starts cooking.

> [!example] How a smart contract "holds" money
> A contract is code at an address with its own storage. When the ERC-20 contract for USDC says you "have" 1,000 USDC, that just means an entry `balances[you] = 1000000000` in its storage, with six decimal places, because computers can't be trusted with fractions. "Sending" is a function call that subtracts from one entry and adds to another. Every DeFi protocol on the floors above is, at bottom, this: code that edits ledger entries according to rules that anyone can read.

---

## 🧺 Floor 3 · Data Availability: the shipping containers called blobs

Ethereum discovered around 2020 that it would never fit the world's transactions on one floor. So it decided to become the **settlement and data layer for rollups** (Floor 4), and rollups need somewhere cheap to post their data. That place is **blobs**.

**How blobs arrived:**
- **Dencun (March 2024, EIP-4844)** introduced *blob-carrying transactions*: about 128 KB packets of data, priced in their own fee market and **deleted after roughly 18 days**. That's long enough for anyone to check them, but the network doesn't have to store them forever. Rollup fees fell by 90% or more overnight. It was the best day in the history of people who move small amounts of money.
- **Fusaka (3 December 2025)** added **PeerDAS (EIP-7594)**. Nodes no longer download every blob; each one samples small pieces and checks them mathematically, so the network can carry many more blobs without anyone needing a bigger internet connection. Fusaka also introduced **"Blob Parameter Only" forks**, small scheduled steps that raise blob capacity without a full upgrade. The first two raised the target and maximum from 6 and 9 per block to **10 and 15**, then **14 and 21**.

> [!tip] The cryptography on this floor: KZG commitments
> Each blob is committed to with a **KZG polynomial commitment**: the data is treated as a polynomial, and a single elliptic-curve point "commits" to all of it. Anyone can then check that a small piece belongs to the blob without seeing the rest, which is what makes PeerDAS's sampling work. KZG needs a one-time **trusted setup**, and Ethereum ran the largest one ever in 2023: more than 140,000 people each mixed in some randomness. It stays secure as long as *any one* of them threw theirs away. (It's also elliptic-curve based, so it's on the quantum menu too.)

---

## 🏗️ Floor 4 · Rollups: renting floor space in bulk

A **rollup** runs its own fast chain and then posts its transaction data (in blobs) plus a claim about the resulting state to Ethereum. If the claim is wrong, Ethereum can tell, and the rollup inherits Ethereum's security. There are two families:

| | **Optimistic rollups** | **ZK rollups** |
|---|---|---|
| How they prove honesty | Assume they're right; anyone can submit a **fault proof** during a challenge window (about 7 days) | Post a **validity proof** (a SNARK or STARK) that the new state is correct |
| Withdrawal to L1 | Slow (wait out the window) unless a bridge fronts you the money | Fast once the proof is verified |
| Big names | **Base**, **Arbitrum One**, **OP Mainnet**, Ink | **Starknet**, Linea, ZKsync Era, Scroll, plus some app-chains |

**The league table (L2BEAT, total value secured, 9 October 2026):** about **$48.9 billion** across 99 tracked projects.
1. **Base** (built by Coinbase on the OP Stack) leads at **$15.5B**.
2. **Arbitrum One** follows at **$11.0B**.
3. A long tail after that. Note **Robinhood Chain** at $2.5B: a brokerage launching an Ethereum L2 is a sentence that would have caused fainting in 2020.

The market has consolidated hard. Base and Arbitrum together hold more than half of all value secured, and dozens of 2023-vintage rollups have become ghost towns.

> [!warning] Rollups come in "stages", and the stage matters more than the logo
> L2BEAT grades rollups on how much you must trust their operators.
> - **Stage 0:** the operators can change the rules or freeze your funds; you're trusting them.
> - **Stage 1:** a working proof system, with only a high-threshold security council able to override it.
> - **Stage 2:** the code alone rules.
>
> Base, Arbitrum One, OP Mainnet, Starknet and Ink are **Stage 1** today. Several big names (Linea, ZKsync Era, Mantle, Robinhood Chain) are still **Stage 0**. Before you park serious money on an L2, check its stage. It's the "is the building up to code?" sticker.

![[ethereum-life-of-a-transaction.svg]]

---

## 🔑 Floor 5 · Accounts & Wallets: your key is your identity (for now)

Ethereum has two kinds of account.
- **Externally owned accounts (EOAs)** are controlled by a private key. Lose the key and the account is gone, together with your dignity.
- **Contract accounts** are controlled by code.

For years the industry tried to make wallets as friendly as apps: recovery without seed phrases, paying fees in USDC, batching "approve" and "swap" into one click. The answer arrived in two parts.
- **ERC-4337 (2023)** built **smart accounts** without changing the protocol. A whole side-economy of "bundlers" and "paymasters" carries special *UserOperations* to the chain.
- **EIP-7702 (Pectra, May 2025)** lets an *ordinary* EOA **delegate** its behaviour to smart-account code while keeping its address. Overnight, every existing wallet could gain batching, spending limits, gas sponsorship and social recovery. The common pattern in 2026 is a 7702 delegation pointing at a 4337-compatible implementation, so the two approaches have converged rather than competed. Millions of accounts have used it.

**Fusaka** also brought a precompile for the **secp256r1 (P-256)** curve, the one inside your phone's secure enclave and in **passkeys**. A wallet can now be secured by Face ID instead of 24 words scribbled on a napkin. It's the most consumer-friendly cryptography change in Ethereum's history, and almost nobody noticed.

> [!warning] The 7702 footgun
> A delegation is powerful in *both* directions. Sign a 7702 authorisation to malicious code and you've handed over the whole account, not just one token. Phishing kits adapted within weeks. **The rule:** only delegate to implementations your wallet vendor ships, and treat any website asking you to "upgrade your account" the way you'd treat a stranger asking for your house keys.

---

## 🪙 Floor 6 · Token Standards: the shared grammar

Standards are why a thousand protocols can work together without a thousand meetings.

| Standard | What it defines | Why you care |
|---|---|---|
| **ERC-20** | Fungible tokens (`transfer`, `approve`, `balanceOf`) | USDC, stETH and every governance token. The `approve` pattern is also the source of most wallet-draining scams |
| **ERC-721 / ERC-1155** | Non-fungible and semi-fungible tokens | NFTs, but also tokenised positions (Uniswap v3 liquidity) and real-world-asset certificates |
| **ERC-4626** | **Tokenised vaults**: deposit an asset, get shares, with standard `deposit`, `redeem` and `convertToAssets` | The backbone of modern yield: Morpho vaults, Yearn, sDAI/sUSDS and most curated strategies |
| **ERC-7540** | **Asynchronous vaults**: deposit and redemption *requests* that settle later | How tokenised T-bill funds and RWA vaults fit DeFi, since real-world redemption isn't instant |
| **ERC-7683** | **Cross-chain intents**: a standard order format that any solver can fill on any chain | The plumbing of the "chain-abstracted" future (Floor 8) |

> [!example] How a vault actually works (preview of the cryptography chapters)
> An ERC-4626 vault is just bookkeeping with one sacred number: **price per share = total assets ÷ total shares**.
> - Deposit 100 USDC when that ratio is 1.05, and you get about 95.24 shares.
> - The vault's strategy earns interest, total assets grow, and each share is worth more.
> - Redeem, and you get the larger amount back.
>
> The classic attack is the **inflation attack**. The first depositor donates assets straight to the vault so the next depositor's shares round down to zero. Modern vaults defend with "virtual shares" and dead-share seeding. The full anatomy of vaults, including rounding direction, reentrancy guards and oracle-priced share accounting, is in the forthcoming *Cryptography & Contracts* chapters.

---

## 🧱 Floor 7 · Money Legos: the primitives

This is the floor the word "DeFi" usually means. Here are the six kinds of shop, with the biggest tenants. The figures are **Ethereum-mainnet TVL from DefiLlama, 9 October 2026**; overall, Ethereum mainnet holds about **$51 billion** of DeFi TVL, roughly eight times Solana.

### 1. Stablecoins: the cash register
About **$305 billion** of stablecoins exist across all chains, and **48% of them, about $145 billion, live on Ethereum**. Tron is a distant second, mostly USDT for payments.

| Type | Examples | How the peg holds | What breaks it |
|---|---|---|---|
| **Fiat-backed** | **USDT** (Tether), **USDC** (Circle) | A company holds T-bills and cash | The issuer (freezes, banking failures) |
| **Crypto-collateralised** | **USDS/DAI** (Sky, formerly MakerDAO), **GHO** (Aave) | Over-collateralised loans, liquidated when collateral falls | Crashes faster than liquidations can run |
| **Synthetic / delta-neutral** | **USDe** (Ethena) | Long spot crypto, short perpetual futures; collects the funding rate | Negative funding for long periods; exchange risk |

### 2. Exchanges (DEXs): the currency exchange
- **Uniswap** invented the **automated market maker**. Instead of an order book, a pool holds two tokens and prices by formula (x · y = k, before v3's concentrated liquidity got clever). **Uniswap v4** (January 2025) added **hooks**: custom code that runs before and after swaps, so a pool can have dynamic fees, built-in limit orders or KYC gates. It turned the AMM into a platform. Hooks also became a new place for scams, so read before you trust one.
- **Curve** specialises in like-for-like swaps (stable against stable, stETH against ETH) with a curve that stays flat near the peg.
- **Balancer** runs weighted pools of up to eight tokens.

### 3. Lending: the bank
- **Aave**, the largest, with **$14.5B on Ethereum** for V3 alone, pools deposits and lends them against over-collateralised borrowers at algorithmic rates.
  - **Aave V4** launched on Ethereum on **30 March 2026** with a **hub-and-spoke** design: shared liquidity "hubs" (*Prime*, *Core* and *Plus*, from low to high risk) feeding specialised "spokes" with their own collateral rules, including real-world assets and fixed-rate credit.
  - It then expanded to Avalanche (July 2026) and to Circle's own L1, Arc (September 2026).
- **Sky Lending** ($6.0B) is the old MakerDAO engine that mints USDS. **SparkLend** ($5.1B) is its lending arm.
- **Morpho Blue** ($5.1B) is the minimalist's answer: tiny immutable lending markets, one collateral and one loan asset each, with **curators** (Gauntlet, Steakhouse, Sentora and others) building ERC-4626 vaults that spread deposits across those markets. Risk management has become a profession. Your yield now comes with a chief risk officer, whose name you've never seen.
- **Compound V3** ($1.3B) is the original. **Maple** ($2.8B) does institutional credit (Floor 9).

> [!tip] The liquidation engine, the beating heart of crypto lending
> Every loan has a **health factor**: collateral value × liquidation threshold ÷ debt.
> - When it drops below 1, anyone may repay part of the debt and seize collateral at a discount (5–10%).
> - **Liquidator bots** race for that bonus. That's why crashes come with fireworks of on-chain liquidations, and why lending protocols live or die on their **oracles**.

### 4. Staking & restaking: the savings account that secures the building
- **Liquid staking** turns staked ETH into a tradable token.
  - **Lido** is the largest protocol on Ethereum, at **$24.1B**. You stake ETH and get **stETH**, which earns validator rewards and can be used as collateral everywhere.
  - Others: **Binance staked ETH** ($8.7B), **ether.fi** ($4.7B), **Rocket Pool** ($1.3B, the most permissionless node set) and **StakeWise**.
- **Distributed validator technology** splits one validator's key across several operators: **SSV Network** ($13.0B) and **Obol** ($1.0B).
- **Restaking** lets staked ETH secure *other* services too, in exchange for extra rewards and extra slashing risk.
  - **EigenLayer**, rebranded **EigenCloud**, holds **$6.5B**. **Kelp** ($1.0B) and ether.fi wrap restaked positions into *liquid restaking tokens*.
  - The joke writes itself: it's yield on yield on yield, and so is the risk.

### 5. Oracles: the windows
Smart contracts can't see the outside world, so **oracles** bring prices in.
- **Chainlink** dominates. Its decentralised oracle networks also power the **CCIP** bridge.
- **Pyth** (pull-based, very fast, born on Solana) and **Chronicle** (Sky's) are the main alternatives.
- **Oracle failure is the most common way lending protocols die.** A manipulated price is a free loan.

### 6. Bridges: the skybridges
Bridges move value between chains.
- **Canonical bridges** are the rollups' own: Arbitrum's ($3.6B), Base's ($3.0B).
- **Messaging networks**: **LayerZero** ($7.1B), Chainlink **CCIP** ($1.5B), Wormhole's **Portal** ($1.4B).
- **USDT0** ($3.3B) is Tether's omnichain USDT.
- Bridges have been crypto's biggest honeypots: most of the largest hacks in history were bridge hacks. Treat every skybridge as a structure designed by the lowest bidder until proven otherwise.

![[ethereum-lego-web.svg]]

---

## 🛠️ Floor 8 · Composed Protocols: contraptions made of legos

Floor 8 holds no new primitives, only **assemblies**: protocols whose whole job is to combine Floor 7 in clever (sometimes too clever) ways.

- **Vault curators and capital allocators.** Morpho's curators, **Spark Liquidity Layer** ($2.3B) and **Concrete** ($1.1B) take deposits and route them across lending markets and strategies. DefiLlama now even has a category called "Risk Curators", which is how you know the industry has grown up, or at least grown a middle-management layer.
- **Yield tokenisation.** **Pendle** splits a yield-bearing token into a **principal token (PT)**, a fixed-rate bond that redeems 1:1 at maturity, and a **yield token (YT)**, a leveraged bet on future yield. It's how DeFi got a fixed-income market, and how traders got a new way to lose money.
- **Basis-trade products.** **Ethena USDe** ($4.8B on Ethereum) and **Falcon Finance** ($1.7B) package the "long spot, short perp" trade into stablecoin-shaped tokens.
- **Aggregators and intents.** You don't pick an exchange any more; you state what you want.
  - **1inch** and **0x** route across DEXs.
  - **CoW Swap** batches orders and lets **solvers** compete to settle them, often matching traders directly ("coincidence of wants") and protecting them from MEV.
  - **UniswapX** runs Dutch auctions among fillers.
  - Across chains, **ERC-7683** gives solvers a common order format, and the Ethereum Foundation's **Open Intents Framework** (February 2025) has rallied the major L2s around it.
  - The end state is **chain abstraction**: you click "swap", and someone else worries about which chain, which bridge and which pool.
- **Looping and leverage vaults.** These automate "deposit stETH → borrow ETH → stake → deposit → repeat". They're excellent in calm markets and educational in volatile ones.

> [!danger] The composability tax
> Every assembly inherits the risks of every part. A Pendle PT on a curated Morpho vault, backed by a basis-trade stablecoin and priced by an oracle, carries **five protocols' worth of smart-contract risk** plus the **economic risk** of the basis trade. When something breaks on Floor 7, Floor 8 is where the dominoes run. The 2022 collapses (Terra, then the lenders that held its assets) were exactly this shape.

---

## 🏛️ Floor 9 · Governance & the Penthouse: DAOs and the suits

At the top, two very different kinds of tenant.

**DAOs** govern the protocols. Token holders vote on parameters, upgrades and treasuries. The reality is less romantic than the theory: turnout is low, large holders and delegates dominate, and the important decisions are often settled in forum posts days before the vote. The well-run DAOs, such as Aave's risk-parameter process and Sky's, have turned into something like boards with very public minutes. And **timelocks** (delays between a vote and its execution) remain the single best protection users have: they give you time to leave the building before the renovation.

**Institutions** have moved into the penthouse. A few markers:
- **Tokenised Treasury and money-market funds**, such as BlackRock's BUIDL, Franklin Templeton's BENJI and their peers, sit mostly on Ethereum.
- Brokerages run their own L2s (Robinhood Chain).
- Aave V4 has spokes designed to hold real-world collateral.
- **Maple** has rebuilt institutional credit on-chain.

That's a story big enough for its own chapters: [[Institutions on Public Chains]] and [[Real World Assets]].

---

## 🔭 The Roof: what the cranes are building

Ethereum's roadmap has been "the Surge, the Verge, the Purge, the Splurge…" for years. In 2026 it gained a cleaner organising idea, **Lean Ethereum**: rebuild the protocol around primitives that survive the next few decades, including quantum computers.

| Horizon | What | Why you'd care |
|---|---|---|
| **Next (Glamsterdam; testnets live, mainnet date TBD)** | **ePBS** (EIP-7732), **block-level access lists** (EIP-7928), gas repricing | Fairer block building, parallel execution, and room for much higher gas limits |
| **2026–27** | Gas limit **toward and beyond 100M**; more blob capacity through further BPO steps; **real-time zkEVM proving** of L1 blocks | Validators could *verify a proof* instead of re-executing everything, the stated path to about 10,000 TPS on L1 itself |
| **~2027** | A production **leanVM**, a minimal zero-knowledge VM for aggregating signatures | The engine that makes post-quantum signatures affordable |
| **~2029 (target)** | **Post-quantum consensus**: hash-based **leanXMSS** signatures replace BLS; a move away from elliptic-curve assumptions in KZG and in user accounts | Ethereum stays standing if a large quantum computer arrives. Smart accounts (Floor 5) are how users will migrate their own keys without a hard fork |
| **Ongoing** | **Native and based rollups**: L2s that reuse L1's own execution or sequencing | Rollups that feel like Ethereum, not neighbours of it |

> [!quote] Where this is all going: Galena's read
> Three forces will shape the next five years of this building.
> 1. **The base layer is getting fast again.** After half a decade of "L1 is for settlement, go use a rollup", gas limits are climbing and zk-proving promises L1 throughput that doesn't sacrifice the Raspberry Pi in the closet. Expect rollups to specialise (brokerages, games, privacy, app-chains) rather than to be the only place things happen.
> 2. **DeFi is becoming infrastructure for regulated money.** Hub-and-spoke lending, async vaults (ERC-7540), curated risk and institutional L2s all point the same way. The penthouse is filling up, and it will want guard rails, permissioned spokes and compliance hooks. The interesting question is whether the permissionless floors below stay permissionless.
> 3. **The cryptography is about to change underneath everyone.** Every elliptic curve in this chapter (secp256k1, BLS12-381, the KZG setup) is due to be retired by around 2029. It will be the largest coordinated cryptographic migration ever attempted on a live financial system, and it's being done in public, which is exactly how it should be done.

---

## 📚 Sources (fetched 9 October 2026)
- **Network upgrades:** [Ethereum Foundation blog, protocol announcements](https://blog.ethereum.org/category/protocol) (Glamsterdam on Sepolia 6 Oct 2026; mainnet not yet scheduled) · [Fusaka mainnet announcement](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement) (3 Dec 2025; BPO schedule)
- **Gas limit and 2026 priorities:** [ethereum.org, "Building on Ethereum in 2026"](https://ethereum.org/latest/building-on-ethereum-in-2026/) · [The Block on the 60M gas limit](https://www.theblock.co/post/380687/ethereum-block-gas-limit-fusaka)
- **Staking:** [PrimeXBT news, validators ≈ 863k, 43.7M ETH staked](https://primexbt.com/news/ethereum-active-validators-fall-to-about-863000-as-staked-eth-climbs-to-approxim)
- **Rollups:** [L2BEAT scaling summary](https://l2beat.com/scaling/summary) (value secured and stages, fetched live)
- **DeFi TVL and stablecoins:** [DefiLlama protocols](https://defillama.com/) · [DefiLlama stablecoins by chain](https://defillama.com/stablecoins/chains) (fetched live via API)
- **Aave V4:** [The Block, "Aave V4 launches on Ethereum mainnet"](https://www.theblock.co/post/395617/aave-v4-launches-ethereum-mainnet)
- **Intents:** [Across, "Unifying Ethereum"](https://across.to/blog/unifying-ethereum-path-to-seamless-crosschain-interoperability) (ERC-7683, Open Intents Framework)
- **Post-quantum / Lean Ethereum:** [pq.ethereum.org](https://pq.ethereum.org/) · [ethereum.org, quantum resistance](https://ethereum.org/roadmap/future-proofing/quantum-resistance/)

---
**Related:** [[Ethereum]] · [[Solana]] · [[Cryptography and Zero Knowledge]] · [[Polynomial Commitments]] · [[Yield Maximization]] · [[Cross-Chain Tradeoffs]]
