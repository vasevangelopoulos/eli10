---
title: "Firewall memory and failure: stateless vs stateful, fail-open vs fail-closed"
description: "Stateless vs stateful firewalls and fail-open vs fail-closed explained like you're 10: the bouncer with no memory, the state table, what happens when a security device breaks, and the exam traps around each."
pubDate: 2026-12-15
number: 18
topic: firewall-modes
chapter: "Gibson & Shelley, Ch. 3"
oneLiner: "A stateless firewall is a bouncer with no memory: every visitor is a stranger. A stateful firewall keeps a clipboard of who invited whom. And when the bouncer faints, the door either swings open for everyone or slams shut on everyone."
grownLiner: "A stateless firewall judges each packet alone against IP, port and protocol rules. A stateful firewall tracks connections in a state table and lets replies back in automatically. If a security device fails, fail-open keeps traffic flowing uninspected (availability) and fail-closed blocks everything (security)."
draft: false
image: "/images/og/firewall-modes.jpg"
imageAlt: "Poster: Stateless vs stateful firewalls, who remembers the conversation? Two panels: a bald bouncer with a clipboard of IP and port rules turning away a delivery boy carrying a reply packet because he has no memory of who was talking (stateless), and a friendly bouncer checking a tablet showing an active sessions state table, letting the reply in for User 4 while blocking a hooded stranger with no established connection (stateful)."
buyerScore:
  budget: 1.5
  pain: 2
  pressure: 1.5
  owner: 1.5
  verdict: "Every firewall sold today is stateful, so the money isn’t in state tracking. It’s in what happens when the device breaks: high-availability pairs, bypass modules and a second WAF or DDoS provider. The fail-open or fail-closed choice is a business decision that security, network and operations often argue about."
  pitch: "When your firewall fails, does your business stop or does your security stop? Let’s decide that on purpose, before an outage decides it for you."
posterGrid: [1.9, 49.1, 50.9, 98.0, 16.2, 75.0, 76.3, 88.5]
panels:
  - title: "Stateless: the bouncer with no memory"
    note: "A stateless firewall checks every packet on its own against its rules. It has no idea that this packet is a reply to something you asked for."
    find: "The bouncer with no memory (stateless)"
  - title: "Stateful: the bouncer who remembers"
    note: "A stateful firewall keeps a state table of live conversations. A reply that matches one walks straight in; a stranger with no conversation is turned away."
    find: "The bouncer who remembers (stateful)"
  - title: "Stateless: rules for both directions"
    note: "Because it remembers nothing, a stateless firewall needs a rule for the way out and another for the way back in, usually a wide range of high ports."
    find: "needs a second rule for the replies"
  - title: "Stateful: the state table"
    note: "The state table lists who is talking to whom, on which ports, and whether the conversation is open. Return traffic is allowed automatically; uninvited traffic needs no extra rule to be blocked."
    find: "state table"
quiz:
  - q: "A firewall blocks the replies to web requests that users inside the network started, unless an admin adds a separate inbound rule for high ports. What kind of firewall is it?"
    options: ["Stateful firewall", "Stateless (packet-filtering) firewall", "Web application firewall", "Next-generation firewall"]
    answer: 1
    why: "A stateless firewall has no state table, so it can’t recognise a reply. It needs explicit rules for the return traffic."
  - q: "A hospital’s inline intrusion prevention system crashes. The hospital decided that patient systems must stay reachable even if inspection stops. Which failure mode did it choose?"
    options: ["Fail-closed", "Fail-open", "Implicit deny", "Stateful failover"]
    answer: 1
    why: "Fail-open keeps traffic flowing, uninspected, when the device fails. It puts availability first and accepts zero protection until it’s fixed."
  - q: "A bank sets its firewall so that if the firewall fails, no traffic passes until it’s repaired. What is the main downside?"
    options: ["Attackers can enter unchecked", "Legitimate users and business traffic are blocked", "The state table is erased", "Packets are inspected twice"]
    answer: 1
    why: "Fail-closed protects the assets but stops the business: nobody gets through, including the people who should."
flashcards:
  - q: "Stateless vs stateful firewall?"
    a: "Stateless judges each packet alone using IP, port and protocol. Stateful tracks connections in a state table, so replies get in automatically and uninvited traffic is dropped."
  - q: "What is a state table?"
    a: "The stateful firewall’s live list of active conversations: source and destination addresses, ports, protocol and connection status."
  - q: "Fail-open vs fail-closed?"
    a: "Fail-open: if the device breaks, traffic flows uninspected (availability first). Fail-closed: if it breaks, all traffic stops (security first)."
  - q: "Which failure mode do security devices normally use?"
    a: "Fail-closed. Failing open needs a deliberate, documented decision that availability matters more than inspection for that link."
  - q: "Layer 4 vs Layer 7 firewall?"
    a: "Layer 4 reads the outside of the envelope: addresses, ports and session state. Layer 7 opens it and reads the application data (NGFWs and WAFs)."
