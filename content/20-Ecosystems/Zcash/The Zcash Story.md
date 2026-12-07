---
type: chapter
title: The Zcash Story
subtitle: "Bitcoin with a cloak: how a chain of zero-knowledge proofs became the world's most serious private money — and survived its own counterfeiting scare"
tags: [defi, zcash, zec, privacy, zero-knowledge, halo2, sapling, orchard, ironwood, nu7, quantum, zsa, crosslink, tachyon, etf]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Ecosystems Hub|Ecosystems]] · [[Zcash]] · companion: [[Zcash Privacy Field Guide]]

# 🛡️ The Zcash Story
### *Bitcoin with a cloak: how a chain of zero-knowledge proofs became the world's most serious private money, and survived its own counterfeiting scare*

> [!abstract] The chapter in one breath
> Bitcoin is a glass bank vault: everyone can see every coin move, forever. **Zcash is the same vault with frosted glass**: the network can verify that every transaction is valid (no double spends, no money printed from nothing) **without seeing who paid whom, or how much**. It does this with **zero-knowledge proofs**, a branch of cryptography that sounds like a magic trick and sometimes behaves like one.
>
> Zcash has had a remarkable 2026:
> - a **critical bug** in its flagship shielded pool, found in May and fixed by July with a brand-new, formally verified pool called **Ironwood**;
> - a **mass walk-out** by its original wallet team, who promptly rebuilt themselves as a new company;
> - the first **spot ETF for a privacy coin** (Grayscale's ZCSH);
> - a price that took ZEC back into the **top ten** crypto assets, at around $1,100–1,300;
> - a concrete plan to go **post-quantum by 2027**.
>
> This chapter tells the whole story: structure, operation, cryptography, the latest innovations, the quantum plan, the ecosystem and the marketplaces. The practical "how do I get in and out privately?" lives in its companion, the [[Zcash Privacy Field Guide]].
>
> *Facts are as of 9 October 2026, from the ZIP index (zips.z.cash), z.cash, SEC filings and primary announcements (sources at the end).*

![The Frosted Vault](zcash-frosted-vault.jpg)
*Figure 5.0: The Frosted Vault — The transparent public bank vault contrasted with the shielded cryptographic chambers of Sprout, Sapling, Orchard, and Ironwood.*

---

## 📜 Part I · Origins: a magic trick goes to production

In 2013, a group of cryptographers at Johns Hopkins, MIT, Technion and Tel Aviv (Eli Ben-Sasson, Alessandro Chiesa, Matthew Green, Ian Miers, Eran Tromer, Madars Virza and others) asked a simple question: *could Bitcoin be made private without trusting anyone?* Their answer, **Zerocash**, used zk-SNARKs, proofs that convince you a statement is true while revealing nothing else, to hide sender, receiver and amount while proving that no money was created or double-spent.

**Zcash launched on 28 October 2016.** It's a Bitcoin cousin at heart:
- a **fixed supply of 21 million ZEC**;
- **halvings** every four years, the most recent in November 2024;
- proof-of-work mining with **Equihash**, a memory-hard puzzle;
- 75-second blocks since 2019's Blossom upgrade, about to become **25 seconds** in NU7.

What makes it different is a second world inside the first: the **shielded pools**.

---

## 🏗️ Part II · Structure: two worlds and four pools

### The transparent world
Zcash's **transparent addresses** (`t1…`) behave exactly like Bitcoin's. They exist for compatibility with exchanges, miners and anything that only speaks Bitcoin. Everything on them is public.

### The shielded world: four generations of pools
Shielded funds live in **pools**, each built on a different generation of cryptography:

| Pool | Launched | Proof system | Trusted setup? | Status (Oct 2026) |
|---|---|---|---|---|
| **Sprout** | 2016 | BCTV14, later Groth16 | Yes (the famous 2016 "ceremony") | Retired: deposits disabled, legacy funds can only leave |
| **Sapling** | 2018 | **Groth16** over **BLS12-381** (a curve Zcash *invented*; Ethereum later adopted it) | Yes ("Powers of Tau" plus a Sapling ceremony) | Active; fast proofs made shielded mobile wallets possible |
| **Orchard** | 2022 (NU5) | **Halo 2** over the Pallas/Vesta curves | **No**: Halo 2 needs no trusted setup | **Sealed in 2026** after the soundness bug; funds migrating out |
| **Ironwood** | 28 July 2026 (NU6.3) | A new, **formally verified** circuit (see ZIP 258 and its companions) | No | The new home of shielded ZEC |

Each pool is fenced by a **turnstile** (ZIP 209). The protocol tracks how much ZEC has entered each pool and refuses to let more leave than went in. It's Zcash's insurance policy: if a pool's cryptography ever breaks, **counterfeit coins can't escape that pool**, and the damage stays bounded and measurable. In 2026 that insurance policy paid out (Part V).

### Unified addresses and keys
Since NU5, wallets use **unified addresses** (`u1…`, ZIP 316), one address that bundles receivers for several pools; the sender's wallet picks the most private one it supports. Behind each address sits a family of keys:
- the **spending key**, which moves money;
- the **full viewing key**, which can see incoming *and* outgoing transactions;
- the **incoming viewing key**, which sees incoming payments only.

Viewing keys are Zcash's quiet superpower: **selective disclosure**. You can show an auditor, tax authority or business partner exactly your own transactions, and no one else's, without handing over your spending power. Privacy *and* compliance, by the owner's choice.

---

## ⚙️ Part III · Operation: what actually happens when you send shielded ZEC

![Anatomy of a Shielded Transaction](zcash-shielded-tx-anatomy.svg)
*Figure 5.1: Anatomy of a Shielded Transaction — The public envelope (nullifiers, commitments, Halo 2 proof, balance stamp) versus the private interior (keys, values, memo).*

A shielded payment is built from a few elegant parts:
1. **Notes.** Shielded money exists as *notes*: little encrypted IOUs that say "this much ZEC belongs to this key".
2. **Note commitments.** When a note is created, a **commitment** (a cryptographic hash that hides its contents) is added to a giant Merkle tree, the **note commitment tree**. Orchard and Ironwood hash it with **Sinsemilla**, a hash designed to be cheap inside proofs.
3. **Nullifiers.** When a note is spent, the spender publishes its **nullifier**, a unique tag derived from the note and the owner's key. Anyone can check that a nullifier hasn't been seen before, which rules out double spends, but nobody can link the nullifier to the commitment it cancels. That unlinkability is the heart of the privacy.
4. **The zero-knowledge proof.** The transaction carries a proof that says, in effect:
   - "I know a note in the tree, I own it, this nullifier belongs to it, and the outputs I'm creating are well-formed";
   - "Inputs minus outputs equals the fee"
   
   all without revealing *which* note, *whose* key or *how much*.
5. **Value commitments and the binding signature.** Amounts are hidden in **homomorphic Pedersen commitments**, which can be added up while still hidden. A **binding signature** proves the hidden inputs and outputs balance, so no ZEC is printed from thin air.
6. **Encrypted notes and memos.** The recipient's note, and a 512-byte **encrypted memo** for invoices, messages or love letters, is encrypted to their key using a Diffie–Hellman key agreement and ChaCha20-Poly1305. The recipient's wallet finds its money by **trial-decrypting** every shielded output on the chain. That's why shielded wallets used to be slow to sync, and why Project Tachyon (Part VI) wants to change it.

> [!tip] The cryptography, decoded
> - **zk-SNARK**: a *Succinct Non-interactive ARgument of Knowledge*. It's short (a few hundred bytes to a few kilobytes), needs no back-and-forth, and proves you *know* a secret satisfying some rules. Zcash compiles "the rules of a valid payment" into an arithmetic **circuit** and proves you have a valid way to fill it in.
> - **Groth16 versus Halo 2.**
>   - Groth16 (Sapling) makes tiny proofs but needs a per-circuit **trusted setup**; if its secret "toxic waste" were kept, someone could forge proofs.
>   - **Halo 2** (Orchard and Ironwood) uses **recursive proof composition** over a cycle of curves (Pallas and Vesta) plus an inner-product polynomial commitment, so it **needs no trusted setup at all**.
>   
>   That removed the most criticised piece of Zcash's design.
> - **Signatures.** Spend authorisation uses **re-randomisable Schnorr signatures**: RedJubjub in Sapling, RedPallas in Orchard. Each spend uses a fresh randomised key, so signatures can't be linked to your identity.
> - Every one of these elliptic-curve tools (Pallas, Vesta, Jubjub, BLS12-381) is vulnerable to a large quantum computer. That's why Part VII exists.

---

## 🏛️ Part IV · Who runs Zcash: a governance soap opera with a happy-ish ending

Zcash has no CEO, but it does have **organisations**, and in 2026 their relationships made headlines.

| Organisation | Role |
|---|---|
| **Zcash Foundation (ZF)** | Non-profit; builds **Zebra**, the Rust full node that has been the **only** consensus node since July 2026; stewards governance processes and ZIP editing |
| **Zcash Open Development Lab (ZODL)** | The former **Electric Coin Company** engineering team (see below); builds the **Zodl** wallet (formerly Zashi) and drives much of the protocol roadmap |
| **Electric Coin Company (ECC) / Bootstrap** | ECC created Zcash; Bootstrap is the non-profit that owns ECC |
| **Shielded Labs** | Funds research and **Crosslink** (hybrid proof-of-stake); funded the audit that found the 2026 Orchard bug |
| **Zcash Community Grants (ZCG)** | Distributes the community share of block rewards to independent builders |
| **Coinholders** | Increasingly consulted through **coinholder polls** on major decisions (dev-fund allocation, the protocol "lockbox") |

**The January 2026 walk-out.** On **7 January 2026**, the entire ECC team, the people who built the Zashi wallet and much of modern Zcash, quit in a coordinated move. They said they'd been "constructively discharged" by Bootstrap's board in a dispute over restructuring and spinning out the wallet. ZEC fell about 20–25% in a day.
- Within 24 hours they had announced a new company, **cashZ**.
- They then organised as the **Zcash Open Development Lab (ZODL)**, and the wallet was relaunched as **Zodl**.
- Bootstrap's position was that a non-profit's legal duties limited what it could approve.

The protocol kept producing blocks throughout, which is rather the point of a protocol.

**Funding.** Zcash has always set aside part of block rewards for development: first a founders' reward, then a 20% dev fund split between ECC, ZF and grants. Since the November 2024 halving it has gone to **Zcash Community Grants** plus a protocol-held **lockbox**, whose release is being decided by coinholders and further upgrades. NU7's candidate **Network Sustainability Mechanism** ZIPs (235 and 237) go further: **remove 60% of transaction fees from circulation** and make issuance *halving-preserving*, a gentle move toward Ethereum-style fee burning for a Bitcoin-style coin.

---

## 🧯 Part V · The 2026 crisis: when the insurance policy paid out

![The Turnstile Holds](zcash-turnstile-timeline.svg)
*Figure 5.2: The Turnstile Holds — Chronology of the 2026 Orchard soundness vulnerability, circuit sealing, and orderly migration through the turnstile to Ironwood.*

On **29 May 2026**, independent researcher **Taylor Hornby**, auditing Zcash for Shielded Labs, found a **critical soundness flaw** in Orchard's zero-knowledge circuit: in the elliptic-curve components of the Halo 2 proving system, present since Orchard launched in 2022. In principle, it could have allowed the **undetectable creation of counterfeit ZEC inside the Orchard pool**.

Here's why Zcash didn't collapse:
1. **The turnstile bounded the damage.** Whatever might have been counterfeited inside Orchard could never leave it in excess of what had legitimately entered. Supply *outside* Orchard was provably safe.
2. **The fix was a new pool.** Rather than patch Orchard in place, developers built **Ironwood**, a new shielded pool with a **formally verified** circuit (its correctness proved mathematically, not just tested) and independent security review. It activated in **NU6.3 on 28 July 2026** at block **3,428,143**. Before that, the zcashd node software reached its scheduled end of support on 18 July, so the upgrade ran on a **Zebra-only network**.
3. **Migration through the turnstile.** Orchard funds move to Ironwood only *through* the turnstile accounting, so the total that crosses is checkable against what was deposited. By **10 September**, about **88% of the sealed Orchard balance had migrated**, leaving roughly 427,000 ZEC still to move.

The market reacted the way markets do: **ZEC halved in June**, then rallied through the summer as the fix landed, the ETF launched and institutions arrived. Shielded holdings recovered to about **4.9 million ZEC, roughly 29% of supply**.

> [!quote] Why this is actually a success story
> Every serious cryptographic system will eventually meet a serious bug. What matters is whether the design **assumed it would**. Zcash's turnstiles were specified in 2019 (ZIP 209) for exactly this scenario, an unknown break in one pool, and in 2026 they did their job: bounded loss, auditable supply, orderly migration. It's the most impressive piece of defensive engineering in this whole book, and it worked on its first real test.

---

## 🚀 Part VI · Recent innovations and what's in the pipeline

| Innovation | What it is | Status (Oct 2026) |
|---|---|---|
| **Zebra + Z3 stack** | Rust full node (Zebra), plus the **Zaino** indexer and **Zallet** wallet, replacing the old C++ zcashd | ✅ Zebra-only network since July 2026 |
| **Ironwood** | Formally verified shielded pool (NU6.3) | ✅ Live since 28 July 2026 |
| **NU7: 25-second blocks** (ZIP 218) | Three times faster blocks, plus limits on shielded actions per block to protect wallets from spam | 🟡 On testnet since early October; developers target a **November** mainnet activation, though z.cash still lists **no activation height** |
| **Network Sustainability Mechanism** (ZIPs 235 and 237, plus drafts 233 and 234) | Burn 60% of fees; halving-preserving issuance | 🟡 NU7 candidates |
| **Zcash Shielded Assets (ZSAs)** (ZIPs 226 and 227) | User-issued tokens *inside* the shielded pool: private stablecoins, private tokenised assets | 🟠 Draft; audited code on testnet; not in the current NU7 list |
| **Crosslink** (Shielded Labs) | Hybrid consensus: keep proof-of-work, add **proof-of-stake finality** (and ZEC staking) | 🟠 Research and testnet in 2026 |
| **Project Tachyon** (Sean Bowe and others) | A deep re-architecture: **oblivious syncing** (wallets stop trial-decrypting the whole chain), far less on-chain data per payment, and massive scalability | 🟠 Staged rollout; the design behind the post-quantum step |
| **Memo bundles** (ZIP 231) | Larger, more flexible encrypted memos | 🟠 Draft |
| **Cross-chain private swaps** | NEAR Intents and Maya integrations in wallets: swap BTC, ETH or USDC straight into shielded ZEC | ✅ Live (see the [[Zcash Privacy Field Guide]]) |

---

## ⚛️ Part VII · Becoming quantum ready

Zcash has an unusual quantum problem and an unusual quantum advantage.
- **The problem:** everything in Part III rests on elliptic curves, which a large quantum computer could break. Worse, shielded transactions store **encrypted notes on-chain forever**. An adversary could "**harvest now, decrypt later**": save today's ciphertexts and read them once quantum computers arrive. For a privacy coin, that's an existential threat even if no coins are ever stolen.
- **The advantage:** the proofs themselves are built so funds can be made **recoverable**. A quantum attacker who can forge signatures still can't spend a note without knowing secrets that are protected by hash functions, which quantum computers barely dent.

**The three-step quantum roadmap** (published by ZODL in May 2026):
1. **Quantum recoverability, ZIP 2005 "Ironwood Quantum Recoverability" (status: Proposed).** Wallets derive keys so that, if elliptic curves are ever broken, users can still **prove ownership and move funds into a safe pool** using hash-based secrets, without exposing their privacy. It's an emergency exit built into the walls. Quantum-recoverable wallets began rolling out from mid-2026.
2. **Post-quantum key exchange (ML-KEM) with Tachyon.** The note encryption moves to **ML-KEM**, NIST's standardised post-quantum key-encapsulation scheme (FIPS 203), as Tachyon arrives. That's the point at which harvested ciphertexts stop being readable in the future, and shielded **privacy itself becomes post-quantum**.
3. **A fully post-quantum shielded pool.** Recoverability-protected funds migrate into a pool whose proofs and signatures are post-quantum throughout. The target is **2027**: "12 to 18 months" from the May 2026 announcement, by ZODL's own timeline.

> [!tip] Why Zcash is a quantum front-runner
> Bitcoin is still debating whether to freeze Satoshi's coins (see [[Bitcoin Quantum Roadmap]]). Ethereum's post-quantum consensus targets about 2029 (see [[The Ethereum Stack]]). Solana has a plan "ready if needed" (see [[The Solana Stack]]). **Zcash has a ZIP, live recoverable wallets and a 2027 target.** A privacy coin can't afford to be late: once a quantum computer exists, every harvested ciphertext becomes readable.

---

## 🌍 Part VIII · The ecosystem and the marketplaces

![The Zcash Archipelago](zcash-archipelago.svg)
*Figure 5.3: The Zcash Archipelago — The sovereign shielded core, liquidity ferries, institutional docks, and the 2027 regulatory horizon.*

### Wallets
- **Zodl** (formerly Zashi, by ZODL) is the flagship mobile wallet: shielded by default, with built-in private swaps via NEAR Intents.
- **Zingo**, **Ywallet**, **Unstoppable** and **Edge** are other shielded-capable wallets.
- **Keystone** offers air-gapped hardware signing for shielded transactions.
- Desktop and server users run **Zebra** plus Zallet.

### Marketplaces: where ZEC trades
1. **Centralised exchanges.** Coinbase, Kraken, Gemini, Binance and others list ZEC, mostly through **transparent** deposits and withdrawals; support for shielded (unified-address) withdrawals varies by exchange. In some jurisdictions privacy coins face delisting pressure. The big one ahead is the **EU's Anti-Money Laundering Regulation (AMLR, Article 79)**. From **10 July 2027** it bars EU-regulated exchanges and custodians from listing, trading or custodying "anonymity-enhancing" coins. It binds the *platforms*, not people: individuals may still hold, self-custody and transact ZEC.
2. **Intent-based cross-chain swaps.**
   - **NEAR Intents** lets wallets swap BTC, ETH, SOL or stablecoins directly into ZEC, and back out, without a centralised exchange. It became one of the biggest drivers of 2025's ZEC demand. Zodl's swaps run on it.
   - **Maya Protocol** (a THORChain-style cross-chain AMM) and **SwapKit** offer further non-custodial routes.
   - *Caveat:* these keep you private **inside Zcash**, but the other side of the swap (your BTC or ETH transaction) still leaves public metadata on its own chain.
3. **Wrapped ZEC elsewhere**, such as bridged representations on Solana, brings ZEC into other chains' DeFi, at the cost of trusting the bridge and giving up shielding while wrapped.
4. **No native DeFi, yet.** Zcash has no smart contracts. **ZSAs** would let private stablecoins and tokenised assets live inside the shielded pool. That's Zcash's eventual path to *private* DeFi.

### Institutions arrive at the privacy coin
- **Grayscale's Zcash ETF (ZCSH)**, converted from its trust and listed on NYSE Arca in **August 2026**, is the **first spot ETF for a privacy coin** (2.5% fee). In September, DCG bought about **$100 million** of shares, paying in ZEC.
- **The Winklevoss twins** filed for a rival spot ZEC ETF on **6 October 2026**: proposed ticker **WINK**, Nasdaq, a 0.25% fee, Gemini as custodian. The filing lists the Orchard flaw as a risk factor, honestly.
- **Cypherpunk Technologies**, a Winklevoss-backed public company, is the largest **ZEC treasury company**: about **323,000 ZEC** (around 1.9% of supply) as of August 2026, with a stated goal of 5%.
- **The market:** ZEC trades at about **$1,100–1,300** in early October 2026 (prices differ across venues), for a market capitalisation near **$19–20 billion**, roughly **tenth** among crypto assets. That's a remarkable comeback for a coin many had written off as a 2017 relic.

---

## 🔭 Part IX · Where Zcash is going

| Horizon | Expect | Why it matters |
|---|---|---|
| **Q4 2026** | **NU7** (25 s blocks, fee burn, halving-preserving issuance), if the November target holds; Orchard migration to Ironwood completes | Faster payments, a sustainability story, and the end of the Orchard chapter |
| **2026–27** | **Quantum-recoverable wallets** everywhere; **ML-KEM** note encryption via **Tachyon**; oblivious sync makes mobile wallets instant | Harvest-now-decrypt-later stops working; shielded becomes as easy as transparent |
| **2027** | A **fully post-quantum shielded pool** (target) | Zcash is likely the first major chain to be post-quantum end to end |
| **2027+** | **ZSAs**: private stablecoins and tokenised assets inside the pool; **Crosslink** proof-of-stake finality and ZEC staking | Zcash could go from private *money* to private *finance* |
| **Regulatory weather** | EU AMLR platform ban (10 July 2027) versus US ETFs; viewing keys as the compliance bridge | Privacy coins either get a "private but auditable" category in law or get pushed to the edges of the regulated world. Viewing keys are Zcash's best argument |

> [!quote] Where this is all going: Galena's read
> 1. **Privacy has become a feature institutions want**, not just something regulators fear. ETFs, treasury companies and Wall Street's own push for confidential transfers (see [[Institutions on Public Chains]]) all point the same way. Zcash, with selective disclosure through viewing keys, is the most mature product in that category.
> 2. **2026 proved the engineering.** A critical bug found by an audit, bounded by a turnstile, fixed with a formally verified pool, migrated in public, with no lost funds proven. That's what a serious monetary system looks like under stress.
> 3. **The quantum clock favours the prepared.** Zcash's plan is the most concrete in the industry. If it ships on time, it will be the reference design others copy.
> 4. **The governance drama is the risk to watch.** Zcash has more organisations than a small government, and January's split showed how fragile the human layer is. Crosslink staking and coinholder polls may eventually move more power to coinholders. Whether that brings stability or a new kind of drama is the open question.

---

## 📚 Sources (fetched 9 October 2026)
- **ZIPs:** [zips.z.cash (index, NU7 candidates, ZIP 2005, ZSA ZIPs 226/227, ZIP 258 NU6.3)](https://zips.z.cash/) · [z.cash: NU7 page (no activation height set)](https://z.cash/upgrade/nu7/) · [z.cash: zcashd deprecation](https://z.cash/support/zcashd-deprecation/)
- **Orchard flaw and Ironwood:** [Crowdfund Insider](https://www.crowdfundinsider.com/2026/07/294291-privacy-focused-zcash-zec-launches-ironwood-upgrade-following-orchard-security-vulnerability/) · [CoinDesk: about $80M into Ironwood on day one](https://www.coindesk.com/tech/2026/07/29/about-usd80-million-zec-crosses-into-zcash-s-new-ironwood-pool-in-the-first-day) · [KuCoin: Q3 2026 migration figures](https://www.kucoin.com/blog/zcash-q3-2026-ironwood-migration-zec-1000-rally)
- **Quantum plan:** [CoinDesk: quantum-recoverable wallets; post-quantum by 2027](https://www.coindesk.com/tech/2026/05/08/zcash-to-roll-out-quantum-recoverable-wallets-within-a-month-go-quantum-proof-by-2027) · [CoinDesk Research: Tachyon and quantum readiness](https://www.coindesk.com/research/building-the-zcash-machine-tachyon-and-quantum-readiness)
- **ECC split:** [CoinDesk: Zashi builders form cashZ](https://www.coindesk.com/markets/2026/01/09/builders-behind-popular-zcash-wallet-zashi-to-launch-new-startup-cashz) · [crypto.news: Zashi rebrands to Zodl](https://crypto.news/zcash-wallet-zashi-rebrands-zodl-team-split-2026/) · [Protos](https://protos.com/zcash-core-team-quits-over-restructuring-conflict-zec-down-20/)
- **ETFs and treasuries:** [SEC: Zcash ETF 8-K (Sept 2026)](https://www.sec.gov/Archives/edgar/data/0001720265/000119312526385317/zcsh-20260908.htm) · [The Block: Winklevoss "WINK" filing](https://www.theblock.co/news/markets/2026-10-06-winklevoss-files-spot-zcash-etf-wink-417826) · [Cypherpunk Technologies Q2 2026 results](https://www.prnewswire.com/news-releases/cypherpunk-technologies-reports-second-quarter-2026-financial-results-302849045.html)
- **Swaps:** [CoinDesk: NEAR Intents and Zashi](https://www.coindesk.com/markets/2025/10/09/near-intents-activity-spikes-as-zcash-s-zashi-wallet-taps-it-for-private-swaps) · [ECC: Zcash + Maya](https://electriccoin.co/blog/zcash-maya-privacy-self-sovereignty-and-decentralization/)
- **EU AMLR:** [didit: AMLR rules for CASPs from July 2027](https://didit.me/blog/amlr-crypto-casp-requirements/) · [ZIP 209: the turnstile rule](https://zips.z.cash/zip-0209)
- **Price:** [CoinDesk ZEC price](https://www.coindesk.com/price/zcash) (prices vary by venue; checked 9 Oct 2026)

---
**Related:** [[Zcash]] · [[Zcash Privacy Field Guide]] · [[Bitcoin]] · [[Bitcoin Quantum Roadmap]] · [[Cryptography and Zero Knowledge]] · [[Polynomial Commitments]]
