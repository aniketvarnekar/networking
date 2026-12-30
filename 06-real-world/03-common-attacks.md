# Common attacks

[Home](../README.md) › [Part 6: Real world](README.md) › Chapter 3

**In this chapter you'll learn:**

- the most common network attacks, and where they happen
- how to spot a false website address
- which protections stop which attacks
- a short list of habits that prevents most problems

**Helpful to know first:** [HTTPS and certificates](../05-application/03-tls-and-https.md), [DNS](../05-application/01-dns.md), and [firewalls](01-firewalls-and-vpns.md).

> [!IMPORTANT]
> This chapter is about recognising attacks and protecting against them. Only test systems that you own, or have clear permission to test. Anything else may be a crime, even if you meant no harm.

## The problem

The internet was built by people who mostly trusted each other. Many of its early protocols simply believe what they're told: [ARP](../02-local-network/03-arp.md) believes any reply, plain DNS believes any answer that looks right, and email believes any sender.

Security was added on top, layer by layer. Knowing where the gaps are helps you to choose the right protection.

People who work in security often describe it as three goals:

| Goal | The question | Broken when... |
|---|---|---|
| **Confidentiality** | Can only the right people read it? | A password is stolen |
| **Integrity** | Has it been changed? | A download is swapped for a harmful one |
| **Availability** | Does it work when it's needed? | A site is flooded and goes down |

## An everyday analogy

Think about protecting a house. A strong front door doesn't help if a window is open, and neither helps if you let in someone who's pretending to be from the gas company.

Attackers look for the **easiest** way in. That's why several simple protections are better than one perfect one.

**Where the analogy breaks down:** a burglar has to come to your street. On the internet, automated programs try every door in the world, day and night. You don't have to be interesting to be a target.

## Where attacks happen

![Phishing and stolen passwords affect you. False hotspots and ARP spoofing happen on local Wi-Fi. False DNS answers and stolen domains affect DNS. Eavesdropping and tampering happen on the internet. Flooding, port scans and password guessing affect the server.](images/03-common-attacks-where.svg)

Let's go through them from left to right.

## Attacks on you

### Phishing

A message pretends to come from your bank, your boss or a delivery company. It wants you to click a link, sign in on a false page or open a file. It usually adds some pressure: "Your account will be closed today!"

This is one of the most common ways that attacks begin, because it's easier to trick a person than to break encryption.

**What protects you:**

- **Go there yourself.** Type the address or use the app, instead of clicking the link.
- **Use a password manager.** It only fills in your password on the **real** domain. If it offers nothing, be suspicious.
- **Use passkeys or a security key** if a site offers them. They only work with the genuine website.

### Stolen passwords

When one website is broken into, its list of passwords often ends up for sale. Attackers then try the same email and password on hundreds of other sites. This is called **credential stuffing**, and it works because people reuse passwords.

**What protects you:**

- a **different password** for every site, kept in a password manager
- **two-factor authentication** (2FA), so that the password alone isn't enough

## Attacks on the local network

### False hotspots

Anyone can create a Wi-Fi network called "Airport Free WiFi". If you join, all your traffic passes through their equipment.

### On-path attacks

An attacker who gets **between** you and the server can try to read or change your traffic. It's also called a **man-in-the-middle** attack. A false hotspot is one way to do it, and [ARP spoofing](../02-local-network/03-arp.md) is another.

**What protects you:** HTTPS. An attacker in the middle can see which site you visit, but can't read the content or show a valid certificate. That's why you should **never click past a certificate warning** on a site that matters. A VPN also helps on networks you don't trust.

## Attacks on DNS

If an attacker can change the answer to "Where is mybank.com?", you'll go to the wrong server, even though you typed the right name. They might:

- **poison a cache**, by getting a false answer into a resolver
- **change your router's settings**, if it still has its default password
- **take over the domain**, by breaking into the owner's account at the company where it was registered

**What protects you:** HTTPS again, because the false server won't have a valid certificate for the real name. The last case is worse: someone who truly controls a domain can get a real certificate. That's why owners should use 2FA on those accounts.

## Attacks on servers

### Flooding: DoS and DDoS

A **denial-of-service** (DoS) attack sends so much traffic that real visitors can't get through. In a **distributed** one (DDoS), it comes from thousands of devices at once. They're often ordinary computers and cameras that have been taken over, known as a **botnet**.

