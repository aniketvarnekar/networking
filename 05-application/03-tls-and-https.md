# TLS and HTTPS

[Home](../README.md) › [Part 5: Application](README.md) › Chapter 3

**In this chapter you'll learn:**

- what the "s" in `https` gives you
- how two strangers can agree on a secret while others listen
- how your browser knows that a website is genuine
- what HTTPS hides, and what it doesn't

**Helpful to know first:** what an HTTP request contains, including cookies, from [HTTP](02-http.md).

## The problem

Your data passes through equipment you don't control: the café's Wi-Fi, your ISP and many routers. With plain HTTP, all of it can be **read**, like a postcard. That creates three risks:

1. **Eavesdropping:** someone reads your password.
2. **Tampering:** someone changes the page on its way to you.
3. **Impersonation:** someone pretends to be your bank.

**TLS** (Transport Layer Security) protects against all three. **HTTPS** is simply HTTP sent through a TLS connection.

| Risk | What TLS provides |
|---|---|
| Eavesdropping | **Encryption:** only the two ends can read the data |
| Tampering | **Integrity:** any change is detected |
| Impersonation | **Authentication:** the server proves who it is |

You'll also hear the name **SSL**. That was the older version. It's no longer safe to use, but the name has stuck.

## An everyday analogy

Imagine meeting an official in a busy station to discuss something private:

1. They show an **ID card**, issued by an authority you trust. You check that the photo and the name match.
2. The two of you agree on a **secret code** that nobody around you can work out.
3. From then on, you talk in that code. Others can hear you, but understand nothing.

**Where the analogy breaks down:** people would struggle to invent a secret code out loud in a crowd without others learning it. Remarkably, mathematics makes that possible.

## Two kinds of encryption

| | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | One shared key locks and unlocks | A pair: one **public**, one **private** |
| **Speed** | Very fast | Much slower |
| **Difficulty** | How do both sides get the key safely? | Too slow for large amounts of data |
| **Used in TLS for** | The actual data | Proving identity, at the start |

TLS uses each for what it does best. Public and private keys are used during the setup, and a fast shared key protects everything after that.

## A worked example: agreeing on a secret in public

How can two people agree on a secret when everyone hears everything they say? With a method called **Diffie-Hellman**. Here it is with tiny numbers.

Both sides, and any listener, know two public numbers: **23** and **5**.

| Step | You | The server |
|---|---|---|
| 1. Choose a secret number | 6 | 15 |
| 2. Work out 5^secret, divide by 23, keep the remainder | 5⁶ → **8** | 5¹⁵ → **19** |
| 3. Send the result openly | Send **8** | Send **19** |
| 4. Take what you received to the power of your own secret, and keep the remainder again | 19⁶ → **2** | 8¹⁵ → **2** |

Both arrive at **2**, although neither ever sent it. A listener saw 23, 5, 8 and 19, but not 6, 15 or 2.

With numbers this small, a listener could try every possibility. Real connections use numbers so large that this would take longer than the age of the universe.

You can check the arithmetic with Python 3:

```bash
python3 -c "print(5**6 % 23, 5**15 % 23, 19**6 % 23, 8**15 % 23)"
```

```text
8 19 2 2
```

## How do you know who you're talking to?

A secret conversation is no use if it's with the wrong person. That's why the server also sends a **certificate**: a file that says "this public key belongs to `www.example.com`".

Anyone could create such a file, so it must be **signed** by a **certificate authority** (CA), an organisation whose job is to check that the applicant really controls the domain.

![A root CA signs an intermediate CA, which signs the certificate for www.example.com. The browser checks each signature back to the root.](images/03-tls-and-https-chain.svg)

Your device comes with a list of a hundred or more **root CAs** that it trusts. For each website, the browser checks:

- Does the **name** on the certificate match the address?
- Is it still **within its dates**?
- Does the chain of **signatures** lead back to a trusted root?

If any answer is no, you see a full-page warning.

The server also has to prove that it holds the matching **private key**, by signing part of the conversation. Copying someone else's certificate isn't enough, because the certificate is public but the private key isn't.

## The TLS handshake

This is how it fits together in TLS 1.3, the current version. It happens right after the [TCP handshake](../04-transport/03-tcp-handshake.md):

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: Hello, I want www.example.com.<br/>Here's my half of the key
    S->>B: Hello. Here's my half
    Note over B,S: Both now have the same secret.<br/>Everything below is encrypted
    S->>B: My certificate, and<br/>proof that it's mine
    Note over B: Check the<br/>certificate
    B->>S: All good. GET /notes/page.html
    S->>B: 200 OK
