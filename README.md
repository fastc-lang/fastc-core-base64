# fastc-core-base64

> **Not implemented yet.** Planned for a 1.x release; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65) and [fastc-core-base64#2](https://github.com/fastc-lang/fastc-core-base64/issues/2). There is no `base64` module in the fastC compiler or its prelude, and this repository contains no code (`src/lib.fc` is comments only, and so is the `v0.1.0` release). The API below is a design plan, not a shipped surface.
>
> *Correction (2026-12-19): earlier versions of this README said the implementation shipped in the fastC v1.0 prelude. It did not.*

Base64 encoding / decoding for [fastC](https://github.com/fastc-lang/fastC).

## Planned API

Design intent only. None of these functions exist yet, and the signatures may change before they ship.

```fc
use base64::encode;       // (bytes: slice(u8)) -> Str
use base64::decode;       // (s: Str) -> opt(Vec[u8])

use base64::encode_url;   // (bytes: slice(u8)) -> Str
use base64::decode_url;   // (s: Str) -> opt(Vec[u8])
```

Alphabet and padding (RFC 4648):

```
encode / decode          §4 standard alphabet (A-Za-z0-9+/), '=' padding
encode_url / decode_url  §5 URL-safe alphabet (A-Za-z0-9-_), no padding
```

`decode` and `decode_url` return `None` on any invalid input: characters
outside the chosen alphabet, malformed padding (for the standard form),
or truncated quanta.

## Planned usage

Illustrative only: this does not compile today.

```fc
use base64::encode;
use base64::decode;
use io::println;

fn main() -> i32 {
    let raw: slice(u8) = b"fastC v1.0";
    let s: Str = encode(raw);          // "ZmFzdEMgdjEuMA=="
    println(s.as_cstr());

    let round: opt(Vec[u8]) = decode(s);
    if (round.is_none()) {
        return 1;
    }
    let back: Vec[u8] = round.unwrap();
    if (back.as_slice() != raw) {
        return 1;
    }
    return 0;
}
```

## Capability policy (planned)

Pure data transform — no `Cap*` token required. `encode`, `decode`,
`encode_url`, and `decode_url` touch no syscalls, no clock, no
filesystem, no network. They allocate a `Str` or `Vec[u8]` and that
is the entire side effect.

## Status

**Not implemented.** The `v0.1.0` tag and release contain no code. Planned for a 1.x release; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65) and [fastc-core-base64#2](https://github.com/fastc-lang/fastc-core-base64/issues/2).

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).

**2.0:** this package is slated to be one of the first fully verified (V3) `fastc-core` modules, with every contract proven statically and no runtime contract checks left ([fastC#27](https://github.com/fastc-lang/fastC/issues/27), in progress).
