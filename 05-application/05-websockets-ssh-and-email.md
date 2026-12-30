# WebSockets, SSH and email

[Home](../README.md) › [Part 5: Application](README.md) › Chapter 5

**In this chapter you'll learn:**

- how a server can send you something without being asked
- how to control a computer from far away, safely
- how an email gets from one person to another
- how email tries to stop people from faking the sender

**Helpful to know first:** [HTTP](02-http.md), the ideas of public and private keys from [TLS and HTTPS](03-tls-and-https.md), and MX and TXT records from [DNS](01-dns.md).

## The problem

HTTP works well when a browser asks and a server answers. But not everything fits that pattern:

1. In a **chat**, a message can arrive at any moment, without you asking for it.
2. To **manage a server**, you need a live, private command line on a computer you can't touch.
3. With **email**, the other person may be offline when you press Send.

Each needs a different kind of conversation, so each has its own protocol.

## An everyday analogy

| Way of communicating | Like... |
|---|---|
| **HTTP** | Asking at an information desk: one question, one answer |
| **WebSocket** | A phone call that stays open, where either person can speak |
| **SSH** | A private, guarded line to your own office, where you can give instructions |
| **Email** | The post: you drop off a letter, and it waits until the other person collects it |

**Where the analogy breaks down:** a letter in an envelope can't be read on the way. An ordinary email can be read by every mail server that handles it.

## WebSockets: a conversation that stays open

With plain HTTP, a chat app would have to keep asking "Anything new?" This is called **polling**, and most of the answers are "no".

![With polling, the browser keeps asking and usually gets the answer no. With a WebSocket, the connection stays open and either side can send at any time.](images/05-websockets-ssh-and-email-polling.svg)

A **WebSocket** starts as an ordinary HTTP request that asks to switch:

```http
GET /chat HTTP/1.1
Host: www.example.com
Connection: Upgrade
Upgrade: websocket
```

If the server agrees, it answers `101 Switching Protocols`. From then on, the same connection carries small messages in **both directions**, at any time. Because it starts as HTTP on the usual ports, it normally passes through firewalls without trouble.

Addresses start with `ws://`, or `wss://` for the encrypted version. Always use `wss://` for real services.

**Good for:** chat, multiplayer games, shared documents and live prices. If only the **server** needs to send updates, there's a simpler option called **server-sent events** (SSE).

## SSH: a safe line to another computer

**SSH** (Secure Shell) lets you type commands on a distant computer as if you were sitting at it. It normally uses TCP port 22, and everything is encrypted.

```bash
ssh asha@server.example.com
```

### Is this the right server?

SSH doesn't use certificate authorities by default. The first time you connect, it shows the server's **fingerprint**, a short summary of its public key, and asks whether you trust it:

```text
The authenticity of host 'server.example.com' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

If you say yes, the key is saved in a file called `known_hosts`. If the key is different next time, SSH refuses to connect and shows a loud warning. The server may have been reinstalled, or someone may be pretending to be it. Find out which before you continue.

### Is this the right person?

You can prove who you are with a password, but a **key pair** is safer:

```mermaid
sequenceDiagram
    participant Y as Your computer<br/>(private key)
    participant S as Server<br/>(your public key)
    Note over Y,S: Encrypted connection is set up first
    Y->>S: I'm asha, and I have this key
    S->>Y: That key is on my list. Prove it's yours
    Note over Y: Sign with the<br/>private key
    Y->>S: Here is my signature
    Note over S: Check it with the<br/>public key
    S->>Y: Welcome, asha
