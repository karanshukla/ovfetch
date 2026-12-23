# Contributing

ovfetch decides which binaries other vinoPilot apps download and trust, so changes are reviewed more strictly here. Read [Verification](docs/verification.md) before changing how hashes, hosts or sources are handled. Report vulnerabilities [privately](SECURITY.md), not in an issue.

## Useful reports

Reports from other Intel NPU generations, driver versions and distros are especially helpful. Please attach the output of `ovfetch detect` and `ovfetch resolve --json`, and say whether the build it chose worked.

## Development setup

This is a standard Cargo project on Rust 1.88 or newer, for Linux `x86_64`. Tests run offline and need neither an NPU nor root.

```bash
cargo test
cargo run -- detect
cargo run -- resolve
```

When trying `install`, pass a `--prefix` in a temporary directory, not one an app is using.

## Before pushing

```bash
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo clippy --locked --no-default-features --all-targets -- -D warnings
cargo test --locked
cargo test --locked --no-default-features
cargo deny check
```

CI also builds and smoke-tests the static musl binary and enforces a line coverage floor.

## Guidelines

- **Scope:** Keep each PR to one concern.
- **The `guard` check will fail:** It fails on purpose for any outside PR that touches more than docs, and only the maintainer can merge past it. You don't need to fix it.
- **Stability contract:** Other vinoPilot apps depend on the commands, flags, JSON output and installed files. See [the full list](docs/development.md#stability-contract-with-other-vino-programs) before changing any of them.
- **Release data:** The weekly Discover workflow records new releases in `data/`. Never edit or remove a recorded hash.
- **Version bounds:** The ceiling is the newest version recorded as working. Describe anything above it as untested, never as known to fail.
- **Hardware-only changes:** If a change can only be verified on an NPU, say so in the PR instead of mocking it away.
- **Comments:** Prefer extracting, naming, or a test named after the rule before adding a comment. Keep any that remain to one line, for a constraint the code can't show. Measurements go in `docs/` with their date and machine.
- **Commits:** Use Conventional Commits (`feat:`, `fix:`, `docs:`, etc.; `data:` for release data), and add user-visible changes under `## [Unreleased]` in `CHANGELOG.md`.
- **CI actions:** Pin every GitHub Actions `uses:` reference to a full commit SHA with a version comment.
- **Dependency advisories:** Include a written reason beside any advisory ignore in `deny.toml`.

## LLM contributions

LLM contributions are welcome. Please follow these practices:

- **Keep changes small and specific.** One tightly scoped change per PR. Don't lump in multiple fixes unless they depend on each other.
- **Own all your code.** Be ready to explain it, take feedback and make changes.
- **Write simply.** PR descriptions and commit messages should be short and easy to understand. Technical details belong in self-documenting code.
- **Say when you're unsure.** Open a draft PR, and an issue that references it if you want to discuss the approach. Proofs of concept are welcome, but don't expect a quick merge.
- **Ask before introducing anything new.** New standards, architectures, languages and libraries need the maintainer's approval first. Open an issue to discuss them.
- **Refactor safely.** Smaller refactors are welcome if they make the code cleaner and better structured (SOLID principles). Add tests that cover the current behaviour first.
- **Always state your testing hardware and setup:** CPU/NPU, NPU driver version, distro, and the commands you ran. If you couldn't test something, say so.

See [docs/development.md](docs/development.md) for CI checks and the module layout.
