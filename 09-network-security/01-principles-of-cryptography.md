# Principles of Cryptography

## Learning Objectives

By the end of this section you should be able to:
- Explain symmetric encryption and its core practical limitation
- Explain asymmetric (public-key) encryption and precisely how it solves that limitation
- Explain why real systems use both types together rather than choosing just one

## Prerequisites

- Module 01, Topic 3: [The Network Core: Packet Switching vs. Circuit Switching](../01-foundations-of-networking/03-the-network-core-packet-vs-circuit-switching.md) — you need "the network is a shared, untrusted medium" as background motivation

## Motivation

Every security mechanism in this module (Topics 2–5) is built from the two ideas in this topic. Understanding *why* asymmetric cryptography exists — not just what it does — is what makes TLS (Topic 3) feel inevitable rather than arbitrary once you get there.

## Problem Statement

Two parties want to exchange messages such that nobody else who might intercept the traffic along the way (recall Module 01: the network core is a shared, packet-switched medium with no inherent privacy) can read the actual content. This requires **encryption** — transforming the message using some secret information (a **key**) such that only someone with the right key can reverse the transformation and recover the original message.

## Concept

### Symmetric encryption: one shared key

In **symmetric encryption**, both parties use the **same, shared secret key** — one party uses it to encrypt (scramble) a message into unreadable **ciphertext**, and the other party uses that identical key to decrypt it back into readable **plaintext**.

```
Plaintext ──[encrypt with KEY]──▶ Ciphertext ──[decrypt with SAME KEY]──▶ Plaintext
```

Symmetric encryption is computationally efficient (fast to encrypt/decrypt large amounts of data) — but it has one glaring practical problem: **both parties need to already share the same secret key before they can communicate securely at all**. If they've never met and have no pre-existing secure channel, how do they agree on that shared key in the first place, without an eavesdropper on the network (Module 01) intercepting the key itself during that very agreement process?

### Asymmetric (public-key) encryption: two mathematically related keys

**Asymmetric encryption** solves this key-distribution problem directly. Each party generates a **key pair**: a **public key**, which can be freely shared with literally anyone, and a **private key**, which is never shared and kept strictly secret. The two keys are mathematically related in a specific way: **data encrypted with the public key can only be decrypted with the corresponding private key** (not with the public key itself, and not with any other key).

```
Anyone with Alice's PUBLIC key ──[encrypt]──▶ Ciphertext ──[decrypt with Alice's
                                                              PRIVATE key only]──▶ Plaintext

  (Alice can freely publish her public key anywhere — anyone can use
   it to send HER a message only SHE can decrypt, since only she
   holds the matching private key.)
```

This directly solves symmetric encryption's key-distribution problem: Alice never needs to secretly share anything in advance — she can publish her public key completely openly, even over an insecure channel an eavesdropper is watching, and it doesn't matter, because knowing the public key alone doesn't let anyone decrypt messages encrypted with it — only Alice's own, never-shared private key can do that.

### Why real systems use both, together

Asymmetric encryption solves the key-distribution problem, but it's computationally far more expensive than symmetric encryption — impractical for encrypting large volumes of ongoing data (like an entire video stream, Module 02, or a large file transfer). Real systems (Topic 3's TLS is the concrete example) solve this by combining both:

1. Use **asymmetric encryption** briefly, at the start of a connection, purely to securely establish a **shared symmetric key** between the two parties — solving the key-distribution problem asymmetric encryption exists for.
2. Switch to **symmetric encryption**, using that just-established shared key, for the actual bulk of the ongoing communication — getting symmetric encryption's computational efficiency for the (typically much larger) remainder of the conversation.

This hybrid approach is precisely why Topic 3's TLS handshake looks the way it does: an initial, asymmetric-cryptography-based exchange (solving key distribution), followed by fast, symmetric-cryptography-based bulk communication for everything after.

## Real-World Analogy

Symmetric encryption is like a lockbox that opens with a specific physical key — perfectly secure once both parties already have a copy of that exact key, but if they've never met, there's no safe way to get a copy of the key to the other person without a courier potentially copying it en route. Asymmetric encryption is like a special mailbox with a slot anyone can drop a letter into (the public key — freely, openly given out to anyone) but which only one specific person holds the only key that can actually open it and retrieve what's inside (the private key, never shared) — you don't need to secretly exchange anything in advance; the mailbox's public "anyone can post it in" property does not compromise the fact that only the private key holder can ever retrieve what's been posted. A real secure system uses the special mailbox briefly, just to safely and openly agree on a shared, one-time physical key for a much faster ordinary lockbox, then uses that ordinary lockbox (much cheaper and faster to use repeatedly) for the actual bulk of the conversation.

