# Security policy

## Reporting a vulnerability

Please report security issues in any rhoella repository privately through
Ribose's coordinated disclosure programme:
<https://www.ribose.com/security/>.

Do not open a public issue for a vulnerability. Include the repository and
version (or commit), a description, the steps to reproduce, and any proof of
concept. We will acknowledge the report and keep you updated on the fix and
disclosure timeline.

## Supported versions

Only the latest released version of each package is supported: the fleet's
release process keeps every registry (RubyGems, npm, crates.io, PyPI) on the
latest release, and a daily audit fails loudly if any leg drifts.

## Scope

- Engines: rhoella (Ruby), rhoella-rs (Rust), rhoella-ts (TypeScript —
  includes `rhoella/wasm`), rhoella-py (Python)
- Data: rhoella-cldr (the sealed CLDR data package)
- Conformance: rhoella-testsuite, and the site rhoella.github.io

The sealed CLDR artifacts are SHA-256 verified against the manifest seal on
every read; a corrupted package fails loudly with a checksum mismatch. If you
find a way past that verification, that is in scope — report it privately.
