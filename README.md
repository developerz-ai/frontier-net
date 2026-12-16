<h1 align="center">🤠 Frontier</h1>

<p align="center"><strong>A new internet on top of the old one. Names nobody can seize, servers with no public address, post-quantum encryption from the first release.</strong></p>

<p align="center">
  <a href="docs/idea.md">blueprint</a> ·
  <a href="docs/engineering.md">engineering</a> ·
  <a href="docs/prior-art.md">prior art</a> ·
  <a href="docs/idea.md#-roadmap">roadmap</a> ·
  <a href="docs/idea.md#-open-questions">open questions</a> ·
  <a href="CLAUDE.md">for agents</a>
</p>

> [!WARNING]
> **Design stage. There is no code to run yet.** The commands below show the goal. Even after the first releases, don't rely on Frontier where being identified is dangerous until its private mode has passed an external cryptographic review.

## What it is

Frontier is an open-source overlay network: it runs over your normal connection and gives apps a private internet of their own.

- **Host from anywhere.** Put a site, game server or API online from a laptop behind a home router or a carrier's CGNAT. No public IP, no open port, no certificate, no CDN account.
- **Fast, or disguised.** The fastest link is the default. One switch makes it look like ordinary HTTPS, and swappable modules add stronger tricks. No disguise lasts forever, so they are built to be replaced.
- **Own your name.** Register once, keep it for life. The registry can refuse a sale; it cannot delete or reassign what is yours.
- **Hide only if you want to.** Public services connect directly, with no detours, for games, calls and shops. Hidden services and visitors go through helpers. `private` is for when it really matters. The app always shows what is hidden.
- **Keep the rest of your internet.** Split tunneling by default: only Frontier traffic goes through Frontier.
- **Invisible in apps.** Developers embed one library. Their users get the benefits without installing or learning anything.
- **Any device.** One library for phones, computers, servers, routers, browsers and small gadgets.
- **Light.** Designed to run on a Raspberry Pi, and to use every core of a big server with the same code.
- **Shield any server.** Put helpers in front of a website, API or game server: its address is not published, and unlike a classic CDN the helpers can't read the traffic. Visitors need Frontier or an app that includes it, and the helpers still see who connects.
- **Lend a hand safely.** Helper nodes pass encrypted traffic inside the network, within caps you set, and never visit normal websites for others.
- **Nobody owns it.** Any number of networks can exist and recognise each other, like e-mail or Mastodon servers, and your identity belongs to you and not to a server.
- **Run your own network.** Same code, your names, your price, your rules, your payment method.

## What it should feel like

```bash
sudo apt install frontier              # after adding our signed repository
frontier up                            # join. No account, no config file
frontier open forum.frontier.alt       # browse
frontier serve 3000                    # host what runs on localhost:3000, free
frontier name buy forum                # want a name? Pay once, keep it for life
frontier serve 3000 --name forum       # now it is forum.frontier.alt
frontier relay --max 50mbps --bridge   # help others get through
```

```cpp
auto net  = frontier::join("frontier");
auto chat = net.dial("chat.alice", frontier::mode::fast);
chat.send("howdy");
```

## How it works

```mermaid
flowchart LR
    U["You"] -- "knows you,<br/>not the content" --> A["Helper A<br/>your pick"]
    A --> B["Helper B<br/>service's pick"]
    S["Hidden service"] -- "dials out,<br/>no open ports" --> B
    N[("Name log<br/>mirrored by anyone")] -. "name → key" .-> U
```

Each helper removes one layer of encryption and passes the rest along. Neither can read the content. Frontier takes the best part of each network before it, along with the lesson it learned the hard way:

| From | We take |
|---|---|
| Tor | Layered circuits, hidden services, proof-of-work under attack |
| Yggdrasil | Your address is your key; zero configuration |
| WireGuard | Small, strict, silent to strangers |
| Tailscale, iroh | Dial a key, punch through home routers |
| Cloudflare | Hide the origin, drop junk early, cache at the edge |
| Certificate Transparency | A public log nobody can quietly rewrite |
| Namecoin, ENS, Handshake | Names as keys, and how squatters ruin them |

## What it won't do

- **No exit to the normal web.** Frontier is not a VPN for other websites.
- **No magic anonymity.** Someone who can watch both ends of a connection can link them, in any low-latency network.
- **No coin.**

The [blueprint](docs/idea.md) lists every limit next to every promise.

## Status and roadmap

| Phase | Result |
|---|---|
| **0. Paper** ← now ([plan](docs/plans/2026/12/17/101-phase-0-paper/overview.md)) | Spec, threat model, simulator |
| 1. Link | Encrypted connections between two home machines |
| 2. Serve | Hidden services through helpers, Docker image |
| 3. Names | Lifetime names, payment methods plug in |
| 4. Reach | Censorship resistance, device apps, SDKs |
| 5. Private | Reviewed high-anonymity mode |
| 6. Scale | 100,000 relays in simulation, one real relay at 10 Gb/s |

## Contributing

The most useful thing today is to **break the design**. Read the [threat model](docs/idea.md#-threat-model), find a promise we cannot keep, and open an issue with the attack. Cryptographers: the [circuit cipher](docs/idea.md#-cryptography) is where we need you most.

## License

[Apache-2.0](LICENSE), for its explicit patent grant: anyone may build their own network on this.

Frontier is an independent project and is not affiliated with Frontier Communications or Verizon.