---

![Poster: Stateless vs stateful firewalls, who remembers the conversation? Two panels: a bald bouncer with a clipboard of IP and port rules turning away a delivery boy carrying a reply packet because he has no memory of who was talking (stateless), and a friendly bouncer checking a tablet showing an active sessions state table, letting the reply in for User 4 while blocking a hooded stranger with no established connection (stateful).](./images/firewall-modes-poster.jpg)

<p class="caption">Tap any part of the poster to explore it.</p>

This lesson goes deeper into two ideas from the [firewalls lesson](/lessons/firewalls/): what a firewall remembers, and what it does when it breaks.

## Stateless vs stateful: who remembers the conversation?

<div class="layer layer-kid">
<p class="layer-name">Like you’re 10</p>

### The bouncer with no memory (stateless)

Imagine a club door with a bouncer holding a list: “Only people with these names and these ticket numbers get in.” You pop outside and order a pizza. Ten minutes later the delivery boy turns up with **your** pizza. The bouncer checks his list. The delivery boy isn’t on it. “Never seen you. Go away.” He has no memory of you ordering anything. Every single person is a stranger to him.

To fix it, you’d have to add a rule: “Let in anyone carrying a pizza box.” Now any stranger with a pizza box walks straight in.

### The bouncer who remembers (stateful)

The second bouncer has a **clipboard**. When you go out to order the pizza, he writes it down: “Kid at table 4 ordered from Tony’s Pizza.” When the delivery boy arrives, he checks the clipboard. “Ah yes, table 4, come in!” A different stranger turns up claiming to have a delivery? Nothing on the clipboard. Turned away. No extra rules needed.

</div>

<div class="layer layer-grown">
<p class="layer-name">Grown-up version</p>

- **Stateless firewall (packet filtering):** judges each packet completely on its own, using header fields only: source and destination IP, port and protocol. It keeps no record of earlier packets, so it can’t tell a reply from a brand-new connection. It **needs a second rule for the replies**: if users browse out on TCP 443, you must also allow inbound traffic from port 443 back to the high, temporary ports their computers picked (1024–65535). That wide-open inbound range is exactly what attackers like.
- **Stateful firewall (stateful inspection):** keeps a **state table** of active connections: who started the conversation, the addresses and ports on both ends, the protocol and the connection’s status (for TCP, whether the handshake finished). Return traffic that matches an entry is allowed automatically. Packets that belong to no conversation, like an unsolicited “reply”, are dropped. Rules get simpler and safer.
- **Both work at Layer 4:** they read addresses, ports and session state, not the content. A stateful firewall still can’t see malware inside an allowed connection.
- **Cost of remembering:** the state table uses memory. Flood it with fake half-open connections (a SYN flood) and a stateful firewall can run out of room, which is one reason DDoS protection sits in front of it.

| | Stateless | Stateful |
|---|---|---|
| Looks at | Each packet on its own | Each packet plus the conversation it belongs to |
| Memory | None | State table of active connections |
| Return traffic | Needs its own rule | Allowed automatically |
| Speed | Very fast, cheap | Slightly more work per packet |
| Where you see it | Router ACLs, cloud network ACLs | Almost every modern firewall |

**Where you’ll meet this in real life:** in AWS, **network ACLs are stateless** (you must allow the return ports yourself) and **security groups are stateful** (replies are allowed automatically). Router [access control lists](/lessons/routers-acls/) are usually stateless too.

</div>

## Fail-open vs fail-closed: what happens when security breaks?

