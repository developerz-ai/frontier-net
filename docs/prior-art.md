# 📚 Prior art: what we take, what hurt them

Every network below solved part of this. The rule: **take the proven part, and write down the scar that came with it.**

Sources checked 2026-12, mostly through search summaries and abstracts. **Read the linked original before building on a claim.** Rows without a link are general background: verify before they carry weight.

## 🧭 The map

| System | We take | Their scar | Our answer |
|---|---|---|---|
| **Tor** | Guards, rendezvous, vanguards, proof-of-work under load | TCP links stall every circuit on one lost packet | QUIC links |
| **I2P** | Every user can be a relay; no exits by design | Peer selection from a distributed database is open to Sybils | Witness-signed relay list |
| **Yggdrasil / cjdns** | Address = key, zero config, self-healing | No anonymity goal; peers learn topology | Identity from keys, paths chosen by the client |
| **Nym / Loopix** | Cover traffic, delays, uniform packets | Cost in latency; gains depend heavily on settings | Separate `mix` mode, later |
| **WireGuard** | Small, opinionated, silent to strangers, one crypto suite | Fixed header bytes make it easy to block | Same discipline, disguised transport |
| **Tailscale / iroh** | Dial a key, punch through NAT, fall back to a relay | Coordination or default relays run by one company | Open relay pool |
| **IPFS / BitTorrent** | Content by hash, anyone can serve it | Lookups show who wants what; DHT can be eclipsed | Lookups through circuits, rotating keys |
| **Namecoin / ENS / Handshake** | A name is a key on a public ledger | Squatting; renewals; admin keys | Pay once, witnessed log, length pricing |
| **GNU Name System** | Encrypted, unlinkable name records | Names are not globally unique | One registry per network |
| **Certificate Transparency** | Append-only logs, proofs, public audit | A log alone can show two faces | Witness co-signatures |
| **Cloudflare** | Hide the origin, cache at the edge, drop junk early | One company sees and controls a lot | Edge roles anyone can run, encrypted chunks |
| **Mastodon, Matrix, e-mail** | Many independent servers that work together, shared block lists | Identity tied to a server; big servers dominate; heavy history sync | Identity is a key; networks recognise each other and share no content |
| **Nostr** | Your key is your identity, any relay will do | No readable unique names, no key recovery | Names and recovery keys |
| **Reticulum / DTN** | Works over any link, store and forward | Niche tooling | Same objects online and offline |
| **SCION** | The sender chooses the path | Needs ISPs to take part | Path choice in the overlay |

## 🧅 Anonymity

