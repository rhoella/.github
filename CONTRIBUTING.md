# Contributing to Rhoella

Thanks for your interest. A few ground rules keep the fleet's central
promise — one semantic, four runtimes, byte-identical outputs — intact.

## Start here

- The site: <https://www.rhoella.org> — getting started, the guide, the
  specifications and the playground.
- The conformance suite: <https://github.com/rhoella/rhoella-testsuite> is
  the single source of truth; no runtime keeps private conformance fixtures.

## The fleet contract

- Every semantic change lands in the Ruby reference (`rhoella/rhoella`) and
  the Rust core (`rhoella/rhoella-rs`) first, then the TypeScript
  (`rhoella-ts`) and Python (`rhoella-py`) ports, with byte-identical string
  and JSON outputs pinned by each leg's tests.
- Semantic changes land in `rhoella/rhoella`'s `testsuite/` working copy
  first (`tools/gen_vectors.rb`, `tools/run_behavior.rb`), then publish as a
  tagged `rhoella-testsuite` snapshot that the sibling repos vendor and
  verify in CI.
- Data is sealed and optional: the engine ships code only; the CLDR data
  lives in `rhoella-cldr` and is checksum-verified against `manifest.json`.
  Never hand-edit baked artifacts — re-bake with the tools and commit the
  delta.
- Package metadata is plain capability text. Changes to requirements,
  dependencies or public API surfaces are the maintainer's call — discuss in
  an issue first.

## Making a change

1. Open an issue describing the bug or proposal (the issue templates help).
2. Branch from `main`, make the change, and add the test that pins the
   behaviour.
3. Run the repository's own suite (each repo's README has the commands) and
   the conformance checks.
4. Open a pull request with a plain description of what changed and why.
   Every change goes through a pull request — never push to `main`.

## Reporting a security issue

See [SECURITY.md](SECURITY.md) — please report privately through
<https://www.ribose.com/security/> rather than opening a public issue.

## License

By contributing you agree that your contributions are licensed under the
repository's license (BSD-2-Clause for the fleet).
