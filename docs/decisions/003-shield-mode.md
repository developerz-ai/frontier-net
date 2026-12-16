# 003: One-helper `shield` mode for services that need protection, not secrecy

Status: accepted
Date: 2026-12-17
Supersedes: –

## Context
A game server wants its address hidden from attackers. Its players don't hide. `fast` protects both and costs two helpers; `direct` protects neither.

## Decision
Add `shield`: visitor → a helper chosen and trusted by the service → service. For the visitor it counts as level 1. The helper is never a volunteer from the public list.

## Alternatives considered
- **Use `fast`**: why not: a second helper adds delay and cost without giving players anything they asked for.
- **Any listed helper as the shield**: why not: a stranger would see visitors' and the server's addresses together.
- **Leave it to existing DDoS services**: why not: they need public addresses, names and contracts, which is what we remove.

## Consequences
- Easier: games, shops and APIs get a hidden address with one hop.
- Harder: one more mode to explain and test. The service must provide or rent helpers.
- Revisit when: measured delay of `fast` is within 5 ms of `shield`.