| Finding | Source | Consequence |
|---|---|---|
| Strong anonymity, low bandwidth overhead, low latency: choose two | [Das et al., IEEE S&P 2018](https://eprint.iacr.org/2017/954); extended in [PoPETs 2020](https://www.petsymposium.org/popets/2020/popets-2020-0056.php) | Modes instead of one compromise |
| Tor's older relay encryption is malleable, which allows tagging attacks. Counter Galois Onion replaces it with wide-block encryption and tag chaining | [Tor Project, 2025-11](https://blog.torproject.org/introducing-cgo/) | Do not nest plain stream ciphers or AEADs |
| One actor ran over 900 Tor servers at its peak, mostly entry and middle | [KAX17 report, 2021](https://www.malwarebytes.com/blog/news/2021/12/was-threat-actor-kax17-de-anonymizing-the-tor-network) | Diversity rules, slow trust |
| German police used timing analysis; Tor says one known case was guard discovery against software without vanguards | [Coverage, 2024-09](https://www.malwarebytes.com/blog/news/2024/09/tor-anonymity-compromised-by-law-enforcement-is-it-still-safe-to-use) | Vanguards are not optional in `private` |
| Nym's default settings protected only slightly better than Tor against the website fingerprinting studied | [PoPETs 2026](https://www.petsymposium.org/popets/2026/popets-2026-0055.pdf) | Cover traffic is not magic. Measure it |
| Tor clients download a view of all relays; Walking Onions removes that cost | [USENIX Security 2020](https://www.usenix.org/conference/usenixsecurity20/presentation/komlo) | Needed sooner with large post-quantum keys |
| Tor multiplexes circuits over one TCP connection, so one lost packet delays all of them | [tor-dev, 2024-10](https://archive.torproject.org/websites/lists.torproject.org/pipermail/tor-dev/2024-October/014926.html) | QUIC between relays. Note: this is stalling inside shared TCP links, *not* "TCP over TCP" |
| Operators of middle relays report blocks by banks and shops; Tor suggests bridges or Snowflake for home users | [tor-relays, 2023-08](https://lists.torproject.org/pipermail/tor-relays/2023-August/021274.html) | Home donors default to unlisted bridges |

## 🥷 Censorship

| Finding | Source | Consequence |
|---|---|---|
| China blocks traffic that looks fully random, using bit counts and printable-character heuristics, since 2021-11 | [USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/wu-mingshi) | "Looks like nothing" fails |
| China decrypts QUIC Initial packets at scale to filter by hostname, since 2024-04 | [USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/zohaib) | Plain QUIC is not a disguise |
| Henan province runs its own firewall, with broader and more volatile blocking than the national one | [IEEE S&P 2025](https://gfw.report/publications/sp25/en) | Pick transports per network |
| Every obfuscated proxy protocol tested could be fingerprinted by the TLS handshake inside it; extra layers helped little | [USENIX Security 2024](https://www.usenix.org/conference/usenixsecurity24/presentation/xue-fingerprinting) | Reshape the first packets, not only the wrapper |
| China has long probed suspected circumvention servers by connecting to them | [USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/wu-mingshi) | Strangers get a normal website |
| Tools that imitated Skype and HTTP were easy to tell from the real thing, even for a weak local censor | ["The Parrot is Dead", IEEE S&P 2013](https://people.cs.umass.edu/~amir/papers/parrot.pdf) | Run the real protocol, adjust only the shape |
| REALITY borrows a real website's TLS handshake and forwards probes to it. Google and others ended domain fronting on their networks around 2018 | Background, no source checked | Borrow a name that fits the address; don't depend on one CDN |
| Proxies can be fingerprinted by the gap between transport and application round trips, whatever the protocol | [NDSS 2025](https://www.ndss-symposium.org/ndss-paper/the-discriminative-power-of-cross-layer-rtts-in-fingerprinting-proxy-traffic) | Disguise covers timing, not only bytes |

## 🔌 Transport and speed

| Finding | Source | Consequence |
|---|---|---|
| Multipath QUIC is RFC 10069 | [RFC Editor, 2026-11](https://www.rfc-editor.org/rfc/rfc10069.html) | Build on the standard |
| User-space WireGuard passed 10 Gb/s with segmentation offloads | [Tailscale, 2023](https://tailscale.com/blog/more-throughput) | A kernel module is not needed for speed |
| UDP offloads raised throughput about 4× on bare-metal Linux | [Tailscale](https://tailscale.com/blog/quic-udp-throughput) | GSO/GRO from the first benchmark |
| Hole punching succeeds 70% ± 7.1% of the time once its prerequisites are met; TCP and QUIC do equally well | [IMC 2026](https://arxiv.org/abs/2604.12484) | Plan relay capacity for the rest |
| With one hard NAT, 256 random probes succeed about 64% of the time, 1,024 about 98% | [APNIC, 2022](https://blog.apnic.net/2022/04/26/how-nat-traversal-works-nat-notes-for-nerds/) | Birthday probing, with a budget |
| With hard NATs on both sides it falls to 0.01% (2,048 × 256 ports), and probing can look like an attack to the NAT | [arXiv 2510.27500](https://arxiv.org/abs/2510.27500) | Two hard NATs stay on the helper |
| Yggdrasil 0.5 replaced its DHT routing with a spanning tree and bloom filters | [Design post, 2023-10](https://yggdrasil-network.github.io/2023/10/22/upcoming-v05-release.html) | "Yggdrasil-style DHT" describes the old version |

## 🔐 Cryptography

| Finding | Source | Consequence |
|---|---|---|
| NIST IR 8547 is final: quantum-vulnerable public-key algorithms deprecated after 2030, disallowed after 2035 | [NIST, 2026-10](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) | Hybrid from the first release |
| X-Wing: 1216-byte public key, 1120-byte ciphertext. Still an Internet-Draft | [draft-11, 2026-09](https://datatracker.ietf.org/doc/html/draft-connolly-cfrg-xwing-kem) | Handshakes do not fit one packet |
| libsodium has ML-KEM-768 and X-Wing since 1.0.22 | [libsodium docs](https://doc.libsodium.org/doc/advanced/ml-kem768) | No custom hybrid code |
| OpenSSL 3.5 LTS ships ML-KEM, ML-DSA, SLH-DSA; supported until 2030-04 | [OpenSSL, 2025-04](https://openssl-library.org/post/2025-04-08-openssl-35-final-release) | Source of ML-DSA |
| ML-DSA-65: 1952-byte key, 3309-byte signature | FIPS 204 | Store hashes, not keys |
| FN-DSA (FIPS 206), with smaller signatures, was still a draft in the latest sources found | [NIST pqc-forum](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/1HXzjlMUU6Y/m/HUXz-ml0AQAJ) | Candidate for suite 2, not suite 1 |
| Hardening libc++ cost Google 0.30% on average | [Google, 2024-11](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html) | No excuse to ship without it |

## 🏷 Names, ledgers, money

| Finding | Source | Consequence |
|---|---|---|
| Of roughly 120,000 Namecoin names, 28 were not squatted and had real content. The authors' blog counts 196,023 names | [Kalodner et al., 2015](https://www.cs.princeton.edu/~arvindn/publications/namespaces.pdf) | Cheap names fill with squatters |
| Log clients can demand a quorum of witness co-signatures, which stops split views | [C2SP tlog-cosignature](https://github.com/C2SP/C2SP/blob/main/tlog-cosignature.md) | The ledger needs no coin |
| An 18-block Monero reorganisation in 2025-09 invalidated about 118 transactions, past the 10-block lock | [The Block](https://www.theblock.co/post/370628) | Settlement rules per payment method |
| `.alt` is reserved for names that are not DNS | [RFC 9476](https://www.rfc-editor.org/rfc/rfc9476) | `name.network.alt` |
| ICANN's 2026 round drew 1,615 applications | [ICANN, 2026-10](https://www.icann.org/en/announcements/details/icann-reveals-2026-round-applications-for-new-generic-top-level-domains-07-10-2026-en) | Never squat on a made-up ending. We have not checked the list for `.frontier` or `.wild` |
| GNS names are either global or memorable, not both | [RFC 9498](https://www.rfc-editor.org/rfc/rfc9498.html) | Why we accept one registry per network |

## 🛡 Attacks

| Finding | Source | Consequence |
|---|---|---|
| Largest publicly disclosed DDoS: 31.4 Tb/s, lasting 35 s | [Cloudflare, 2025 Q4](https://blog.cloudflare.com/ddos-threat-report-2025-q4/) | Spread and hide. Small relays cannot absorb it |
| Tor services ask for Equi-X proof-of-work only when under stress | [Tor spec](https://spec.torproject.org/hspow-spec/v1-equix.html) | Same approach |
| The published Equi-X and HashX code is LGPL-3.0 | [equix crate](https://docs.rs/crate/equix/0.6.1/source/Cargo.toml), 2026-12 | Can't simply be linked into closed apps |
| Sybil nodes can censor chosen content in the IPFS DHT; detection and mitigation exist | [NDSS 2024 preprint](https://arxiv.org/abs/2307.12212) | DHT holds descriptors only, under rotating keys |

## 🌐 Browsers

| Finding | Source | Consequence |
|---|---|---|
| Safari has long failed to resolve `*.localhost` | [WebKit bug 160504](https://bugs.webkit.org/show_bug.cgi?id=160504) | The gateway can't promise "any browser" |
| IPFS gateways fold a dotted name into one label (dots become hyphens, hyphens are doubled), so each site is separate | Background, no source checked | Same shape for `forum-frontier.localhost` |
| Chrome sends typed names with unknown endings to search | [chromium-discuss](https://groups.google.com/a/chromium.org/g/chromium-discuss/c/vNcGU6vmK5Q) | Typed `.alt` names leak in a normal profile |
| Chrome can pin an extension's button only by policy | [Google](https://support.google.com/chrome/a/answer/9867568) | The badge needs the separate window, or a user who pins it |
| Android web views can be sent through a proxy | [Android](https://developer.android.com/reference/androidx/webkit/ProxyController) | Phone app without our own engine |

## ⚖️ Outside the protocol

| Finding | Source | Consequence |
|---|---|---|
| Verizon completed its purchase of the internet provider Frontier in 2026-01 | [Verizon](https://www.verizon.com/about/news/introducing-frontier-verizon-company) | Trademark check before launch |
| EU Cyber Resilience Act: manufacturers report since 2026-09-11, open-source stewards from 2027-12-11 under current guidance | [Goodwin, 2026-09](https://www.goodwinlaw.com/en/insights/publications/2026/09/alerts-lifesciences-technology-preparing-for-eu-cyber-resilience-act) | Selling names may change which role applies. Legal advice needed |
| Firefox treats `.onion` as a secure context through an explicit exception | [Mozilla bug 1382359](https://bugzilla.mozilla.org/show_bug.cgi?id=1382359) | `.alt` gets no such treatment |
