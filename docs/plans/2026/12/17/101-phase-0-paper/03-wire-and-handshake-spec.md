# 03: wire format and handshake

> Part of [overview.md](overview.md). The text is the product: if a reader has to ask, it's a bug in the spec.

## Files
- `spec/README.md`: order of reading, MUST/SHOULD wording, draft status
- `spec/identity.md`: node ID, key encoding, suite numbers
- `spec/handshake.md`: messages, transcript, key schedule, retry cookie, errors
- `spec/link.md`: packet framing, counters, rekeying, closing
- `spec/genesis.md`: genesis file, limits, what may change, peer records, family number
- `spec/pow.md`: the one proof-of-work standard
- `spec/vectors/*.json`: inputs and exact expected bytes
- `tools/vectors/`: the generator, using libsodium and OpenSSL

## Steps
1. Draft suite 1 with `protocol-architect`, starting from a published pattern (Noise hybrid or the KEM handshakes in prior work). → verify: the text names the source and lists every change to it.
2. Byte layout for each message. → verify: each packet is ≤ 1200 bytes, and the cookie is in each first-flight packet.
3. State rules: loss, reordering, duplicates, replay, restart, clock error. → verify: a table covers every state × every event.
4. Who learns what. → verify: the `threat-check` skill returns `holds`.
5. Vectors: 3 valid handshakes, 1 retry, 10 broken ones (cut short, changed suite list, wrong key, replay, oversized). → verify: the generator gives identical files twice from one seed.
6. `decision-reviewer` attacks the whole draft. → verify: `accept`, record `suite-1-handshake`.

## Limits to prove in the text
| Limit | Check |
|---|---|
| No stored state before the address is proven | State table shows "nothing stored" for the first event |
| Reply ≤ 3× the bytes received until then | Worst case summed in bytes |
| Changing the offered suites breaks the handshake | One of the broken vectors |

## Done when
- Vectors exist for every message, and a fuzz target is described for every parser, ready for phase 1.
