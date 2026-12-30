# Wi-Fi

[Home](../README.md) › [Part 2: Local network](README.md) › Chapter 4

**In this chapter you'll learn:**

- how Wi-Fi carries data without cables
- what bands and channels are, and how to choose between them
- why Wi-Fi is usually slower than the number on the box
- how your device joins a network, and what keeps it private

**Helpful to know first:** what [frames and MAC addresses](01-ethernet-and-mac-addresses.md) are, and what a [switch](02-switches-and-vlans.md) does.

## The problem

On a switch, every device has its own cable. In the air, everyone shares the same space. That creates three problems that cables don't have:

1. **Interference.** If two devices send at the same moment, their signals mix and neither can be understood.
2. **Eavesdropping.** Anyone nearby can pick up the signal, even from outside the building.
3. **Fading.** Walls, distance and other gadgets weaken the signal.

Most of what makes Wi-Fi different from Ethernet is about solving these three.

## An everyday analogy

Picture a group of people talking in one room.

- **Only one can speak at a time**, or nobody understands. Polite people wait for a gap.
- **Everyone can hear everything**, so private matters need a secret code.
- **Further away means harder to hear**, so people have to speak more slowly and clearly.

Some other groups may be talking in the next room. If the doors are closed, they don't disturb you. Those separate rooms are like Wi-Fi **channels**.

**Where the analogy breaks down:** people notice right away when they talk over each other. A Wi-Fi device usually can't hear others while it's sending, so it needs other ways to avoid and detect clashes.

## The main parts

| Term | Meaning |
|---|---|
| **Access point** (AP) | The device that provides the Wi-Fi signal and joins it to the wired network. At home, it's usually built into your router |
| **SSID** | The network's name, as you see it in the list on your phone |
| **BSSID** | The MAC address of one particular access point's radio |
| **Band** | A range of radio frequencies, such as 5 GHz |
| **Channel** | A smaller slice of a band |

A large office might have 50 access points all using the same SSID. Your phone moves between them as you walk around, which is called **roaming**.

## Bands and channels

Wi-Fi uses three main bands:

| Band | Range | Speed | Good to know |
|---|---|---|---|
| **2.4 GHz** | Longest | Slowest | Crowded. Also used by Bluetooth, and disturbed by microwave ovens |
| **5 GHz** | Medium | Fast | Many more channels. A good choice for most uses |
| **6 GHz** | Shortest | Fastest | The least crowded, but needs newer devices |

Lower frequencies get through walls better. Higher ones have room for more data.

### Why channels matter

On 2.4 GHz, the channels are numbered only 5 MHz apart, but a normal signal is about 20 MHz wide. That means neighbouring channels **overlap**:

