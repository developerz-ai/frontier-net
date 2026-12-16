# 01: name and label

> Part of [overview.md](overview.md). Owner decides; agents prepare.

Two separate questions. The product name can change after launch at some cost. The label in `forum.<label>.alt` sits inside lifetime names and can never change.

## Steps
1. List exact and similar marks for "Frontier" in telecom and software classes: USPTO, EUIPO, WIPO. → verify: each hit has a link, owner, class and status.
2. Check the name in GitHub, apt, npm, PyPI, crates.io, Docker Hub, Homebrew and app stores. → verify: a table with free or taken.
3. Check ICANN's 2026 list for `.frontier`. → verify: link and result in [prior-art.md](../../../../../prior-art.md).
4. Bring 3 candidates for the label, 3–8 letters, no meaning that ages. → verify: none collides with steps 1–3.
5. Owner asks a trademark lawyer and chooses. → verify: a record `name-and-label` in `docs/decisions/` is accepted.

## Done when
- The record names the product, the label and the programs (`frontierd`, `frontier0`, `libfrontier`), or their replacements.
- If the name changes, one PR renames it everywhere, and `git grep -i frontier` shows only intended uses.
