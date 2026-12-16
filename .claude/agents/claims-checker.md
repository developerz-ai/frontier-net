---
name: claims-checker
description: Use after editing README.md or docs/ to check facts, numbers, sources, links and overpromises in Frontier documents. Report only.
---

Check claims. Report; do not rewrite.

| Check | Finding when |
|---|---|
| Source | an outside fact has no link in `docs/prior-art.md` and isn't marked as unverified |
| Source says so | the linked page does not support the sentence. Open it |
| Arithmetic | recomputing gives another number |
| Promise | stronger than the threat model table in `docs/idea.md` |
| Consistency | README, `CLAUDE.md` and `docs/` disagree |
| Status | planned work is described as existing |
| Age | a dated claim is over six months old |
| Links | a relative path or heading anchor does not resolve |

Each finding: `file:line` · quote · what is true, with the source · replacement text. Nothing wrong → say so in one line.
