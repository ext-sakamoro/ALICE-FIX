# Changelog

All notable changes to ALICE-FIX will be documented in this file.

## [Unreleased]

### Security
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock、他の依存は動かしていない)
- 依存: alice-ledger を 0.4 に上げた (lock で alice-identity 5.0.0 / alice-sign 0.3.1 / alice-sync 0.10.0 を通る、alice-sign 0.3 は署名の検証を strict にした) sha2 0.11.2 は crates.io で取り下げられたので 0.11.3 にした alice-crypto・alice-db・alice-zip・alice-det-math は元の rev のまま 公開 API は変わらない
- 依存: alice-ledger を main (alice-sync 0.9 / alice-sign 0.2) に、alice-sign を 0.2 に上げた (ed25519-dalek 3 / curve25519-dalek 5.1.0) RUSTSEC-2026-0620 (curve25519-dalek 4.x の AVX-512 backend の scalar 乗算) の版を lock から外す 鍵・署名の byte 列は同じ (alice-sign の golden で固定) alice-crypto 0.7.1・alice-identity も合わせて動いた、alice-db・alice-zip・alice-det-math は元の rev のまま

### Changed
- Cargo.lock: alice-db を main に取り直し、alice-db が前に rev で引いていた alice-serial も ALICE-Serial の main branch から (同じ commit 16b34eb) になった
- 依存: `alice-ledger` (path) を ALICE-Ledger の main (git、branch、0.3.0) から取る `Cargo.lock` を追跡し、clippy と試験は `--locked` で走らせる CI は隣の repo の clone (`.github/alice-siblings`) をやめ、lock の alice-* がすべて git から来て `alice-det-math` が 1 つ以下であることを確かめる step を足した `scripts/preflight.sh` は生成し直した 公開 API は変わらない

## [0.1.1] - 2026-03-04

### Added
- `ffi` — C-ABI FFI 33 `extern "C"` functions (Memory/Message/Builder/Parser/Session/Convert/Version)
- Unity C# bindings — 33 DllImport + 5 RAII IDisposable handles (`bindings/unity/AliceFix.cs`)
- UE5 C++ bindings — 33 extern C + 5 RAII unique_ptr handles (`bindings/ue5/AliceFix.h`)
- FFI prefix: `af_fix_*`
- README.md
- 139 tests (124 core + 15 FFI)

### Fixed
- `cargo fmt` trailing space修正

## [0.1.0] - 2026-02-23

### Added
- `tag` — well-known FIX tag constants (FIX 4.4 / 5.0)
- `message` — `FixMessage` parsed tag/value map representation
- `parser` — zero-copy FIX wire-format parser with checksum validation
- `builder` — `FixBuilder` message serializer (auto BeginString, BodyLength, Checksum)
- `session` — FIX session state machine (Logon, Logout, Heartbeat, sequence gap detection)
- `convert` — conversions between FIX field values and ALICE-Ledger types (`Side`, `OrderType`, `TimeInForce`)
- Integration with ALICE-Ledger order types
- 124 tests (123 unit + 1 doc-test)
