# Changelog

All notable changes to TraceZero are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.3] — 2026-12-19

### Changed
- **Consolidated repository**: `SyntaxSouq/TraceZero-v0.1.1` and
  `SyntaxSouq/TraceZero-v0.1.2` are merged into `SyntaxSouq/TraceZero`. Releases
  are now tracked as the `v0.1.1` / `v0.1.2` / `v0.1.3` git tags and GitHub
  Releases instead of separate repositories.
- Project URLs, README badges, CONTRIBUTING, SECURITY and the HTML report
  footer point to the canonical repository.
- README: version selector replaced by a Releases table, stack section
  updated, scheduled-scan docs corrected (no bundled timer yet).
- Version bumped to `0.1.3`.

### Fixed
- `--rotate` no longer gives up when `shadowshift rotate` fails (e.g. an older
  ShadowShift without that subcommand); it falls back to `stem` NEWNYM and
  reports the CLI error. ShadowShift 2.0.1 ships `shadowshift rotate`.
- JSON reports carry the real package version instead of a hard-coded `0.1.0`.
- HTTP-header probe retries reflection endpoints and normalizes header names,
  so one slow endpoint does not fail the entire probe.

## [0.1.2] — 2026-12-17

### Added
- **Windows support**: the `dns_leak` probe now enumerates configured resolvers
  on Windows via PowerShell (`Get-DnsClientServerAddress`, locale-independent),
  and private/loopback/link-local classification uses `ipaddress` so both IPv4
  and IPv6 resolvers are handled correctly.
- CI test matrix now runs on `windows-latest` alongside Ubuntu and macOS
  (Python 3.11 + 3.12).
- README "Platform support" section covering Linux, macOS and Windows.
- Unit tests for the DNS resolver helpers (no network required).

### Changed
- `pyproject.toml` classifiers now list macOS and Windows in addition to Linux.
- `ruff check` / `ruff format` cleanup across the codebase so the CI lint job
  passes (import order, `X | None` annotations, line formatting); `B008`
  ignored for Typer's documented `typer.Option(...)` default pattern.
- Version bumped to `0.1.2`.

## [0.1.1] — 2026-12-17

### Added
- **HTML + PDF reporters** (`tracezero scan --html report.html --pdf report.pdf`),
  backed by Jinja2 + WeasyPrint with a graceful HTML-only fallback.
- **Branding assets** — SVG logo, PNG logo, OG banner, sanitized demo
  screenshots and a looping demo GIF, regenerated via `scripts/make_assets.py`.
- **SOCKS proxy support** — `httpx[socks]` + `socksio` in base dependencies so
  the bundled `tor` profile (`socks5h://127.0.0.1:9050`) works out of the box.
- `CHANGELOG.md`.

### Changed
- **`dns_leak` probe rewritten (v2)**: instead of relying on a flaky third-party
  reflection endpoint, it now combines three independent signals — local
  resolver enumeration from `/etc/resolv.conf`, a DoH control query to
  `dns.google/resolve`, and an optional best-effort reflection probe. Each
  degrades gracefully. The probe now always produces a stable hash, so the
  correlator accounts for DNS configuration as a linkability vector.
- README: demo GIF hero, sanitized screenshot, v0.1.1 roadmap entry.
- Version bumped to `0.1.1`.

### Fixed
- DNS leak probe no longer fails with `301` redirects / `JSONDecodeError`
  when `api.ip.sb` returns non-JSON or redirects.
- `httpx` client honours redirects (`follow_redirects=True`) for probe
  endpoints.

## [0.1.0] — 2026-12-16

### Added
- Initial project scaffold: Typer CLI (`scan`, `compare`, `list`, `report`,
  `doctor`, `wipe`), DuckDB history store, weighted-overlap correlator,
  JSON reporter, ShadowShift integration stub, `default` and `tor` profiles.
- Five probes: `ip_geo`, `dns_leak`, `ipv6_leak`, `http_headers`,
  `tls_fingerprint`.
- 6 smoke tests, GitHub Actions CI (lint + test + build), SECURITY.md,
  CONTRIBUTING.md, docs/ARCHITECTURE.md.
