# 🤠 Frontier: the blueprint

An open-source overlay network where names cannot be seized, services need no public IP, and everything is end-to-end encrypted with post-quantum keys from the first release.

**Status, 2026-12:** design only, no code. Sources for every external claim: [prior-art.md](prior-art.md). Numbers marked 🎯 are targets we set, not measurements.

| Jump to | |
|---|---|
| Why and for whom | [Problem](#-problem) · [Promises](#-what-we-promise-and-what-we-dont) |
| How it works | [Modes](#-modes) · [A request, end to end](#-a-request-end-to-end) · [Wire](#-wire-and-transport) · [Crypto](#-cryptography) · [NAT and CGNAT](#-getting-through-nat-and-cgnat) · [Link styles and censorship](#-link-styles-plain-https-stealth) |
| The network | [Relays](#-helper-nodes) · [Directory](#-finding-relays-and-services) · [Names](#-names-pay-once-own-forever) · [Many networks](#-one-codebase-many-networks) · [Federation](#-nobody-owns-it-networks-of-networks) |
| Scale and attacks | [DDoS](#-ddos) · [Scale](#-scale-the-arithmetic) · [Threat model](#-threat-model) |
| Using it | [Hosting](#-hosting-and-using-it) · [Devices and split tunneling](#-devices-and-split-tunneling) · [Invisible in apps](#-invisible-inside-apps) · [Any device](#-any-device-one-library) · [Edge and offline](#-edge-cache-and-offline) |
| Building it | [Engineering](engineering.md) · [Repo](#-planned-repo-layout) · [Roadmap](#-roadmap) · [Rejected](#-rejected-ideas) · [Open questions](#-open-questions) |

## 🔥 Problem

| Broken today | What it costs people |
|---|---|
| A name is rented from a registrar | One letter to one company and the site is gone |
| An address is a location | Change network, lose the connection; publish a service, publish your home |
| Hosting needs a public IP, a port forward, a certificate and a CDN account | Most people never host anything |
| Tor protects metadata but pays for it in latency | People use it for emergencies, not daily life |
| Fast overlays (WireGuard, Tailscale, Yggdrasil) don't try to hide who talks to whom | Fine for a company, not for a source or a dissident |
| Recorded traffic can be decrypted later by a quantum computer | Today's secrets have an expiry date |

**Users and their one job**

| User | Job |
|---|---|
| Host | Put a site, game server, mailbox or API online from any machine, in one command |
| Visitor | Open a name and have it work, even on a hostile network |
| Donor | Lend bandwidth, with a hard cap, without becoming anyone's exit node |
| Builder | Dial a name from an app in three lines of code |
| App user | Use an app that happens to run on Frontier, without ever hearing the word |
| Network owner | Run their own network: own names, own price, own rules |

**Success metric:** a person with no networking knowledge goes from download to a reachable hidden service in under 60 seconds 🎯, behind a home NAT.

## 🤝 What we promise, and what we don't

Priority order for defaults: **fast → reliable → secure → private**. The order picks defaults. It never weakens a mode: when a mode promises a property, speed does not get to break it.

| We promise | We do not promise |
|---|---|
| Content is end-to-end encrypted in every mode | Anonymity in `direct` mode: the other end sees your IP |
| A registered name cannot be deleted or reassigned by us | That a name is registered for you: the owner of a registry can refuse a sale |
| Helpers never connect to the normal internet on behalf of others | That a donor's IP is never put on a blocklist. Sites do block Tor's non-exit relays |
| `private` mode hides both ends from each other and from any single relay | Protection from someone watching both ends of the circuit at once. Low-latency designs cannot give that |
| The disguise can be swapped without touching the rest | That the default network works behind every firewall, or that any disguise lasts. It is an arms race |
| Many ways in, and no single service whose loss stops traffic | Surviving any flood. A saturated cable is saturated, whatever the protocol |

**The client always shows which mode a connection uses and what that mode hides.** Apps that embed Frontier get the same facts from the SDK.

## 🧅 Modes

Strong anonymity, low latency, low bandwidth overhead: an anonymity system gets two (the anonymity trilemma, [prior-art](prior-art.md#-anonymity)). So Frontier has modes, not one compromise.

| Mode | Path | Hides | Does not hide | Relay bytes per payload byte | For |
|---|---|---|---|---|---|
| `direct` | Hole-punched peer to peer; relay only if punching fails | Content | Your IP from the peer | 0, or 1 when relayed | Games, calls, file sync, your own machines |
| `shield` | Client → **the service's own helper** → service | The service's IP from visitors | Your IP: the service's helper sees both sides | 1 | Game servers, shops, APIs that need protection and low delay |
| `fast` | Client → **A** → **B** → service | Client IP from service, service IP from client, content from both helpers | The link, if A and B collude or one party watches both. A also learns which services B hosts | 2 for bulk, more for tiny packets, +1 through a bridge | Web, APIs, shops, streaming |
| `private` | 3 client hops + 3 service hops, meeting at a rendezvous relay | Both ends from each other and from any single relay | End-to-end timing correlation by a global observer | 6 | Whistleblowing, sensitive hosting |
| `mix` (later, research) | Fixed-size packets, random delays, cover traffic | Much more of the timing | Nothing is free: seconds of delay | High | Messages, mail, name registration |

### Who picks the mode: public by choice, hidden by choice

Most services are not secret and most visitors don't mind being seen, just as on today's web. They should not pay for hops they don't need. So each side sets a minimum, and **the connection uses the stricter of the two**. A service asks for `direct` (`--public`), `shield` (`--shield`), `fast` (default) or `private`, from weakest to strictest. A visitor asks for `direct` (normal, the default in the device app and CLI), `fast` (hide my IP) or `private`. The SDK has no default: a developer must name one.

| | Visitor: **normal** (default) | Visitor: **hide my IP** | Visitor: **private** |
|---|---|---|---|
| Service: **public** | `direct`, no helpers: the fastest path there is | `fast`, through two helpers | `private` |
| Service: **shielded** (`--shield`) | `shield`, one helper | `fast` | `private` |
| Service: **hidden** (default for `frontier serve`) | `fast` | `fast` | `private` |
| Service: **private** | `private` | `private` | `private` |

**In the app this is one slider.** Set it once for everything, or differently per app or per service.

| Level | Name | Uses | You give up |
|---|---|---|---|
| 1 (default) | **Fastest** | Direct where the service is public, helpers where it is hidden | Public services see your IP |
| 2 | **Hide my IP** | Always at least two helpers | Some delay |
| 3 | **Private** | Six hops, padding, locked apps | Clearly slower |
| 4 (later) | **Maximum** | `mix`: random delays and cover traffic | Seconds of delay; messages and mail only |

Example: games on 1, browser on 2, one sensitive app on 3. How the connection *looks* from outside (Speed, HTTPS, Stealth) is a second, separate choice. **Encryption is the same at every level** and can't be turned down.

**A service can require a level.** It is in the witnessed log, or in the key address itself, so nobody on the way can lower it or replay an older record.

| Service | Might require |
|---|---|
| Game server, shop, video | 1: anyone, fastest path |
| Forum, clinic, support group | 2: visitors must hide their IP, so the host never holds a list of them |
| Newsroom drop box | 3 |

**A network can set a minimum too,** within the limits of its genesis file. The strictest of the three wins: network, service, visitor.

| Network | Minimum | Effect |
|---|---|---|
| Main network, games, shops | 1 | Everyone chooses for themselves |
| Community in a censored country | 2 | `--public` and `--shield` don't exist there, and no member connects `direct` anywhere unless they allowed it for that network themselves |
| Network for journalists and sources | 3 | Everything takes six hops. Needs about three times the helper capacity of level 2, and a large, independent helper list: with a small one it hides less than level 3 on the main network |

- Raising the minimum is immediate for new connections. Lowering it follows the [rules for loosening](#-one-codebase-many-networks).
- **The minimum follows its members.** It covers the network's own services and is also the floor for its members' clients everywhere. Otherwise a link to a public service elsewhere would reveal who belongs to it. A member may lower it for one other named network, after a warning. A visit uses the stricter of the home and the visited network.

If your level is lower, the client raises it for that service and says so. If it can't reach the required level, it doesn't connect.

**You see it beside the address,** in the browser's own bar, near where `https` and the padlock used to be:

| Badge | Means |
|---|---|
| ⚡ **Direct** | Encrypted. This service can see your IP (also used for `shield`, where its helper sees it) |
| 🛡 **IP hidden** | Encrypted, through helpers. The service doesn't see your IP |
| 🧅 **Private** | Encrypted, six hops |
| ⚠️ **Outside Frontier** | A normal website or a fallback. None of the above applies |

- The badge says **what is hidden, never "safe"**. Many people read the padlock as "this site is honest". It never meant that, and a scam can use level 3 too.
- The browser extension or device app draws it outside the page, so a page can't fake it. In Chrome and Edge an extension only gets a toolbar button, hidden until pinned: the "Open in Frontier" window pins it, and elsewhere setup isn't finished until you have. The browser's own "Not secure" label can still appear on `.alt` pages; first start explains it. A browser without them, including one that uses only the local gateway, shows no badge.
- A tap shows the details: level, look, number of helpers, who owns the name and since when. Words and shapes carry the meaning, not color alone.

- **A public service puts its address in its signed record.** It still gets a lifetime name, encryption, roaming and login by key. It gives up hiding, and can be flooded like any normal server.
- **Hosting is hidden unless you say `--public`.** Publishing a home address by accident can't be undone. A wrong guess in the other direction only costs some speed.
- **A normal visitor shows their IP to public services**, as on any website. The client says so at first start, shows it per connection, and lets you raise the level for everything or per app.
- **Nothing steps down by itself**, and that holds for everything a page loads: a page reached in `fast` never causes a `direct` connection to another service. Otherwise one embedded image would reveal every visitor.
- **A service can't lower its level overnight.** The level of a named service is in the witnessed log. Lowering it (3 → 2, or hidden → public) takes effect 30 days 🎯 after the witnesses dated it, or at once with the recovery key. Raising it is immediate. A key address has its level built in: another level is another address. Otherwise a stolen owner key could quietly start collecting visitors' IPs. Clients that knew the old level also ask once.

```bash
frontier serve 3000                    # hidden
frontier serve 25565 --public          # game server: direct, lowest delay
frontier serve 25565 --shield eu,us    # address hidden behind your own helpers in two regions
frontier up --hide-ip                  # always through helpers: services don't get my address
```

**One real server, many helpers: `--shield`.** The server's address stays hidden, as behind a CDN, but visitors who don't hide need only one helper. The helpers must belong to the service or to someone it trusts, because they see both sides; a volunteer from the list is never used. The software enforces it: a helper carries `shield` traffic only for services its operator has configured, listed relays refuse one-hop circuits, and clients refuse a shield helper that appears in a relay list they hold. For visitors it counts as level 1: a page reached in `fast` never loads anything through `shield`.

**It works for any server**: websites, shops, APIs, mail, databases, chat, video, games. Think of Cloudflare, without the part that reads your traffic:

| | Cloudflare-style service | `shield` helpers |
|---|---|---|
| Hides the server, spreads visitors over many places | ✅ | ✅ |
| Stops floods | ✅ huge capacity | As much as the helpers you use can carry |
| Can read your traffic | Usually yes | **No**, it is encrypted end to end |
| Filters bad requests (web firewall), caches dynamic pages | ✅ because it can read them | ❌ the server does that itself. [Caches](#-edge-cache-and-offline) serve public files |
| Who can visit | Anyone with a browser | Only people with Frontier, or an app that includes it. Keeping a normal site beside it can give the address away |
| Knows who visits, and where the server is | Yes | **Yes, the same.** Only the content is hidden from the helper |
| Who can offer it | The company you signed up with | Anyone: yourself, a friend, a hosting company that sells it |
| Switching | Change DNS, wait, trust the next one | Sign a new record. Use several providers at once |

Selling shield capacity is an ordinary business: the service pays the provider directly, and Frontier takes no part in it.

| Example: a multiplayer game | How |
|---|---|
| Players notice nothing | `libfrontier` is inside the game: no VPN prompt, no account, no install, and players' machines never relay |
| One helper is attacked | Sessions are keyed end to end with the server, so players move to another helper without logging in again |
| Low delay | Helpers stand in a few regions; the game measures and keeps the best. Positions go as datagrams that are never sent twice |
| Private matches | The server accepts only listed player keys, or the group runs its own closed network |
| Anti-cheat and bans | By key, not by IP. Keys are free, so serious games tie them to an account |

Limits: one more hop is never faster than a good direct route. If the real address leaks once, attackers go around the helpers and the server needs a new one. Serious games rent helpers with real capacity.

**For games, calls and trading, every millisecond counts.** On `direct`:

| Trick | Saves |
|---|---|
| No helper in the path, no padding, no fixed cells | All detours |
| Returning visitors send data in the first packet (0-RTT). Single-use ticket tied to the visitor's current address, only for requests safe to replay, off when the service is under load | One round trip |
| Unreliable datagrams: a late packet is dropped, not waited for | Stalls after loss |
| Small queues and paced sending | Delay while a download runs |
| Several routes measured all the time. A detour or fallback uses only the **service's own** helpers, since whoever relays a direct connection sees both addresses | Poor internet routing |
| `plain` link style | A second handshake and layer |

🎯 When not relayed, `direct` adds under 1 ms to the normal round trip on a desktop computer, and opens a first connection in no more round trips than HTTPS over TCP.

Rules that make the modes honest:

- **The client picks A, the service picks B.** In `fast`, B knows the service's real IP, because the service connects to it. B is the service's own choice, like a CDN. If that is unacceptable, use `private`.
- **B should be shared by many services.** If B serves one name, then A, which sees B, knows what you are visiting. Even a shared B narrows it down, and sizes and timing narrow it further. A dedicated ingress gives this privacy up: the descriptor says so and the client shows it.
- **A service sets its minimum mode, and so does the visitor.** Either may go stronger, never weaker. No silent fallback: if `private` cannot connect, it fails.
- **A circuit takes its relays only from the list signed by its own network's witnesses.** A relay may be on many lists; that is how networks share a pool and a crowd to hide in. A genesis file either sets a helper policy or adopts another network's list by ID, and then has no policy of its own. Age, measurements and roles count per list: nothing earned in one network counts in another. A visit to a recognised network uses that network's list for the whole circuit. A service's own ingress helpers and bridges stay outside the policy, and are never a visitor's A or a middle hop.
- **Separate identities, separate circuits.** Streams are isolated per app and per destination, so two accounts never share a path by accident.
- **Sticky first hops in every mode.** `fast` keeps two A helpers for months, picked from relays with a track record; latency only ranks those two. `private` adds layered middle hops (vanguards). Choosing new first hops often guarantees picking a bad one eventually.

## 📡 A request, end to end

`fast` mode, opening `forum.frontier.alt`:

```mermaid
sequenceDiagram
    participant U as You
    participant A as Helper A (your pick)
    participant B as Helper B (service's pick)
    participant S as forum (hidden)
    Note over S,B: S keeps an outbound tunnel to B. No open ports.
    U->>U: Resolve name → owner key (local proof check)
    U->>A: Fetch signed service descriptor through the overlay
    U->>A: Hybrid handshake, keys K_A
    U->>B: Hybrid handshake through A, keys K_B
    U->>S: Hybrid handshake through A and B, keys K_S
    U->>A: K_A( K_B( K_S( data ) ) )
    A->>B: K_B( K_S( data ) )
    B->>S: K_S( data )
    S-->>U: Same path back, each helper adds its layer
```

| Party | Sees | Never sees |
|---|---|---|
| Your ISP | A connection to A, timing, volume | The name, the service, the content |
| Helper A | Your IP, helper B, and so the list of services B hosts | Content |
| Helper B | Helper A, the service's IP | Your IP, content |
| Service | Content, helper B | Your IP |
| Someone who edits a packet in transit | Nothing useful | The altered packet fails authentication at the service and is dropped |

**Names are never looked up in DNS.** A lookup that leaks to the ISP gives away the visit before the first encrypted byte.

## 🔌 Wire and transport

| Decision | Why |
|---|---|
| QUIC (RFC 9000) for links between nodes | Loss on one stream does not stall the others, connections survive a network change, years of deployment |
| Reliable streams **and** unreliable datagrams | Files want the first, voice and games the second |
| Terminate TCP at the edge, carry its bytes as a stream | Running TCP's retransmission on top of another reliable layer collapses under loss |
| Multipath QUIC (RFC 10069, 2026-11) for Wi-Fi + 5G at once | Failover without a pause; traffic can be split across circuits, as Tor's Conflux does |
| One cell size in `private`, three size classes in `fast` | Equal sizes hide what is inside. In `fast`, padding a 100-byte voice packet to a full cell would cost about 11× per hop |
| End-to-end congestion control plus per-circuit fair queueing on relays | One bulk download must not add delay for everyone sharing a helper |
| Forward error correction only on lossy, real-time flows | It costs bandwidth, so it must earn it |
| Zero-copy buffers, one shard per core, batched UDP (GSO/GRO, `io_uring`) | Tailscale passed 10 Gb/s from user space with segmentation offloads |

**Sizes that drive the design**

| Fact | Consequence |
|---|---|
| We assume only 1200 usable bytes per UDP packet, QUIC's floor | Cells are sized to fit that; no fragmentation on the underlay |
| An IPv6 interface must offer an MTU of at least 1280 | `frontier0` offers 1280 and splits or terminates traffic itself. One IP packet does not fit one cell |
| A hybrid public key is 1216 bytes, its ciphertext 1120 | The handshake spans several packets. The retry cookie must be in **each** one, or an attacker makes us hold half-finished handshakes |
| An ML-DSA-65 signature is 3309 bytes, its key 1952 | Never per packet. Registering a name stores only a hash; a later change stores keys and signatures |

**Latency.** Light in fibre costs about 1 ms of round trip per 100 km of path, so no protocol can promise "30 ms worldwide". What we control is detours: a nearby A from the sticky set, and B near the service. 🎯 `fast` adds under 30% to the direct round trip at the median, within a continent, without a bridge.

## 🔐 Cryptography

Post-quantum from the first release. Adding it later leaves all earlier recordings exposed and breaks the wire format once.

| Job | Choice | Note |
|---|---|---|
| Key agreement | X-Wing: X25519 + ML-KEM-768 | Safe if either half holds. In libsodium since 1.0.22; still an Internet-Draft, so pin the version |
| Long-lived signatures | Ed25519 **and** ML-DSA-65, both must verify | Names, descriptors, releases |
| Emergency signatures | SLH-DSA | Hash-based, huge, slow: for the recovery key only |
| Packets between two ends | ChaCha20-Poly1305, or AES-256-GCM with hardware support | |
| Circuit layers, `fast` | One length-preserving stream layer per hop, plus the end-to-end AEAD | Marking packets between A and B is possible, but two colluding helpers already break `fast` |
| Circuit layers, `private` | Tweakable wide-block cipher with a per-packet counter | Its own cipher ID, used only here; needs outside review |
| Node identity | Hash of the suite ID and both public keys | The full 32 bytes are the identity, never a shortened address |

**Why not simply nest three AEAD layers?** Two reasons. Each tag adds 16 bytes, so packet size reveals the hop. And with malleable layers, two bad relays can mark a packet at one end and recognise it at the other. Tor is replacing its relay encryption for this reason (Counter Galois Onion, 2025). CGO chains each cell to the last one, which assumes ordered delivery. Frontier also carries datagrams that get lost, so it needs a per-packet variant: a changed packet turns into noise and nothing else. **This is the riskiest piece of original design here.** The cell format and cipher IDs get an outside review before they are frozen in phase 0, and `private` does not ship until the full construction has been reviewed too.

**Handshake rules**

- Authenticate relays with their KEM keys, not signatures: smaller and faster.
- Every session uses fresh ephemeral keys; long streams rekey by time and by bytes.
- 0-RTT data only for requests that are safe to replay.
- Packet counters are offset per hop. A counter that survives a hop is a tracking cookie.

**Adding new crypto is easy, mixing it is impossible.** A *suite* is one number naming a complete, reviewed set: KEM, signatures, cipher, hash. A new suite is one module, one set of test vectors, one decision record.

| Rule | Prevents |
|---|---|
| Whole suites only, never pick-your-own parts | Combinations nobody analysed |
| The offered suite list is part of the handshake transcript | Downgrade attacks |
| Each network sets a minimum suite and a retirement date | Old suites living forever |
| Suites are compiled in, never loaded at runtime | A plugin that replaces your crypto |

## 🕳 Getting through NAT and CGNAT

Many home and most mobile connections share one public address with strangers (carrier-grade NAT). Nobody can open a port there. **A service in Frontier only ever dials out, so CGNAT never stops it from being reachable.** What the tricks below buy is a *direct* path, which is faster and free.

All run at once, and traffic starts on the relay immediately. The connection upgrades itself when a better path appears.

| Order | Trick | Works when |
|---|---|---|
| 0 | Start through a helper | Always, if any transport gets out |
| 1 | Same LAN | Both are at home |
| 2 | IPv6 on both ends, opening the firewall from inside | No NAT on IPv6, common on mobile |
| 3 | Ask the router for a port: PCP, NAT-PMP, UPnP | Own router, no CGNAT above it |
| 4 | UDP hole punching, timed through the helper | Most home NATs: about 70% in the largest study, prerequisites met |
| 5 | TCP simultaneous open | UDP is blocked, NAT is friendly |
| 6 | Birthday probing: many ports at once, so one guess hits | One side has a hard NAT. 256 probes ≈ 64%, 1,024 ≈ 98% |
| – | Both sides have a hard NAT | Guessing is hopeless (0.01% in one estimate). Stay on the helper |

- **Probing has a budget.** It looks like a port scan, and can use up the sessions a carrier gives a household. Off by default on mobile data.
- **Keep-alives adapt** to how long each NAT remembers a mapping, to save battery.
- **A direct path shows your IP to the peer.** Hole punching is for `direct` mode only; `fast` and `private` never try it.

## 🥷 Link styles: plain, HTTPS, stealth

How a connection looks from outside is a setting, separate from the mode. Any style works with any mode, with one exception: a disguise that you or the network's genesis file **chose** also turns on "hide my IP". The automatic move to `https` where UDP is blocked does not: it is there to get through, not to hide. A public service's address is in a public record, so a costume on a direct connection hides nothing.

| Style | What an observer sees | Availability | Cost |
|---|---|---|---|
| **`plain`** (default, fastest) | Encrypted UDP, framed like QUIC and keyed directly by our own handshake: one handshake, one layer. No fixed string, but anyone who looks can tell it is not web traffic | Built in | None |
| **`https`** | An ordinary HTTP/3 connection to a web server, or TLS on port 443 where UDP is blocked | Built in, one switch | A second handshake and a second layer of encryption |
| **`stealth`** (the tricks) | Whatever works this month: bridges, WebRTC, a CDN, reshaped timing and sizes | Swappable modules | More speed |

If you know NordVPN's protocol menu, it is the same idea: `plain` plays the part of NordLynx (fast, modern), `https` that of OpenVPN over TCP 443 (gets through most places), `stealth` that of NordWhisper (made for networks that block VPNs).

```bash
frontier up                    # plain: fastest
frontier up --look https       # looks like web browsing
frontier up --look stealth     # best installed trick, or name one: --look webrtc
```

| Rule | Why |
|---|---|
| The setting lives in the protocol: both ends negotiate it, and a network can set its own default in the genesis file | A network for a censored country starts with `https`, and can make "hide my IP" the visitor default; a game network stays `plain` |
| If `plain` is blocked, the client moves to `https` by itself | It must just work. On that connection it never moves back by itself |
| "Always disguise" is one switch | The first `plain` attempt is already visible. In a dangerous place it must never happen |
| Tricks are modules outside the core | Hiding from a censor is a cat-and-mouse game. The mouse must change clothes without surgery |
| A module handles only encrypted packets: `open`, `send`, `receive`, `close` | A bad one can block traffic, not read it |
| No fixed magic bytes or readable network ID in any style | This can't be fixed later |

On computers a module can run as a separate program, as Tor's pluggable transports do; on phones it is compiled in. `https` fools a glance and simple filters, not a national firewall that studies us. That is the job of the tricks, and the rest of this section is about them.

**The trade-off of a fast default:** if mostly people in danger choose `https`, choosing it says something about them. The closer `https` gets to free, the stronger the case for making it the default. We measure it in phase 2.

| Lesson | What we do |
|---|---|
| A fixed magic number in each packet is a gift to a firewall | Nothing recognisable on the wire: no magic bytes, no network ID, no version in clear |
| "Looks like random noise" is also a fingerprint. China has blocked fully encrypted traffic since 2021 | Look like something common, not like nothing |
| China decrypts QUIC Initial packets to read the hostname | Never put a telling name there |
| Censors connect to suspects to see what answers | A node stays silent, or serves a real website, unless the caller proves it knows the node's key |
| Proxies leak through timing differences between layers | Terminate and pace at the edge; test against published detectors |
| A public relay list is a block list | Unlisted bridges, handed out by invitation, and short-lived ones in volunteers' browsers (the Snowflake idea) |

**Styles are never raced.** Trying them all at once would show an observer every fingerprint in one second. The order is `plain`, then `https`, unless "always disguise" is on. A trick is used only when the user or the network's genesis file turns it on, one at a time. What worked is remembered per **access network** (this Wi-Fi, this carrier), so one restrictive café doesn't slow you down at home.

### China, and places like it

For a network that wants to work there, the Great Firewall is the test to design for. It combines several systems, so no single trick beats it.

| What it does | Our counter | Still weak because |
|---|---|---|
| Blocks known addresses | Unlisted bridges, each shown to few people; fast replacement; volunteers' browsers as short-lived bridges | A patient censor poses as a user and collects them |
| Blocks random-looking traffic | Real HTTP/3 and TLS, from a common library, with a common fingerprint | Fingerprints age. Transports must update faster than the client |
| Reads the hostname in TLS and QUIC | A hostname that is allowed there and fits the server's address | A mismatch between name and address is itself a signal |
| Probes suspects | An ordinary website answers anyone without the key | The site must be believable |
| Recognises a TLS handshake *inside* a TLS tunnel | Our inner protocol is not TLS; sizes and timing are reshaped | Apps still send TLS through us, so the first packets need padding and merging |
| Slows or drops UDP | Switch to TCP 443 in seconds | Slower |
| Adds provincial firewalls: Henan's blocked more names than the national one | Choose transport **per network**, not per country | Needs measurements from inside |
| Removes apps from stores | Signed APKs, mirrors, device-to-device sharing | iOS has no good answer |
| Shuts the internet down | Local mesh, USB stick, satellite link if there is one | Only what is nearby |

**Borrowing a famous name** (`stealth` module `borrow`, the idea behind REALITY). The connection names a real, popular website. Anyone who probes the bridge without its key is passed through to that real site and sees its genuine certificate. Only a client with the key gets Frontier.

| Choice of name | Verdict |
|---|---|
| `google.com` | Poor. Blocked in China, and Google's sites live on Google's own addresses, so a rented server claiming to be Google stands out |
| `microsoft.com` | Better known to be allowed, same address problem unless the bridge runs somewhere that fits |
| A popular, allowed site hosted at the **same provider** as the bridge | Best: name, address and certificate all agree |
| Going through a big CDN for real | Strong, since blocking it breaks many sites. Needs the CDN to allow it; large providers have shut such tricks down before |

**Costumes.** A costume is a name *and* a traffic shape that belong together. They ship as signed data, so the list changes without a new release.

| Costume | Shape it copies | Good for | Candidates to test |
|---|---|---|---|
| Browsing | Short bursts, long pauses | Web, default | Large news, shopping and software sites allowed in that country |
| Messenger | Tiny packets both ways, always connected, some photos | Chat, login, notifications | WhatsApp, Telegram, Signal, Messenger, WeChat, LINE |
| Video call | Steady stream both ways | Voice, games | Real WebRTC, as used by Meet, Teams, Zoom on the web |
| Social and video | Large downloads in waves | Streaming, downloads | YouTube, Facebook, Instagram, TikTok, Netflix |
| Work and cloud | Long sessions, file sync | Offices, laptops | Microsoft 365, GitHub, Dropbox |
| Updates | One big download, then silence | Bulk transfer | Windows, Android and game updates |

- **Pick by country.** WhatsApp and Facebook are a fine costume in Colombia and a useless one in China, where they are blocked.
- **The address problem applies to all of them.** WhatsApp runs on Meta's addresses. Against a censor who checks, only the *shape* can be borrowed there, together with a name that fits the bridge.
- **Speak the real protocol or don't bother.** Research on imitating Skype found that partial copies are easy to spot. So real HTTP/3, real TLS, real WebRTC, with the shape adjusted on top.
- **A costume has a speed.** Nobody downloads 50 GB through a messenger. The client changes costume or slows down.
- **Not for getting past a payment.** Free messaging on a plane or a prepaid plan is a service someone pays for. Costumes exist against censorship and snooping; we don't ship or tune any for dodging a Wi-Fi or data bill. Frontier works there when the plan covers it.

The client picks the name per bridge from a tested list, never one name for all: a thousand servers claiming to be the same site is a fingerprint. We pass traffic through to the real site and never imitate its pages to a person.

| Rule | Why |
|---|---|
| A bridge is an extra hop in front: bridge, **then your own sticky A**, then the rest | Censors run bridges too. A bridge sees your IP and A, never B or the service. Only it needs a disguise, and only it gets burned |
| Bridges are handed out by trust: invitations, small groups, slowly | When one is blocked, we learn which group leaked it |
| New modules ship as a small signed update, within days | The other side works every day |
| Test against real censors with established measurement groups (OONI), never with unaware users | People can be punished for it |
| The client says when the disguise is weak, and can hide its own icon and history | In some countries, having the app is the risk |

🎯 For a network that ships these modules: first connection in under 30 s with an invitation, and a working path again within 24 h of a new block. **We do not claim it is unblockable.**

**One helper is enough to join a network.** Any helper can hand a newcomer the genesis file, the signed relay list and the latest name-log head. From then on the client knows the whole network and no longer needs that first helper.

| You have | What happens |
|---|---|
| An invitation: helper address + helper identity (32 bytes) + network ID | Safe even if that helper is hostile. The client fetches the helper's full key and checks it against the identity. The genesis file must match the ID, and the lists must carry the witnesses' signatures |
| Only a helper's address | Refused, on purpose. Helpers stay silent to callers who don't know their key, and without the ID anyone on the way could answer as a different network. Ask for the full link |
| Nothing | The main network's ID and some first helpers are built in |

A hostile first helper can refuse to answer, or hand over a list up to a day old. Newcomers accept nothing older; the 7-day allowance is only for clients that held a newer list before. It cannot invent a network that matches your ID. Clients ask a second helper from the list right away, and keep a set of known helpers for next time. A helper only answers for networks that it has opted into.

**Getting that first helper's address** is the easiest thing to block, so there are many ways: seed list, DNS-over-HTTPS, invitation link or QR code, nearby devices over LAN or Bluetooth, a file on a USB stick. Local discovery is off on untrusted networks, because announcing Frontier on café Wi-Fi is itself a leak.

## 🛰 Helper nodes

A helper moves encrypted cells between Frontier nodes. Nothing else.

| Guarantee to a donor | How |
|---|---|
| No traffic to normal websites from your IP | There is no exit code in the binary. Not a setting: absent |
| Hard caps | Mbps, GB per day, connections, CPU. Enforced before any work is done |
| You cannot read what you carry | Layered encryption |
| You store no one's content | Caching is a separate role that you must turn on |
| You choose which networks may list you | A relay appears in a network's list only with its own signature for that network. This controls who can find you, not what a circuit carries: a relay on several lists cannot tell which network a circuit is for, a relay on one list can. Another network may adopt that list without asking you |

**Honest limits.** Operators of Tor middle relays report banks and shops blocking their home IP, just for being on the public list. So the **default for a home connection is an unlisted bridge**; publicly listed relays are for servers.

**Helpers must not become a weapon.** "It only speaks our protocol" is not enough, because an attacker can advertise a victim's address as a "node". So:

1. Never send more than 3× the bytes received until the address is proven (QUIC's own rule).
2. Only dial addresses that existing relays have already validated.
3. One small probe per unproven address, with a global budget.
4. Hop limits and no loops: a circuit can never be extended through itself.

**Sybil resistance.** In 2021 one actor was found to have run over 900 Tor relays. Keys are free, so counting keys means nothing.

| Defence | Effect |
|---|---|
| A circuit never uses two relays from one operator, network block or hosting provider | One big attacker has to look like many |
| Bandwidth is measured by others, never self-declared | No claiming 100 Gb/s to attract traffic |
| New relays earn roles with age; guard is the last one | An attack becomes slow and expensive |
| [Tests and reports](#reporting-a-bad-helper) | Failing or lying helpers lose their role |
| Statistical checks for relays that appear and change together | Finds families that don't declare themselves |

**Who may become a helper?** Helpers are the backbone: without them there is no hidden service, no way around a bad NAT and no level 2 or 3. So who gets in matters, and each network decides. Policies can be combined as "any of these", for example "invite, or pay".

| Policy | How a helper gets in | Fits | Weak spot |
|---|---|---|---|
| **Open** (main network) | Signs up with its key and a [proof-of-work](#proof-of-work-one-standard), free | Public networks | Anyone includes attackers, so trust is earned slowly |
| **Invite** | A trusted helper or the owner signs an invitation, limited in number and time | Communities | One careless member lets in a group |
| **Approval** | Applies, and the owner says yes or no | Clubs, companies | Slow, and the owner knows every operator |
| **Fee** | Pays once per key, and is listed after the payment **settles**, as with names. The relay only shows the registry's invoice and contains no payment code | Commercial networks, spam control | Keeps out pranksters, not a rich attacker. It also keeps out volunteers. A card payment tells the owner, and anyone who can compel the owner, who runs each helper |
| **Closed** | Only keys the owner has listed | Family, company | Few helpers, all known to one person |

| Rule for every policy | Why |
|---|---|
| Getting in is only the start. New helpers are still measured, earn roles with age, and are kept apart by operator and provider | Paying or knowing someone proves nothing about intent |
| A fee buys entry, never a better position | Otherwise an attacker buys the first hop |
| A helper, the one that invited it, and helpers sharing an inviter up to two steps back are one family and never share a circuit. Invitations signed by the owner start separate families. Only a helper with the guard role may invite | An invitation chain can be one person, and must be slow to build |
| Witnesses turn invitations into a family number. The list never says who invited whom | In a dangerous place, the invitation graph is a list of suspects |
| When witnesses remove a guest, the inviter's invitations pause for 90 days 🎯, and end at the third | Makes people careful, without letting one planted guest silence an inviter |
| Unlike names, helpers **can** be removed, by the witness quorum and with a public reason | A bad helper is a danger to others |
| The policy decides who is *listed* in this network. A helper may serve several networks with different policies | Same opt-in signature as always |
| Loosening the policy takes 30 days 🎯 and can be [vetoed](#-one-codebase-many-networks). Tightening it doesn't throw out existing helpers | A stolen owner key can't open the door overnight, and people who lend machines get no surprise |

```bash
frontier relay --join frontier                      # open
frontier relay --join pirates --invite <code>       # by invitation
frontier network policy --relays invite,fee         # for the owner of a network
```

**A closed or small network hides less.** If one person approved every helper, that person may be able to see both ends. The client shows this, and level 3 warns when a network has too few independent operators.

### Reporting a bad helper

A report button alone would be a weapon: attackers would report honest helpers until only their own are left. So **a report never punishes. It triggers a test, and only proof or repeated tests have consequences.**

| What it did | Can it be shown? | What happens |
|---|---|---|
| Signed two contradicting statements | **Proof.** Anyone can check it | Removed at the next list |
| Is slow or unreachable | **Testable.** Separate measuring nodes send test traffic; witnesses only co-sign the results | Loses its role until tests pass again. Never removed for this: a flooded helper is a victim |
| Damages traffic, or lies about its speed | Testable, same way | Probation, then removed by the quorum, with a public reason and a right to appeal |
| Treats some services or countries worse | Testable, if tests come from many places | Same |
| Quietly records who connects | **Cannot be seen from outside** | No report system helps. Protection comes from design: no helper sees enough, and operators are kept apart |

**Your own client doesn't wait for anyone.** It avoids a failing helper at once. But it changes its first hop only rarely, even when annoyed: otherwise an attacker would break the honest ones until you land on theirs.

**The game, and the move against it**

| A cheater's move | Counter-move |
|---|---|
| Report rivals with a thousand fake identities | Neither the number of reports nor who sent them counts. A report carries no identity, can't be linked to another one, costs a small [proof-of-work](#proof-of-work-one-standard), and only moves a helper forward in the test queue |
| Flood an honest helper, then report it, so that it fails the test | Being overloaded costs a role for a while, never the place in the list. Test times are random, and a report doesn't set them |
| Behave for testers, cheat others | Middle and service-side helpers can't tell tests from normal circuits. **A first hop sees who is testing**, so it is tested from many ordinary addresses. One that cheats only chosen visitors can still pass; what limits it is the design, not the test |
| Get caught, come back under a new key | New helpers start at the bottom. Starting over must always cost more than behaving |
| Be good for a year, then strike | Trust falls much faster than it rises, and no operator ever carries more than a small share 🎯 |
| Run many helpers that vouch for each other | Helpers never rate each other. Families and providers are kept apart |
| Bribe or pressure the judges | 5 of 7 witnesses, public reasons. Anyone can repeat the tests |
| Report to learn who uses which path | A report names the helper, the kind of problem and the day. Never the circuit. It is sent later, through a different path |
| Accuse for money | No rewards for reports. Payment would create accusations |

The aim is simple: **honest work is the most profitable strategy, and cheating earns little before it is noticed.** How well the numbers hold is a question for `sim/`, with attackers who play all of these moves.

In plain use: `frontier report <helper>` or one tap, with "slow", "broken" or "suspicious". `frontier relay status` shows an operator their own standing and how to fix it.

**Incentives.** v1 pays nobody. Paying per byte invites fake traffic, and a token attracts the wrong crowd. What we use: hosting in `direct` or `fast` runs an *unlisted* helper by default, with a small cap (never in `private`, where going on- and offline together would expose the host); large services bring their own ingress capacity; a network owner may fund servers from name sales.

## 🗂 Finding relays and services

| Need | Mechanism | Why not the obvious way |
|---|---|---|
| Which relays exist | A list co-signed hourly by a quorum of independent **witnesses** | An open DHT lets an attacker choose your relays. Sybil attacks on IPFS's DHT are published and work |
| One relay's keys | Fetched singly with a proof against that list (the Walking Onions idea) | 100,000 relays × 1216-byte keys is over 120 MB, too much for a phone |
| Where a service is | Signed descriptor in a DHT under a key that changes daily | Storage nodes cannot read it, or follow a key address from day to day |
| Nearby paths | Measured latency and regions | Global route flooding dies at scale |

Witnesses are a deliberate, visible bit of centralisation. They can refuse a relay; they cannot read traffic.

| Rule | Why |
|---|---|
| 7 witnesses, clients require 5 separate signatures | Any two groups of 5 share 3 members, so showing someone a different list takes 3 dishonest witnesses. With 3 of 5 it would take one |
| Individual signatures, not one merged signature | A witness that signs two versions convicts itself |
| A list is fresh for 24 h and usable for 7 days with a warning | Knocking witnesses offline must not switch off the network |
| Different countries and hosting providers, reachable only over Frontier | One court or one flood does not reach them all |

**What the DHT hides, and what it doesn't.** For an unregistered key address, storage nodes cannot link a slot to a service. Registered names are public, so anyone can compute the slot for each name; fetching through circuits and caching hide only *who* asks. The outer descriptor signature uses a blinded Ed25519 key and exists to stop junk. The inner part is encrypted and carries the full hybrid signature, because no standard way to blind ML-DSA exists that we know of.

## 🏷 Names: pay once, own forever

One registry per network. You send a public key and a payment, once, for life. After that nobody can take the name away, including the registry.

**The ledger does not need a coin.** The registry is an append-only transparency log, the design that keeps web certificate authorities honest, plus rules that everyone checks.

| Property | How |
|---|---|
| Nobody can delete or reassign | The first valid entry for a name wins. Any later entry must be signed by its current owner. There is no delete operation to call |
| Nobody can rewrite history | Each log head commits to all earlier entries. Witnesses replay the rules and co-sign |
| Nobody can show two versions | Clients require 5 of 7 witness signatures |
| Nobody can show an *old* version | The log feeds a verifiable map, name → latest entry. A phone accepts a proof only under a head less than 24 h old 🎯 |
| Everybody keeps a copy | Any node can mirror it. A registration is ~200 bytes, so 100 million names is about 20 GB. A change carries its keys and signatures, about 5.3 KB, so mirrors can check every rule themselves |
| Lookups are light and private | Phones get a small proof instead of the full log, fetched over the overlay |
| It outlives the registry | Witnesses co-sign a dated head every day, with or without the registry, so proofs stay fresh. Owners can hand a signed change straight to the witnesses, who stop co-signing a registry that leaves it out for more than 3 days. After 30 days of silence the witnesses continue the log, only for changes signed by owners. Names keep working **and can still be repaired**; only new sales stop |

An EVM or Solana contract can replace the log through the same interface. If so, the contract must have **no admin and no upgrade key**; otherwise "nobody can delete" depends on who holds that key.

**An entry stores:** name · hash of the owner's keys · hash of the recovery key · minimum level. No addresses, no e-mail, no payment data.

**Where the service lives** is a separate record, signed by the owner, free to update and stored off the ledger. Newest version wins; old versions cannot be replayed.

**Life of a registration**

```mermaid
stateDiagram-v2
    [*] --> Committed: hash of name, salt, both keys, network ID
    Committed --> Reserved: reveal, name is free
    Reserved --> Paid: payment seen
    Paid --> Settled: payment can no longer be reversed
    Settled --> Logged: entry published and witnessed
    Logged --> [*]
    Reserved --> Expired: no payment in time
    Paid --> Expired: reversed or double-spent
    Expired --> [*]
```

**Payment is an adapter.** The network owner decides: Monero, Solana, EVM, cards, invite codes, free. An adapter does two things: *create an invoice* and *report a settled payment*, each exactly once. Relays and clients contain no payment code.

> ⚠️ **A name is irreversible and most payments are not.** Log only after *settlement*. In September 2025 Monero suffered an 18-block reorganisation, deeper than its 10-block lock, so "10 confirmations" is not final. Card payments can be charged back for months. Each adapter states its own settlement rule.

**Known problems, and what we do**

| Problem | Answer |
|---|---|
| Squatting. A 2015 study found 28 real sites among some 120,000 Namecoin names | Auctions for the shortest names, a reserved list at launch, prices that rise with volume. It softens the problem, it does not solve it |
| Lost key = lost name, forever | Recovery key made at registration and kept offline |
| Stolen key | The recovery key outranks the owner key, see below |
| Look-alike letters | v1 allows only `a–z 0–9 -` |
| The registry refuses to sell you a name | Run another network, or use the key itself as an address: it always works and costs nothing |
| The registry owner is a person who can be pressured | They can be made to stop selling. They cannot be made to delete |

**Key rules.** They are fixed in the genesis file, because they cannot be added later.

| Event | Rule |
|---|---|
| Owner key changes the owner or sells the name | Takes effect after a public delay (30 days 🎯). The recovery key can veto it, and a veto counts once a quorum of witnesses has it, whether or not the registry logged it |
| A service lowers its level, including hidden → public | Logged. 30 days 🎯 from the witnessed date, or at once with the recovery key |
| Both keys sign | Immediate |
| Recovery key changes | Only the recovery key can do that |
| Crypto suite retires | The recovery key is SLH-DSA in every suite and stays valid, so it can move the name to the new suite |
| A key address moves to a new suite | The old keys sign a successor record; clients follow it for at least 5 years |
| Recovery key is stolen | The name is lost. We say so before you pay |

**Why `.alt`?** `forum.frontier.alt`: the IETF reserved `.alt` for names outside DNS (RFC 9476). Invented endings such as `.wild` or `.frontier` can be sold by ICANN to someone else, and the 2026 round drew 1,615 applications. The `.alt` is always shown and always required: a shortened `forum.frontier` typed into a browser would go to whoever owns that ending.

## 🍴 One codebase, many networks

| Each network owns | Everyone shares |
|---|---|
| Its [minimum level](#who-picks-the-mode-public-by-choice-hidden-by-choice), name registry, price and payment method | The wire protocol and the code |
| Its [rules for helpers](#-helper-nodes), minimum crypto suite, witnesses | Relays that sign up for several networks |
| Its name: `alice.pirates.alt` | SDKs, tools, transports |

- A network is one signed **genesis file**: registry key, recovery key, witnesses, suites, and the **limits** of its rules. Its hash *is* the network ID, so it never changes.
- **What can change** lives in the network's own witnessed log, next to its names: the current helper policy, the current minimum level, the minimum version. They can only move inside the limits. Tightening is immediate. Loosening takes 30 days 🎯 from the witnessed date, can be vetoed with the network's recovery key, and each client asks its user once.
- **Labels can collide, IDs cannot.** Nobody hands out labels under `.alt`, so the first network you join claims its label on your device, and a second one with the same label needs a nickname. The main network's ID is built in; any other is joined by file or hash, never by label alone.
- Each network's witnesses sign that network's relay list.
- The network ID is mixed into each handshake. Traffic for one network cannot be replayed into another.
- Only the two ends learn which network a circuit is for. A relay that serves several networks can't tell which one a circuit is for.
- Private networks for a family or a company are the same thing, with an invite list.

## 🤝 Nobody owns it: networks of networks

There is no "the" Frontier. Anyone can start a network, there can be any number, and they can join up, as e-mail servers, Mastodon servers and Matrix servers do.

**Joining means recognising each other, never merging.** Two networks may both have a `forum`. Since every name carries its network, `forum.frontier.alt` and `forum.pirates.alt` live side by side and nobody loses theirs.

| Step | What happens |
|---|---|
| 1. Recognise | A network signs a short *peer record* into its witnessed log: the other's network ID, the label it goes by here, until when. It takes effect 30 days 🎯 after the witnessed date. **A label bound to one ID is never bound to another by the same network**: first entry wins, as with names |
| 2. Use | Your client can open names of the other network without joining it first. It checks them against **that** network's own log and witnesses, and remembers which ID the label meant |
| 3. Part | The network that signed ends it with public notice (30 days 🎯). The label stays retired. Anyone who added the other network themselves keeps it |

| Rule | Why |
|---|---|
| Recognition works in one direction at a time. Joining up is two networks each doing it | A small network can recognise a big one without asking |
| A label that suddenly means another ID is treated as a collision and needs a nickname | A stolen owner key can't redirect every link to a network |
| It is not passed on: A knows B and B knows C doesn't mean A knows C | One careless network can't bring in a hostile one |
| A peer record vouches for an ID and a label, not for names or content | No network can create or change names in another |
| A relay signs up for each network that lists it. A network that *adopts* a list gets those relays as they are | Recognising a network never volunteers anyone's machine. Adoption can, and donors are told so when they sign up |
| The user has the last word: add, rename or block any network | A network's politics don't decide what you can reach |

**What we learned from the others**

| From | We take | We avoid |
|---|---|---|
| **E-mail** | Anyone can run a server and still reach everyone | A few giants deciding whose messages arrive |
| **Mastodon (ActivityPub)** | Many communities with their own rules; the right to cut ties with a bad one | Identity tied to a server: when it closes, you start again. Here your key and name outlive every server |
| **Matrix** | Conversations copied to every participating server, so none can end them; shared, optional block lists | Copying and reconciling everyone's history, which is heavy. We share names and IDs, not content |
| **Nostr** | Your key is you; use any relay | No readable unique names, and lost keys with no way back |
| **IPFS, web3** | Content by hash; names as keys | Needing a coin to take part |

**Apps on top.** Mastodon, Matrix or Nostr servers could run as Frontier services: no public IP, and a name nobody can take from them. They expect normal domains and certificates, so each needs testing first.

**What "nobody owns it" means, honestly**

| Part | Who has power | What limits it |
|---|---|---|
| Code | Today: this project's maintainers | Apache-2.0: copy it and go your own way |
| Protocol | Whoever writes `spec/` | Public decisions, and two independent implementations before anything is final. Goal: a neutral foundation once other networks exist |
| One network | Its registry owner and witnesses | Can refuse sales and peers. Can't delete names, read traffic or stop you from using another network |
| The main network | Its founders, at the start | It has no special rights in the code beyond being the built-in default, and a fork can change that line |

## 🛡 DDoS

Principle: **an unproven packet costs us almost nothing, and an attacker something.**

| Layer | Defence |
|---|---|
| First packet | Short keyed check that requires knowing the relay's key, run in XDP on large relays. Failure means silence. In `https` the check hides in a field that TLS fills with random bytes anyway |
| Handshake | Stateless cookie first. No memory and no post-quantum maths until the address is proven |
| Circuit | Token buckets per peer and per circuit; fair queueing; load shedding, unproven traffic first |
| Service under attack | [Proof-of-work](#proof-of-work-one-standard) that rises with load, or tickets for known users who skip the queue |
| Ingress | Everyone gets a public set of ingress helpers, which we expect to lose under attack. **Clients with a ticket** (proof-of-work, payment or an account) get a small private set derived from that ticket (shuffle sharding). Without the ticket, free identities would reveal every ingress in minutes |
| Helpers | At least 3 ingress helpers per service, in different networks. A flooded helper drops the attacked service first |
| Origin | Hidden service: no public address, it dials out. **Public service: the ingress rows above don't apply.** It needs its own capacity, or goes hidden while under attack; its old address stays known, so it needs a new one, and coming back within 30 days takes the recovery key |
| Static content | Served by caches; the origin never sees the load |

### Spotting and stopping an attack on a helper

On Linux the first two steps run in the kernel through XDP, at the network card's driver: checked programs, no kernel module. Elsewhere the same rules run in normal code, more slowly.

| Step | When | What |
|---|---|---|
| 1. Drop | Every packet | No valid key check, no further work. Stops scanners and stray traffic, not someone who has read the relay list |
| 2. Limit | Every packet | Rate per proven sender and per service, plus **one total budget for replies to unproven addresses**. Such a reply is never larger than the question. Over budget: dropped, unanswered. All in fixed memory |
| 3. Notice | Within 1 s 🎯 | `frontierd` compares with the usual: new handshakes, failed checks, one service far above its normal |
| 4. React | At once, by itself | Tighter limits, [proof-of-work](#proof-of-work-one-standard) for newcomers, the attacked service's new traffic dropped first. Running sessions go on |
| 5. Relax | Minutes | Every block ends by itself; the operator sees what happened and why |

| Rule | Why |
|---|---|
| Never block an address that isn't proven | Senders can be faked. Attackers would make us block innocent people |
| Blocks by IP are short; longer ones go by key or ticket | Behind CGNAT, hundreds of homes share one address |
| A service can tell its own helper "drop this circuit" or "refuse this key or ticket". An address only in `shield`, and only briefly. Never another helper's address | Only the service recognises abuse of the game or shop itself. In `fast`, the address in front of its helper belongs to thousands of people |
| A helper never acts on such a request for another service | Otherwise blocking becomes a weapon |

### Proof of work: one standard

Wherever a stranger can ask for something for free, the same puzzle puts a price on it. One format, one implementation, one review: `spec/pow.md`.

| Used for | When |
|---|---|
| New connections to a helper or service | Only under load; normally zero |
| Tickets for a private ingress set | Always, small |
| Reserving a name | Always, small |
| Signing up as a helper in an open network | Once, larger |
| Reporting a helper | Always, small |

| Part of the standard | Choice |
|---|---|
| Puzzle | Leaning Equi-X, as used by Tor. Open: its code is LGPL-3.0, which doesn't fit a library built into closed apps, and its fast path needs to create code at run time, which iOS and our own sandbox forbid. See [open questions](#-open-questions) |
| Tied to | Purpose, who is asked, and a fresh value: minutes for connections and tickets, a day for names and helper sign-up, so a Raspberry Pi can finish. Also the network ID when a service, registry or witness is the one asked, never when it is a helper, which must not learn it. Also the asker's proven address or key where there is one. Work for one thing can't be used for another or stored up. Through `fast` and `private` someone else can solve it: there it prices a request and identifies no one |
| Effort | A bid: more work goes ahead in the queue. The price follows the load by itself |
| Used once | A small sliding memory of recent solutions |
| Order | After the address is proven, before any expensive step |
| Ceiling | About 5 s on a cheap phone 🎯. Above that, the service uses tickets or accounts |

**Limits.** A botnet computes for free on other people's machines, and a phone pays more in time and battery than a server. So it slows attackers down, never decides alone, and has an alternative (ticket, account, invitation) wherever a person could get stuck. It creates no coins and secures no ledger.

**What this cannot do.** The public record is 31.4 Tb/s (2025). Nobody's protocol saves a 1 Gb/s server from that: packets fill the cable before any code runs. Frontier makes the target hard to find, cheap to replace and spread out. Absorbing a flood still takes real capacity. And **an attack on a service is an attack on its helpers**, including the neighbours they host.

## 📈 Scale: the arithmetic

For 100 million users, 5–10% online at peak, 0.5–1.5 Mb/s each: **2.5–15 Tb/s** of useful traffic.

| | `fast` | `private` |
|---|---|---|
| Relay traffic | 5–30 Tb/s | 15–90 Tb/s |
| 10 Gb/s relays needed, run at half load | 1,000–6,000 | 3,000–18,000 |

What follows:

- **Volunteers cannot carry the next Amazon.** Donated relays give reach, bridges and path diversity. Big services pay for their own ingress, as they pay a CDN today, and give up hiding their visitors from helper A.
- **Packets hurt before bytes do.** 10 Gb/s of full cells is about a million packets per second. Small messages are worse, since each fills a cell. Hence batching and XDP.
- **Traffic that is not relayed is the cheapest.** Direct paths and caches decide the bill. Hole punching succeeds about 70% of the time in the largest public study, so plan for relaying the rest.
- **No global state per user.** Nothing in the design lists users or floods their movements.

| Relay class | CPU | RAM | Link | Role |
|---|---|---|---|---|
| Home, Raspberry Pi 4 and up | 2 cores | 512 MB in the machine, [under 64 MB used](engineering.md#-budgets) 🎯 | 20–100 Mb/s cap | Bridge |
| Server | 4–8 cores | 8 GB | 1–10 Gb/s | Middle, ingress |
| Backbone | 32+ cores | 64 GB | 25–100 Gb/s, XDP | Ingress for large services, cache |

Specs are estimates until we benchmark.

## 🎯 Threat model

| Adversary | `direct` | `fast` | `private` |
|---|---|---|---|
| Wi-Fi owner or ISP reading traffic | ✅ | ✅ | ✅ |
| ISP learning which service you visit | ❌ sees the service's IP | ✅ unless an app keeps a clearnet fallback | ✅ |
| Service learning your IP | ❌ | ✅ in apps and protected browsers; ❌ in an ordinary browser, one image from a normal website is enough | ✅ locked app only |
| Client learning the service's IP | ❌ | ✅ | ✅ |
| One malicious relay | ✅ none in the path; ⚠️ if relayed, the service's helper sees both IPs | ⚠️ A learns your IP and which services B hosts; B learns the service's IP | ✅ |
| Two colluding relays in your path | – | ❌ | ⚠️ depends on which two |
| Someone watching both ends | ❌ | ❌ | ❌ padding only raises the cost |
| A future quantum computer reading old recordings | ✅ | ✅ | ✅ |
| Registrar takes the name away | ✅ | ✅ | ✅ |
| Hosting provider is found and pressured | ❌ the IP is in a public record | ⚠️ every B it used knows the IP | ✅ |
| Malware on your device, or logging in with your real name | ❌ | ❌ | ❌ |

`shield` is `direct` for the visitor (the service can learn your IP) and `fast` for the service's address, except that its own helper knows it.

**C++ is part of the threat model.** It parses hostile input from strangers. The price of choosing it:

| Control | Detail |
|---|---|
| Hardened standard library in production | Google measured about 0.3% average cost |
| Every parser is fuzzed continuously | No fuzz target, no merge |
| Process separation | The process that reads packets never holds long-term keys; seccomp and Landlock sandbox |
| Embedded apps: smaller attack surface | There is no process separation inside someone else's app. The SDK has no relay, directory or DHT-serving code, and uses a sandboxed process where the system offers one |
| A minimum version, carried in the witnessed relay list | Old apps that embed an old SDK are refused after 90 days' notice, and the SDK tells the app to update. Otherwise no bug or old suite could ever be retired |
| `std::span` and typed reads, no raw pointer arithmetic in parsers | Enforced by lint |
| Reproducible builds; releases signed by a quorum of individual keys and recorded in the witnessed log | The version already installed checks a new package against the log **before** it goes in, through every channel (apt, Docker, stores where possible). A new build can't be trusted to check itself. The very first install trusts the repository key |

**Content and responsibility.** The network has no delete button, and nobody is forced to carry or store anything. Relays cannot see content. Cache operators choose what they host, and any client or cache can subscribe to signed block lists. The choice sits with each person, never with the network as a whole.

## 🧰 Hosting and using it

Planned experience on Ubuntu, nothing here exists yet.

**1. Install and join.** From a signed apt repository, so updates arrive with the rest of the system.

```bash
sudo apt install frontier     # after adding our signed repository
frontier up                   # joins the main network; starts again at boot
```

**2. Pick another network, if you want one.** A link or QR code carries one helper's address, its identity and the network ID. That is all it takes: any helper can bring you in, and the ID stops a fake network from posing as the real one.

```bash
frontier join frontier://pirates/...   # shows name, price and rules, then asks
frontier networks                      # list, switch, leave. Several at once is fine
```

**3. Browse.** Free, no account.

```bash
frontier open forum.frontier.alt       # or type it in a configured browser
```

A bare `forum` works only with `--net`, and the full name is shown first. Otherwise a second network could answer for a name the first one doesn't have.

**4. Host.** Also free: the key is the address. **You pay once only if you want a name.**

```bash
frontier serve 3000                    # localhost:3000 → a long key address, right now
frontier name buy forum                # price → invoice or QR → waits for settlement
frontier serve 3000 --name forum       # forum.frontier.alt, for life
```

| `frontier name buy` does | So that |
|---|---|
| Checks the name and shows the one-time price before anything else | No surprises |
| Makes the recovery key and makes you save it **before** paying | Losing the laptop does not lose the name |
| Reserves the name for a short time (15 min 🎯) in return for a small proof-of-work, then shows the payment methods | Nobody grabs it while you pay, and nobody blocks it for free. A name that expired unpaid twice is sold pay-first |
| Survives a closed terminal or a reboot | A paid name always arrives |

The payment covers the name. The site still runs on your machine and is online while that machine is, unless you use [caches](#-edge-cache-and-offline) or rent a server from anyone.

**5. Help others, or reach your own machines.**

```bash
frontier relay --max 50mbps --bridge   # donate bandwidth
frontier ssh box.alice.frontier.alt    # your own computer, from anywhere
```

The same five steps are five buttons in the device app. `frontier doctor` explains in plain words what is wrong and how to fix it.

| Way in | For | Order |
|---|---|---|
| SOCKS5 and HTTP proxy, with a password per app | Browsers and apps, no admin rights. The password also keeps apps on separate circuits | 1st |
| Local web gateway, `forum-frontier.localhost` | Ordinary browsers | 1st |
| Docker image / sidecar | `docker compose` services get a name without opening a port | 1st |
| `libfrontier`, C ABI | Everything else is built on it | 1st |
| `frontier0` network interface (TUN) | Any TCP or UDP program unmodified: SSH, databases, mail | 2nd |
| SDKs: Swift, Kotlin, TypeScript, then Rust, Go, Python, Ruby | Apps that [embed the network](#-invisible-inside-apps) | 2nd |
| Other devices: browsers, routers, TVs, gadgets | See [any device](#-any-device-one-library) | 2nd–3rd |
| Device app | Phones and laptops, with [split tunneling](#-devices-and-split-tunneling) | 2nd |
| nginx module | Operators who already run nginx. The sidecar covers the need first | 3rd |
| XDP fast path | Large relays | 3rd |
| Linux kernel module | Only if measurements show that TUN is the bottleneck | Maybe never |

```cpp
auto net  = frontier::join("frontier");
auto chat = net.dial("chat.alice", frontier::mode::fast);
chat.send("howdy");
```

**How old programs work.** The client answers lookups itself and gives each name a private local IPv6 address, valid only on that machine. SMTP works between Frontier servers because the client also answers mail lookups. Mail to Gmail does not: that needs an exit, and we don't have one.

### Where it lives in the system

**One background service per device.** It answers `.alt` names and carries the traffic through a virtual network card, so every program works without knowing about Frontier: browsers, mail, games, SSH. Nothing is loaded into other programs.

| System | How | Not |
|---|---|---|
| Linux | `frontierd` as a systemd service, TUN, `.alt` routed to it by systemd-resolved | Kernel module: one bug takes down the machine |
| Windows | Windows service with the Wintun card, `.alt` sent to it by a name-resolution rule | DLL inside other programs: fragile, and antivirus treats it as malware |
| macOS, iOS | Network Extension | Kernel extension |
| Android | App using `VpnService`; a library for apps that embed us | Root |

This solves *reaching* `.alt` in any program. Browsers still need the steps below for secure pages, the badge and blocking outside content.

**Gateways: nothing to install at all.**

| Gateway | How you join | Who can see what |
|---|---|---|
| **Home box** (router, NAS, Raspberry Pi) | Join its Wi-Fi. Phones, TVs and consoles in the house can open `.alt` names | Its owner can see which services you open, and any content the app doesn't encrypt itself |
| **Your own box, from anywhere** | Scan a QR code with the standard WireGuard app; it carries a preshared key per device. Only traffic to `.alt` addresses goes to your box, **and so does every name lookup the phone makes while the tunnel is on**. Always level 2 or higher. With the tunnel off, a `.alt` link leaks to the normal DNS. Works before we have a phone app | Its owner sees every site name the phone looks up, the services you open and unencrypted content. Phone to box is WireGuard, not our hybrid handshake: against a future quantum computer it is safe only while the QR code stays secret |
| **Public web gateway**, `forum.gateway.example` | A normal link in any browser. Good for showing a site to someone new | Its operator can see **everything**, including passwords, and your IP |

- A gateway lets people *into* Frontier. It is not an exit: nobody reaches normal websites through it.
- Public gateways are read-only by default, show a banner saying who runs them, and serve only services that allow it. They never serve a service that requires level 2 or higher.
- Anyone can run one, and its operator answers for what it shows, like any website. `frontierd` never runs one unasked.
- Devices with the client skip the home box and keep their own end-to-end encryption.

**More easy ways in, by effort.** Ideas to test with users, not promises.

| Idea | Why it could spread |
|---|---|
| Share link: opens through a public gateway, then offers the app | The first visit needs no install |
| Phone as a gateway: its hotspot brings friends in | Spreads in person |
| Plugins: WordPress, Godot, Unity, Docker Compose, Home Assistant | Hosts are already there. "Publish on Frontier" is one button |
| Ready-made image for a Raspberry Pi or travel router | Plug in, scan, done |
| Web client in WebAssembly | A link is the app. The site serving it must be trusted |

### Browsers: no fork

A fork means shipping someone else's security fixes within days, forever. We own a thin layer around browsers that others maintain.

| Step | What | Covers |
|---|---|---|
| 1 | **Local gateway.** `forum-frontier.localhost` in Chrome, Edge and Firefox; Safari only where it resolves `*.localhost` | Works on day one, nothing to install in the browser. Level 1 only for an address you opened yourself, level 2 for anything a page loads. No badge, no blocking of outside content |
| 2 | **Extension** for Chrome, Edge and Firefox, talking to `frontierd` | `.alt` links, the badge, blocking of outside content, level per site. Typed names are safe only from step 3 |
| 3 | **"Open in Frontier" window**: the installed browser started with its own clean profile, our extension and proxy already set | Keeps Frontier browsing apart from normal logins and cookies |
| 4 | **Phone app with the system's web view**, sent through our proxy | iOS 17 and later, and Android, where extensions are limited. Apple and Google patch the engine |
| Level 3 | **A hardened browser someone already maintains**, such as Mullvad Browser (Tor Browser without Tor), pointed at our proxy | Hiding the IP is useless if the browser itself is recognisable. Needs their agreement and our tests. Desktop only: we know of no such browser for phones |

- **Why not only an extension?** Browsers switch features off on pages they don't consider secure, and no public authority issues certificates for `.alt`. They generally do treat `*.localhost` as secure, so the gateway stays underneath. Firefox made an exception for `.onion`; asking for one for us is a long shot worth taking later.
- **One label per name.** `forum.frontier.alt` becomes `forum-frontier.localhost` (a hyphen in a name is doubled). With `forum.frontier.alt.localhost`, all names would count as one website, and any of them could set cookies for the others. Our gateway also strips `Domain` from cookies. This shape ends up in bookmarks, so it is settled before the first release.
- **The gateway answers only its own browser.** Websites can also call `localhost`, so it needs a per-profile secret and checks where each request comes from.
- **Extension limits are real.** Stores can remove it, and Chrome restricts what extensions may block. Where blocking isn't possible, the proxy of step 3 refuses outside addresses instead.
- **To be tested per browser in phase 2**: secure pages, secure DNS bypass, WebRTC leaks, and the badge.

## 📱 Devices and split tunneling

Installs like a VPN app: one switch, on phones and computers. It differs in one way. A VPN sends **everything** through one company. Frontier has no exits, so **only Frontier traffic enters it**, and the rest of the internet works as before, at full speed.

| Rule set | What enters Frontier | For |
|---|---|---|
| **Names** (default) | Only `.alt` names that belong to networks you joined | Everyone |
| **Per app** | The apps you pick; others don't see Frontier at all | Separating work, bank and private use |
| **Locked app** | The app may reach Frontier **and nothing else**. Network down means blocked, never a fallback | `private` mode, sensitive apps |
| **Subnet** | A home or office network behind one of your own nodes | Reaching the printer, NAS or cameras |

**Where split tunnels leak, and the fix**

| Leak | Fix |
|---|---|
| A `.alt` lookup escapes to the normal DNS server | The client answers all `.alt` queries itself, and fails closed when it is off |
| A `.alt` page loads an image from a normal website, which sees your real IP | Blocked by default in every mode, by the browser extension and the device app. A browser set up by hand, without them, is **not** protected |
| A hidden page loads something from a *public* `.alt` service, which sees your real IP | The extension and the app know the page and enforce its level for everything it loads. The gateway and HTTP proxy can't see the page, so any request that didn't start in the address bar or on the same origin (`Sec-Fetch-Site` missing, or other than `none` and `same-origin`) gets at least level 2. SOCKS shows no headers: one login is one level, never level 1 for a browser |
| A `.alt` name typed in the address bar goes to the search engine (Chrome, Edge) or to DNS (Firefox), because the browser doesn't know the ending | The "Open in Frontier" window is set up so it never is. In a normal profile use links or the extension's keyword: a bare typed name is **not** protected, and setup says so |
| A browser with built-in secure DNS skips our resolver and sends the name to its DNS company | Browser policy where possible, otherwise that browser goes through the proxy |
| IPv6, WebRTC or a second interface goes around the tunnel | Firewall rules for locked apps, not only routes |
| The tunnel drops for a second and traffic falls back | Locked apps have no other route |

| Platform | Mechanism | Limit to design around |
|---|---|---|
| Linux | TUN, cgroup and nftables rules per app | Distribution differences |
| Windows | Wintun, per-app filtering (WFP) | Signed driver and installer |
| macOS, iOS | Network Extension | Tight memory limit on iOS; per-app rules there need a managed device |
| Android | `VpnService` with app allow and deny lists | One VPN at a time: Frontier and another VPN cannot both be on |

**What people already like in VPN apps such as NordVPN, and our version.** The device app should feel just as simple: one big button, three looks (**Speed · HTTPS · Stealth**), and everything else out of the way.

| VPN app feature | In Frontier |
|---|---|
| Quick connect | One button; the best path is chosen for you, without helpers where none are needed |
| Obfuscated servers | The `https` and `stealth` looks |
| Kill switch | Locked apps: no Frontier, no traffic |
| Split tunneling | On by default, per name or per app |
| Double VPN | `fast` already uses two helpers, and nobody sells you both |
| Onion over VPN | `private` mode |
| Mesh network between your own devices | `direct` mode and `frontier ssh` |
| Post-quantum encryption | Always on, not a setting |
| Auto-connect on unknown Wi-Fi | Same, plus "always disguise" on networks you choose |
| Ad and malware blocking | Optional block lists you subscribe to |
| Pick a country, watch foreign streaming | **No.** That needs exits. Frontier reaches Frontier services, not other websites |
| "We keep no logs, trust us" | Less to trust: no helper has both your address and the content |

Battery is a feature: one connection to a helper, no relaying on mobile data, sleep when idle.

## 👻 Invisible inside apps

The best outcome: **people use Frontier without knowing it exists.** An app links `libfrontier`, and its servers have no public address, no DNS, no certificate to renew. There is no VPN prompt, no admin right and no second app to install. Because the library works inside the app's own process, it also works alongside any VPN.

| A chat app, game, shop or bank app gets | Without |
|---|---|
| With hidden services: servers with no public address to attack or block | A DDoS contract and hostname rotation |
| Calls and transfers straight between users, with relay fallback | Running STUN and TURN servers |
| Connections that survive Wi-Fi → 5G | Reconnect logic |
| Post-quantum end-to-end encryption | Touching cryptography |
| Login by key | Passwords |

**Migration path for an existing app:** link the SDK → plug it into the app's HTTP client → keep the normal URL as a fallback, **which the SDK reports as status `clearnet`** → mark the service `no-fallback` when the numbers look good. Clients remember that mark and fail closed from then on, so nobody can force a downgrade by blocking us. Apps that choose `private` never have a fallback.

**Invisible does not mean secret.** Hidden proxy SDKs have turned millions of people's phones into other people's exit points. Ours cannot become that:

| Rule | Enforced by |
|---|---|
| An embedded client **never relays** for others | The relay code is not in the SDK build |
| It uses no one's data plan or battery beyond the app's own traffic | Same |
| The app can ask which mode is active and what it hides, and must not claim more | SDK API and licence-neutral guidelines |
| `direct` and `shield` show your IP to the other side, so an app never uses it silently | The developer must choose it in code; in the device app it is the visitor's setting |
| Every app has its own identity | No shared ID that could link a person across apps |
| No other program can borrow that identity | The SDK opens no local port; it plugs into the HTTP client inside the app. Where a socket is unavoidable it needs a random password per launch |

## 🔧 Any device, one library

**If it has a network connection, it should be able to speak Frontier.** We ship the libraries; others build the products.

The trick that makes it portable is a **core without I/O**: it never opens a socket, starts a thread or reads the clock. It takes packets and the time in, and gives packets and events out. Each platform adds a thin adapter. The same property lets `sim/` run thousands of nodes in one process and replay any bug exactly.

| Device | How it joins | Package | Profile |
|---|---|---|---|
| iPhone, iPad, Android | Library in the app, or the device app | Swift package, Maven | Full client |
| Windows, macOS, Linux | Library, CLI or device app; x86-64 and ARM64 | Installers, Homebrew, apt, npm, PyPI, crates | Full client, can serve and relay |
| Servers, containers | Daemon or sidecar | Docker, static binary | Everything |
| Home routers, NAS | Daemon for the whole home | OpenWrt package, NAS app | Gateway: devices that can't run our code get in through it |
| Smart TVs, set-top boxes, consoles | Library, where the platform allows native code | C ABI | Full client |
| Browsers | WebAssembly core over WebTransport, WebRTC or WebSocket to a helper | npm | Client only, through helpers that offer WebRTC, or WebTransport with a certificate hash from the relay list. The site that serves the page is trusted completely: it could change the code for one visitor |
| Raspberry Pi class, cars, drones, cameras | Library | C ABI, Yocto recipe | Client and service |
| Microcontrollers (ESP32, ARM Cortex-M class) | `leaf` profile | C source | Pins its **owner's** key, not a helper's. The owner signs a short helper list and firmware updates for it. Without an update path it is labelled "works until suite N retires" |
| Too small, or closed | Through a gateway on the same network | – | The last metres are not protected by Frontier |

| Rule | Why |
|---|---|
| One core, one C ABI, thin wrappers | Ten independent implementations mean ten sets of security bugs |
| Features are build profiles (`full`, `client`, `leaf`), not forks | A leaf still speaks the same wire protocol and the same suites |
| `leaf` keeps post-quantum encryption | Devices stay in the field for 15 years; they need it most. Memory cost is to be measured in phase 1 |
| The key belongs to the device and can be transferred or revoked by its owner | A gadget that outlives its maker's cloud keeps working |
| Every supported platform is tested in CI, and the others are labelled "community" | "Any device" without tests is a slogan |

## 💾 Edge cache and offline

- **Sites that outlive their server.** A static site is a signed manifest plus chunks addressed by hash. Any cache can serve a chunk, and the visitor checks it. Caches hold encrypted chunks for services that ask for that.
- **Cache nodes opt in** per service or per list. Relays never store content.
- **Store and forward.** Messages to someone offline wait, encrypted, at nodes that person chose, then arrive late rather than never.
- **No internet at all.** Two phones nearby, a village mesh, a USB stick: the same signed objects travel over any link.

## 🌳 Planned repo layout

| Path | Holds |
|---|---|
| `spec/` | Wire format and protocol, with test vectors. The source of truth |
| `core/` | C++23, no I/O: `crypto/` `wire/` `transport/` `circuit/` `directory/` |
| `platform/` | Sockets, clock, randomness and TUN per system: Linux, Windows, Apple, Android, WebAssembly, embedded |
| `libfrontier/` | C ABI and C++ header |
| `daemon/` | `frontierd`, the `frontier` CLI, proxies, TUN |
| `registry/` | Log, witness, payment adapters. Never linked into relays |
| `transports/` | Swappable tricks. `plain` and `https` are built in; everything works without this folder |
| `sdks/` | Thin wrappers over the C ABI |
| `deploy/` | Docker images, Compose examples, nginx module |
| `sim/` | Network simulator: thousands of nodes, loss, attackers |

Dependencies: libsodium ≥ 1.0.22, OpenSSL ≥ 3.5 for ML-DSA and SLH-DSA on full systems, a portable C implementation behind the same interface for `leaf` and WebAssembly, one QUIC library. Cloudflare's `quiche` is Rust, so the C candidates are ngtcp2 and picoquic.

## 🗺 Roadmap

A phase ends when its check passes, not on a date.

| Phase | Ships | Done when |
|---|---|---|
| **0. Paper** | Spec, threat model, simulator, QUIC spike, name and label check | Two people can implement the handshake from `spec/` alone and interoperate; an external cryptographer has reviewed the cell format and cipher IDs |
| **1. Link** | Suite 1 (hybrid, post-quantum), `direct` mode, NAT traversal, `libfrontier` on an I/O-free core | Two home machines connect; the core also builds for iOS, Android, WebAssembly and one microcontroller; every parser fuzzed for 72 h without a crash |
| **2. Serve** | Link styles `plain` and `https`, the module slot, helpers, `fast` mode, witnesses and the relay list, `shield` mode, helper policies open, invite, approval and closed, network minimum level (1–2), attack detection in normal code (XDP in phase 6), standard proof-of-work, helper tests and reports, `frontier serve`, apt repository, Docker, local browser gateway, **home box with WireGuard QR code** | Download to reachable service in under 60 s, behind NAT; a phone with only the WireGuard app opens a `.alt` name |
| **3. Names** | Transparency log, recovery keys, `frontier name buy`, peer records between networks, fee policy for helpers, payment adapters: free, invite, Monero | Someone buys a name and hosts under it on a fresh Ubuntu without help; the registry server is wiped, every name still resolves, and one owner replaces a key |
| **4. Reach** | **Share links through public gateways**, browser extension with the badge, first tricks (`webrtc`, `cdn`, reshaping), bridges, invitations, device apps with split tunneling, embeddable SDKs | Connects from networks that block UDP and unknown protocols. A leak test finds zero packets outside the tunnel for a locked app |
| **5. Private** | Six-hop mode, network minimum level 3, guards, vanguards, padding | External crypto review published, findings fixed |
| **6. Scale** | XDP, caches, shuffle sharding, multipath | Simulated 100,000 relays; one relay sustains 10 Gb/s |

Until phase 5 is done, the README and the client say plainly: **not for situations where being identified is dangerous.**

## 🚫 Rejected ideas

| Idea | Why not |
|---|---|
| Our own browser fork | Endless security patching for a small team. Thin layer on browsers others maintain |
| Exit nodes | Donors would carry other people's abuse. It is the promise that makes donating safe |
| Post-quantum "in phase 3" | Breaks the wire format and leaves early traffic recordable |
| Magic bytes and network ID in each packet, to filter junk cheaply | One firewall rule blocks the network. A keyed check filters as well and shows nothing |
| Waiting 10 Monero confirmations, then minting | Already been exceeded in practice |
| Mix-and-match algorithms, crypto plugins loaded at runtime | Untested combinations, downgrade attacks, supply-chain risk |
| Own blockchain with a coin | A small chain is cheap to attack, and the coin becomes the product. A witnessed log gives us what we need |
| Pay-per-byte relay rewards in v1 | Rewards fake traffic |
| A DHT as the only source of relays | Attackers get to pick your path |
| Linux kernel module early | Kernel code can't be C++, must be GPL-compatible, and is fatal when wrong. User space is fast enough |
| Flat mesh routing for everyone | Yggdrasil's tree is excellent for reach but exposes topology. Anonymity needs chosen paths |

## ❓ Open questions

Each gets a decision record in `docs/decisions/` before the phase that needs it.

| # | Question | Leaning | Blocks |
|---|---|---|---|
| 1 | Which QUIC library? | Spike ngtcp2 and picoquic: multipath, datagrams, licence, and whether the TLS handshake can be replaced. `plain` uses our hybrid handshake as the QUIC handshake; `https` keeps genuine QUIC-TLS outside with ours inside, or it could not pass for HTTP/3 | Phase 0 |
| 2 | `private` cipher for lossy datagrams | Wide-block with a per-packet tweak and its own cipher ID; find the reviewer now | Phase 0 design, phase 5 ship |
| 3 | Is "Frontier" usable as a name? Frontier is also a US internet provider, owned by Verizon since 2026-01 | Trademark search now. Choose the `.alt` label separately: it ends up inside lifetime names and can never change | Phase 0 |
| 4 | Secure pages in normal browsers | [No fork](#browsers-no-fork): `*.localhost` gateway, then extension, then a separate window. No local certificate authority | Phase 2 |
| 5 | Who are the first witnesses? | 7 independent parties, 5 signatures, different countries and hosts | Phase 2 |
| 6 | Legal duties of the registry owner: payments, sanctions, trademarks, EU Cyber Resilience Act | Ask a lawyer before running a public relay list, and about "we cannot delete" in particular: a trademark order against a name is the likely first test | Phase 2 |
| 7 | Lifetime names and squatting | Rules go in the genesis file, since sales can't be undone: auction for names up to 4 characters, reserved list, price rising with volume per buyer | Phase 3 |
| 8 | Padding: how much is worth it, in `fast` too? | Measure in `sim/` against published attacks | Phase 2 for `fast`, 5 for `private` |
| 9 | Let people send normal web traffic through **their own** server, as a personal VPN? | Separate program, own devices only, never part of `frontierd`. It must not blur the no-exit promise | Phase 4 |
| 10 | How do networks recognise each other, and who looks after the protocol later? | Signed one-way peer records, not passed on; a foundation once there are independent networks | Phase 3; the genesis file must leave room for it in phase 0 |
| 11 | How many independent operators does level 3 need before the client stops warning? | Derive it in `sim/` from the share of captured circuits; don't guess a number | Phase 5 |
| 12 | How fast should a helper's trust rise and fall, and what share may one operator carry? | Simulate all the cheater's moves; pick values where cheating loses | Phase 2 |
| 13 | Which puzzle for proof-of-work? | Equi-X written from its specification, or a licence grant from its author, or another puzzle. Must run without run-time code and be measured on a cheap phone | Choice in phase 0, ships in phase 2 |
