# Rhoella

Rhoella — from the Greek ῥοία, the *flow* — is a minimal **Fluent (FTL)** localization engine with
byte-identical semantics across Ruby, Rust, TypeScript and Python, plus a checksum-sealed
**CLDR 49** locale layer. Built in normative publishing — standards documents and their labels —
and at home anywhere localized labels flow.

**[www.rhoella.org](https://www.rhoella.org)** · [Playground](https://www.rhoella.org/playground/) · [Guide](https://www.rhoella.org/guide/) · [Specifications](https://www.rhoella.org/specs/) · [Formats: Fluent and MessageFormat 2](https://www.rhoella.org/formats/)

## The fleet

| repository | role | registry |
|---|---|---|
| [rhoella](https://github.com/rhoella/rhoella) | the Ruby reference and the SSOT testsuite | RubyGems: `gem install rhoella` |
| [rhoella-rs](https://github.com/rhoella/rhoella-rs) | the Rust core | crates.io: `cargo add rhoella` |
| [rhoella-ts](https://github.com/rhoella/rhoella-ts) | the TypeScript port — includes `rhoella/wasm` (the Rust core in WebAssembly) | npm: `npm install rhoella` |
| [rhoella-py](https://github.com/rhoella/rhoella-py) | the Python port | PyPI: `pip install rhoella` |
| [rhoella-cldr](https://github.com/rhoella/rhoella-cldr) | the optional sealed CLDR 49 data package | gem, crate, npm, PyPI: `rhoella-cldr` |
| [rhoella-testsuite](https://github.com/rhoella/rhoella-testsuite) | the conformance snapshot every runtime vendors | — |
| [rhoella.github.io](https://github.com/rhoella/rhoella.github.io) | the site at www.rhoella.org | — |

## Quick start

```sh
gem install rhoella        # Ruby
npm install rhoella        # TypeScript / Node — includes rhoella/wasm for the browser
cargo add rhoella          # Rust
pip install rhoella        # Python
```

The optional locale data ships separately (`rhoella-cldr` on RubyGems, npm, crates.io and PyPI).
