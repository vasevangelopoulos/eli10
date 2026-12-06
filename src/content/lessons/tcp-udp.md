---
title: "TCP vs UDP: how data gets sent"
description: "TCP and UDP explained like you're 10: the three-way handshake, guaranteed vs best-effort delivery, the ports to know for the exam, and how attackers abuse both with SYN floods and UDP amplification."
pubDate: 2026-12-06
number: 16
topic: tcp-udp
chapter: "Gibson & Shelley, Ch. 3"
oneLiner: "TCP is a courier who rings the bell first, numbers every box and waits for your signature. UDP is a kid on a skateboard throwing boxes over the fence without stopping. One is careful, the other is fast."
grownLiner: "TCP is connection-oriented: a three-way handshake (SYN, SYN-ACK, ACK), then numbered, acknowledged and re-sent data. UDP is connectionless best-effort delivery: no handshake, no acknowledgements, much less overhead. Attackers abuse TCP with SYN floods and UDP with spoofed amplification attacks."
draft: false
image: "/images/og/tcp-udp.jpg"
imageAlt: "Poster: TCP vs UDP, how data gets sent. TCP side: two computers doing the three-way handshake (SYN, SYN-ACK, ACK), then a courier delivering numbered boxes, getting a signature and re-sending missing box number 2. Best for web, email and file transfer. UDP side: a skateboarder throwing data boxes at a house without stopping, some falling into a drain as lost data. Best for video streaming, online gaming, voice calls and DNS."
buyerScore:
  budget: 1.5
  pain: 1.5
  pressure: 1
  owner: 1
  verdict: "Nobody buys TCP or UDP. What gets bought is protection from attacks that abuse them, mainly DDoS mitigation, and that budget sits with whoever loses money when the website goes down."
  pitch: "Every online business runs on TCP and UDP. The money is in stopping attackers from turning them into weapons."
posterGrid: [2.8, 48.0, 52.1, 97.2, 24.0, 49.8, 50.3, 82.5]
panels:
  - title: "TCP: the three-way handshake"
    note: "Before any data moves, the two sides agree to connect: SYN (“want to talk?”), SYN-ACK (“yes, you?”), ACK (“yes, sending now”)."
    find: "The three-way handshake"
  - title: "UDP: no handshake"
    note: "UDP skips the introductions and just starts sending. That makes it fast, and it also means nobody checks who really sent it."
    find: "None: it just starts sending"
  - title: "TCP: guaranteed and acknowledged"
    note: "Every piece of data is numbered and acknowledged. If number 2 goes missing, the receiver says so and it gets re-sent, in the right order."
    find: "missing ones are re-sent"
  - title: "UDP: fire and forget"
    note: "No acknowledgements and no re-sending. A lost packet stays lost, which is fine for a video call where a late sound is worse than a missing one."
    find: "Best effort: nothing is acknowledged"
quiz:
  - q: "In what order does the TCP three-way handshake happen?"
    options: ["ACK, SYN, SYN-ACK", "SYN, SYN-ACK, ACK", "SYN, ACK, FIN", "HELLO, OK, GO"]
    answer: 1
    why: "The client sends SYN, the server answers SYN-ACK, and the client confirms with ACK. Only then does data flow."
  - q: "Why is UDP a good fit for voice calls and online games?"
    options: ["It encrypts everything", "It guarantees every packet arrives", "It’s fast and doesn’t wait to re-send lost packets, so audio and movement stay live", "It only works on port 443"]
    answer: 2
    why: "For real-time traffic, a late packet is useless. UDP skips the waiting and re-sending, so it keeps up with the conversation."
  - q: "An attacker sends thousands of SYN packets and never answers the server’s SYN-ACKs. What is this?"
    options: ["UDP amplification", "A SYN flood", "DNS poisoning", "A broadcast storm"]
    answer: 1
    why: "A SYN flood leaves the server holding thousands of half-open connections until it runs out of room for real users."
flashcards:
  - q: "TCP vs UDP in one line each?"
    a: "TCP: connection-oriented, reliable, ordered, slower. UDP: connectionless, best effort, unordered, faster."
  - q: "What are the three steps of the TCP handshake?"
    a: "SYN (client asks to connect), SYN-ACK (server agrees and asks back), ACK (client confirms). Then data flows."
  - q: "Does TCP’s reliability make it secure?"
    a: "No. TCP guarantees delivery, not privacy. Plain TCP can be read by anyone on the path. Encryption comes from TLS, SSH or a VPN on top."
  - q: "Which common services use UDP?"
    a: "DNS lookups (53), DHCP (67/68), NTP (123), SNMP (161) and real-time traffic like voice calls, online games and live video."
  - q: "How does UDP amplification work?"
    a: "UDP has no handshake, so an attacker can fake the victim’s address. They send small requests to servers that send big answers, and all the answers flood the victim."
---

![Poster: TCP vs UDP, how data gets sent. TCP side: two computers doing the three-way handshake (SYN, SYN-ACK, ACK), then a courier delivering numbered boxes, getting a signature and re-sending missing box number 2. Best for web, email and file transfer. UDP side: a skateboarder throwing data boxes at a house without stopping, some falling into a drain as lost data. Best for video streaming, online gaming, voice calls and DNS.](./images/tcp-udp-poster.jpg)

<p class="caption">Tap any panel to explore it.</p>

<div class="layer layer-kid">
<p class="layer-name">Like you’re 10</p>

There are two ways to get a pile of boxes to your friend’s house.