![On the 2.4 GHz band, channels 1, 6 and 11 don't overlap. Channel 3 overlaps with both 1 and 6.](images/04-wifi-channels.svg)

That's why the usual advice is to use only **1, 6 or 11** on 2.4 GHz. Two networks on the **same** channel can hear each other and take turns. On partly overlapping channels, they mostly just hear noise from each other, which is often worse.

On 5 and 6 GHz, there are far more channels that don't overlap, so this is less of a problem.

## Taking turns

Before sending, a Wi-Fi device:

1. **listens** to check that the channel is quiet
2. **waits** a short random time, so that two waiting devices don't both start at once
3. **sends** its frame
4. **waits for an acknowledgment**, a short reply that says "got it"
5. if there's no reply, **waits longer and tries again**

The technical name is **CSMA/CA**, where "CA" stands for collision **avoidance**.

Wi-Fi therefore does something that Ethernet doesn't: it resends lost frames itself. Air is so much less reliable than cable that leaving it all to TCP would be too slow.

All this waiting has a price. The speed your device shows is the **link rate**, the raw speed of the radio. Actual downloads often reach only around half to two-thirds of it.

## Joining a network

```mermaid
sequenceDiagram
    participant P as Your<br/>phone
    participant A as Access<br/>point
    A->>P: Beacon: "HomeWiFi" is here
    P->>A: I'd like to join
    A->>P: OK, you're connected
    Note over P,A: Both prove they know<br/>the password, and<br/>agree on secret keys
    P->>A: Encrypted: may I have an IP address?
    A->>P: Encrypted: use 192.168.1.20
```

- An access point announces itself about ten times a second, in short messages called **beacons**.
- The password itself is **never sent** through the air. Each side proves that it knows it, and they use it to create fresh keys.
- Finally, your phone gets an IP address, using a protocol called **DHCP**. Part 3 covers this.

### Keeping it private

| Security | Use it? | Why |
|---|---|---|
| **Open** (no password) | With care | Usually nothing is encrypted by the Wi-Fi itself |
| **WEP** | Never | Can be broken in minutes |
| **WPA** (the first version) | No | Outdated |
| **WPA2** | Yes | Still good with a long, hard-to-guess password |
| **WPA3** | Best | Much harder to attack by guessing passwords |

Wi-Fi encryption only covers the trip between your device and the access point. After that, HTTPS and other encryption protect your data.

## A worked example: the slow device problem

Two devices share one channel, and each wants to send **30 megabits**. To keep it simple, we'll ignore the time spent waiting.

- A new laptop, close to the access point, sends at 300 Mbps: 30 ÷ 300 = **0.1 seconds**
- An old phone, far away, sends at 30 Mbps: 30 ÷ 30 = **1 second**

![A bar 1.1 seconds long. The laptop uses the first 0.1 seconds, and the old phone uses the remaining second.](images/04-wifi-airtime.svg)

Together they send 60 megabits in 1.1 seconds. That's about **55 Mbps** for the whole channel, even though the laptop can do 300.

The two devices sent the **same amount of data**, but the phone used ten times as much **airtime**. This is why one distant or old device can slow down everyone on the same channel, and why moving it closer, or to another band, can help everybody.

## Try it yourself

### 1. Look at your connection

```bash
# macOS (takes a few seconds)
system_profiler SPAirPortDataType

# Linux, if it uses NetworkManager
nmcli device wifi list

# Windows
netsh wlan show interfaces
```

On a Mac, you can also hold `Option` and click the Wi-Fi icon in the menu bar. Look for the channel, the band, the security type and the link rate. macOS calls the link rate "Transmit Rate".

### 2. Read your signal strength

macOS shows signal strength in **dBm**, a negative number where **closer to zero is stronger**. Linux and Windows usually show a percentage instead.

| Signal | What to expect |
|---|---|
| -50 dBm or better | Excellent |
| -51 to -67 dBm | Good enough for video calls |
| -68 to -75 dBm | Weak: browsing works, but calls may stutter |
| Below -75 dBm | Poor and unreliable |

These limits are rough. A drop of 3 dB means **half** the signal power, so -70 is half as strong as -67.

### 3. Take a walk

Check the signal and link rate next to your access point, then behind one wall, then in the furthest room. The rate drops with the signal, because your device sends more slowly to be understood.

### 4. See how crowded your channel is

The macOS and Linux commands above also list nearby networks and their channels. On Windows, use `netsh wlan show networks mode=bssid`. How many networks share your channel? If you're on 2.4 GHz, is anyone using a channel other than 1, 6 or 11?

## Common misconceptions

**"Full bars mean fast internet."**
The bars show only the signal between you and the access point. The channel could be crowded, or the line to your ISP slow.

**"5 GHz Wi-Fi and 5G are the same thing."**
**5 GHz** is a Wi-Fi radio band. **5G** is the fifth generation of mobile phone networks. They're unrelated.

**"Hiding the network name makes it secure."**
The name can still be picked up whenever a device connects. Use WPA2 or WPA3 with a strong password instead.

**"More access points always means better Wi-Fi."**
If they share a channel, they also have to take turns. Placement and channel choice matter more than the number.

## Going deeper (optional)

<details>
<summary><b>What do names like Wi-Fi 6 and 802.11ax mean?</b></summary>

<br/>

**802.11** is the family of technical standards behind Wi-Fi. The simpler numbers were added later, to make them easier to compare:

| Name | Standard | Bands |
|---|---|---|
| Wi-Fi 4 | 802.11n | 2.4 and 5 GHz |
| Wi-Fi 5 | 802.11ac | 5 GHz |
| Wi-Fi 6 | 802.11ax | 2.4 and 5 GHz |
| Wi-Fi 6E | 802.11ax | 2.4, 5 and 6 GHz |
| Wi-Fi 7 | 802.11be | 2.4, 5 and 6 GHz |

New and old devices can usually work together, using the newest features that both support.

</details>

<details>
<summary><b>Can someone who knows the Wi-Fi password read my traffic?</b></summary>

<br/>

With **WPA2** and a shared password, possibly. If they record the moment your device joins, they can work out your keys and unscramble the Wi-Fi layer. **WPA3** prevents this by creating keys in a way that the password alone can't reveal.

Either way, HTTPS still protects what you send to websites. In a café with one password on the wall, that's what you're relying on.

</details>

<details>
<summary><b>What is the hidden node problem?</b></summary>

<br/>

Listening first only works if you can hear the others. Imagine an access point in the middle of a house, with a laptop at each end. Both laptops can hear the access point, but not each other. Each thinks the channel is quiet, they send together, and the access point hears a jumble.

To avoid this, a device can first send a short "request to send". The access point answers "clear to send", which everyone can hear, so the others stay quiet.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Access point** | Provides Wi-Fi and joins it to the wired network |
| **SSID** | The name of a Wi-Fi network |
| **Band** | A range of radio frequencies: 2.4, 5 or 6 GHz |
| **Channel** | A smaller slice of a band |
| **CSMA/CA** | Listen, wait, send: how Wi-Fi devices take turns |
| **Link rate** | The raw radio speed, higher than what you really get |
| **Airtime** | How long a device occupies the channel |
| **WPA2 and WPA3** | The security standards to use |
| **dBm** | A measure of signal strength. Closer to zero is stronger |

## Summary

- Wi-Fi devices **share the air**, so only one can send at a time on a channel.
- **2.4 GHz** reaches further. **5 and 6 GHz** are faster and less crowded.
- On 2.4 GHz, stick to channels **1, 6 or 11**.
- Real speeds are well below the **link rate**, and one slow device affects everyone on the channel.
- Use **WPA3** or **WPA2** with a strong password, and rely on HTTPS as well.

## Quiz

**1. Your 2.4 GHz network is on channel 4. Why might switching to channel 1 or 6 help?**

<details>
<summary>Show answer</summary>

<br/>

Channel 4 **overlaps with both 1 and 6**, so it picks up noise from networks on either one, and disturbs them too.

</details>

**2. Which signal is stronger: -45 dBm or -70 dBm?**

<details>
<summary>Show answer</summary>

<br/>

**-45 dBm.** Closer to zero is stronger.

</details>

**3. Your laptop shows a link rate of 600 Mbps, but downloads reach only 350 Mbps. Is something broken?**

<details>
<summary>Show answer</summary>

<br/>

Probably not. The link rate is the raw radio speed. Waiting, acknowledgments and other devices use up some of the airtime, so around half to two-thirds is normal.

</details>

**4. Why does Wi-Fi resend lost frames itself, when Ethernet doesn't?**

<details>
<summary>Show answer</summary>

<br/>

Frames are lost **far more often** in the air than in a cable. Resending right away is much quicker than waiting for TCP to notice.

</details>

**5. You have a strong Wi-Fi signal, but no website will load. What does that tell you?**

<details>
<summary>Show answer</summary>

<br/>

The link to your access point is probably fine, so the problem is likely to be **further along**: your router, your ISP's line, or DNS.

</details>

---

**Previous:** [ARP](03-arp.md) · [Contents](../README.md#contents) · **Next:** [IPv4 addresses](../03-internet-layer/01-ipv4-addresses.md)
