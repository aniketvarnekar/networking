# Module 08 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Wireless Link Characteristics** — attenuation, interference, multipath propagation, and the hidden terminal problem
- [x] **Wi-Fi (802.11)** — access points, association, and CSMA/CA's collision-avoidance answer to Module 07's collision-detection approach
- [x] **Cellular Networks: 4G and 5G** — cells, base stations, licensed spectrum, and what's actually changed across generations
- [x] **Mobility Management** — why a moving device is a genuinely new problem, the home-reference-point approach, and handoff

## Practical Connections

- **"Why is my Wi-Fi worse in a crowded apartment building"** is now directly explainable through Topic 1's interference (many uncoordinated networks sharing unlicensed spectrum) rather than a vague complaint.
- **Choosing between Wi-Fi and cellular data for an application** with specific reliability needs is a direct, practical application of Topic 3's licensed-vs-unlicensed spectrum trade-off.
- **A dropped call or stalled video while driving/walking** is now a specific, diagnosable phenomenon (Topic 4's handoff) rather than an unexplainable glitch.
- **IoT and real-time application design decisions** referencing "5G" (Topic 3) can now be evaluated against its actual, specific design goals (low latency, massive device density) rather than a vague "faster" marketing claim.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| Attenuation vs. interference vs. multipath | Three physically distinct causes of wireless signal degradation — distance-based weakening, unwanted external signals, and self-interference from reflected copies of the same signal |
| CSMA/CD (Module 07) vs. CSMA/CA | CD relies on detecting a collision while transmitting (works over wires); CA focuses on avoiding collisions in the first place (needed because wireless collision detection is unreliable) |
| Wi-Fi's unlicensed spectrum vs. cellular's licensed spectrum | Unlicensed: free, shared, uncoordinated, more interference-prone; licensed: paid, exclusive, carrier-controlled, more interference-protected |
| A device relocating vs. a network failure (Module 06) | Relocation is normal, expected behavior the network must actively support; failure is an abnormal condition the control plane detects and routes around |

## What's Next

Modules 01–08 have covered how data physically and logically moves across the Internet, from the application layer down to a single wireless hop — but almost nothing so far has addressed whether that data is protected from being read, altered, or spoofed by someone who shouldn't have access to it. **Module 09 — Network Security** closes that gap: the cryptographic principles underlying all secure communication, how integrity and authentication are verified, how HTTPS/TLS actually secures the web traffic from Module 02, and how firewalls and intrusion detection protect a network's boundary.

Type **"Continue"** when you're ready for Module 09.
