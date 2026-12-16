# 05: simulator

> Part of [overview.md](overview.md). Needs the skeleton from 02.

It answers design questions before real users depend on the answers, and later runs the real `core/` unchanged.

## Files
- `sim/`: event loop, virtual clock, seeded randomness, links, NATs, nodes
- `sim/scenarios/*.toml`: one file per question
- `sim/README.md`: how to run, and what the model leaves out

## Steps
1. Event loop with fake time. → verify: the same seed gives the same output hash twice, and on two machines.
2. Links with delay, loss, reordering and limited speed. → verify: measured values are within 1% of the settings over 1 million packets.
3. NAT types, including carrier-grade. → verify: each type passes a table of allowed and refused packets.
4. Two attackers: one who watches chosen links, one who runs a share of the nodes. → verify: the share of circuits they capture matches the calculated value for uniform selection.
5. First scenarios: cost of padding and size classes; latency of `fast`; effect of sticky first hops over 6 simulated months. → verify: each ends in one table in `docs/`.

## Done when
- 1,000 nodes and 1 simulated hour finish in under 10 minutes on an 8-core machine 🎯.
- `sim/README.md` lists at least 5 things the model ignores, so nobody quotes a result too far.
