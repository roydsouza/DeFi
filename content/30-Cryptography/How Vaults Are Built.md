---
type: chapter
title: How Vaults Are Built
subtitle: "Inside the safe: share accounting, rounding wars, PDAs, datums, covenants — how five chains lock up other people's money, and how it goes wrong"
tags: [defi, vaults, smart-contracts, erc-4626, erc-7540, aave, morpho, solana, pda, anchor, cardano, eutxo, plutus, aiken, bitcoin, taproot, miniscript, covenants, babylon, zcash, security, formal-verification]
as_of: 2026-10-09
updated: 2026-10-09
author: galena
---

🏠 [[index|Flight Deck]] · [[Cryptography Hub]] · companion: [[The Cryptographer's Toolkit]]

# 🏦 How Vaults Are Built
### *Inside the safe: share accounting, rounding wars, PDAs, datums, covenants. How five chains lock up other people's money, and how it goes wrong*

> [!abstract] The chapter in one breath
> A **vault** is the most important object in DeFi: a contract that holds other people's money and follows rules about who may take it out, how much, and when. Every lending market, staking pool, yield product, bridge and tokenised fund in this book is a vault in disguise.
>
> Every vault, on every chain, has to answer the same three questions:
> 1. **Custody:** who or what controls the assets?
> 2. **Accounting:** whose share is whose?
> 3. **Policy:** what may happen, by whom, and when?
>
> The five chains answer in very different ways:
> - **Ethereum:** contracts that *own* tokens and keep a ledger of shares;
> - **Solana:** keyless addresses controlled by programs;
> - **Cardano:** coins locked by scripts that judge each spend;
> - **Bitcoin:** keys, timelocks and (maybe one day) covenants;
> - **Zcash:** a cold wallet and a viewing key.
>
> This chapter opens each safe, shows the mechanism, and then shows the burglars' favourite tricks.

![Five Safes](five-safes.jpg)
*Figure 6.2: Five Safes — Five architectural vault designs across Ethereum (ledger & clockwork), Solana (keyless PDA robot arm), Cardano (crystal script & judge's gavel), Bitcoin (heavy iron & timelock hourglass), and Zcash (frosted safe).*

---

## Part I · Ethereum: contracts that own things and keep ledgers

On Ethereum, a contract can **own tokens directly**. A vault contract holds, say, 10 million USDC in its own balance (an entry in the USDC contract's storage) and keeps its **own ledger** of who's entitled to what. Almost all modern vaults follow one standard.

### 1. ERC-4626: the shared grammar of vaults
An ERC-4626 vault takes an **asset** (USDC, WETH, stETH…) and issues **shares**, which are themselves ERC-20 tokens. Everything hinges on one ratio:

> **price per share = totalAssets ÷ totalSupply (of shares)**

| Function | What it does | Rounding (in the vault's favour) |
|---|---|---|
| `deposit(assets)` | Take assets, mint shares = assets × supply ÷ totalAssets | Shares **round down** (you get slightly fewer) |
| `mint(shares)` | Mint exactly N shares; take the assets required | Assets **round up** (you pay slightly more) |
| `withdraw(assets)` | Give exactly N assets; burn the shares required | Shares burned **round up** |
| `redeem(shares)` | Burn N shares; give assets = shares × totalAssets ÷ supply | Assets **round down** |
| `convertToAssets` / `convertToShares` / `preview*` | Read-only quotes | Must match what actually happens |

**Why the rounding rules matter:** integer maths always rounds, and each rounding decides who gets the dust. If a vault ever rounds in the *user's* favour, an attacker can deposit and withdraw a million times and walk off with the vault one wei at a time. The standard's rule, **always round against the person interacting**, is the whole security model in five words.

**Where the yield comes from:** the vault deploys its assets into a **strategy** (lending on Aave, a Morpho market, staking, T-bills). As the strategy earns, **totalAssets grows while totalSupply doesn't**, so each share is worth more. Depositors never "claim" yield; their shares simply redeem for more.

### 2. The inflation (donation) attack, and its cure
The classic vault exploit:
1. The attacker is the **first depositor** and deposits 1 wei, receiving 1 share.
2. The attacker **donates** a large amount (say 10,000 USDC) directly to the vault's balance, *without* depositing. totalAssets jumps, and 1 share is now worth 10,000 USDC.
3. A victim deposits 9,999 USDC. Shares = 9,999 × 1 ÷ 10,000, which rounds down to **0 shares**.
4. The attacker redeems the single share and takes nearly everything.

**The cure (now standard):** **virtual shares and assets**, as in OpenZeppelin's `_decimalsOffset`. The vault pretends there are always some extra shares and assets on the books, so a donation is mostly captured by the phantom holders and the attack becomes unprofitable. Other defences are seeding every new vault with a **dead deposit** (shares sent to an unspendable address) and requiring a **minimum first deposit**.

### 3. Fees: minted, not taken
Good vaults don't skim assets for fees; they **mint shares to the fee recipient**.
- A **management fee** accrues over time: x% a year, minted pro rata.
- A **performance fee** takes a cut of gains above a **high-water mark**, so the manager isn't paid twice for recovering a loss.

Minting dilutes everyone equally and keeps the accounting honest. Fee logic is also a favourite hiding place for bugs, which is why auditors read it first.

### 4. Curated vaults: Morpho as the case study
**Morpho** separates DeFi lending into two layers:
- **Morpho Blue markets:** tiny, **immutable** lending markets, each defined by exactly five parameters:
  1. loan asset;
  2. collateral asset;
  3. **oracle**;
  4. **interest-rate model**;
  5. **LLTV** (the liquidation loan-to-value).
  
  No governance can change a market after creation, so there's no admin key to steal.
- **Vaults on top (MetaMorpho / vault V2):** ERC-4626 vaults run by **curators** (Gauntlet, Steakhouse, Sentora and others) that allocate deposits across many markets, within **caps**.
  - **Roles:** **owner**, **curator** (sets caps), **allocator** (moves funds) and **guardian** (can veto).
  - **Timelocks** sit on anything that *increases* risk: raising a cap or adding a market.
  - The idea is that depositors can see a risky change coming and leave first.

> [!tip] The timelock is the most underrated security feature in DeFi
> A **timelock** forces a delay (hours to days) between a decision and its effect. It turns "trust the admins" into "trust the admins, *or leave before their change lands*". When you evaluate a vault, ask three questions:
> - What's the timelock on risk-increasing changes?
> - Who can **pause** it?
> - Who can **upgrade** it?

### 5. Lending vaults: Aave's aTokens and the liquidity index
Aave doesn't use ERC-4626 shares. Your deposit is an **aToken** (aUSDC, say) whose **balance grows** every block. Underneath:
- the contract stores your **scaled balance** (deposit ÷ liquidity index at deposit time);
- it multiplies by the **current liquidity index**, which compounds with the supply rate;
- your visible balance = scaled balance × current index.

It's the same idea as share price, presented as a rising balance. Aave V4 (March 2026) reorganised this around **hubs** that hold liquidity and **spokes** that apply collateral rules (see [[The Ethereum Stack]]).

**Liquidation math, the vault's immune system:**
- **Health factor** = Σ(collateral × price × liquidation threshold) ÷ debt.
- Below 1, anyone may repay part of the debt and seize collateral **plus a bonus** (5–10%).
- If collateral can't cover the debt, the protocol has **bad debt**, handled by reserves, insurance modules or socialised losses (Morpho markets socialise bad debt to that market's suppliers, which is one reason curators matter).

### 6. Asynchronous vaults: ERC-7540 for the real world
Tokenised funds can't redeem instantly; T-bills settle on business days. **ERC-7540** extends 4626 with **requests**: `requestDeposit`, then later `deposit`, and `requestRedeem`, then later `redeem`, with explicit pending and claimable states. It's how BUIDL-style funds and RWA credit pools fit DeFi's grammar (see [[Real World Assets]]).

### 7. Upgradeability: the master key problem
Many vaults sit behind **proxies** (transparent or UUPS). The logic contract can be swapped, which is great for fixing bugs and terrible if the upgrade key is stolen or misused. The industry's answers, from strongest to weakest:
1. **immutability** (Morpho Blue, Uniswap cores);
2. **upgrades behind long timelocks** controlled by a DAO;
3. **security councils** (multisigs) for emergencies only;
4. "a team multisig can upgrade instantly", which is a red flag for serious money.

### 8. How Ethereum vaults get robbed (and defended)

| Attack | How it works | Defence |
|---|---|---|
| **Reentrancy** | The vault sends tokens *before* updating its ledger; the receiver calls back in and withdraws again (The DAO, 2016) | **Checks-effects-interactions** ordering; reentrancy guards; beware **read-only reentrancy**, where another contract reads your stale state mid-call |
| **Oracle manipulation** | A flash loan pushes a thin pool's price; the vault values collateral at the fake price | Robust oracles (Chainlink, TWAPs, multiple sources), sanity bounds, never spot prices from a single pool |
| **Rounding and precision** | Tiny rounding errors repeated in a loop, or empty-market edge cases | Round against the user; virtual shares; fuzzing and invariant tests |
| **Donation / inflation** | See §2 | Virtual offset, dead shares |
| **Access-control slip** | A function meant for admins is callable by anyone | Role checks, audits, formal verification |
| **Signature replay / approval phishing** | Old permits reused; users tricked into unlimited approvals | Nonces, deadlines, domain separators (EIP-712); wallet simulation |
| **Upgrade or governance capture** | A malicious upgrade or a flash-loaned governance vote | Timelocks, vote snapshots, guardians |

**The modern assurance stack:** independent **audits**, **fuzzing and invariant testing** (Foundry, Echidna), **formal verification** (Certora, Halmos, K) of properties like "total claims ≤ total assets", **bug bounties** (Immunefi), and **monitoring** with automatic pause triggers.

---

## Part II · Solana: keyless addresses run by programs

On Solana, programs are **stateless** and data lives in **accounts** (see [[The Solana Stack]]). So who holds a vault's tokens?

### 1. Program-derived addresses (PDAs): safes with no keyhole
A **PDA** is an address derived from a program ID plus some **seeds** (e.g. `["vault", user_pubkey]`) plus a **bump** byte, chosen so the address is deliberately **off the Ed25519 curve**. Being off the curve means **no private key exists for it**: nobody can sign for it, not even the developers. Only the program that derived it can authorise moves, by calling `invoke_signed` with the same seeds.

A Solana vault is typically:
- a **vault state account** (a PDA) holding the ledger: total shares, parameters, authority;
- one or more **token accounts owned by the PDA**, holding the actual USDC or SOL;
- **user position accounts** (often PDAs seeded by the user's key) recording each depositor's shares.

Moving funds means the program makes a **cross-program invocation (CPI)** into the token program, *signing as the PDA*.

### 2. Anchor and account validation: the real security perimeter
Because every account is *passed in* by the caller, the program must **check each one**:
- Is it owned by the right program?
- Is it the PDA it claims to be, with the right seeds and bump?
- Did the right person sign?
- Is the token account's mint the expected one?

The **Anchor** framework encodes these as declarative constraints (`seeds`, `bump`, `has_one`, `owner`, `signer`, `token::mint`…). Forgetting one is the Solana equivalent of leaving the safe open.

| Solana-specific attack | How it works | Defence |
|---|---|---|
| **Missing signer check** | The program assumes the "authority" account signed, but never checks | `Signer` constraints |
| **Missing owner check / account substitution** | The attacker passes a fake account with the same layout | Owner checks, Anchor typed accounts, discriminators |
| **PDA confusion** | Wrong or colliding seeds let one user's PDA stand in for another's | Unique, well-namespaced seeds; canonical bump |
| **Arithmetic overflow / rounding** | As on Ethereum | Checked maths; round against the user |
| **CPI to an arbitrary program** | The vault calls a program address supplied by the attacker | Hard-code or verify program IDs |
| **Token-2022 surprises** | Transfer **fees**, **hooks** or **interest-bearing** displays change what "amount received" means | Read actual balances after transfer; handle extensions explicitly |

**Institutional custody on Solana** runs through **Squads**, a smart-account and multisig program with **timelocks**, **spending limits** and role-based permissions. It holds a large share of serious treasuries.

---

## Part III · Cardano: coins locked by judges

Cardano uses **EUTXO**, Bitcoin's coin model extended with data and scripts. There are no balances held by contracts. Instead, **coins (UTXOs) sit at a script address**, and the **validator script** acts as a judge every time someone tries to spend them.

### 1. Datum, redeemer, context
Every spend from a script address presents three things to the validator:
- **Datum:** the state attached to the locked UTXO ("this vault holds 1,000 ADA; total shares are 950; the owner is X").
- **Redeemer:** the action requested ("withdraw 50 shares").
- **Script context:** the *entire* spending transaction (all inputs, outputs, signatures and validity interval).

The validator returns **true or false**. If true, the transaction is valid and typically **creates a new UTXO at the same address with an updated datum**: the vault's new state.

### 2. What makes it different
- **Determinism.** You know a transaction's outcome and **exact fee before submitting it**. Either it validates as built, or it fails without charging you a fee (only a collateral input is at risk if a script unexpectedly fails). There are no surprise reverts mid-execution.
- **Concurrency is the hard part.** A vault's state lives in *one* UTXO, which only *one* transaction can spend per block. Popular vaults use **batchers** (off-chain agents that aggregate many user requests into one spend), **multiple state UTXOs**, or order-book designs.
- **Modern tooling:** **Aiken**, a friendly language compiling to Plutus Core; Plutus V3 with **BLS12-381 built-ins**; and **reference inputs, inline datums and reference scripts** (CIPs 31, 32, 33), which make reading shared state and reusing scripts cheap.
- **Formal methods.** Cardano's culture favours specifying validators formally and testing them with property-based tools, which suits vaults well.

| Cardano-specific attack | Defence |
|---|---|
| **Double satisfaction**: one payment satisfies two validators' "you must pay X" checks at once | Tag outputs uniquely and tie each to its input |
| **Datum hijack / missing datum checks**: outputs created with attacker-chosen state | Validate the continuing output's datum and address strictly |
| **Token dust / value inflation**: extra tokens slipped into the vault UTXO bloat it or break logic | Check the exact value and token set of continuing outputs |

---

## Part IV · Bitcoin: keys, clocks and (maybe) covenants

Bitcoin has no general smart contracts, but it has a **small, sharp script language** and, since Taproot (2021), very expressive key and script combinations.

### 1. What you can build today
- **Multisig.** M-of-N keys, in P2WSH, or in **Taproot** where a cooperative **MuSig2** spend looks like an ordinary single signature and alternative conditions hide in a **script tree** until needed.
- **Timelocks.** **CLTV** (absolute: "not before block N or date D") and **CSV** (relative: "not until N blocks after this coin was created"). They're the basis of **recovery paths**: "2-of-3 today, or 1-of-3 after 6 months".
- **Miniscript.** A structured way to write and *analyse* spending policies ("A and B, or C after 90 days"), so wallets can prove what a script does. It's the foundation of modern self-custody vault setups.
- **Pre-signed transaction vaults.** Sign a chain of transactions in advance (deposit → unvault with delay → spend), then delete the keys. The design is clever but operationally fragile.
- **Babylon staking:** a real-world Bitcoin "vault" that lets BTC secure proof-of-stake chains *without leaving Bitcoin*. Coins sit in a Taproot script with a **timelock** and a **slashing path** enforced by **extractable one-time signatures (EOTS)**: if the staker double-signs on the other chain, their key leaks and the slashing transaction becomes spendable.

### 2. What Bitcoin vaults are waiting for: covenants
A **covenant** restricts *where* a coin can go next, not just *who* can spend it. With covenants, real vaults become possible: "this coin can only move to my cold address, after a delay, unless I claw it back".
- Proposals include **CTV** (BIP-119, Draft), **CHECKSIGFROMSTACK** (BIP-348), **OP_TXHASH** (BIP-346) and **OP_CHECKCONTRACTVERIFY** (BIP-443). The dedicated **OP_VAULT** design (BIP-345) is now marked *Closed*, though its ideas live on in those broader proposals (see the [[Bitcoin Improvement Proposals Guide]]).
- **None is activated as of October 2026.** Bitcoin's conservative governance means covenant debates move in years, not months.

---

## Part V · Zcash: the cold wallet and the spy-glass

Zcash has **no smart contracts**, so its vaults are operational, not programmatic:
- **Cold storage** with air-gapped hardware signing for shielded funds (Keystone).
- **Viewing keys** let an auditor, accountant or co-trustee **watch** a vault's shielded balance and transactions without being able to spend.
- **Multi-party custody** of shielded funds is an active research area (threshold signing for RedPallas spend authorisation, FROST-style).
- **The future vaults:** **ZSAs** would bring private tokens into the pool, and **Crosslink** would bring ZEC **staking**, which brings staking vaults. See [[The Zcash Story]].

---

## Part VI · Bridges: vaults with a postal service

A **bridge** is a vault on chain A paired with a minting contract on chain B:
- **Lock-and-mint:** lock 100 ETH in the vault on Ethereum, mint 100 "wrapped ETH" on the other chain.
- **Burn-and-mint:** for issuer-controlled tokens like USDC via **CCTP**, the issuer burns on one chain and mints on the other. There's no vault and no honeypot.
- **Liquidity networks and intents** (Across and others): solvers front you funds on the destination chain and reclaim them later.

Bridges have been the **largest honeypots in crypto history**, because a lock-and-mint vault holds *everyone's* money and its security is only as good as whoever verifies the cross-chain message (a multisig, an oracle network or a light-client proof). The industry is moving from **multisig-verified** bridges to **light-client and ZK-verified** ones, and to native burn-and-mint where an issuer exists.

---

## 🧭 A checklist before you trust a vault

> [!important] Ten questions
> 1. **Custody:** who or what controls the assets: a contract, a PDA, a script, a multisig, a company?
> 2. **Upgradeability:** can the code change? Who can change it, and with what **timelock**?
> 3. **Pause and freeze:** who can halt it, and can they *move* funds or only *stop* them?
> 4. **Oracles:** which ones, how robust, what fallbacks?
> 5. **Strategy:** where does the yield come from, and what's the worst plausible loss?
> 6. **Dependencies:** which other protocols (lenders, bridges, stablecoins) must stay solvent? (The "composability tax" from [[The Ethereum Stack]].)
> 7. **Accounting:** standard (ERC-4626 or 7540) or bespoke? How is rounding handled? How is the inflation attack defended?
> 8. **Assurance:** audits by whom, formal verification of what, bug-bounty size, time live with real money (the "Lindy" test)?
> 9. **Exit:** how fast can you withdraw in a crisis, and what happens if everyone tries at once?
> 10. **Keys:** for your own position, is your wallet secure (hardware, multisig, passkey), and are your **approvals and delegations** (ERC-20 approvals, EIP-7702 delegations) clean?

---

## 🔭 Where vault engineering is going

| Trend | What it means |
|---|---|
| **Immutable cores, curated edges** | Morpho- and Uniswap v4-style designs: tiny immutable primitives with permissioned risk management on top. Less "trust the code upgrade", more "choose your curator" |
| **Formal verification as standard** | After a decade of exploits (and Zcash's 2026 circuit bug), proving invariants like "solvency" and "no free shares" mathematically is becoming the price of entry for serious TVL |
| **Async and permissioned vaults** | ERC-7540, Token-2022 hooks and Aave V4 spokes let regulated assets live in DeFi vaults with compliance rules built in |
| **Post-quantum custody** | Smart accounts and Squads-style multisigs gain **post-quantum signature options** (hash-based or lattice-based keys). Vault owners will rotate keys long before users do |
| **Intent-driven vaults** | Users state goals ("best stable yield, max 2% drawdown"); solver networks and curators compete to fill them across chains |
| **Bitcoin covenants (maybe)** | If CTV, OP_VAULT or similar activate, Bitcoin gets native clawback vaults, a large upgrade for self-custody. Until then, Taproot, miniscript and timelocks carry the load |
| **AI-assisted auditing** | Automated reasoning about contracts is improving fast; expect it to catch more bugs before attackers do, and to be used by attackers too |

> [!quote] Galena's read
> Every great DeFi failure, from The DAO and the bridge hacks to the oracle exploits and the rounding bugs, was a **vault** that answered one of the three questions (custody, accounting, policy) carelessly. The best vault designers of 2026 have absorbed that lesson into **architecture**:
> - immutable cores, so there's no admin key to steal;
> - virtual shares, so there's no inflation attack;
> - timelocks, so there are no surprise changes;
> - formal proofs, so there are no unknown edge cases.
>
> The next lesson is the quantum one. The vaults that will hold the world's money in 2035 are being designed right now, and the good ones are leaving room to change their locks.

---

## 📚 Sources and further reading
- [EIP-4626: Tokenized Vaults](https://eips.ethereum.org/EIPS/eip-4626) · [EIP-7540: Asynchronous ERC-4626 Tokenized Vaults](https://eips.ethereum.org/EIPS/eip-7540) · [OpenZeppelin: ERC-4626 and the inflation attack](https://docs.openzeppelin.com/contracts/5.x/erc4626)
- [Morpho docs](https://docs.morpho.org/) · [Aave docs](https://aave.com/docs)
- [Solana: Program Derived Addresses](https://solana.com/docs/core/pda) · [Anchor book](https://www.anchor-lang.com/)
- [Cardano: EUTXO and Plutus](https://docs.cardano.org/) · [Aiken](https://aiken-lang.org/)
- [BIP-341 (Taproot)](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) · [BIP-119 (CTV)](https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki) · [BIP-345 (OP_VAULT, Closed)](https://github.com/bitcoin/bips/blob/master/bip-0345.mediawiki) · [Miniscript](https://bitcoin.sipa.be/miniscript/) · [Babylon docs](https://docs.babylonlabs.io/)
- [Zcash ZIPs](https://zips.z.cash/)

---
**Related:** [[The Cryptographer's Toolkit]] · [[The Ethereum Stack]] · [[The Solana Stack]] · [[The Zcash Story]] · [[Real World Assets]] · [[Cold Custody and OPSEC]] · [[Yield Maximization]]
