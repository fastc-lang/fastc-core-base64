# AGENTS.md

**Status: facade over the fastC prelude.** The code is `mod base64`, `mod base32`, `mod hex` in the fastC compiler's prelude. `src/lib.fc` re-exports it; there is no separate implementation here.

## For agents

- In a plain fastC program, use the prelude directly: `use base64::<name>;`. No dependency is needed.
- If the project depends on this package, import it as a module: `mod fastc_core_base64;` then `use fastc_core_base64::<name>;`. Add it with `fastc add https://github.com/fastc-lang/fastc-core-base64 --name fastc_core_base64`.
- Never name the dependency or module `base64`; it collides with the prelude module.
- The API is in README.md and matches the prelude exactly; do not invent functions that are not listed.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them outside `mod caps`.
- Don't write `mod fastc-core-base64;` (hyphens are not allowed in module names).
- Don't describe this repository as an independent implementation; it is a facade.

## License

MIT.
