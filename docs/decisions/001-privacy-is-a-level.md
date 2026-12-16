# 001: Privacy is a level each side chooses

Status: accepted
Date: 2026-12-17
Supersedes: –

## Context
The first draft sent everyone through two helpers. Games, calls and shops pay for that in delay, and most services have nothing to hide. The owner asked for public services, low latency and adjustable levels.

## Decision
Service and visitor each set a minimum level and the stricter one is used. Visitors start at level 1 (`direct` to public services). Hosting is hidden unless the owner says `--public`. A named service's level is in the witnessed log, and lowering it takes 30 days or the recovery key. Encryption is identical at every level. Details: [blueprint](../idea.md#who-picks-the-mode-public-by-choice-hidden-by-choice).

## Alternatives considered
- **Two helpers for everyone**: why not: delay and relay traffic for people who don't need it.
- **Public hosting by default**: why not: a home address published by accident can't be taken back.
- **The service alone decides**: why not: visitors could not protect themselves.

## Consequences
- Easier: games, calls, large public services; far less relay traffic.
- Harder: public services see visitors' IPs and can be flooded at their own address. Everything a page loads must inherit its level, in every client.
- Cannot be undone: addresses already published, IPs already seen.
- Revisit when: measured delay of `fast` is close enough to `direct` that hiding by default costs little.

Reviewed by `decision-reviewer` (Fable): accept with changes, twice. All findings were applied; the gateway cookie problem was solved with one label per name instead of the proposed filter.
