# Message Integrity, Authentication, and Digital Signatures

## Learning Objectives

By the end of this section you should be able to:
- Explain cryptographic hash functions and what property makes them useful for integrity checking
- Explain how digital signatures provide both integrity and authentication, using Topic 1's asymmetric cryptography
- Explain the certificate/PKI trust problem: how do you know a public key genuinely belongs to who it claims?

## Prerequisites

- [Principles of Cryptography](01-principles-of-cryptography.md)

## Motivation

Topic 1 solved confidentiality (keeping a message secret from eavesdroppers) but explicitly left open a different problem: verifying a message hasn't been tampered with, and verifying it genuinely came from who it claims. This topic solves both, and closes with the specific trust problem (certificates) that Topic 3's TLS spends real effort solving.

## Problem Statement

Even a perfectly encrypted message (Topic 1) doesn't, by itself, prove two things a real secure system usually also needs: that the message's content wasn't altered in transit (**integrity**), and that it genuinely originated from the party it claims to (**authentication**). An attacker who can intercept and modify network traffic (Module 01's shared, packet-switched medium makes this a real, structural possibility, not a far-fetched scenario) could tamper with a message, or forge one entirely claiming to be from someone else — encryption alone doesn't prevent either.

## Concept

### Cryptographic hash functions: a fingerprint for data

A **cryptographic hash function** takes an input of any size and produces a fixed-size output (called a **hash** or **digest**), with a critical property: even a tiny change to the input produces a completely different, unpredictable-looking hash output — making it computationally infeasible to find two different inputs that produce the same hash, or to modify an input while preserving its original hash value.

```
"Transfer $100"  ──[hash function]──▶  a4f8c9...  (a specific, fixed-length digest)

"Transfer $900"  ──[hash function]──▶  7b2e51...  (a COMPLETELY different digest,
                                                     even though only one character
                                                     of the original input changed)
```

This property makes a hash function useful as a **fingerprint** for data: if you know what hash a piece of data *should* produce, and you recompute the hash of data you actually received, a mismatch immediately reveals that the data was altered somewhere along the way.

### From a plain hash to a MAC: adding a secret

A plain hash alone doesn't provide integrity against a deliberate attacker, though — if an attacker can modify both the message *and* recompute a new, matching hash for their modified version (since the hash function itself is public and known to everyone), the plain hash provides no real protection. This is solved with a **MAC (Message Authentication Code)**: a hash-like function that also incorporates a **shared secret key** (Topic 1's symmetric key) — producing a value only someone who also knows that shared secret key could have correctly computed, which an attacker without the key cannot forge, even though the hash function itself remains publicly known.

### Digital signatures: integrity and authentication, using asymmetric cryptography

A **digital signature** achieves both integrity and authentication using Topic 1's asymmetric cryptography, in a specific, clever way — notice it runs the public/private key roles in the **opposite** direction from Topic 1's confidentiality use case:

```
Signing (done by the sender, using their OWN private key):

  Message ──[hash]──▶ digest ──[encrypt digest with sender's
                                  PRIVATE key]──▶  "signature"

  Sender sends: (original message, signature)

Verifying (done by anyone, using the sender's PUBLIC key):

  Received message ──[hash]──▶ digest A  (recomputed independently)

  Received signature ──[decrypt with sender's PUBLIC key]──▶ digest B
                                                                (recovers the
                                                                 originally-signed
                                                                 digest)

  Does digest A == digest B?
       │
  ┌────┴────┐
 Yes         No
  │           │
 Verified   Rejected — either the message was altered, or the
 authentic   signature wasn't genuinely produced by the claimed
 and         sender's private key
 unaltered
```

This single mechanism provides **both** properties this topic opened with:
- **Integrity**: if the message were altered after signing, the recomputed digest (A) wouldn't match the digest recovered from the signature (B).
- **Authentication**: only someone holding the claimed sender's actual private key could have produced a signature that correctly decrypts (using the sender's public key) into the matching digest — nobody else can forge this, since they don't have that private key.

### The remaining gap: certificates and the PKI trust problem

Digital signatures let you verify "this message was signed by whoever holds this specific private key" — but this leaves one crucial question entirely unanswered: **how do you know that a given public key actually belongs to the specific person or organization you think it does**, in the first place? Nothing about asymmetric cryptography itself (Topic 1) or digital signatures (this topic) answers that on their own — an attacker could simply generate their own key pair and claim their public key belongs to, say, your bank.

This is solved (imperfectly, but workably) via **certificates** and a **Public Key Infrastructure (PKI)**: a trusted third party (a **Certificate Authority**, or CA) verifies an organization's identity through some out-of-band process, then issues a **certificate** — a digitally-signed statement (using the CA's own private key, exactly per this topic's digital signature mechanism) asserting "this specific public key genuinely belongs to this specific organization." Anyone who already trusts the CA (because, e.g., the CA's own public key/certificate came pre-installed in their browser or operating system) can verify this certificate's signature and, by extension, trust that the public key inside it genuinely belongs to the claimed organization — without needing to have independently verified that organization's identity themselves.

