# fastc-core-base64

[![CI](https://github.com/fastc-lang/fastc-core-base64/actions/workflows/ci.yml/badge.svg)](https://github.com/fastc-lang/fastc-core-base64/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/fastc-lang/fastc-core-base64?sort=semver)](https://github.com/fastc-lang/fastc-core-base64/releases) [![License](https://img.shields.io/github/license/fastc-lang/fastc-core-base64)](LICENSE)

> **Status: shipped in the fastC prelude; this package is a facade over it.** The implementation is `mod base64`, `mod base32`, `mod hex` in the fastC compiler's built-in prelude (since fastC 1.1), so every fastC program can already `use base64::...;` with no dependency. `src/lib.fc` re-exports that surface so the package can be added with `fastc add`, pinned by commit and sha256, and imported under its own name. It has no implementation of its own; moving the code into this repository is tracked in [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65). CI builds and runs the example against the latest fastC release and against fastC main (built from source) on every push and weekly.
>
> *Correction (2026-12-20): up to and including the `v0.1.0` tag, `src/lib.fc` in this repository was comments only, and an earlier README described the package as not implemented or as shipping from this repository. 0.2.0 is the first version with code.*

RFC 4648 codecs: base64, base32 and hex for [fastC](https://github.com/fastc-lang/fastC).

## Two ways to use it

**From the prelude (no dependency).** Works in any fastC program:

```c
use base64::<name>;
```

**As a package.** Pins the code you depend on and shows its capabilities at `fastc add` time:

```bash
fastc add https://github.com/fastc-lang/fastc-core-base64 --name fastc_core_base64
```

```c
mod fastc_core_base64;
use fastc_core_base64::<name>;
```

Both run the same code: the package calls into the prelude module. `--name fastc_core_base64` is needed on fastC 1.3, where the default dependency name `fastc-core-base64` cannot appear in a `mod` line; from fastC 1.4 the default works and is imported as `mod fastc_core_base64;`. Do not name the dependency `base64`: that collides with the prelude module (`redefinition of 'base64'`).

## API

```c
// base64 (re-exported from the prelude's `mod base64`)
pub fn encode(data: ref(Vec[u8])) -> Str             // section 4, '=' padding
pub fn decode(s: ref(Str)) -> opt(Vec[u8])           // padding required
pub fn encode_url(data: ref(Vec[u8])) -> Str         // section 5 URL-safe, no padding
pub fn decode_url(s: ref(Str)) -> opt(Vec[u8])       // padding optional
pub fn encoded_len(n: usize) -> usize                // 4 * ((n + 2) / 3)
pub fn std_alphabet() -> raw(u8)
pub fn url_alphabet() -> raw(u8)
pub fn encode_radix(data: ref(Vec[u8]), alphabet: raw(u8), bits: u32, pad: bool) -> Str
pub fn decode_radix(s: ref(Str), alphabet: raw(u8), bits: u32, padding: i32, fold_case: bool) -> opt(Vec[u8])

// base32 and hex (wrappers over the prelude's `mod base32` and `mod hex`)
pub fn base32_encode(data: ref(Vec[u8])) -> Str
pub fn base32_encode_unpadded(data: ref(Vec[u8])) -> Str
pub fn base32_decode(s: ref(Str)) -> opt(Vec[u8])
pub fn base32_encode_hex(data: ref(Vec[u8])) -> Str
pub fn base32_encode_hex_unpadded(data: ref(Vec[u8])) -> Str
pub fn base32_decode_hex(s: ref(Str)) -> opt(Vec[u8])
pub fn base32_std_alphabet() -> raw(u8)
pub fn base32_hex_alphabet() -> raw(u8)
pub fn hex_encode(data: ref(Vec[u8])) -> Str
pub fn hex_encode_upper(data: ref(Vec[u8])) -> Str
pub fn hex_decode(s: ref(Str)) -> opt(Vec[u8])
```

## Notes

Bytes go in as `ref(Vec[u8])` (for text, `addr(s.data)`). Decoders return
`none` on any invalid input and accept only the canonical encoding
(RFC 4648 section 3.5). The encoders carry `@ensures` clauses on the
output length, checked at run time. No capability is needed. In the
prelude the three codecs are separate modules (`base64::`, `base32::`,
`hex::`); this package puts them in one module, with `base32_` and
`hex_` prefixes because fastC has no import renaming.

## Capabilities

None. Every function here is a pure computation or a read of process state.

## Example

[`examples/smoke.fc`](examples/smoke.fc), run in a project that added this package (`fastc run`):

```c
// fastc-core-base64 smoke test. Prints ZmFzdEMgdjEuMA== and exits 0.

mod fastc_core_base64;

use fastc_core_base64::encode;
use fastc_core_base64::decode;
use fastc_core_base64::hex_encode;
use fastc_core_base64::base32_encode;

fn main() -> i32 {
    let text: Str = str::from_cstr(cstr("fastC v1.0"));
    let s: Str = encode(addr(text.data));
    str::write_line(addr(s));
    let ok_b64: bool = false;
    let ok_hex: bool = false;
    if let back = unwrap_checked(decode(addr(s))) {
        let decoded: Str = Str { data: back };
        ok_b64 = str::eq(addr(decoded), addr(text));
        let h: Str = hex_encode(addr(text.data));
        let want_h: Str = str::from_cstr(cstr("66617374432076312e30"));
        ok_hex = str::eq(addr(h), addr(want_h));
    }
    let f: Str = str::from_cstr(cstr("foobar"));
    let b32: Str = base32_encode(addr(f.data));
    let want_32: Str = str::from_cstr(cstr("MZXW6YTBOI======"));
    if (ok_b64 && (ok_hex && str::eq(addr(b32), addr(want_32)))) {
        return 0;
    }
    return 1;
}
```

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) fails if `src/lib.fc` has no code or no public items, installs fastC (the latest release, cosign-verified as in the fastC install docs, and in a second job fastC main built from source), type-checks and format-checks `src/lib.fc`, then creates a project with `fastc new`, adds this repository with `fastc add` at the commit under test, and runs `examples/smoke.fc`. It runs on Linux and macOS, on every push and pull request and weekly, so a change to the prelude surface breaks this build on fastC main before it ships in a release.

## Releasing

1. In [CHANGELOG.md](CHANGELOG.md), move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading, and set `version` in `fastc.toml` to `X.Y.Z`.
2. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`.

The [release workflow](.github/workflows/release.yml) then creates the GitHub Release with that changelog section as its notes. It fails if CHANGELOG.md has no section for the tag.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
