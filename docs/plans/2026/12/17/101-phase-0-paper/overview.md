# Phase 0: paper

## Goal
Decide what can't be changed later and write it down so precisely that two people who never talk can build the same handshake. No product code.

## Context
- Phase and exit check: [roadmap](../../../../../idea.md#-roadmap). Rules: [CLAUDE.md](../../../../../../CLAUDE.md).
- The repo is Markdown only. Slice 02 adds the first code and the first commands; until then no `bin/` exists.
- Three one-way doors are open: name and label, QUIC library, `private` cipher. Their slices **start with `/decide`**.

## Slices

| # | Slice | Needs | Can run beside |
|---|---|---|---|
| [01](01-name-and-label.md) | Product name and `.alt` label | Owner | All |
| [02](02-build-and-quic-spike.md) | Build skeleton, QUIC library choice | – | 01, 03 |
| [03](03-wire-and-handshake-spec.md) | Wire format, suite 1, handshake, test vectors | 02's decision for the final framing | 01, 05 |
| [04](04-cell-format-review.md) | Cells, cipher IDs, outside review | 03 | 05 |
| [05](05-simulator.md) | Simulator | 02's skeleton | 03, 04 |
| [06](06-interop.md) | Two independent implementations | 03 | 05 |

## Done when
- Two implementations, written from `spec/` alone, complete a handshake with each other in both directions.
- An external cryptographer's report on the cell format and cipher IDs is in the repo, with every finding answered.
- Decision records exist for the three open doors.
- `sim/` replays a 1,000-node run bit for bit from its seed.

## Risks
| Risk | Plan |
|---|---|
| No reviewer found, or no budget | Start the search in week one. Phase 1 may start without the report; the format stays marked `draft` and nothing is released on it |
| Neither QUIC library lets us replace the handshake | Record it. Then `plain` needs its own framing, which is a new decision, not a patch |
| X-Wing is still an Internet-Draft | Pin the draft number in the suite definition. A changed final version becomes suite 2 |
