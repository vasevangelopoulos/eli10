---
title: "File transfer: FTP, SCP, SFTP and FTPS"
description: "FTP, SCP, SFTP and FTPS explained like you're 10: why plain FTP leaks your password, which ones ride on SSH and which on TLS, the ports for the exam, and the SFTP vs FTPS trap."
pubDate: 2026-12-06
number: 17
topic: file-transfer
chapter: "Gibson & Shelley, Ch. 3"
oneLiner: "FTP carries your files in an open box past a spy with binoculars. SCP and SFTP push them through a locked SSH tunnel. FTPS gives the old FTP postman a locked briefcase. Same job, very different safety."
grownLiner: "FTP (TCP 20/21) sends files and passwords in plain text. SCP and SFTP run inside SSH on TCP 22: SCP just copies, SFTP manages files fully. FTPS is FTP wrapped in TLS (TCP 989/990, or 21 with explicit TLS). SFTP and FTPS are different protocols."
draft: false
image: "/images/og/file-transfer.jpg"
imageAlt: "Poster: File transfer protocols, FTP, SCP, SFTP and FTPS. Four panels: a postman carrying an open box of data past a spy with binoculars (FTP, unencrypted); the postman pushing a locked SSH safe through a glass tube between two computers (SCP, encrypted with SSH); the postman walking through an armoured SSH tunnel with files and a clipboard (SFTP, encrypted with SSH); and the postman carrying a locked briefcase next to a padlock shield and a certificate badge (FTPS, encrypted with TLS)."
buyerScore:
  budget: 1.5
  pain: 2
  pressure: 2
  owner: 1
  verdict: "The protocols are free; the spend is on managed file transfer platforms for exchanging sensitive files with partners. After MOVEit, the pain is real and regulators care, but ownership is often split between IT, security and the business teams that send the files."
  pitch: "Every payroll file, invoice batch and patient record you swap with a partner is a breach waiting to happen unless the transfer is encrypted, controlled and logged."
posterGrid: [1.6, 49.6, 51.1, 99.2, 12.7, 54.4, 56.9, 98.8]
panels:
  - title: "FTP: unencrypted"
    note: "Plain FTP sends files, usernames and passwords as readable text. Anyone watching the network can copy them."
    find: "FTP (File Transfer Protocol)"
  - title: "SCP: encrypted with SSH"
    note: "Secure Copy pushes files through an SSH connection on port 22. Simple and fast, but it only copies."
    find: "SCP (Secure Copy)"
  - title: "SFTP: encrypted with SSH"
    note: "SFTP also runs inside SSH on port 22, but it’s a full file manager: list, rename, delete, resume. Despite the name, it isn’t FTP."
    find: "SFTP (SSH File Transfer Protocol)"
  - title: "FTPS: encrypted with TLS"
    note: "FTPS is the original FTP with TLS encryption and certificates added, the same protection that puts the padlock on HTTPS websites."
    find: "FTPS (FTP Secure)"
quiz:
  - q: "A company must stop sending files with FTP because passwords travel in plain text. It wants to use the SSH server it already runs on port 22. What should it use?"
    options: ["FTPS", "SFTP", "TFTP", "Telnet"]
    answer: 1
    why: "SFTP runs inside SSH on TCP 22. FTPS also encrypts, but it uses TLS and its own ports, not SSH."
  - q: "Which statement about SFTP and FTPS is true?"
    options: ["They are the same protocol with two names", "SFTP uses SSH; FTPS is FTP with TLS", "SFTP uses TLS; FTPS uses SSH", "Neither is encrypted"]
    answer: 1
    why: "The names are similar, but SFTP is an SSH-based protocol and FTPS is classic FTP wrapped in TLS."
  - q: "Which ports would you expect for implicit FTPS?"
    options: ["TCP 20 and 21", "TCP 22", "TCP 989 and 990", "UDP 69"]
    answer: 2
    why: "Implicit FTPS uses TCP 990 for control and 989 for data. Explicit FTPS starts on 21 and switches to TLS."
flashcards:
  - q: "Which file transfer protocols use SSH, and which use TLS?"
    a: "SSH (TCP 22): SCP and SFTP. TLS: FTPS (TCP 989/990, or 21 with explicit TLS). Plain FTP (TCP 20/21) uses nothing."
  - q: "SCP vs SFTP?"
    a: "Both run over SSH on port 22. SCP just copies files. SFTP is a full file manager: list folders, rename, delete and resume interrupted transfers."
  - q: "Is SFTP just FTP with encryption?"
    a: "No. SFTP is a separate protocol that runs inside SSH. FTP with encryption is FTPS."
  - q: "What’s wrong with plain FTP?"
    a: "Everything, including the username and password, crosses the network as readable text, so anyone capturing traffic can steal both the files and the login."
  - q: "What is TFTP?"
    a: "Trivial FTP: a stripped-down version on UDP 69 with no login and no encryption. Used to load configs onto network devices, and should never face the internet."
---

![Poster: File transfer protocols, FTP, SCP, SFTP and FTPS. Four panels: a postman carrying an open box of data past a spy with binoculars (FTP, unencrypted); the postman pushing a locked SSH safe through a glass tube between two computers (SCP, encrypted with SSH); the postman walking through an armoured SSH tunnel with files and a clipboard (SFTP, encrypted with SSH); and the postman carrying a locked briefcase next to a padlock shield and a certificate badge (FTPS, encrypted with TLS).](./images/file-transfer-poster.jpg)