| Kind | What it uses up |
|---|---|
| **Volume** | The internet connection, with sheer amounts of data |
| **Protocol** | Memory for connections, as in a [SYN flood](../04-transport/03-tcp-handshake.md#going-deeper-optional) |
| **Application** | Processing power, with requests that are hard to answer, such as searches |

**What protects a site:** a [CDN](02-proxies-load-balancers-and-cdns.md) or special service that can absorb the traffic, limits on how many requests each visitor may send (**rate limiting**), and SYN cookies.

### Port scans and password guessing

Automated programs constantly check every public address for open ports, then try common passwords or known weaknesses.

**What protects a server:**

- close every port that isn't needed
- use [SSH keys](../05-application/05-websockets-ssh-and-email.md) instead of passwords
- install security updates quickly
- slow down or block repeated failed sign-ins

## Worked examples

### 1. Is this link genuine?

You get an email that says "Confirm your account", with this link:

![In https://www.mybank.com.secure-login.example/mybank.com/signin, the real domain is secure-login.example.](images/03-common-attacks-link.svg)

Work through it step by step:

1. Ignore `https://`. It says that the connection is private, not that the site is honest.
2. Find the **first single slash** after that. Everything after it is just a page name, and can say anything.
3. Read the host name **from right to left**. It ends in `secure-login.example`. That's the real domain.
4. The `www.mybank.com` in front is only a subdomain. The owner of `secure-login.example` can put any words there.

This link has nothing to do with the bank. Some other tricks to look out for:

| Trick | Example | Look closely at |
|---|---|---|
| Similar letters | `rnybank.example` | `r` and `n` together look like `m` |
| Digits for letters | `mybank1ng.example` | `1` instead of `i` |
| Extra words | `mybank-support.example` | A completely different domain |
| A different ending | `mybank.example` instead of `mybank.com` | The last part |

Domains with endings such as `.co.uk` have one more part, so there you'd read the last **three**.

### 2. How strong is this password?

Suppose that a website's password list is stolen, and an attacker can try **10 billion guesses per second** on their own computers. How long does it take to try every possibility?

| Password | Possibilities | Time |
|---|---|---|
| 8 lowercase letters | 26⁸ ≈ 209 billion | **21 seconds** |
| 8 letters and digits, upper and lower case | 62⁸ ≈ 218 trillion | **6 hours** |
| 4 random words from a list of 7,776 | 7776⁴ ≈ 3.7 × 10¹⁵ | **4 days** |
| 5 random words from the same list | 7776⁵ ≈ 2.8 × 10¹⁹ | **90 years** |
| 12 letters and digits, upper and lower case | 62¹² ≈ 3.2 × 10²¹ | **10,000 years** |

Two lessons: **length beats complexity**, and each extra word or character multiplies the work. This only holds if the choice is truly random. `Password123!` is on every attacker's list and would be found at once.

The speed varies a lot. Well-designed websites store passwords in a way that's deliberately slow to guess.

## Suspicious message? A quick check

```mermaid
flowchart TD
    A["A message asks you<br/>to do something"] --> B{"Did you<br/>expect it?"}
    B -->|"No"| D["Don't click"]
    B -->|"Yes"| C{"Is it urgent, or<br/>about money or<br/>passwords?"}
    C -->|"Yes"| D
    C -->|"No"| E{"Is the domain<br/>exactly right?"}
    E -->|"No"| D
    E -->|"Yes"| F["Probably fine"]
    D --> G["Check another way:<br/>type the address<br/>or call them"]
```

## Try it yourself

### 1. Practise reading links

Which of these belong to the owner of `example.com`?

1. `https://login.example.com/reset`
2. `https://example.com.account-check.example/login`
3. `https://example-com.example/example.com`
4. `https://www.example.com/help?from=other-site.example`

<details>
<summary>Show answers</summary>

<br/>

1. **Yes.** `login` is a subdomain of `example.com`.
2. **No.** The real domain is `account-check.example`.
3. **No.** The real domain is `example-com.example`.
4. **Yes.** Everything after the `/` doesn't change where you're going.

</details>

### 2. Check for leaked accounts

The website [Have I Been Pwned](https://haveibeenpwned.com) tells you whether an email address appears in known data leaks. If yours does, change that password everywhere you used it, and turn on 2FA.

### 3. Check your own computer and router

1. See which programs are listening, using the commands in [Ports and sockets](../04-transport/01-ports-and-sockets.md#try-it-yourself). Do you recognise them all?
2. Make sure your [firewall](01-firewalls-and-vpns.md#try-it-yourself) is on.
3. Sign in to your router. Change the password if it's still the default, install any updates, and check that Wi-Fi uses WPA2 or WPA3.

### 4. Look at an attack in a log

These lines are from a made-up server log, but any public server sees thousands like them:

```text
09:14:01 Failed password for root from 203.0.113.44 port 40112
09:14:02 Failed password for admin from 203.0.113.44 port 40118
09:14:03 Failed password for test from 203.0.113.44 port 40125
09:14:04 Failed password for oracle from 203.0.113.44 port 40131
```

What's happening, and what would you do?

<details>
<summary>Show answer</summary>

<br/>

One address is trying a different user name every second, which no person would do. It's an automated **password-guessing** attack.

Turn off password sign-in and use keys, allow SSH only from known addresses, and block addresses after several failures.

</details>

## A short checklist

| For you | For your server |
|---|---|
| Use a password manager, with a different password for each site | Default deny in the firewall |
| Turn on 2FA or passkeys | SSH keys only, no passwords |
| Install updates promptly | Install updates promptly |
| Never ignore certificate warnings | HTTPS everywhere |
| Go to important sites yourself, not through links | Backups that you have **tested** |

## Common misconceptions

**"Nobody would bother to attack me."**
Most attacks are automated and don't choose their targets.

**"The site has a padlock, so it's genuine."**
Phishing sites have valid certificates too. Check the **domain**.

**"Strong encryption solves security."**
It protects data on its way. It doesn't help if you type your password into the wrong website.

**"Changing SSH to an unusual port keeps attackers out."**
It cuts down the noise in your logs, but a full scan still finds it. Treat it as tidying up, not as protection.

## Going deeper (optional)

<details>
<summary><b>What is a zero-day?</b></summary>

<br/>

A weakness that attackers know about before the software's maker has fixed it. The maker has had "zero days" to prepare. They're valuable, and used mostly against important targets.

Most successful attacks use **old** weaknesses, for which an update has existed for months. That's why updating matters more than worrying about zero-days.

</details>

<details>
<summary><b>Are all kinds of 2FA equally good?</b></summary>

<br/>

Any 2FA is much better than none, but they differ:

| Kind | Strength |
|---|---|
| Code by text message | Weakest: phone numbers can be hijacked, and codes can be phished |
| Code from an app | Better, but a false website can still ask you for the code |
| Security key or passkey | Best: tied to the real domain, so it doesn't work on a false one |

</details>

<details>
<summary><b>What should I do if I think I've been phished?</b></summary>

<br/>

Act quickly, from a device that you trust:

1. **Change the password** on the real site, and anywhere else you used it.
2. **Sign out all other sessions**, if the site has that option, and turn on 2FA.
3. If you gave card or bank details, **call your bank**, using the number on your card.
4. If it's a work account, **tell your IT team** right away. They would much rather know early.

There's no need to feel embarrassed. It happens to experts too.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Phishing** | Tricking someone into giving away information or access |
| **Credential stuffing** | Trying stolen passwords on other websites |
| **On-path attack** | Getting between two sides to read or change traffic |
| **DDoS** | Flooding a service with traffic from many devices |
| **Botnet** | Many hijacked devices controlled by one attacker |
| **Rate limiting** | Restricting how many requests someone can make |
| **2FA** | Needing a second proof as well as a password |
| **Passkey** | A sign-in method that only works on the genuine site |

## Summary

- Attackers take the **easiest** route, and that's often a person, not a protocol.
- **HTTPS** defeats most attacks on the path, as long as you respect its warnings.
- Read a link's **real domain** from right to left, starting at the first single slash.
- A password manager and 2FA stop most **stolen password** attacks.
- For servers: close ports, install updates, use keys, and be able to absorb floods.

## Quiz

**1. What's the real domain in `https://paypal.com.verify-user.example/login`?**

<details>
<summary>Show answer</summary>

<br/>

**`verify-user.example`.** The part before it is just a subdomain, chosen by the attacker.

</details>

**2. You're on café Wi-Fi, and your bank's website shows a certificate warning. What should you do?**

<details>
<summary>Show answer</summary>

<br/>

**Stop.** Someone may be between you and the bank. Use your mobile connection instead, and don't sign in until the warning is gone.

</details>

**3. How does a password manager help against phishing?**

<details>
<summary>Show answer</summary>

<br/>

It fills in a password only on the **exact domain** it was saved for. On a lookalike site, it stays quiet.

</details>

**4. Why is a DDoS harder to block than a flood from a single computer?**

<details>
<summary>Show answer</summary>

<br/>

It comes from **thousands of addresses**, often belonging to ordinary people, so you can't simply block one source.

</details>

---

**Previous:** [Proxies, load balancers and CDNs](02-proxies-load-balancers-and-cdns.md) · [Contents](../README.md#contents) · **Next:** [Cloud networking](04-cloud-networking.md)
