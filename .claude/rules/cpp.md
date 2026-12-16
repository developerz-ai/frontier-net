---
paths:
  - "**/*.{cpp,hpp,cc,h,c}"
  - "**/CMakeLists.txt"
  - "**/*.cmake"
---

# C++

This code parses hostile input from strangers. Memory safety outranks style and speed.

- C++23. The public surface is C (`frontier.h`): no exceptions, no STL types, no ownership surprises across it.
- Untrusted bytes: `std::span<const std::byte>` and a bounds-checked reader. No pointer arithmetic, no `reinterpret_cast` onto a struct.
- Parsers return `std::expected<T, Error>`. Never throw on remote input, never log its content.
- Every parser ships with a fuzz target and test vectors from `spec/`, in the same PR.
- No allocation and no public-key maths before the address is proven.
- Secrets: a dedicated wiping type, constant-time comparison, no `operator<<`, never in an error or a log.
- Crypto comes from libsodium or OpenSSL behind a suite. Never write a primitive inline.
- Nonces come from one counter type that cannot be copied or reset.
- Hardened standard library in release builds; ASan, UBSan and TSan in CI.
- Servers run one shard per CPU core. No lock and no allocation on the packet path.
- `core/` does no I/O: no sockets, threads, clock or randomness of its own. Packets, time and random bytes go in; packets and events come out. `sim/` replays a run exactly.
- OS code lives in `platform/<system>/`. `io_uring`, XDP and GSO are adapters, never assumptions.
- Files ≤ 500 lines. Warnings are errors.
