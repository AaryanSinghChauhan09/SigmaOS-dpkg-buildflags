# AGENTS.md — SigmaOS-dpkg-buildflags

## Build & Test

```sh
cargo build
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

## Rules

- No unsafe code (`#![forbid(unsafe_code)]`).
- No hardcoded secrets — env vars or secret manager only.
- GPL-3.0-or-later. SigmaOS identity only; no upstream project references.
- Single `main` branch; tests follow AAA pattern.
- Component manifest: `COMPONENT.toml`. Interconnect: `tools-sigmaos.sh`.
- NO DEMO & NO STUB — real working code only.

## Component notes

- `dpkg-buildflags`-compatible port (perl dpkg 1.22.6): vendor feature
  tables (Debian/Ubuntu/Devuan/Default), Dpkg::Arch tuple tables,
  buildflags.conf parsing, DEB_* env overrides, --get/--origin/--status/
  --query/--query-features/--list/--export/--dump actions.
- Differential-verified: 100/100 scenarios byte-identical vs real
  `dpkg-buildflags` 1.22.6 (stdout/stderr/rc) across command, option,
  env-var, vendor, malformed-config, changelog, and I/O-error cases.
- Replicates perl IO semantics: directory `buildflags.conf` reads as
  empty (open succeeds, readline hits EISDIR, unchecked close is
  ignored); errno text uses `strerror` wording without Rust's
  `(os error N)` suffix.

## Repository Skill

- Read `.agents/skills/sigmaos-dpkg-buildflags-maintenance/SKILL.md` before changing code, tests, manifests, or documentation.
- Also load `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` (universal rules for all SigmaOS repos).
- Also load `~/.agents/skills/sigmaos-engineering-principles-extended/SKILL.md` (domain-specific rules).
- Also load `.agents/skills/sigmaos-debian-mint-parity/SKILL.md`, `.agents/skills/sigmaos-testing-and-verification/SKILL.md`, and `.agents/skills/sigmaos-docs-wiki-and-security/SKILL.md`.

## Debian / Mint Track (Stability & Packaging)

- [ ] Signed .deb publish into trixie-sigmaos via SigmaOS-pkgs-deb/scripts/publish-deb.sh
- [ ] Installed-system verification on clean trixie: apt install sigmaos-dpkg-buildflags
- [ ] Output byte-identical to Debian reference implementation on trixie

Maintenance & R&D (Debian-like stability):

- Track Debian stable releases and backport safe semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every flag/option vs. Debian reference behavior.
- Regression watch: run differential tests on every Debian point release in CI; record results in wiki/Regression-matrix.md.
