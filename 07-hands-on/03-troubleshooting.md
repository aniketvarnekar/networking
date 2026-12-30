# Troubleshooting

[Home](../README.md) › [Part 7: Hands-on](README.md) › Chapter 3

**In this chapter you'll learn:**

- a simple method that works for almost any network problem
- which command to run at each step
- what common symptoms usually mean
- how to ask for help so that people can actually help you

**Helpful to know first:** the tools from [Command-line tools](01-command-line-tools.md).

## The problem

"The internet is broken." There are dozens of possible causes, spread over your device, your router, your ISP and the website.

Many people try things at random: restart this, change that setting, reinstall something. Sometimes it works, but you don't know why, and you may have broken something else on the way.

A **method** is faster. It cuts the number of possible causes with every step.

## An everyday analogy

A lamp doesn't light up. You wouldn't start by rewiring the house. You'd check the simple things in order: is it plugged in? Is the bulb good? Do other things in the room work?

That last question is the cleverest. If the whole room is dark, the lamp isn't the problem.

**Where the analogy breaks down:** a lamp is either on or off. Networks can be half broken: slow, unreliable, or working for some sites and not for others.

## Before you type anything: three questions

| Question | Why it helps |
|---|---|
| **What exactly fails?** | One website, or everything? One app, or all of them? |
| **Who else is affected?** | Just this device, everyone at home, or people elsewhere too? |
| **What changed?** | A new router, an update, a VPN, a moved desk? |

The answers often point straight to the right place:

| Who or what is affected | Look here first |
|---|---|
| One website, for everybody | The website. Wait, or tell its owner |
| One website, just for you | DNS, a saved copy, or a VPN |
| Everything, on one device | That device |
| Everything, on every device at home | The router or the ISP |

## The method: from the bottom up

Each layer depends on the one below. So start at the bottom and stop at the **first step that fails**:

![Six steps from bottom to top: connected at all, address and router, reach the internet, names work, port open, application answers.](images/03-troubleshooting-ladder.svg)

### Step 1: Am I connected at all?

Is the cable in? Is Wi-Fi on, and joined to the **right** network? Is aeroplane mode off? It sounds silly, but it saves a lot of time.

### Step 2: Do I have an address and a router?

```bash
# macOS
ifconfig en0
route -n get default

# Linux
ip addr
ip route

# Windows
ipconfig
```

| You see | It means |
|---|---|
| A private address, such as `192.168.1.20`, and a gateway | Good, carry on |
| An address starting with `169.254` | [DHCP](../03-internet-layer/04-dhcp.md) failed. Reconnect, then restart the router |
| No address at all | You aren't connected: back to step 1 |