## Advantages

- **Symmetric encryption** is fast and computationally efficient, ideal for bulk data once a shared key is established.
- **Asymmetric encryption** solves the key-distribution problem without requiring any prior secure channel between the two parties at all — a genuinely elegant answer to a problem that seems, at first glance, almost paradoxical (how do you securely agree on a secret over a channel you don't yet trust?).
- **Combining both** gets the best of each: secure key establishment with no prior shared secret needed, followed by efficient bulk communication.

## Limitations

- **Symmetric encryption alone requires solving key distribution some other way** — which is precisely the problem that motivated asymmetric cryptography's invention in the first place.
- **Asymmetric encryption alone is too computationally expensive** for encrypting large volumes of ongoing data efficiently, which is why it's used briefly (for key establishment) rather than for an entire conversation's actual content.
- **Neither mechanism, by itself, verifies *who* you're actually communicating with** — encrypting a message to "whoever holds this public key" says nothing about whether that public key genuinely belongs to the party you think it does; this is exactly the gap Topic 2's discussion of authentication and certificates addresses.

## Best Practices

- When reasoning about any secure communication protocol, expect to see exactly this pattern: a brief asymmetric-cryptography-based exchange to establish trust/keys, followed by symmetric encryption for the bulk of the actual data — recognizing this pattern makes new protocols (like Topic 3's TLS) far easier to parse quickly.
- Never conflate "encrypted" with "verified who it's from" — encryption alone (this topic) protects confidentiality; verifying identity requires the additional mechanisms Topic 2 covers.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Asymmetric encryption is strictly better than symmetric encryption, so symmetric encryption is obsolete." | Asymmetric encryption is far more computationally expensive; real systems use it briefly for key establishment specifically because symmetric encryption remains the efficient choice for actual bulk data — they solve different parts of the problem. |
| "A public key needs to be kept secret, similar to a private key." | The public key is meant to be freely, openly shared with anyone — its security property comes entirely from the fact that only the mathematically-paired private key (never shared) can decrypt what was encrypted with it. |
| "Encrypting a message with someone's public key proves you're talking to the real person, not an impostor." | Encryption alone only ensures that only the holder of the matching private key can read the message — it says nothing about whether the public key you have genuinely belongs to who you think it does; that's a separate, distinct problem (Topic 2's authentication/certificates). |

## Interview Questions

1. **Q: What's the core practical limitation of symmetric encryption, and how does asymmetric encryption solve it?**
   A: Symmetric encryption requires both parties to already share the same secret key, which is difficult to establish securely if they have no prior secure channel. Asymmetric encryption solves this by using two mathematically related keys — a freely-shareable public key and a never-shared private key — letting anyone send an encrypted message that only the intended private-key holder can decrypt, with no prior secret exchange needed.

2. **Q: Why do real secure protocols use both symmetric and asymmetric encryption together, rather than just one?**
   A: Asymmetric encryption solves key distribution but is computationally too expensive for bulk data; symmetric encryption is efficient for bulk data but requires an already-shared key. Combining them — using asymmetric encryption briefly to establish a shared symmetric key, then symmetric encryption for the actual bulk communication — gets the advantages of both.

3. **Q: Does encrypting a message with someone's public key guarantee you're actually communicating with that specific person?**
   A: No — it only guarantees that whoever holds the matching private key can read it. It says nothing about whether the public key you used genuinely belongs to the party you intend to reach; verifying that is a separate concern, addressed by authentication mechanisms and certificates (Topic 2).

## Summary

- **Symmetric encryption** uses one shared key for both encryption and decryption — efficient, but requires a way to securely establish that shared key in advance.
- **Asymmetric encryption** uses a mathematically related public/private key pair — the public key can be freely shared, and only the corresponding private key can decrypt what was encrypted with it, solving the key-distribution problem with no prior shared secret needed.
- Real systems combine both: asymmetric encryption briefly, to establish a shared symmetric key, then symmetric encryption for efficient bulk communication — the pattern Topic 3's TLS follows directly.
- Encryption alone doesn't verify identity — that's a distinct problem, covered in Topic 2.
