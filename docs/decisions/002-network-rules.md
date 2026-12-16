# 002: A network fixes limits forever and changes rules inside them

Status: accepted
Date: 2026-12-17
Supersedes: –

## Context
Each network chooses who may run helpers, its minimum level and which other networks it recognises. The network ID is the hash of the genesis file, so anything in that file can never change. Rules that can change need another home, and a stolen owner key must not be able to loosen them quietly.

## Decision
- The genesis file holds keys, witnesses, suites and the **limits** of the rules.
- Current helper policy, minimum level and minimum version live in the network's own witnessed log, so a network that adopts another's relay list keeps its own rules. Tightening is immediate. Loosening takes 30 days, can be vetoed with the recovery key, and each client asks once.
- A circuit uses only the relay list the genesis file names: the network's own, or one adopted by ID.
- The minimum level also covers its members when they visit other networks.
- Networks recognise each other through one-way peer records in the witnessed log. A label is bound to one ID for good.

## Alternatives considered
- **All rules in the genesis file**: why not: a change of policy would create a new network and break every name.
- **All rules freely changeable by the owner**: why not: one stolen key opens a closed network.
- **One relay pool for all networks**: why not: anyone could start a network and bring in their own relays, so no helper policy would mean anything.

## Consequences
- Easier: networks can adjust without losing their names.
- Harder: small networks have small crowds to hide in, unless they adopt a bigger list.
- Cannot be undone: ID rule, log format, label binding, family numbers. They freeze in phase 0.
- Revisit when: `sim/` shows that typical lists are too small for level 3.

Extends [001](001-privacy-is-a-level.md): the strictest of network, service and visitor wins.
