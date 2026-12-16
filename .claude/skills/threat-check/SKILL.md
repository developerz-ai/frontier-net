---
name: threat-check
description: Use when a Frontier change touches a mode, handshake, cell format, relay selection, name log, split tunnel, SDK behaviour or any promise to users — walks the threat model before the change is accepted.
---

# Threat check

1. Write one line: what changes, and which promise it touches.
2. Fill the table for the new design. "Nothing new" is a valid cell; an empty one is not.

   | Party | Learns now | Learned before |
   |---|---|---|
   | User's ISP or firewall | | |
   | Helper A (user's pick) | | |
   | Helper B (service's pick) | | |
   | Service | | |
   | Witness / registry | | |
   | Other users and apps on the device | | |

3. Try each attack: replay · reorder · drop · alter · fake many nodes · collude A+B · stolen key · spoofed source address · flood · downgrade · crash and restart.
4. Linkability: does any value stay the same across hops, sessions, names, apps or networks? It is a tracking cookie → derive it per use.
5. Failure: does it fail closed? A fallback that reveals the IP → reject.
6. Compare with the threat model table in `docs/idea.md`. A cell got worse → `/decide`, never a quiet edit.
7. Update the table and the promises in the same PR.

Output: the filled table, attacks that succeed, and one verdict: `holds` / `holds with changes` / `breaks <promise>`.
