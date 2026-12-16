# ⚙️ Engineering: small by default, fast when there is more

How the C++ is built and how people work on it. The design itself: [idea.md](idea.md). Rules loaded with each C++ file: [cpp.md](../.claude/rules/cpp.md).

**Status, 2026-12:** planned. No scripts and no code yet; numbers marked 🎯 are targets. Hardware notes are background knowledge, to be confirmed by `bin/bench`.

## 🎯 Budgets

| | Raspberry Pi 4 class | Laptop | Server, 32 cores |
|---|---|---|---|
| Memory, idle client | < 20 MB | < 30 MB | – |
| Memory, home helper with 200 circuits | < 64 MB | same | – |
| CPU when idle | < 0.5% of one core | < 0.1% | – |
| Throughput, helper | > 300 Mb/s | > 2 Gb/s | > 10 Gb/s |
| Added delay per helper, median | < 0.5 ms | < 0.2 ms | < 0.1 ms |
| Program size | < 15 MB | same | same |

A change that breaks a budget fails the gate, like a failing test.

## 📏 One design, from 1 core to 64

**Share nothing.** Each thread owns its connections, memory and timers. A Pi runs one or two such threads, a big server one per core. Same code, no special "server edition".

| Choice | Small device | Big machine |
|---|---|---|
| Threads | 1–2, set from cores and memory at start | One per core, pinned, spread over memory nodes |
| A packet belongs to | The only thread | The core that owns its connection ID, steered in the kernel with eBPF |
| Between threads | Nothing to send | Fixed-size single-producer queues, in batches |
| Network I/O | `recvmmsg`/`sendmmsg` with GSO and GRO | `io_uring`, then XDP, where `bin/bench` shows a gain |
| Post-quantum handshakes | Same thread, rate-limited | Separate small pool, so a burst of new visitors doesn't delay running calls |

It reads limits from the container (cgroups), not only from the machine. Under pressure it drops new work first and never grows without bound.

## 🧠 Memory

| Technique | Gain |
|---|---|
| Packet buffers from a fixed pool, allocated once at start | No `malloc` while packets flow, no fragmentation after months of uptime |
| Encrypt and decrypt in place; headers written into space reserved at the front | No copies |
| Arena per handshake, freed in one go | Nothing leaks when a handshake dies halfway |
| `std::pmr` at the edges, plain index handles inside | Small, checkable references: index + generation instead of raw pointers, so a stale one is caught |
| Hot fields together, cold ones elsewhere; per-thread data on its own cache lines | Fewer cache misses, no false sharing |
| Hard cap per peer and in total | One visitor can't use up the memory |
| Keys in locked memory that is wiped after use | Not in swap, not in crash dumps |

## 🧮 Algorithms

| Job | Use | Instead of |
|---|---|---|
| Timers by the hundred thousand | Hierarchical timer wheel | A sorted tree |
| Find a connection by ID | Flat open-addressing table with keyed hashing (SipHash) | Node-based maps; unkeyed hashes let attackers force collisions |
| Fair sharing between circuits | Deficit round robin, with FQ-CoDel-style delay control | First come, first served |
| Replay protection | Sliding bitmap | A list of seen packets |
| Rate limits for unknown senders | Count-min sketch: fixed memory | One counter per address |
| Name log mirror | Append-only file, memory-mapped, with a compact index | Holding it in RAM |
| File chunks | BLAKE3 tree hashing: verified while streaming, parallel | Hash at the end |

## 🏎 SIMD

1. **Use audited crypto first.** libsodium and OpenSSL already contain assembly for AVX2, AVX-512 and NEON, and pick it at run time. We never write our own.
2. **Choose the cipher by hardware.** Without AES instructions, as on a Raspberry Pi 4, ChaCha20-Poly1305 is the faster one. With them, AES-256-GCM. Both are part of suite 1, and the two ends agree on one inside the signed handshake, favouring the weaker device.
3. **Batch.** Eight packets encrypted together use wide registers far better than eight in a row.
4. **Our own SIMD** only for forward error correction, bitmaps and table lookups, through one small wrapper (`std::simd` or Highway), with a plain version that tests compare against.
5. **One download per system.** Features are detected at start, so the same file runs on old and new chips.

Rule for all of the above: **no trick without a benchmark that shows the gain, and it is removed when the gain is gone.**

## 🔨 Build

| Choice | Why |
|---|---|
| Clang, C++23, CMake presets, Ninja | One command on each system |
| `mold` linker, `ccache`, precompiled headers | Short wait after an edit |
| Release: ThinLTO, profile-guided optimisation, hardened libc++ | Speed without giving up the checks |
| Dependencies pinned by hash | Same build everywhere, reproducible |
| Cross-builds for ARM, Windows, Apple, Android, WebAssembly in CI | "Any device" stays true |
| `noexcept` packet path, errors as values | No hidden cost, no surprise jumps |

## 🧑‍💻 Working on it

Scripts are the interface: for people, for agents and for CI. Each runs from a fresh clone, prints little on success, and says how to fix a failure.

| Command | Does | 🎯 |
|---|---|---|
| `bin/setup` | Installs everything, checks the machine | < 5 min, once |
| `bin/dev` | Builds, starts 5 nodes on this machine with a demo service, opens it | < 15 s |
| `bin/test [path]` | Unit tests, or only those for one file | < 10 s, < 3 s for one |
| `bin/check` | The gate: format, lint, build, tests, budgets. CI runs the same | < 5 min |
| `bin/fuzz <parser>` | Fuzzes one parser with the saved corpus | until stopped |
| `bin/bench [name]` | Measures, and compares with `main` | < 2 min |
| `bin/sim <scenario>` | Runs a simulated network; `--seed` replays it exactly | – |
| `bin/trace <run>` | Shows one packet's way through every node, as a timeline | – |
| `bin/pi <host>` | Builds for a Raspberry Pi, copies, runs the benchmark there | < 1 min |
| `bin/help` | Lists all of this | instant |

| Habit | Effect |
|---|---|
| A bug report is a seed | `bin/sim --seed 4711` shows the same bug to everyone |
| Sanitizer builds are the default while developing | Memory bugs show up on the first run, not in production |
| A real Raspberry Pi and a small phone in the test lab | The small end is measured, not assumed |
| Errors name the value, the place and the fix | Less searching for the next person or agent |