![Diagram: Fail-open vs fail-closed, what happens when security breaks. Left: a power failure leaves the security gates open so employees can leave safely, but a burglar walks in too (fail-open, prioritises availability; con: zero security while broken; use cases: fire exits, emergency exits, shopping turnstiles). Right: a power failure slams a vault gate shut, locking out a worker with a coffee and a briefcase while the guard says nobody gets in until it's fixed (fail-closed, prioritises security; con: business stops and legitimate users are locked out; use cases: bank vaults, military gates, classified server rooms).](./images/firewall-modes-fail.jpg)

<div class="layer layer-kid">
<p class="layer-name">Like you’re 10: when the gate breaks</p>

The power goes out in a big building and the electric gates stop working. The builders had to decide in advance what the gates do when that happens.

**Fail-open:** the gates swing open. Everyone can get out safely, and nobody gets stuck in a queue. But the burglar waiting outside strolls in too, because there’s no guard on the gate any more.

**Fail-closed:** the gates slam shut and lock. The treasure in the vault is safe. But the people who work there are stuck outside with their coffee, and nothing gets done until someone fixes the power.

Neither is “right.” A fire exit should open. A bank vault should lock. You pick based on what hurts more: people getting stuck, or the treasure going missing.

</div>

<div class="layer layer-grown">
<p class="layer-name">Grown-up version: failure modes</p>

- **Fail-open** prioritises **availability**. If the device loses power, crashes or overloads, traffic keeps flowing, but **uninspected**. Some hardware firewalls and intrusion prevention systems have dedicated bypass ports (“fail-to-wire”) that physically connect the cable straight through when the box dies.
- **Fail-closed** prioritises **confidentiality and integrity**. If the device fails, all traffic stops. Nothing bad gets in, but nothing good gets through either, so the business stops until it’s fixed.
- **Security devices normally fail closed.** US government firewall standards require it and treat failing open as an exception that needs a formal risk acceptance.
- **Failure modes only matter for inline devices.** A device sitting **inline** (traffic must pass through it, like a firewall or IPS) can stop traffic when it breaks. A **tap or monitor** device (like an IDS watching a copy of the traffic) can’t, so its failure only means you lose visibility.
- **The way out of the trade-off is redundancy:** a high-availability pair of firewalls, so one fails over to the other, and you never have to choose between open and closed.

**The exam traps:**

- **Fail-open = availability, fail-closed = security.** If the question stresses keeping a service running, or human safety, the answer is fail-open. If it stresses protecting data or assets, it’s fail-closed.
- **Physical security uses different words for the same idea:** a door that **unlocks** when power fails (fire exits) is **fail-safe**; one that **stays locked** (server rooms, vaults) is **fail-secure**. Don’t mix the two sets up.
- **Fail-open is not “implicit allow.”** Implicit deny is a rule about traffic that matches nothing in a working firewall. Failure modes are about what happens when the firewall isn’t working.

</div>

## Quick recap: the other firewall types in this block

- **Host-based vs network-based:** a host-based firewall protects one device (like Windows Defender Firewall on your laptop). A network-based firewall sits at the border between the internet and your internal network and protects everyone behind it.
- **Layer 4 vs Layer 7:** Layer 4 firewalls (stateless and stateful) read only the outside of the envelope: addresses, ports and session state. Layer 7 firewalls open the envelope and read the application data.
- **WAF (web application firewall):** a specialised Layer 7 firewall, usually placed in the [screened subnet](/lessons/screened-subnet/) in front of web servers, that blocks web attacks like SQL injection and cross-site scripting.
- **NGFW (next-generation firewall):** a Layer 7 firewall that uses deep packet inspection to recognise specific applications, so it can block Facebook Messenger while still allowing normal web browsing.

The [firewalls lesson](/lessons/firewalls/) covers these four in full.

## A real-world example

Cloudflare sits in front of millions of websites as a reverse proxy, CDN and WAF, so its outages show both failure modes at internet scale.

On **2 July 2019**, Cloudflare pushed a new WAF rule worldwide in one go. Its badly written regular expression sent CPUs to 100% on every server handling web traffic. Visitors to Cloudflare-protected sites got “502 Bad Gateway” errors for about half an hour, and at its worst traffic dropped by 82%. The security layer broke, and the business behind it stopped: the cost of a control that fails closed.

On **18 November 2025**, an intermittent Cloudflare outage (not an attack: a configuration file used by its bot management system doubled in size) knocked sites offline again. This time some customers moved their domains away from Cloudflare so their sites stayed reachable. That’s choosing to fail open: the sites stayed up, but without the WAF in front. Security researchers warned that some of those sites relied on Cloudflare to stop SQL injection, that attackers may have noticed the protection was gone, and that customers should review their logs for the gap.

The lesson: decide your failure mode on purpose, before an outage. And if neither answer is acceptable, pay for redundancy.

<div class="layer layer-buyer">
<p class="layer-name">Why a buyer cares</p>

- **The risk it reduces:** two kinds of disaster. A security device that fails closed can take the whole business offline. One that fails open can leave it unprotected exactly when attackers are watching. Both happen, and both end up in front of the board.
- **Pressure:** regulators now care about **resilience**, not just protection. UK and EU financial services rules (the EU’s Digital Operational Resilience Act and the UK’s operational resilience regime) expect firms to keep important services running through disruption, including failures at critical third parties like security providers. Government standards still require firewalls to fail closed.
- **Who owns it at a company:** the network team runs the firewalls, security sets the policy, and operations or the business owns uptime. The fail-open or fail-closed decision sits between them, which is why it’s often never formally made.
- **What gets bought:** **high-availability firewall pairs** (doubling the hardware and licences), **bypass modules** for inline IPS, **redundant or multi-vendor WAF and DDoS protection** (Cloudflare, Akamai, AWS, F5, Imperva), and resilience testing. Stateful inspection itself is standard in every firewall, so nobody buys it on its own.
- **A good discovery question:** *“If your main firewall or your WAF provider went down tomorrow at 9am, does traffic stop or does protection stop, and who made that call?”*

</div>

## The one thing to remember

A stateless firewall judges every packet as a stranger; a stateful one remembers the conversation. When a security device breaks, fail-open keeps the business running unprotected, fail-closed keeps it protected but stopped, and only redundancy avoids choosing.
