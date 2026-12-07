---
type: guide
title: Ethereum Improvement Proposals Guide
generated: 2026-10-09
tags: [defi, improvement-proposals, guide, curated]
---

🏠 [[index|Flight Deck]] · [[Ethereum]] · complete list: [[EIP and ERC Directory]] · read with: [[The Ethereum Stack]]

# 📜 Ethereum Improvement Proposals Guide

> [!abstract] Ethereum changes by **EIPs**: protocol upgrades argued in public, bundled into named forks (London, Shanghai, Dencun, Pectra, Fusaka, Glamsterdam). Its application standards are **ERCs**: the shared grammar that lets a thousand protocols interoperate. Of about 1,200 live proposals, these are the ones that shaped the money, the machine and the roadmap.
> *Commentary is Galena's; **titles, statuses and links come straight from the official repository** (regenerated 2026-10-09 by `90-Telemetry/Tools/build_proposal_guides.py`), so they can't drift.*

## 🧭 Process

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**EIP-1**](https://eips.ethereum.org/EIPS/eip-1) · EIP Purpose and Guidelines | Living | The constitution of the process itself: how an idea becomes Draft, Review, Last Call and Final, and who the editors are. |

## 💸 Fees and transactions: how you pay

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**EIP-155**](https://eips.ethereum.org/EIPS/eip-155) · Simple replay attack protection | Final | Chain IDs in signatures, so a transaction signed for one Ethereum network can't be replayed on another. Born of the 2016 ETH/ETC split. |
| [**EIP-1559**](https://eips.ethereum.org/EIPS/eip-1559) · Fee market change for ETH 1.0 chain | Final | London, 2021. The base fee is **burned** and moves with demand; tips go to proposers. It made fees predictable and ETH supply sensitive to usage. |
| [**EIP-2718**](https://eips.ethereum.org/EIPS/eip-2718) · Typed Transaction Envelope | Final | The typed-transaction envelope that every new transaction type (access lists, 1559, blobs, 7702) slots into. |
| [**EIP-2930**](https://eips.ethereum.org/EIPS/eip-2930) · Optional access lists | Final | Optional access lists: declare what you'll touch, pay a little less. The ancestor of Glamsterdam's block-level access lists. |
| [**EIP-4844**](https://eips.ethereum.org/EIPS/eip-4844) · Shard Blob Transactions | Final | **Dencun, 2024.** Blob-carrying transactions: cheap, temporary data for rollups. L2 fees fell about 90% overnight. |
| [**EIP-7623**](https://eips.ethereum.org/EIPS/eip-7623) · Increase calldata cost | Final | **Pectra.** Raises the cost of heavy calldata so bulk data moves to blobs, which caps worst-case block size. |
| [**EIP-7825**](https://eips.ethereum.org/EIPS/eip-7825) · Transaction Gas Limit Cap | Final | **Fusaka.** A cap on gas per transaction, so one giant transaction can't hog a block. It prepares the ground for parallel execution. |
| [**EIP-7918**](https://eips.ethereum.org/EIPS/eip-7918) · Blob base fee bounded by execution cost | Final | **Fusaka.** Ties the blob base fee to execution cost so blob prices can't collapse to dust. |
| [**EIP-7702**](https://eips.ethereum.org/EIPS/eip-7702) · Set Code for EOAs | Final | **Pectra, 2025.** Lets an ordinary account (EOA) set its code to a smart-account implementation. Batching, sponsorship and recovery for every existing wallet. Powerful and phishable; see [[The Ethereum Stack]], Floor 5. |

## ⚖️ Consensus and staking: who keeps the clock

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**EIP-3675**](https://eips.ethereum.org/EIPS/eip-3675) · Upgrade consensus to Proof-of-Stake | Final | **The Merge, 2022.** Proof-of-work ends and Ethereum's execution moves under the proof-of-stake beacon chain. Energy use fell by about 99.9%. |
| [**EIP-4895**](https://eips.ethereum.org/EIPS/eip-4895) · Beacon chain push withdrawals as operations | Final | **Shanghai, 2023.** Staked ETH can finally be **withdrawn**. Liquid staking's risk profile changed overnight. |
| [**EIP-4788**](https://eips.ethereum.org/EIPS/eip-4788) · Beacon block root in the EVM | Final | **Dencun.** Exposes the beacon chain's block root inside the EVM, so contracts (staking pools, restaking) can verify consensus-layer facts trustlessly. |
| [**EIP-6110**](https://eips.ethereum.org/EIPS/eip-6110) · Supply validator deposits on chain | Final | **Pectra.** Validator deposits are processed on the execution layer, faster and simpler than the old deposit-contract polling. |
| [**EIP-7002**](https://eips.ethereum.org/EIPS/eip-7002) · Execution layer triggerable withdrawals | Final | **Pectra.** Lets withdrawal credentials (including smart contracts) trigger validator exits. Essential for trust-minimised staking pools. |
| [**EIP-7251**](https://eips.ethereum.org/EIPS/eip-7251) · Increase the MAX_EFFECTIVE_BALANCE | Final | **Pectra.** Raises the max effective balance from 32 to **2,048 ETH**. Validators consolidate, which is why the count fell while stake rose. |
| [**EIP-7917**](https://eips.ethereum.org/EIPS/eip-7917) · Deterministic proposer lookahead | Final | **Fusaka.** A deterministic proposer lookahead: everyone knows upcoming proposers in advance, the basis for preconfirmations and based rollups. |
| [**EIP-7732**](https://eips.ethereum.org/EIPS/eip-7732) · Enshrined Proposer-Builder Separation | Last Call | **Glamsterdam (testnets live; mainnet TBD).** Enshrined proposer-builder separation: block building moves into the protocol, so relays are no longer trusted. |

## ⚙️ The EVM: the machine itself

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**EIP-1153**](https://eips.ethereum.org/EIPS/eip-1153) · Transient storage opcodes | Final | **Dencun.** Transient storage: cheap per-transaction scratch space. Uniswap v4's hooks and many reentrancy locks rely on it. |
| [**EIP-5656**](https://eips.ethereum.org/EIPS/eip-5656) · MCOPY - Memory copying instruction | Final | **Dencun.** MCOPY, a cheap in-memory copy. Small, beloved by compilers. |
| [**EIP-6780**](https://eips.ethereum.org/EIPS/eip-6780) · SELFDESTRUCT only in same transaction | Final | **Dencun.** SELFDESTRUCT now only works in the transaction that created the contract. It removed a long-standing source of chaos and prepared state for future tree changes. |
| [**EIP-2537**](https://eips.ethereum.org/EIPS/eip-2537) · Precompile for BLS12-381 curve operations | Final | **Pectra.** BLS12-381 precompiles: verify BLS signatures and pairing-based proofs cheaply on-chain. |
| [**EIP-7951**](https://eips.ethereum.org/EIPS/eip-7951) · Precompile for secp256r1 Curve Support | Final | **Fusaka.** A secp256r1 (P-256) precompile, so **passkeys and phone secure enclaves** can sign Ethereum transactions directly. |
| [**EIP-7939**](https://eips.ethereum.org/EIPS/eip-7939) · Count leading zeros (CLZ) opcode | Final | **Fusaka.** CLZ (count leading zeros), a tiny opcode that makes maths and compression libraries cheaper. |
| [**EIP-7928**](https://eips.ethereum.org/EIPS/eip-7928) · Block-Level Access Lists | Last Call | **Glamsterdam.** Block-level access lists: every block declares what it touches, enabling **parallel execution** and faster sync. |

## 🧺 Data availability: room for the rollups

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**EIP-7691**](https://eips.ethereum.org/EIPS/eip-7691) · Blob throughput increase | Final | **Pectra.** Raised blob target and maximum to 6 and 9 per block. |
| [**EIP-7594**](https://eips.ethereum.org/EIPS/eip-7594) · PeerDAS - Peer Data Availability Sampling | Final | **Fusaka, Dec 2025.** **PeerDAS**: nodes sample blobs instead of downloading them all, the key to scaling data without bigger nodes. |
| [**EIP-7892**](https://eips.ethereum.org/EIPS/eip-7892) · Blob Parameter Only Hardforks | Final | **Fusaka.** Blob-Parameter-Only forks: small scheduled steps that raise blob capacity without a full upgrade (to 10/15, then 14/21). |
| [**EIP-7934**](https://eips.ethereum.org/EIPS/eip-7934) · RLP Execution Block Size Limit | Final | **Fusaka.** A cap on the encoded size of an execution block, a safety rail as gas limits rise. |

## 🪙 ERCs: the shared grammar of apps

| Proposal | Status | What it does, and why it matters |
|---|---|---|
| [**ERC-20**](https://ercs.ethereum.org/ERCS/erc-20) · Token Standard | Final | The fungible-token interface (`transfer`, `approve`, `balanceOf`). Every stablecoin and governance token speaks it, and its `approve` pattern causes most wallet-draining scams. |
| [**ERC-165**](https://ercs.ethereum.org/ERCS/erc-165) · Standard Interface Detection | Final | Interface detection: "do you support X?". The polite handshake between contracts. |
| [**EIP-712**](https://eips.ethereum.org/EIPS/eip-712) · Typed structured data hashing and signing | Final | Typed structured-data signing: wallets show *what* you're signing, not a hex blob. The basis of permits and gasless orders. |
| [**ERC-721**](https://ercs.ethereum.org/ERCS/erc-721) · Non-Fungible Token Standard | Final | Non-fungible tokens. Also used for tokenised positions and RWA certificates. |
| [**ERC-1155**](https://ercs.ethereum.org/ERCS/erc-1155) · Multi Token Standard | Final | Multi-token contracts (fungible and non-fungible in one), efficient for games and batches. |
| [**ERC-1271**](https://ercs.ethereum.org/ERCS/erc-1271) · Standard Signature Validation Method for Contracts | Final | Signature validation for **smart contracts**, letting multisigs and smart accounts "sign" messages. |
| [**ERC-2612**](https://ercs.ethereum.org/ERCS/erc-2612) · Permit Extension for EIP-20 Signed Approvals | Final | `permit`: approve with a signature instead of a transaction. Gasless approvals, and gasless phishing, so read before signing. |
| [**ERC-4337**](https://ercs.ethereum.org/ERCS/erc-4337) · Account Abstraction Using Alt Mempool | Final | Account abstraction without a protocol change: UserOperations, bundlers, paymasters. Now usually paired with EIP-7702. |
| [**ERC-4626**](https://ercs.ethereum.org/ERCS/erc-4626) · Tokenized Vaults | Final | **Tokenised vaults.** The standard that made yield composable; see [[How Vaults Are Built]]. |
| [**ERC-7540**](https://ercs.ethereum.org/ERCS/erc-7540) · Asynchronous ERC-4626 Tokenized Vaults | Final | **Asynchronous vaults:** deposit and redeem *requests*. How tokenised funds and RWAs fit DeFi. |
| [**ERC-3643**](https://ercs.ethereum.org/ERCS/erc-3643) · T-REX - Token for Regulated EXchanges | Final | **Permissioned tokens (T-REX):** identity-checked transfers for regulated securities and tokenised funds. |
| [**EIP-5792**](https://eips.ethereum.org/EIPS/eip-5792) · Wallet Call API | Final | Wallet call batching (`wallet_sendCalls`): one click, many calls. The dApp side of smart accounts. |
| [**ERC-6551**](https://ercs.ethereum.org/ERCS/erc-6551) · Non-fungible Token Bound Accounts | Review | Token-bound accounts: an NFT that owns its own wallet. |
| [**ERC-7579**](https://ercs.ethereum.org/ERCS/erc-7579) · Minimal Modular Smart Accounts | Draft | Modular smart accounts: interoperable plug-in modules (validators, executors, hooks) across account vendors. |
| [**ERC-7683**](https://ercs.ethereum.org/ERCS/erc-7683) · Cross Chain Intents | Draft | **Cross-chain intents:** a standard order format any solver can fill on any chain. The backbone of chain abstraction. |

## 🔭 What to watch

- **Glamsterdam** mainnet (EIP-7732 ePBS, EIP-7928 BALs) once a date is set.
- Further **BPO** steps and the gas limit's climb toward and past 100M.
- **Lean Ethereum** proposals: hash-based validator signatures, STARK aggregation and post-quantum user accounts (via smart-account standards such as ERC-4337 and ERC-7579).
- State-tree and statelessness EIPs (Verkle and binary-tree designs) for real-time proving and lighter nodes.

---
**Related:** [[EIP and ERC Directory]] · [[Ethereum]] · [[The Ethereum Stack]]
