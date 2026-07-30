# Mock Interview Walkthrough

## How to Use This Topic

This topic is a worked, transcript-style example of a networking interview question being answered well — including a moment of genuine hesitation and a graceful recovery. Read it once for content, then read it again purely for *structure*: notice how the answer is organized, where it pauses to check in, and how it recovers when it hits a gap, since these delivery habits matter as much as raw knowledge in a real interview.

---

## The Question

**Interviewer:** "Can you explain what happens, at a network level, when two computers establish a TCP connection and start exchanging data?"

## The Answer (Transcript)

**Candidate:** "Sure — I'll walk through it in the order it actually happens, and flag the main things going on at each step.

First, there's connection setup. TCP uses what's called a three-way handshake. The client sends a segment with the SYN flag set, and it picks its own initial sequence number — call it `x`. The server responds with a segment that has both SYN and ACK set: SYN because the server is also proposing its own initial sequence number, `y`, and ACK because it's acknowledging the client's sequence number by setting the acknowledgment field to `x+1`. Then the client sends a final ACK, acknowledging `y+1`. At that point both sides have exchanged and confirmed each other's starting sequence numbers, and the connection is considered established.

A natural follow-up here is *why three steps and not two* — the reason is that with only two, the server would never get confirmation that the client actually received and acknowledged its own initial sequence number. The third step closes that gap.

Once the connection's open, data exchange begins. TCP treats the data as a continuous stream of bytes, not discrete messages — so the sequence number on a given segment is actually the byte-stream position of its first byte, not a count of how many segments have been sent. The receiver sends back acknowledgments that are cumulative — an ACK for byte 1500 means everything up through byte 1499 has been received correctly.

There are two separate mechanisms managing how much data can be in flight at once. Flow control uses the receive window, which the receiver advertises based on how much buffer space it currently has available — this protects the receiver specifically, from being overwhelmed by a sender that's faster than the receiving application can actually consume data. Separately, there's congestion control, which is about protecting the *network*, not the receiver — TCP doesn't get any explicit signal from routers that congestion is happening, so it infers it from packet loss, and adjusts its own sending rate using a congestion window that starts small and grows —"

**Interviewer:** "Can you go into a bit more detail on exactly how that growth works?"

**Candidate:** "Yeah — so there are two phases. Right at the start, it's in slow start, where the congestion window roughly doubles every round-trip time — so it's actually growing quite aggressively at first, despite the name. That continues until either a loss is detected, or the window hits a threshold. After that, it switches to congestion avoidance, where growth becomes linear instead — just a small, fixed increase per round-trip time, since at that point the sender has some sense it's operating close to the network's actual capacity and wants to probe more cautiously.

And then when loss does happen, the window gets cut sharply — commonly halved — rather than reduced gradually. That combination — linear growth, sharp cut on loss — is called AIMD, additive increase multiplicative decrease, and it produces that characteristic sawtooth pattern if you graph throughput over time.

Actually, let me back up for a second — I want to make sure I answer the mechanism for *how* loss is actually detected, since I glossed over it. There are two ways: either a timer expires with no ACK received in time, which is the more conservative, slower path; or — and this is the faster one — the sender gets three duplicate ACKs in a row for the same byte number, which tells it a later segment arrived out of order because an earlier one is apparently missing, and it retransmits immediately without waiting for the timer. That's called fast retransmit.

So to summarize the full picture: handshake to establish the connection and exchange initial sequence numbers, then data exchange using byte-based sequence numbers and cumulative ACKs, with flow control protecting the receiver via the advertised window, and congestion control protecting the network via the congestion window's slow-start/congestion-avoidance/AIMD behavior, using either timeout or fast retransmit to actually detect loss."

## What This Answer Does Well

- **States the structure up front** ("I'll walk through it in the order it actually happens") — this gives the interviewer a map before the details start, and makes it easy for them to follow or interrupt at a specific point.
- **Proactively answers a likely follow-up** (the "why three steps" question) without being asked — a strong signal of genuine understanding, not memorized recall, exactly the "explain the why" habit this course was built around.
- **Recovers gracefully mid-answer** ("Actually, let me back up for a second") rather than plowing ahead and leaving a real gap unaddressed, or, worse, pretending the gap doesn't exist. Noticing your own omission and correcting it live reads as *more* competent than never having had the gap at all — it demonstrates you know what a complete answer requires.
- **Closes with a compact summary** — useful both for the interviewer's note-taking and as a signal that the candidate has an organized mental model, not just a pile of disconnected facts.

## What Would Have Made It Weaker

- Listing facts (SYN, ACK, sequence numbers, congestion window) without ever explaining *why* each piece exists — this is precisely the "syntax over reasoning" trap this course's README explicitly built its whole teaching philosophy around avoiding.
- Never proactively connecting flow control and congestion control back to *what each one protects* — this is one of the single most commonly probed distinctions (Module 03, Topics 6–7; Module 10, Topic 1, Rank 10), and glossing over it invites a pointed follow-up that a candidate ideally wants to have already pre-empted.
- Treating the interviewer's follow-up as a sign of failure rather than a normal, expected part of a technical conversation — a good candidate treats "can you go into more detail" as an invitation, not a correction.

## A General Principle for Interview Delivery

Notice that the strongest moments in this transcript are exactly the moments that mirror this course's own recurring structure: state the mechanism, then explain the problem it solves, then (when relevant) note the trade-off it makes. If you've internalized that habit from reading Modules 01–09 — rather than just memorizing individual facts from each — it will show up naturally in exactly this way under real interview conditions, without needing to consciously perform it.
