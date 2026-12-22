# fastc-core-base64 has moved

**This package now lives in [fastc-lang/fastc-core](https://github.com/fastc-lang/fastc-core/tree/main/packages/base64), in the directory `packages/base64`**, with its full git history. Its code, issues, pull requests, CI and releases are there. The open issues moved too: #8 is [fastc-lang/fastc-core#1](https://github.com/fastc-lang/fastc-core/issues/1) and #2 is [fastc-lang/fastc-core#2](https://github.com/fastc-lang/fastc-core/issues/2).

Add it from there:

```bash
fastc add https://github.com/fastc-lang/fastc-core --path packages/base64 --name fastc_core_base64
```

`--path` needs fastC main (unreleased, milestone 2.0). With fastC 1.5 or earlier, clone fastc-core and use a path dependency: `fastc_core_base64 = { path = "../fastc-core/packages/base64" }`.

This repository is no longer maintained and will be removed. A `fastc.toml` or `fastc.lock` entry that points at it stops working then: add the package again from fastc-core.

## License

MIT, see [LICENSE](LICENSE).