```

It costs **one round trip** before the first request can be sent. The older TLS 1.2 needed two.

## What HTTPS hides, and what it doesn't

![With HTTP, everything is visible. With HTTPS, IP addresses and the amount and timing of data are visible, the website name is usually visible, and everything else is hidden.](images/03-tls-and-https-visible.svg)

Your ISP can usually tell that you visited `example.com`, but not which page you read or what you typed. The name is visible because the browser sends it in its first message, before encryption begins. One server may hold many websites, so it needs to know which certificate to show. DNS lookups can reveal the name too.

## Try it yourself

### 1. Look at a certificate

In your browser, open any `https` site, click the icon beside the address and look for the connection or certificate details. Find the name, the dates and who issued it.

You can do the same from a terminal on macOS or Linux:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

```text
subject=CN=example.com
issuer=C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
notBefore=Nov 24 23:48:34 2026 GMT
notAfter=Feb 22 23:53:08 2027 GMT
```

This real example is valid for about 90 days. Certificates are kept short so that a stolen key isn't useful for long. Most sites renew them automatically.

### 2. See the errors safely

The website [badssl.com](https://badssl.com) has deliberately broken examples for testing:

```bash
curl https://expired.badssl.com
curl https://wrong.host.badssl.com
curl https://self-signed.badssl.com
```

Each one fails for a different reason. The messages include "certificate has expired", "no alternative certificate subject name matches", and "self signed certificate". The exact words depend on your version of curl. Open them in your browser too, to see its warning pages.

### 3. See the handshake

```bash
curl -sv -o /dev/null https://example.com
```

Look for the lines that mention `TLS handshake`, `TLSv1.3` and `certificate verify ok`.

## What to do when you see a warning

| Warning | Possible reasons |
|---|---|
| **Expired** | The owner forgot to renew it, or your computer's **clock is wrong** |
| **Wrong name** | The site is set up badly, or you've reached a different server than you expected |
| **Unknown issuer** | A test server, a company network that inspects traffic, or an **attack** |

If it's a site where you sign in or pay, **don't continue**. On public Wi-Fi, a warning on every site often means that you first have to accept the network's sign-in page.

## Common misconceptions

**"The padlock means the site is safe."**
It means the connection is private, and that you're talking to the site named in the address bar. A scam at `examp1e-bank.com` can have a perfectly valid certificate. Always read the name.

**"HTTPS hides which websites I visit."**
It usually doesn't. It hides which **pages**, and what you do there.

**"HTTPS is only needed for passwords and payments."**
Without it, anyone in between can change the page, add adverts or steal your cookies.

**"HTTPS makes websites slow."**
The handshake costs about one round trip. The encryption itself is hardly noticeable on modern devices.

## Going deeper (optional)

<details>
<summary><b>What if a server's private key is stolen later?</b></summary>

<br/>

Suppose someone records your encrypted traffic today and steals the server's key next year. With older methods, they could then unlock everything they had recorded.

In TLS 1.3, both sides choose **new** secret numbers for each connection and delete them afterwards. The server's long-term key is only used to prove its identity, so stealing it doesn't unlock past conversations. This is called **forward secrecy**.

</details>

<details>
<summary><b>How does a website get a certificate?</b></summary>

<br/>

The owner has to prove that they control the domain, for example by placing a special file on the website or adding a certain DNS record. The CA checks it, then signs the certificate.

**Let's Encrypt** does this for free, and automatically. It launched in 2015 and is a big reason why most of the web now uses HTTPS.

</details>

<details>
<summary><b>Can my company read my HTTPS traffic?</b></summary>

<br/>

On a device that it manages, possibly. The company can install its **own root CA** on the device. Its equipment can then present its own certificate for each website, read the traffic, and encrypt it again on the way out.

You can check by looking at who issued a website's certificate. If it's your company's name, the traffic is being inspected. On a personal device without that root, you'd get a warning instead.

</details>

<details>
<summary><b>Why can't an attacker switch me back to plain HTTP?</b></summary>

<br/>

They can try. If you type `example.com` and your browser starts with `http`, an attacker could step in before the redirect to HTTPS.

**HSTS** closes that gap. It's a header that tells the browser: "for the next year, only ever use HTTPS for this site". Browsers also come with a list of sites that are HTTPS-only from the very first visit.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **TLS** | The protocol that encrypts a connection and checks identity |
| **HTTPS** | HTTP sent through TLS |
| **Encryption** | Scrambling data so that only the right person can read it |
| **Public key** and **private key** | A matching pair, one shared and one kept secret |
| **Key exchange** | Agreeing on a shared secret in public |
| **Certificate** | A signed statement that a public key belongs to a domain |
| **Certificate authority** | An organisation that checks and signs certificates |
| **Root CA** | An authority that your device already trusts |

## Summary

- TLS gives you **encryption, integrity and authentication**.
- Both sides create a **shared secret** without ever sending it.
- A **certificate** proves the server's identity, through a chain of signatures leading to a trusted root.
- HTTPS hides pages and content, but usually **not the website's name**.
- A valid certificate means you've reached the site **named in the address bar**, not that the site is honest.

## Quiz

**1. Which three things does TLS provide?**

<details>
<summary>Show answer</summary>

<br/>

**Encryption** (nobody can read it), **integrity** (nobody can change it unnoticed) and **authentication** (the server is who it claims to be).

</details>

**2. You're on café Wi-Fi, reading `https://news.example/politics/story-7`. What can the café's owner see?**

<details>
<summary>Show answer</summary>

<br/>

Probably that you connected to **`news.example`**, and how much data you exchanged. Not which story you read.

</details>

**3. Why does TLS use symmetric encryption for the data itself?**

<details>
<summary>Show answer</summary>

<br/>

It's **much faster**. Asymmetric methods are used only for the setup.

</details>

**4. Every website suddenly shows an "expired certificate" warning on one laptop. What's the likely cause?**

<details>
<summary>Show answer</summary>

<br/>

The laptop's **date or time is wrong**. Certificates are checked against the computer's own clock.

</details>

---

**Previous:** [HTTP](02-http.md) · [Contents](../README.md#contents) · **Next:** [HTTP/2 and HTTP/3](04-http2-and-http3.md)