```

The private key **never leaves your computer**, so there's nothing for an attacker to steal on the way or guess at the server. Give out only the public key, whose file name ends in `.pub`.

SSH does more than command lines. It also copies files (with `scp` and `sftp`), carries `git` traffic, and can protect other connections by sending them through a **tunnel**.

## Email: store and forward

An email makes several hops, and waits at each one if necessary:

![Asha's app sends to her mail server with SMTP. Her server sends to Ben's server with SMTP. Ben's app fetches the message with IMAP.](images/05-websockets-ssh-and-email-journey.svg)

| Protocol | Job |
|---|---|
| **SMTP** | **Pushes** mail from an app to a server, and from server to server |
| **IMAP** | Lets an app **read** mail that stays on the server, so all your devices match |
| **POP3** | An older way that downloads mail, and often removes it from the server |

If you read your email in a browser, the page itself uses HTTPS. Between different providers, it's still SMTP.

### Is the sender genuine?

SMTP dates from the early 1980s, and lets anyone write any "From" address. Three checks were added later, all using DNS **TXT records**:

| Check | The question it answers |
|---|---|
| **SPF** | Is this server allowed to send mail for `example.com`? |
| **DKIM** | Does the message have a valid signature from `example.com`? |
| **DMARC** | What should you do if those checks fail, and does the visible "From" address match? |

Mail that fails these checks often ends up in spam, or is rejected.

## A worked example: following one email

Asha (`asha@example.com`) writes to Ben (`ben@example.org`):

1. Asha presses Send. Her app connects to **her own** mail server using SMTP on port 587, and signs in.
2. Her server looks at the part after the `@`, which is `example.org`, and asks DNS: "Where does `example.org` receive mail?"
3. The **MX record** says `mail.example.org`. A second lookup gives its IP address.
4. Her server connects to that address using SMTP on port 25, and hands over the message.
5. Ben's server checks SPF, DKIM and DMARC, looks for spam, and puts the message in Ben's mailbox.
6. Hours later, Ben opens his app. It connects using IMAP on port 993 and shows the message.

**What if Ben's server is down at step 4?** Asha's server keeps the message and tries again, often for several days. If it never succeeds, Asha gets a message saying that it couldn't be delivered.

Notice that Asha and Ben are never connected to each other, and don't have to be online at the same time.

## Try it yourself

### 1. Talk over a WebSocket

Open a new, empty browser tab with the address `about:blank`, then open the **Console** in the developer tools (`F12`, or `Cmd+Option+I` on a Mac). Paste this:

```js
const ws = new WebSocket('wss://ws.postman-echo.com/raw');
ws.onmessage = (event) => console.log('Received:', event.data);
ws.onopen = () => ws.send('hello');
```

This is a public test server that repeats whatever you send, so don't send anything private. You should see `Received: hello`. The connection is still open, so send something else:

```js
ws.send('still here');
```

Finish with `ws.close()`. Your browser may ask you to confirm before it lets you paste into the console. That's a good habit: only paste code there if you understand it.

### 2. Check a server's SSH fingerprint

On macOS or Linux, ask GitHub's server for its public key, and show the fingerprint. This doesn't sign you in:

```bash
ssh-keyscan -t ed25519 github.com 2>/dev/null | ssh-keygen -lf -
```

```text
256 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU github.com (ED25519)
```

Compare it with the ED25519 fingerprint that GitHub publishes in its documentation. If they match, you're really talking to GitHub. This is how you should answer that first "are you sure?" question.

### 3. See how a domain handles email

```bash
dig +short MX gmail.com
dig +short TXT gmail.com
dig +short TXT _dmarc.gmail.com
```

The first shows where its mail is delivered. In the second, look for the line that starts with `v=spf1`. The third shows the DMARC rules. On Windows, use `nslookup -type=MX gmail.com` and `nslookup -type=TXT gmail.com`. Try your own email address's domain as well.

### 4. Read an email's history

Open any email and look for an option such as **Show original**, **View source** or **View message headers**. Find:

- the `Received:` lines, one for each server, with the **newest at the top**
- `spf=`, `dkim=` and `dmarc=`, usually followed by `pass`

## Common misconceptions

**"A WebSocket is faster than HTTP."**
The bytes travel at the same speed. It saves the cost of asking again and again.

**"SSH and TLS are the same thing."**
They're both encrypted and use similar mathematics, but they're separate protocols. They differ most in how they decide who to trust.

**"Email is private."**
Connections between mail servers are usually encrypted, but each server along the way can read the message. For real privacy, the message itself has to be encrypted from end to end.

**"If the From address is right, it's from that person."**
The name shown can be anything, and a genuine account can be broken into. Be careful with unexpected links and requests for money, whoever they seem to come from.

## Going deeper (optional)

<details>
<summary><b>What is an SSH tunnel?</b></summary>

<br/>

Suppose a database only accepts connections from the server it runs on, which is good practice. This command gives you access without opening it to the internet:

```bash
ssh -L 5433:localhost:5432 asha@server.example.com
```

Anything you send to port 5433 on **your** computer travels through the encrypted SSH connection and comes out at port 5432 on the server. To the database, it looks like a local connection.

Only do this on systems where you have permission, because it goes around the firewall.

</details>

<details>
<summary><b>How do phone notifications work when an app is closed?</b></summary>

<br/>

If every app kept its own connection open, your battery would soon be empty. Instead, your phone keeps **one** connection to Apple or Google. An app's server sends its message to them, and they pass it on to your phone, which wakes the app or shows the notification.

</details>

<details>
<summary><b>Why does a new mail server have trouble delivering?</b></summary>

<br/>

Because most email sent in the world is spam, receiving servers are suspicious. They look at the **reputation** of the sending IP address, whether reverse DNS (a PTR record) is set up, and whether SPF, DKIM and DMARC pass.

A new server has no reputation, and many home connections block port 25 completely. That's why most people and companies use an established provider.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **WebSocket** | A connection that stays open so both sides can send at any time |
| **Polling** | Asking again and again whether there's anything new |
| **SSH** | An encrypted way to control another computer |
| **Fingerprint** | A short summary of a public key, used to check a server |
| **SMTP** | Sends email between apps and servers |
| **IMAP** | Reads email that stays on the server |
| **MX record** | The DNS entry that says where a domain receives mail |
| **SPF, DKIM and DMARC** | Checks that help detect a faked sender |

## Summary

- **WebSockets** start as HTTP, then stay open for messages in both directions.
- **SSH** gives you an encrypted command line on another computer. Check the **fingerprint** the first time.
- **Key pairs** are safer than passwords, because the private key never leaves your computer.
- Email is **stored and forwarded**: SMTP sends it, and IMAP reads it.
- **SPF, DKIM and DMARC** use DNS to make faked senders easier to spot.

## Quiz

**1. Why is polling wasteful for a chat app?**

<details>
<summary>Show answer</summary>

<br/>

Most requests get the answer "nothing new", and new messages still have to **wait** until the next time the app asks.

</details>

**2. Which SSH key do you put on the server: the public or the private one?**

<details>
<summary>Show answer</summary>

<br/>

The **public** key. The private one stays on your computer, and you should never share it.

</details>

**3. SSH suddenly warns that a server's key has changed. What should you do?**

<details>
<summary>Show answer</summary>

<br/>

**Stop, and find out why.** Ask whoever runs the server whether it was reinstalled or replaced, and compare the new fingerprint before you connect.

</details>

**4. Asha's mail server has a message for `ben@example.org`. How does it know where to send it?**

<details>
<summary>Show answer</summary>

<br/>

It looks up the **MX record** for `example.org` in DNS, then the IP address of the server named there.

</details>

---

**Previous:** [HTTP/2 and HTTP/3](04-http2-and-http3.md) · [Contents](../README.md#contents) · **Next:** [Firewalls and VPNs](../06-real-world/01-firewalls-and-vpns.md)
