---
type: topic-note
layer: synthesis
title: Hybrid Public Key Encryption
description: Architectural overview of RFC 9180 HPKE modes (Base, Auth, PSK, AuthPSK) and cryptographic mechanics.
resource:
  - https://www.rfc-editor.org/rfc/rfc9180.html
updated: 2026-07-31
tags: [cryptography, hpke, protocols, key-exchange, security]
authorship: sibyl-draft
---

🏠 [[index|Flight Deck]]

# 🔒 Hybrid Public Key Encryption (HPKE)
[[index|Flight Deck]] > [[Decentralized Finance]] > [[Cryptography and Zero Knowledge]] > Hybrid Public Key Encryption

> **One line:** A standardized framework (RFC 9180) combining asymmetric Key Encapsulation Mechanisms (KEMs), Key Derivation Functions (KDFs), and symmetric Authenticated Encryption (AEAD) into a single, modular hybrid encryption scheme.

---

## 1 · Overview of HPKE Modes

HPKE defines four operational modes depending on whether the sender's static identity (private key) and/or a pre-shared key (PSK) are integrated into the key schedule:

| Mode | Value | Sender Static Key | Pre-Shared Key (PSK) | Core Security Property |
|---|---|:---:|:---:|---|
| **Base** | `0x00` | ❌ No | ❌ No | **Confidentiality only.** Anyone can encrypt to the recipient. No origin authentication. |
| **PSK** | `0x01` | ❌ No |  Yes | **Confidentiality + Relationship Auth.** Binds encryption to a shared symmetric secret. |
| **Auth** | `0x02` |  Yes | ❌ No | **Confidentiality + Origin Auth.** Proves sender ownership of static private key `skS`. |
| **AuthPSK** | `0x03` |  Yes |  Yes | **Confidentiality + Origin + Relationship Auth.** Combines both static key and PSK. |

---

## 2 · Mathematical Mechanics: DHKEM Base vs. Auth

The fundamental difference between **Base mode** and **Auth mode** resides in the Key Encapsulation Mechanism (KEM) step. 

Let $pk_R$ be the recipient's static public key, and $sk_S$ be the sender's static private key. The sender generates an ephemeral key pair $(sk_E, pk_E)$ where $pk_E$ acts as the encapsulation (`enc`) transmitted on the wire.

### 2.1 Base Mode: `Encap(pkR)`
In Base mode, the KEM shared secret is derived solely from the ephemeral-static Diffie-Hellman exchange:

1.  Generate ephemeral $(sk_E, pk_E)$.
2.  Compute the Diffie-Hellman shared key:
    $$dh = \text{dh}(sk_E, pk_R)$$
3.  Derive the KEM shared secret $ss$ by running a KDF on $dh$ concatenated with the public keys.
4.  Output $(ss, enc)$ where $enc = pk_E$.

*Since any actor can generate an ephemeral key pair, anyone can encapsulate to $pk_R$. Recipient decapsulation only verifies that the ciphertext was constructed under $pk_E$.*

### 2.2 Auth Mode: `AuthEncap(pkR, skS)`
In Auth mode, the KEM shared secret incorporates the sender's static key to bind the key derivation to the sender's identity:

1.  Generate ephemeral $(sk_E, pk_E)$.
2.  Compute two Diffie-Hellman shared keys:
    *   Ephemeral-Static: $dh_1 = \text{dh}(sk_E, pk_R)$
    *   Static-Static: $dh_2 = \text{dh}(sk_S, pk_R)$
3.  Concatenate the two keys:
    $$dh = dh_1 \parallel dh_2 = \text{dh}(sk_E, pk_R) \parallel \text{dh}(sk_S, pk_R)$$
4.  Derive the KEM shared secret $ss$ by running a KDF on $dh$ concatenated with the public keys and identity markers.
5.  Output $(ss, enc)$ where $enc = pk_E$.

*Origin authentication is achieved because only the holder of the sender's private key $sk_S$ can compute $dh_2$. If the recipient successfully decrypts, they have mathematical assurance that the message was encrypted by the owner of $pk_S$.*

---

## 3 · Key Schedule and Context Binding

Once the KEM shared secret is derived, HPKE initializes an encryption context using the KDF. The inputs to this key schedule differ by mode:

```
                  KEM Shared Secret (ss)
                          │
  Base Mode    ──► ┌──────▼──────┐
  PSK Mode     ──► │             │ ◄── PSK + PSK ID
  Auth Mode    ──► │ KeySchedule │ ◄── Sender Public Key (pkS)
  AuthPSK Mode ──► │             │ ◄── pkS + PSK + PSK ID
                   └──────┬──────┘
                          │
                   Encryption Context (AEAD key, nonce)
```

By mixing these variables into the Key Derivation Function:
- **Context Binding:** HPKE enforces that keys cannot be re-bound or used in a different mode.
- **Domain Separation:** An AEAD ciphertext encrypted under Base mode cannot be accepted under Auth mode.

---

## 4 · Protocol Integration & Trade-offs

HPKE is the default hybrid encryption engine in modern protocols, including **TLS 1.3 Encrypted Client Hello (ECH)**, **Messaging Layer Security (MLS)**, and **Oblivious HTTP (OHTTP)**. 

### 4.1 Base Mode + Outer Signature vs. Auth Mode
When designing encrypted document or message envelopes, developers choose between:

1.  **Encrypt-then-Sign (HPKE Base + Outer Signature):**
    *   HPKE runs in Base mode for confidentiality.
    *   An outer signature (e.g., ML-DSA or Ed25519) signs the ciphertext.
    *   *Properties:* Zero-knowledge friendly, simple timing-side-channel mitigation, but leaks metadata (who signed) to routing layers unless hidden.
2.  **HPKE Auth Mode (inside the envelope):**
    *   Confidentiality and origin authentication are handled in a single KEM step.
    *   *Properties:* Encrypted metadata (sender identity can be kept inside the AEAD payload), but requires recipient public keys to be known beforehand and lacks non-repudiation features (the recipient can forge messages to themselves since they can calculate $dh_2$ using their own private key $sk_R$ and $pk_S$).

---
## Related
[[Post-Quantum Cryptographic Accumulators]] · [[Cryptography and Zero Knowledge]] · [[Decentralized Finance]]