<p class="caption">Tap any panel to explore it.</p>

<div class="layer layer-kid">
<p class="layer-name">Like you’re 10</p>

You need to get a stack of secret drawings to your friend across town. You hire a postman. There are four ways he can carry them.

**FTP is the open box.** He runs down the street holding the drawings in a see-through box. A spy hiding in the bushes reads every page through his binoculars, and even copies down the password you whispered to the postman.

**SCP is the locked safe in a secret tube.** He puts the drawings in a locked safe and slides it through a glass tube straight to your friend. Quick and simple, but that’s all he does: deliver.

**SFTP is the armoured tunnel.** Same lock and the same secret tunnel, but now the postman has a clipboard. Inside the tunnel he can deliver, pick things up, check what’s already there, rename folders and tidy up.

**FTPS is the old postman with a briefcase and a badge.** It’s the same postman from the open-box days, but now he carries a locked briefcase and shows an official badge proving he’s the real postman.

**Careful:** SFTP and FTPS sound like twins, but they aren’t even cousins. One uses the secret tunnel, the other uses the briefcase.

</div>

<div class="layer layer-grown">
<p class="layer-name">Grown-up version</p>

| Protocol | Encrypted by | Port |
|---|---|---|
| FTP | Nothing | TCP 20 and 21 |
| SCP | SSH | TCP 22 |
| SFTP | SSH | TCP 22 |
| FTPS | TLS | TCP 989 and 990, or 21 |

- **FTP (File Transfer Protocol)** is the original, from the early 1970s. It uses one connection for commands (TCP 21) and another for the data (TCP 20 in active mode, or a random high port in passive mode). It sends **everything in plain text**, including the username and password, so anyone capturing traffic can steal both.
- **SCP (Secure Copy)** copies files over an [SSH](/lessons/remote-access/) connection on TCP 22. Encrypted and simple, but it only copies: no folder listings, no resuming. Modern OpenSSH versions actually run the `scp` command over SFTP behind the scenes.
- **SFTP (SSH File Transfer Protocol)** also runs inside SSH on TCP 22, but it’s a full file manager: upload, download, list folders, rename, delete and resume interrupted transfers. One port makes it easy to allow through a firewall.
- **FTPS (FTP Secure)** is classic FTP with **TLS** added, the same encryption and certificates behind HTTPS. **Implicit** FTPS uses TCP 990 for control and 989 for data. **Explicit** FTPS starts on TCP 21 and switches to TLS with an `AUTH TLS` command. Because it still uses separate data connections, it’s harder to get through firewalls than SFTP.

**The exam traps:**

- **SFTP is not “FTP with encryption.”** It’s a separate protocol built on SSH. FTP with encryption is **FTPS**.
- **If the question mentions SSH or port 22,** the answer is SCP or SFTP. If it mentions **TLS, SSL or certificates,** it’s FTPS.
- **TFTP (Trivial FTP)** is a stripped-down version on **UDP 69** with no login and no encryption. It’s used to load configurations onto routers and phones, and should never be reachable from the internet.
- **Replacing FTP:** the secure-protocol answer is SFTP or FTPS. Never Telnet, never TFTP.

</div>

## A real-world example

In May 2023, the Cl0p ransomware gang exploited a previously unknown flaw in **MOVEit Transfer**, a popular managed file transfer product from Progress Software. They didn’t break the encryption. They used a SQL injection bug in the web application to walk off with the files sitting on the servers. One victim was **Zellis**, a UK payroll provider, and through it the staff data of eight of its customers, including **British Airways, the BBC and Boots**. BBC staff were told their ID numbers, dates of birth, home addresses and National Insurance numbers may have been taken. Later tallies put the total at more than 2,000 organisations and tens of millions of people. The lesson: a secure protocol protects files **while they move**. It doesn’t protect the server where they wait.

<div class="layer layer-buyer">
<p class="layer-name">Why a buyer cares</p>

- **The risk it reduces:** stolen files and stolen logins. Companies swap payroll files, invoices, patient records and card data with partners every day, and plain FTP still turns up in audits.
- **Pressure:** UK GDPR expects personal data to be protected in transit. **PCI DSS** requires strong encryption for card data crossing public networks. After MOVEit, auditors and cyber insurers ask how file transfer servers are patched and exposed.
- **Who owns it at a company:** IT infrastructure runs the servers, security sets the rules, and the business teams (payroll, finance, operations) own the partners who send and receive files. That split is why it’s often neglected.
- **What gets bought:** **managed file transfer (MFT)** platforms such as **Progress MOVEit, Fortra GoAnywhere, Kiteworks, Axway** and **IBM Sterling**, which add automation, access control, encryption at rest and a full audit trail on top of SFTP and FTPS.
- **A good discovery question:** *“Which partners send you sensitive files today, how do they send them, and when was that server last patched?”*

</div>

## The one thing to remember

FTP is an open box. SCP and SFTP lock files inside SSH on port 22. FTPS locks FTP with TLS. And SFTP is not FTPS.
