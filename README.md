# tartarus-sha256 (`t_sha256`)

A **clean-room**, freestanding, zero-allocation ISO C89 implementation of **SHA-256 (NIST FIPS 180-4)** — verified end-to-end by **[Tartarus](https://github.com/itsAndrewHolder/Tartarus)** (Tier 0 `portable`, MISRA C:2025 zero deviations).

Built strictly from NIST FIPS 180-4 and a code-free behavioral specification ([`docs/specs/t_sha256.md`](docs/specs/t_sha256.md)) with locked clean-room evidence ([`docs/cleanroom/t_sha256.json`](docs/cleanroom/t_sha256.json)), `t_sha256` beats its upstream behavioral oracle (`B-Con/crypto-algorithms` `cfbde48`) across every message size (`1.036×` to `1.212×`, see [`BENCH.md`](BENCH.md)) while wiping both the rolling message schedule and context via `t_secure_zero`.

## Features

- **Freestanding, pure, zero-allocation Tier 0 ISO C89:** no `<string.h>`, `<stdlib.h>`, heap allocation, recursion, `long long`, or user function-like macros (`env=freestanding`, `concurrency=pure`, `memory=no_alloc`, `compliance=portable`).
- **Native 16-bit DOS & big-endian SPARC safe:** tracks message length via dual 32-bit counters (`total_lo`, `total_hi`) with explicit carry and a FIPS 180-4 $2^{61}-1$-byte overflow guard (`T_SHA256_ERR_OVERFLOW`), running natively in 16-bit real-mode DOS and on bare-metal big-endian SPARC LEON3 without unaligned word accesses.
- **Zero-copy block compression & rolling 16-word schedule:** compresses full blocks straight from caller memory, uses overflow-free modular additions that fold to single `add` instructions under `-O2`/`-O3` while passing `-fsanitize=unsigned-integer-overflow` and CBMC `--unsigned-overflow-check`.
- **Automatic secret teardown & finalized-state guard:** wipes the 16-word schedule window after each compressing call and wipes the entire context in `t_sha256_final` via `t_secure_zero`; rejects double-finalization or post-final updates with `T_SHA256_ERR_FINALIZED`.
- **Hex formatting with capacity query & constant-time comparison:** `t_sha256_to_hex` supports size queries (`hex_out == NULL, hex_cap == 0`) and reports needed capacity (`65` bytes); `t_sha256_equal` runs independent of digest contents.
- **Polyglot C89 / C++ header:** [`t_sha256.h`](t_sha256.h) compiles as `-std=c89 -pedantic-errors` and links into C++ (C++98 through C++26).

## API

```c
#include "t_sha256.h"

t_sha256_status_t t_sha256_init(t_sha256_ctx_t *ctx);
t_sha256_status_t t_sha256_update(t_sha256_ctx_t *ctx, const t_u8 *data, t_u32 len);
t_sha256_status_t t_sha256_final(t_sha256_ctx_t *ctx, t_u8 *digest_out);
t_sha256_status_t t_sha256_hash(const t_u8 *data, t_u32 len, t_u8 *digest_out);
t_sha256_status_t t_sha256_to_hex(const t_u8 *digest, char *hex_out, t_u32 hex_cap,
                                  t_u32 *out_needed);
t_bool            t_sha256_equal(const t_u8 *a, const t_u8 *b);
```

Status enum `t_sha256_status_t`: `T_SHA256_OK`, `T_SHA256_ERR_ARG`, `T_SHA256_ERR_OVERFLOW`, `T_SHA256_ERR_FINALIZED`, `T_SHA256_ERR_CAPACITY`.

## Benchmarks & Verification

Head-to-head against `B-Con/crypto-algorithms` (`cfbde48`, GCC `-O2`/`-O3`, see [`BENCH.md`](BENCH.md)):
- **Throughput:** `1.036×` (64 B `-O3`) to `1.212×` (64 KiB `-O2`, `394.6 MiB/s` vs `325.6 MiB/s`) even with mandatory `t_secure_zero` schedule/context wipes enabled on every call.
- **Parity:** 206 spec vectors (including 1,000,000 `'a'`, chunked updates, and 1 MiB vectors) match Python `hashlib.sha256` byte-for-byte.
- **Tartarus Tier 0 verification:** Layer 0 contract lock + clean-room spec/evidence gates, Layer 1 (GCC `-fanalyzer`, Clang 20, Clang-Tidy, Cppcheck MISRA C:2025, `tartarus-lint`), Layer 2 (16-bit real-mode DOS on FreeDOS QEMU), Layer 3 (32-bit big-endian SPARC LEON3 + glibc), Layer 4 (ASan/LSan/UBSan/MSan/TySan, musl, Windows LLP64, `100%` fn / `>= 85%` line coverage, cross-arch differential execution), and Layer 5 (CBMC bounded model checking, `--unwind 65`).

Reproduce verification:

```bash
TARTARUS_FORMAL_TIMEOUT=120 tartarus check . --phase verify --json
```

## License

Dual-licensed under **MIT OR Apache-2.0**, at your option — see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
