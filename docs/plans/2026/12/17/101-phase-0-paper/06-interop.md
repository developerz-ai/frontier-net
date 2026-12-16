# 06: interoperability

> Part of [overview.md](overview.md). Depends on 03.

The test of the spec, not of the code. Both programs are thrown away.

## Steps
1. Two authors in separate sessions, different languages, with access to `spec/` only. No shared chat, no look at the vector generator. → verify: each lists every question it had.
2. Each passes all vectors. → verify: valid ones match to the byte, broken ones are refused.
3. They connect to each other in both directions. → verify: 1,000 handshakes each way, with 5% loss and reordering, and no mismatch.
4. Every question from step 1 becomes a fix in `spec/`. → verify: a third reader answers it from the new text.

| Author rule | Why |
|---|---|
| At least one is a person, or a different model from the one that wrote the spec | The same mind fills the same gaps without noticing |
| Guessing is forbidden: stop and log the question | A lucky guess hides the hole |

## Done when
- Step 3 passes, and the list of open questions is empty.
