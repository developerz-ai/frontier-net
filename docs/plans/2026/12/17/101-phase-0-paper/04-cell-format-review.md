# 04: cells, cipher IDs, outside review

> Part of [overview.md](overview.md). Depends on 03.

## Files
- `spec/cells.md`: sizes, size classes, padding, commands
- `spec/circuit-ciphers.md`: the `fast` layers and the `private` wide-block construction, each with its own ID
- `docs/reviews/`: scope, report, our answers

## Steps
1. Write one page for reviewers: what we claim, what we don't, what worries us. → verify: a cryptographer outside the project says the scope is clear.
2. Contact at least 5 candidates from authors cited in [prior-art.md](../../../../../prior-art.md) and known audit firms. → verify: names, dates and answers are tracked privately, not in this repo.
3. Draft `cells.md`. → verify: byte sums fit 1200 for all size classes, including a bridged path.
4. `/decide` question 2 with at least two published wide-block designs. → verify: a record `private-circuit-cipher` in `docs/decisions/` is accepted as `draft until reviewed`.
5. Vectors for both ciphers, including a lost, a reordered and a changed packet. → verify: the changed packet fails at the end and affects no other packet.
6. Send, receive, answer. → verify: each finding is fixed, or answered in public with a reason.

## Done when
- The report is published, or published in summary if the reviewer asks, and the formats are marked `frozen`.
- This covers the format only. The full `private` construction gets its own review before phase 5 ships.
