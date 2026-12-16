---
description: Write a multi-file plan for one roadmap phase or feature. Plan only, no implementation
argument-hint: [phase or feature]
---

# /planx $ARGUMENTS

1. Read the phase and its "done when" in `docs/idea.md`, plus every accepted decision it depends on. Undecided one-way door → run `/decide` first.
2. Explore what exists. Cite `path:line`; never guess.
3. Write `docs/plans/<YYYY>/<MM>/<DD>/<1NN>-<slug>/`:
   - `overview.md`: goal, context, ordered slices, done when, risks
   - `<NN>-<aspect>.md`: files, steps each with `verify: <command>`, tests, done when
   - `status.yml`: the only tracker
4. A slice fits one PR and can be executed by someone who reads only the overview and that slice.
5. Parser or handshake slice → it includes test vectors and a fuzz target.
6. No adjective without a check: "fast" → a number and how to measure it.
