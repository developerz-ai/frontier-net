---
description: Turn an open design question into a reviewed decision record
argument-hint: [question, or its number in docs/idea.md]
---

# /decide $ARGUMENTS

1. Read the question in `docs/idea.md`, the rejected ideas, and `docs/decisions/`. Already decided → stop and link it, unless something changed.
2. Research primary sources: RFCs, papers, specs, source code. Add what you find to `docs/prior-art.md` with a date.
3. `protocol-architect` writes ≥ 2 real options: who learns what, byte sizes, failure cases, undo cost.
4. `decision-reviewer` (Fable) attacks the preferred option. Fix and repeat until it accepts. Two rejections on the same point → change the option, not the wording.
5. Write `docs/decisions/NNN-<slug>.md`: Status · Date · Context · Decision · Alternatives with why not · Consequences · Revisit when. Add the row to `docs/decisions/README.md`.
6. Update `docs/idea.md`: remove the open question and link the record.
7. Run the `threat-check` skill if a promise moved.

Trademark, legal or money questions → bring the options to the owner; do not decide.