This entire certificate mechanism is precisely what Topic 3's TLS relies on to solve the "am I actually talking to my bank's real server, and not an impostor" problem — a direct, practical payoff of everything covered in this topic.

## Real-World Analogy

A cryptographic hash function is like a tamper-evident seal on a package: even a tiny alteration to the contents breaks the seal in an obviously detectable way, though anyone could apply a *new*, valid-looking seal to a tampered package if they wanted to (which is exactly why a plain hash alone isn't enough against a deliberate attacker). A digital signature is like a notary's specific, hard-to-forge personal wax seal stamped over that tamper-evident seal — anyone can verify the notary's specific seal design is genuine (using the notary's widely-known, public seal pattern) and can therefore trust both that the contents haven't been altered since the notary sealed it, and that the notary specifically (not just anyone) really did seal it. A certificate is like a licensing board's own official seal on the notary's credentials themselves, vouching "this specific notary's seal can genuinely be trusted to represent this specific person/organization" — letting you trust a notary's seal on a document even if you've never personally met or verified that notary yourself, as long as you already trust the licensing board that vouched for them.

## Advantages

- **Cryptographic hash functions** provide fast, reliable tamper detection for data of any size, reduced to a small, fixed-length fingerprint.
- **Digital signatures** provide both integrity and authentication in a single mechanism, using the same asymmetric key-pair infrastructure from Topic 1, just applied with the roles of public/private key reversed compared to confidentiality's use case.
- **Certificates/PKI** let trust be established at scale, without requiring every single pair of communicating parties to have independently, personally verified each other's identity in advance.

## Limitations

- **A MAC requires a pre-shared secret key** (Topic 1's symmetric-key problem again), which limits its use to parties who've already established that shared secret through some other means.
- **Digital signature verification only proves the signer held a specific private key** — it doesn't independently prove that private key genuinely belongs to who it claims, which is exactly the gap certificates/PKI exist to fill.
- **PKI's trust ultimately rests on trusting the Certificate Authorities themselves** — if a CA is compromised, or issues a certificate incorrectly/fraudulently, the entire chain of trust built on that certificate is undermined; this is a real, structural limitation of the PKI model, not a hypothetical edge case.

## Best Practices

- When evaluating whether a system provides confidentiality, integrity, or authentication (or some combination), check each property against this topic's precise definitions separately — they are genuinely distinct guarantees, and a system providing one does not automatically provide the others.
- When reasoning about "why should I trust this website's certificate," trace the actual chain of trust back to a Certificate Authority you (or your browser/OS) already trust — this is the real mechanism underlying that trust, not something to take entirely on faith.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A plain cryptographic hash alone is enough to prevent an attacker from tampering with a message." | An attacker who can modify the message can also simply recompute a new, matching hash for their modified version, since the hash function itself is public — genuine protection against a deliberate attacker requires either a shared-secret MAC or a private-key-based digital signature. |
| "A digital signature uses the recipient's public key, similar to Topic 1's confidentiality use case." | It's the opposite: the sender signs using their OWN private key, and anyone verifies using the sender's public key — a deliberately reversed use of the same key-pair mechanism, aimed at authentication/integrity rather than confidentiality. |
| "A certificate proves a public key is trustworthy on its own merits." | A certificate is a claim, digitally signed by a Certificate Authority, that a specific public key belongs to a specific claimed identity — its trustworthiness ultimately depends on trusting the issuing CA, not on any property of the public key itself. |

## Interview Questions

1. **Q: Why isn't a plain cryptographic hash function, by itself, sufficient to protect a message's integrity against a deliberate attacker?**
   A: Because the hash function itself is public and known to everyone — an attacker who modifies the message can simply recompute a new, correctly-matching hash for their altered version, so a plain hash alone doesn't distinguish a legitimate message from a tampered one with a freshly-recomputed hash.

2. **Q: How does a digital signature provide both integrity and authentication using the same mechanism?**
   A: The sender signs by encrypting a hash of the message with their own private key. A verifier recomputes the hash independently and decrypts the received signature using the sender's public key; a match confirms both that the message wasn't altered (integrity) and that it was genuinely signed by whoever holds that specific private key (authentication) — something no one else could forge without that private key.

3. **Q: What problem do certificates and PKI solve that digital signatures alone do not?**
   A: Digital signatures only prove a message was signed by whoever holds a specific private key — they don't prove that key genuinely belongs to the identity it claims. Certificates, issued and digitally signed by a trusted Certificate Authority, assert that a specific public key genuinely belongs to a specific claimed identity, letting parties trust that link without needing to have independently verified it themselves.

## Summary

- **Cryptographic hash functions** produce a fixed-size fingerprint of data, useful for detecting tampering, but insufficient alone against a deliberate attacker who can recompute a matching hash for altered data.
- **MACs** (using a shared secret key) and **digital signatures** (using asymmetric key pairs, roles reversed from Topic 1's confidentiality use case) both provide genuine, attacker-resistant integrity — digital signatures additionally provide authentication.
- **Certificates**, issued by trusted **Certificate Authorities**, solve the remaining problem of verifying that a public key genuinely belongs to its claimed owner — the foundation Topic 3's TLS relies on to verify it's actually talking to the server it intends to.
