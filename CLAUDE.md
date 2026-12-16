# Frontier

Overlay network in C++23: hidden services without a public IP, lifetime names on a witnessed log, hybrid post-quantum encryption, relays that never exit to the clearnet.

**Status, 2026-12: design only.** The repo is Markdown. There is no build, no test and no `bin/` yet. Never invent a command or claim something works; phase 0 comes first → [roadmap](docs/idea.md#-roadmap).

## Response rules
- Execute. No preamble, no restating the task.
- Lead with the answer. Reasoning after, only if non-obvious.
- Disagree when the user is wrong. State the correction once.
- Read before speculating. "I don't know, checking", then check.
- End summary: 1–2 sentences.

## Design doctrine (outranks instinct)

Defaults follow **fast → reliable → secure → private**. The order picks defaults; it never weakens what a mode promises.

| Rule | Fails when |
|---|---|
| Relays have no clearnet exit: the code is absent, not disabled | a flag could turn it on |
| No silent downgrade of mode, suite or split tunnel: fail closed | a `private` dial "falls back" to `fast` |
| Anonymity is a choice, encryption is not. Public service + level 1 visitor = `direct`; hosting is hidden unless `--public` | hops are forced on people who don't need them, or an address is published without being asked for |
| Hybrid post-quantum from the first release | a doc schedules it for later |
| Link style is a setting: `plain` (default, fastest), `https` (built in), `stealth` (swappable modules) | a magic number or network ID is sent in clear, a trick lands in `core/`, or a client drops from `https` to `plain` by itself on the same connection, or ignores "always disguise" |
| Whole crypto suites, compiled in | an API lets a caller pick a cipher |
| No custom cryptography ships without outside review | `private` mode loses its warning before the review |
| No state, no heavy maths before an address is proven | a handshake packet allocates memory first |
| The registry can refuse a sale, never delete or reassign a name | an admin or upgrade key exists, or a mirror can't verify a change itself |
| Rules that can't be added later live in the genesis file: key hierarchy, witness quorum, pricing limits | a name is sold before they are decided |
| Payments stay in registry adapters | a relay or client links payment code |
| Log a name after payment *settles*, not after N confirmations | a reversed payment leaves a permanent name |
| The core does no I/O: no sockets, threads or clock. Platforms are adapters | `core/` includes an OS header |
| Each network sets who may be a helper: open, invite, approval, fee, closed | a fee or an invitation buys a better position in circuits |
| The embedded SDK never relays for others | relay code is in the SDK build |
| A circuit uses only the relay list its genesis file names: its own, or one adopted by ID | a relay from any other list is used |
| One proof-of-work standard, bound to its purpose; never the only way in for a person | a feature invents its own puzzle |
| A report about a helper triggers a test, never a punishment | counting reports changes a helper's standing, reports can be linked to each other, or a flooded helper is removed as if it had cheated |
| Never block an unproven address | a faked sender gets someone else blocked |
| Every promise sits next to its limit | a doc says "anonymous", "unblockable" or "DDoS-proof" |

Reasons and rejected options: [docs/idea.md](docs/idea.md#-rejected-ideas). Do not re-propose a rejected idea without naming what changed.

## Vocabulary
One word per thing, in docs, code and UI.

| Word | Means | Not |
|---|---|---|
| helper / relay | Node that forwards cells. "Helper" to users, `relay` in code | jump node, exit |
| bridge | Unlisted helper for censored users | |
| service | Something hosted, reached by name or key | hidden server |
| mode | The path: `direct` `shield` `fast` `private` `mix` | tier |
| level | 1–4: the minimum a network, service or visitor asks for. The strictest picks the mode | mode |
| link style | How a connection looks from outside: `plain`, `https`, `stealth` | mode |
| suite | One numbered, complete crypto set | cipher list |
| witness | Independent co-signer of the name log and relay list | validator, miner |
| registry | The one seller of names in a network | registrar |
| peer record | One network's signed recognition of another | merge, bridge |
| genesis file | Signed definition of a network | config |

Programs: `frontierd` daemon · `frontier` CLI · `libfrontier` C ABI · `frontier0` interface · names `<name>.<network>.alt`.

## Working here

| When | Do |
|---|---|
| Choosing anything costly to reverse (wire format, crypto, ledger, public API, promises) | `/decide <question>`: ≥ 2 real options, then the Fable review |
| Changing a promise, mode or handshake | Skill `threat-check` |
| A claim about the outside world | Source and date in [prior-art.md](docs/prior-art.md). Unsourced: say so |
| A number | Show the arithmetic, cite it, or mark it 🎯 target |
| Planning a phase | `/planx <phase>` |

**Models:** design decisions and their review go to Fable (`decision-reviewer`). Everyday work uses the session model.

## Writing
- One topic per file, one owner per fact. Link instead of repeating.
- Tables for three or more rows. Short sentences. No marketing adjectives without a check.
- Date what will age (`2026-12`). Delete wrong docs.
- `README.md` is for people who have never heard of this: no jargon without an explanation.

## Git
- Branch → PR → green → merge. Never `--force`, never `git stash`.
- `git add` named paths only.
- Public repo: no secrets, private hosts, client names or personal e-mails.

## Where to look

| Need | Read |
|---|---|
| The design | [docs/idea.md](docs/idea.md) |
| Performance, memory, SIMD, budgets, planned scripts | [docs/engineering.md](docs/engineering.md) |
| Evidence, sources, other networks | [docs/prior-art.md](docs/prior-art.md) |
| Current work: phase 0 | [plan](docs/plans/2026/12/17/101-phase-0-paper/overview.md), tracked in its `status.yml` |
| Decisions and why | [docs/decisions/](docs/decisions/README.md) |
| C++ rules | [.claude/rules/cpp.md](.claude/rules/cpp.md), loads with C++ files |
| House standards | [gold-standards-in-ai](https://github.com/developerz-ai/gold-standards-in-ai) |

## Do not build
Exit nodes · a coin or own blockchain · pay-per-byte relay rewards · runtime crypto plugins · a kernel module before TUN is measured to be the bottleneck.
