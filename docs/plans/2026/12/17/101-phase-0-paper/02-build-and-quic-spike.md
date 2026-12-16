# 02: build skeleton and QUIC spike

> Part of [overview.md](overview.md). Throwaway spike code; the skeleton stays.

## Files
- `CMakeLists.txt`, `CMakePresets.json`: C++23, Clang, warnings as errors, hardened libc++, ASan/UBSan and TSan presets
- `bin/setup`, `bin/check`: install, and the one gate that CI also runs. The other scripts in [engineering.md](../../../../../engineering.md#-working-on-it) come with the phase that needs them
- `.github/workflows/ci.yml`: `bin/setup` + `bin/check`
- `spikes/quic/`: one program per library. Deleted when the record is accepted

## Steps
1. Skeleton with one trivial test. → verify: `bin/check` passes on a fresh Ubuntu and in CI.
2. The same echo program on ngtcp2 and picoquic. → verify: both print the result of every row below.
3. `/decide` question 1. → verify: a record `quic-library` in `docs/decisions/` is accepted.
4. Add the commands to `CLAUDE.md`, which now says there are none. → verify: each one runs as written.

| Question for each library | Measured by |
|---|---|
| Can the TLS handshake be replaced? | A stub handshake with fixed keys carries one stream |
| Datagrams (RFC 9221) | 1 million sent on loopback, loss counted |
| Multipath (RFC 10069) | Kill one of two paths; seconds until data flows again |
| Runs without its own sockets, threads or clock | Whole test driven by memory buffers and a fake clock |
| Speed on one core | Gb/s and packets/s at 1200 bytes, with and without GSO; CPU, kernel and compiler written down |
| Builds for iOS, Android, WebAssembly, ESP32 | Compiles: yes or no, with the first error |
| Licence, releases and security fixes in the last 12 months | Links |

## Done when
- The record shows the full table for both, and says what we lose with the winner.