**TCP is the careful courier.** First he rings the bell: “Hi, can I deliver?” Your friend says “Yes! Ready?” and he says “Ready, here they come.” Every box has a number on it, and your friend signs for each one. If box number 2 never turns up, your friend says “I didn’t get number 2!” and the courier brings it again. Slow, but every box arrives, in the right order.

**UDP is a kid on a skateboard.** He doesn’t ring the bell. He just whizzes past, throwing boxes over the fence, and never stops. Super fast! But if a box lands in a drain, it’s gone, and nobody goes back for it.

**Which one do you want?** For your homework, you want the courier: a missing page ruins it. For a live football commentary on a walkie-talkie, you want the skateboarder: if you miss one word, you don’t want it repeated five seconds late while the game moves on.

</div>

<div class="layer layer-grown">
<p class="layer-name">Grown-up version</p>

**TCP (Transmission Control Protocol)** and **UDP (User Datagram Protocol)** both carry data between applications, on top of IP. They differ in how much they care whether it arrives.

| | TCP | UDP |
|---|---|---|
| Setting up | Three-way handshake first | None: it just starts sending |
| Delivery | Numbered and acknowledged, and missing ones are re-sent | Best effort: nothing is acknowledged or re-sent |
| Order | Rebuilt in the right order | As it arrives |
| Overhead | More (20+ byte header) | Less (8-byte header) |
| Typical uses | Web, email, file transfer, SSH | DNS, DHCP, NTP, calls, games |

### The three-way handshake

1. **SYN:** the client asks to connect (“synchronise”).
2. **SYN-ACK:** the server agrees and asks back.
3. **ACK:** the client confirms. Now data can flow.

A connection ends with a **FIN** exchange when both sides are done, or with a **RST** (reset) when one side cuts it off.

### Ports to know for the exam

A **port** number tells the receiving computer which application the data is for. TCP and UDP each have their own set of 65,535 ports.

| Service | Protocol and port |
|---|---|
| HTTP / HTTPS | TCP 80 / TCP 443 |
| SSH | TCP 22 |
| SMTP (sending email) | TCP 25 |
| FTP | TCP 20 and 21 |
| DNS | UDP 53 (TCP 53 for zone transfers and large answers) |
| DHCP | UDP 67 and 68 |
| NTP | UDP 123 |
| SNMP | UDP 161 |

### Three things the poster simplifies

- **Reliable is not the same as secure.** TCP guarantees the data *arrives*, not that it’s *private*. Anyone on the path can read plain TCP. Encryption comes from TLS (HTTPS), SSH or a VPN on top.
- **UDP isn’t completely blind.** It carries a small checksum, so the receiver can throw away a damaged packet. It just never asks for it again.
- **Not all streaming is UDP.** On-demand video often travels over TCP, or over QUIC, a newer protocol that runs on UDP. Classic UDP territory is *real-time* traffic: calls, games and live broadcasts.

### How attackers abuse them

- **SYN flood (TCP):** the attacker sends a huge number of SYNs and never sends the final ACK. The server keeps each half-open connection waiting until it runs out of room for real users. Decades on, Cloudflare still reports it as the most common network-layer DDoS attack. Defences include **SYN cookies** and DDoS protection.
- **UDP reflection and amplification:** UDP has no handshake, so the sender’s address can be faked. The attacker sends small requests to servers such as DNS or NTP, using the **victim’s address** as the sender. The servers send much bigger answers, all to the victim.
- **Port scanning:** attackers send SYNs to many ports to see which ones answer. An answer reveals a running service to target.
- **Firewalls see them differently.** A [stateful firewall](/lessons/firewalls/) can follow a TCP connection from handshake to FIN. UDP has no connection, so the firewall has to guess with timers.

</div>

## A real-world example

On 28 February 2018, GitHub was hit by what was then the largest DDoS attack ever recorded: **1.35 terabits per second**. The attackers used **memcached**, a caching tool that some companies had left open to the internet on UDP. They sent tiny requests with GitHub’s address faked as the sender, and each one triggered a reply up to tens of thousands of times bigger. GitHub was down for about five minutes before its DDoS provider, Akamai, took over its traffic and scrubbed out the flood within roughly ten minutes.

<div class="layer layer-buyer">
<p class="layer-name">Why a buyer cares</p>

- **The risk it reduces:** downtime. SYN floods and UDP amplification are among the oldest and cheapest ways to knock a website offline, and DDoS attacks are often rented by the hour.
- **Pressure:** for banks and insurers in the EU, **DORA** requires them to prove they can stay up through disruption, DDoS included. For everyone else it’s the cost of being offline. Cloudflare’s DDoS reports regularly list **gaming and gambling** among the most-attacked industries, and victims who know who attacked them most often name a competitor.
- **Who owns it at a company:** the network or infrastructure team, with the security operations team. At online-first businesses like betting, gaming and e-commerce, the CTO cares most, because downtime is lost revenue by the minute.
- **What gets bought:** **DDoS protection** from Cloudflare, Akamai, NETSCOUT (Arbor), Radware, F5 or AWS Shield, either always-on or switched on when an attack starts.
- **A good discovery question:** *“If your site went down for an hour during your busiest event of the year, what would that cost, and who would get the first call?”*

</div>

## The one thing to remember

TCP shakes hands, numbers everything and re-sends what’s lost: reliable but slower. UDP just throws it: fast but best effort. Reliable doesn’t mean secure, and attackers abuse both.