Next, check the router itself with `ping` and the gateway's address. If it doesn't answer, look for it in your [ARP cache](../02-local-network/03-arp.md#1-see-your-arp-cache). If it has a MAC address there, the local network is working, and the router just ignores pings.

### Step 3: Can I reach the internet, without using names?

```bash
ping -c 4 1.1.1.1
```

On Windows, leave out `-c 4`. If this works, your connection is fine. If it fails but step 2 was OK, the problem is probably in the router or at the ISP. If your network blocks ping, try `nc -vz -w 5 1.1.1.1 443` instead.

### Step 4: Do names work?

```bash
nslookup example.com
```

If step 3 works and this doesn't, it's [DNS](../05-application/01-dns.md). Try another resolver with `nslookup example.com 1.1.1.1`.

### Step 5: Is the port open?

```bash
nc -vz -w 5 example.com 443
```

**Refused** means the service isn't running. A **timeout** suggests a firewall.

### Step 6: Does the application answer correctly?

```bash
curl -v https://example.com
```

Look at the error number or status code. By now you know that the network is fine, so the cause is TLS, the web server or the application.

> [!TIP]
> In a hurry? Start with step 6. If `curl` works, all the steps below it work too. If it fails, its error message often tells you which step to jump to.

## The method in one picture

```mermaid
flowchart TD
    A["ping 1.1.1.1"] --> B{"Works?"}
    B -->|"No"| C{"Do I have a<br/>normal address?"}
    C -->|"No"| C1["Wi-Fi, cable<br/>or DHCP"]
    C -->|"Yes"| C2["Router or ISP"]
    B -->|"Yes"| D["nslookup<br/>example.com"]
    D --> E{"Works?"}
    E -->|"No"| E1["DNS"]
    E -->|"Yes"| F["curl -v<br/>the website"]
    F --> G{"What<br/>happens?"}
    G -->|"Timed out"| G1["Firewall, or<br/>server is off"]
    G -->|"Refused"| G2["Service isn't<br/>running"]
    G -->|"Certificate<br/>error"| G3["TLS, or your<br/>clock"]
    G -->|"4xx or 5xx"| G4["The website<br/>itself"]
```

## Worked examples

### Case 1: "Nothing loads, but Wi-Fi is connected"

| Check | Result | What it tells you |
|---|---|---|
| `ifconfig en0` | `192.168.1.20` | DHCP worked |
| `ping 1.1.1.1` | Replies in 8 ms | The internet connection works |
| `nslookup example.com` | "connection timed out; no servers could be reached" | **DNS is the problem** |
| `nslookup example.com 1.1.1.1` | An address | Another resolver works |

**Cause:** the resolver given out by the router isn't answering. **Fix:** restart the router, or set `1.1.1.1` or `8.8.8.8` as the DNS server. To users, it looked as if "the entire internet" was down.

### Case 2: "Our new server doesn't work"

You've started a web app on a server. It works there, but not from your laptop.

| Check | Result | What it tells you |
|---|---|---|
| On the server: `curl http://127.0.0.1:8080` | The page | The app is running |
| From the laptop: `ping server` | Replies | The server can be reached |
| From the laptop: `nc -vz server 8080` | "Connection refused" | Nothing is listening on **that** address |
| On the server: `ss -tln` | `127.0.0.1:8080` | **It only accepts local connections** |

**Cause:** the app [listens only on `127.0.0.1`](../04-transport/01-ports-and-sockets.md#who-can-connect-listening-addresses). **Fix:** change its settings to listen on the server's network address, and check that the firewall allows only the people who should have access.

If the result had been a **timeout** instead of "refused", you'd have looked at the firewall first.

### Case 3: "Calls stutter every afternoon"

| Check | Result | What it tells you |
|---|---|---|
| Speed test in the morning | 100 Mbps | Enough bandwidth |
| `ping` to the router in the afternoon | 3 to 250 ms, 4% loss | The problem is **between you and the router** |
| The same, using a cable | 1 ms, no loss | **It's the Wi-Fi** |
| List of nearby networks | Nine others on the same channel | The channel is crowded |

**Cause:** too many neighbours on the same [Wi-Fi channel](../02-local-network/04-wifi.md#why-channels-matter). **Fix:** move to the 5 GHz band or a quieter channel, or use a cable for calls.

The key step was comparing Wi-Fi with a cable. **Change one thing at a time**, and see whether the result changes.

## Symptoms and likely causes

| Symptom | Likely causes |
|---|---|
| "Server not found" | Misspelled name, or DNS |
| "Connection refused" | The service isn't running, or you have the wrong port |
| "Connection timed out" | Firewall, wrong address, or the server is off |
| "No route to host" | A device on your network is off, or a route is missing |
| Certificate warning | Expired certificate, wrong clock, or someone in between |
| `502`, `503` or `504` | A server **behind** the website's proxy has a problem |
| Works by address, but not by name | DNS |
| Works at home, but not at work | A firewall or proxy at work |
| Works on mobile data, but not on Wi-Fi | Your router, ISP or DNS |
| Small pages load, but large ones hang | Packet size (MTU), often because of a VPN |
| Fast speed test, but slow browsing | Latency, DNS, or the website itself |

## Habits that help

1. **Change one thing at a time.** Otherwise, you won't know what fixed it.
2. **Undo** a change that didn't help, before you try the next.
3. **Write down** what you tried and what happened.
4. **Compare** something that works with something that doesn't: another device, another network, another website.
5. **Turn off the VPN** early on, just to test. It changes routes, DNS and packet size, all at once.
6. **Don't leave the firewall off** after a test.

## Asking for help

"It doesn't work" can't be answered. This can:

> **What I'm trying to do:** open `https://shop.example` from my laptop, on office Wi-Fi.
>
> **What happens:** `curl: (28) Connection timed out`. It started at about 14:00 today.
>
> **What works:** other websites. The shop also opens on my phone's mobile data.
>
> **What I've tried:** `nslookup` gives an address. `nc -vz shop.example 443` times out. I turned the VPN off, with no change.

Anyone reading this knows right away to look at the office firewall. Before you post in public, remove passwords, keys and your public IP address.

## Try it yourself

### 1. Record what "normal" looks like

Problems are easier to spot if you know what's usual. While everything is working, run these and save the results:

```bash
ping -c 10 1.1.1.1
nslookup example.com
curl -4 -s -o /dev/null -w 'DNS %{time_namelookup}  TCP %{time_connect}  TLS %{time_appconnect}  total %{time_total}\n' https://example.com
```

### 2. Find the fault

What's the most likely cause of each one?

1. `ping 1.1.1.1` works, and `nslookup example.com` works, but `curl https://example.com` says the certificate isn't valid yet.
2. Your address is `169.254.33.8`.
3. `nc -vz db.example 5432` is refused, but `ping db.example` works.
4. Your phone can open a website on mobile data, but nobody can open it on the home Wi-Fi. Other websites work.

<details>
<summary>Show answers</summary>

<br/>

1. Your computer's **clock** is probably wrong, set to a date in the past.
2. **DHCP** failed. Reconnect to the network, then check the router.
3. The **database isn't running**, or it only listens on `127.0.0.1`.
4. Something about the home connection: perhaps an old **DNS** answer saved in the router, or the website blocks your home's public address. Compare `nslookup` results on both networks.

</details>

## Common misconceptions

**"Restarting the router fixes everything."**
It helps with some problems, but it also destroys the evidence. Run a few checks first.

**"It worked yesterday, so it can't be the settings."**
Certificates expire, leases run out and updates install themselves. Things change without you doing anything.

**"It's never my own computer."**
Check it first. It's the easiest part to test.

**"The first strange thing I see is the cause."**
Networks are full of harmless oddities. Make sure that it explains **all** the symptoms.

## Going deeper (optional)

<details>
<summary><b>Do I always have to start at the bottom?</b></summary>

<br/>

No. There are three ways to go about it:

- **Bottom up:** good when nothing works at all.
- **Top down:** good when only one application fails.
- **Start in the middle:** test step 3 first. If it works, the lower half is fine. If it doesn't, ignore the upper half. This halves the problem with one command, and it's what experienced people usually do.

</details>

<details>
<summary><b>How do I test for a packet size problem?</b></summary>

<br/>

Send pings of a certain size that aren't allowed to be split up. A 1500-byte packet holds 1472 bytes of ping data, plus 8 for ICMP and 20 for IP:

```bash
# macOS
ping -c 2 -D -s 1472 1.1.1.1

# Linux
ping -c 2 -M do -s 1472 1.1.1.1

# Windows
ping -n 2 -f -l 1472 1.1.1.1
```

If this fails, but a smaller size such as 1300 works, something on the path has a lower limit. That's normal with a VPN, as long as the devices know about it. Some networks block large pings anyway, so treat the result as a hint.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Symptom** | What you notice, such as "the page doesn't load" |
| **Cause** | What's really wrong |
| **Bottom up** | Checking from the lowest layer to the highest |
| **Baseline** | A record of how things look when they're working |

## Summary

- First ask: **what** fails, **who** is affected, and **what changed**?
- Check from the **bottom up**, and stop at the first step that fails.
- `ping 1.1.1.1`, `nslookup` and `curl -v` together narrow down most problems.
- **Compare** a working case with a broken one, and change **one thing at a time**.
- When asking for help, say what you did, what happened, and what does work.

## Quiz

**1. `ping 1.1.1.1` works, but no website opens by name. What's the likely cause?**

<details>
<summary>Show answer</summary>

<br/>

**DNS.** The connection works, but names aren't being turned into addresses.

</details>

**2. A website doesn't open on your laptop, but works on your phone using the same Wi-Fi. Where do you look?**

<details>
<summary>Show answer</summary>

<br/>

On the **laptop**: its VPN, DNS settings, firewall, clock or browser. The router, the ISP and the website are all working.

</details>

**3. Why shouldn't you change several settings at once?**

<details>
<summary>Show answer</summary>

<br/>

If it starts working, you won't know **which change** fixed it. One of the others may also have caused a new problem.

</details>

---

**Previous:** [tcpdump and Wireshark](02-tcpdump-and-wireshark.md) · [Contents](../README.md#contents) · **Next:** [The full URL walkthrough](04-full-url-walkthrough.md)
