# tartarus-sha256 (`t_sha256`)

A clean-room, freestanding, zero-allocation ISO C89 implementation of **SHA-256 (NIST FIPS 180-4)**—verified end-to-end by all **18 [Tartarus](https://github.com/itsAndrewHolder/Tartarus) v0.2.0 gates**.

Written from scratch strictly from NIST FIPS 180-4 without inspecting third-party SHA-256 C implementations, `t_sha256` provides a portable streaming and one-shot SHA-256 API using only pure 32-bit arithmetic, audited Tartarus wrapping/rotation primitives (`t_wrap_add_u32`, `t_rotr_u32`), automatic `t_secure_zero` state teardown on finalization, lowercase hex formatting, and constant-time digest equality.

## Features

- **Freestanding, pure, zero-allocation ISO C89:** no `<string.h>`, `<stdlib.h>`, heap allocation, recursion, `long long`, or user function-like macros.
- **Native 16-bit DOS & big-endian SPARC safe:** tracks message length via dual 32-bit counters (`bytes_lo`, `bytes_hi`) with explicit carry and a FIPS 180-4 $2^{61}$-byte overflow guard (`T_SHA256_ERR_OVERFLOW`), running natively in 16-bit real-mode DOS and on bare-metal big-endian SPARC LEON3 without unaligned word accesses.
- **Polyglot C89 / C++17 header:** [`t_sha256.h`](t_sha256.h) compiles as `-std=c89 -pedantic-errors` and links into C++17 via `extern "C"`.
- **Overflow-free modular arithmetic:** all $2^{32}$ additions and right rotations route through Tartarus `v0.2.0` audited primitives (`t_wrap_add_u32`, `t_rotr_u32`), passing both `-fsanitize=unsigned-integer-overflow` and CBMC `--unsigned-overflow-check`.
- **Automatic context teardown:** `t_sha256_final` wipes `ctx->buf`, `ctx->state`, and the message schedule via `t_secure_zero`, preventing accidental reuse until `t_sha256_init`.

## API

```c
#include "t_sha256.h"

t_i32  t_sha256_init(t_sha256_ctx_t *ctx);
t_i32  t_sha256_update(t_sha256_ctx_t *ctx, const t_u8 *data, t_u32 len);
t_i32  t_sha256_final(t_sha256_ctx_t *ctx, t_u8 out_digest[T_SHA256_DIGEST_SIZE]);
t_i32  t_sha256_hash(const t_u8 *data, t_u32 len, t_u8 out_digest[T_SHA256_DIGEST_SIZE]);
t_i32  t_sha256_to_hex(const t_u8 digest[T_SHA256_DIGEST_SIZE], char *out_hex, t_u32 out_cap);
t_bool t_sha256_equal(const t_u8 a[T_SHA256_DIGEST_SIZE], const t_u8 b[T_SHA256_DIGEST_SIZE]);
```

Status codes: `T_SHA256_OK` (`0`), `T_SHA256_ERR_ARG` (`-1`), and `T_SHA256_ERR_OVERFLOW` (`-2`).

## Tartarus Verification (v0.2.0 — 18 / 18 gates)

Verified with **Tartarus v0.2.0** (`env=freestanding`, `concurrency=pure`, `memory=no_alloc`):

- **Layer 0:** SHA-256 contract lock (`rulebook_rev=2`), polyglot C89/C++17 header check, red-phase non-vacuity proof, and zero-clobber contract amendment (`L0-amend-nonvacuous`).
- **Layer 1:** GCC `-fanalyzer`, Clang 20, Clang-Tidy, Cppcheck MISRA, and `tartarus-lint` (`@tartarus-file` provenance stamp, `<=100`-col cap, `<=2048`-byte stack frames, assertion density).
- **Layer 2:** Open Watcom **16-bit real-mode DOS** on headless FreeDOS 1.4 (QEMU) with JPL canary guards (no 32-bit fallback).
- **Layer 3:** bare-metal **32-bit big-endian SPARC LEON3** (`-nostdlib`, SPARC V8 trap table).
- **Layer 4:** 64-bit Linux GCC/Clang (`O0`/`O2`), ASan/LSan/UBSan (with unsigned-integer-overflow), MSan, TySan, musl, Windows LLP64 (`mingw-w64` + `clang-cl` UCRT), and cross-architecture differential execution across 4 targets.
- **Layer 5:** CBMC bounded model checking (`--unwind 66 --unwinding-assertions`) proving argument validation, symbolic 64-bit counter overflow boundaries, 1-block/2-block/full-block padding & zeroization, symbolic `to_hex` bounds/charset/NUL, and symbolic `equal` reflexivity/bit-flip detection.

### Differential Parity Audit

Verified under Clang 20 ASan + UBSan across **206 / 206** test vectors (`0..140` byte lengths, 64 pseudo-random lengths up to `4,096` bytes across chunk sizes `1..65`, and the NIST `1,000,000` `'a'` vector) with **100% exact match** against both `B-Con/crypto-algorithms` (`sha256.c`) and Python `hashlib.sha256`, plus C++17 `extern "C"` linkage.

Reproduce Tartarus verification:

```bash
tartarus check . --phase verify --json
```

## Status & Upcoming v0.4.0 Sync

This standalone repository currently holds the **v0.2.0** baseline verified above. In the main [Tartarus](https://github.com/itsAndrewHolder/Tartarus) v0.4.0 branch (`m4`), `core/t_sha256` has been redone clean-room from NIST FIPS 180-4 (CP 4.0b, locked clean-room spec + similarity gate + evidence log, beating upstream `>= 1.00x`). By v0.4.0 M5 (CP 5.9–5.12a), Tier 0 slices also move to a strictly preprocessor-free C89 surface keeping **only `#include` and one whole-file include guard per header** (zero function-like macros, zero conditional directives, zero user object-like `#define` constants; C++ consumption via export-generated `.hpp`). The synced v0.4.0 standalone release lands here in M14.

## License

Dual-licensed under **MIT OR Apache-2.0**, at your option — see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
