# SigmaOS-dpkg-buildflags

dpkg-buildflags-compatible build flags query/export tool

**Status:** Stable · rust · GPL-3.0-or-later

## Component Contract

- **Provides:** `dpkg-buildflags`, `sigmaos-dpkg-buildflags`
- **Depends on:** none declared
- **Test evidence:** `cargo test (12 tests); clippy --all-targets -D warnings; fmt --check; 100/100 differential scenarios byte-identical vs dpkg-buildflags 1.22.6; tests/build-deb.sh PASS`

## Overview

`dpkg-buildflags`-compatible build-flags query/export tool — a Rust port of
the dpkg 1.22.6 perl implementation including the vendor feature machinery
(Debian/Ubuntu/Devuan/Default), `Dpkg::Arch` tuple tables, buildflags.conf
parsing, and `DEB_*` environment overrides.

## Usage

```sh
sigmaos-dpkg-buildflags --dump                 # all flags KEY=value
sigmaos-dpkg-buildflags --get CFLAGS           # single flag
sigmaos-dpkg-buildflags --origin CFLAGS        # vendor|system|user|env
sigmaos-dpkg-buildflags --status               # full status report
sigmaos-dpkg-buildflags --query                # deb822 format
sigmaos-dpkg-buildflags --query-features hardening
sigmaos-dpkg-buildflags --list                 # supported flag names
sigmaos-dpkg-buildflags --export=sh|make|cmdline|configure
sigmaos-dpkg-buildflags --help / --version
```

## Fidelity

Byte-identical observable behaviour vs the reference tool: stdout/stderr
text, exit codes (including perl `die` `$!`/`$?` propagation quirks),
warning deduplication and line numbers, vendor detection via
`/etc/dpkg/origins`, `DPKG_ORIGINS_DIR`/`DPKG_DATADIR` overrides, and the
Ubuntu `debian/changelog` debug-prefix-map path.

## Packaging

`scripts/build-deb.sh` builds the binary with cargo and packs it as
`sigmaos-dpkg-buildflags_<ver>_<arch>.deb` via `dpkg-deb` for the SigmaOS Debian overlay
(`SigmaOS-pkgs-deb`, suite `trixie-sigmaos`). The binary
installs as `/usr/bin/sigmaos-dpkg-buildflags` — never the upstream archive name — so
it cannot collide with the corresponding Debian package.
`tests/build-deb.sh` verifies the package. Flags: `--debug`,
`--output=DIR`, `--version=VER` (default `0.1.0-1` from `Cargo.toml`).

## What's next

- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- `SigmaOS-dpkg` — package manager core
- `SigmaOS-dpkg-mergechangelogs` — changelog tooling
- `SigmaOS-deb-systemd-helper` / `SigmaOS-deb-systemd-invoke` — maintainer-script helpers

## Links

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-dpkg-buildflags)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)
