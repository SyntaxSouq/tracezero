<p align="center">
  <img src="docs/logo.png" alt="TraceZero" width="140" />
</p>

<h1 align="center">TraceZero</h1>

<p align="center">
  <strong>Rotate, then verify your assumptions.</strong><br/>
  Privacy-posture self-audit for your Tor/VPN stack.<br/>
  Network probes and heuristic cross-session linkability; browser probes are planned.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-blue.svg"></a>
  <a href="https://pypi.org/project/tracezero-cli/"><img alt="PyPI" src="https://img.shields.io/pypi/v/tracezero-cli.svg"></a>
  <a href="https://github.com/SyntaxSouq/TraceZero/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/SyntaxSouq/TraceZero/ci.yml?branch=main"></a>
  <a href="https://github.com/SyntaxSouq/TraceZero/releases"><img alt="Release" src="https://img.shields.io/github/v/release/SyntaxSouq/TraceZero"></a>
  <a href="https://pypi.org/project/tracezero-cli/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/tracezero-cli.svg"></a>
  <a href="#contributing"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
</p>

<p align="center">
  <img src="docs/demo.gif" alt="TraceZero demo — scan, probe table, and cross-session linkability" width="820">
</p>

---

> **One repository, every release.** `tracezero-v0.1.1` and `tracezero-v0.1.2`
> now live here as git tags and [GitHub Releases](https://github.com/SyntaxSouq/TraceZero/releases).
> See [Releases](#releases) below.

You rotated your Tor exit. Great. But your **JA3 fingerprint didn't change**,
your **canvas hash is identical**, and your **Accept-Language still reads
`en-US,en;q=0.9`**. Those stable signals may let an observer correlate
sessions; an IP change alone does not establish unlinkability.

**TraceZero is the tool that tells you this.**

## TL;DR

```bash
pipx install tracezero-cli  # or: uv tool install tracezero-cli
tracezero scan --profile tor --rotate --persist
```

Illustrative output (synthetic addresses and fingerprints):

```
tracezero scanning profile=tor  probes=5
  ✓ ip_geo             info     Exit 203.0.113.42 (AS64512, DE)
  ✓ dns_leak           info     System resolver: 10.0.0.1 (ASN ?)
  ✓ ipv6_leak          info     No routable IPv6 detected
  ✓ http_headers       info     HTTP headers look like 'firefox'
  ✓ tls_fingerprint    low      JA3=DEMO0000…  JA4=t13dDEMO00 (from 203.0.113.42)

Cross-session linkability
┏━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ prior session┃ score ┃ shared vectors                               ┃
┡━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ 3a1c0f92     │ 0.87  │ tls_fingerprint, http_headers                │
│ 9b8e2c41     │ 0.82  │ tls_fingerprint                              │
│ c02d1f77     │ 0.68  │ http_headers, dns_leak                       │
└──────────────┴───────┴──────────────────────────────────────────────┘
drift vs baseline: tls_fingerprint unchanged across 3 rotations
```

TraceZero highlights **which vectors** stayed stable. Its score is a
heuristic, not proof of identification or an anonymity guarantee.

<p align="center">
  <img src="docs/screenshots/scan.png" alt="Sanitized TraceZero scan output: probe table and 1.00 linkability score" width="820">
  <br><em>Demo uses placeholder values (203.0.113.42, AS64512, DEMO hashes) — no real IP or fingerprint is shown.</em>
</p>

## What it does

TraceZero runs a suite of **network-side probes** from your machine —
*through* your actual Tor / VPN / proxy — and measures:

| Vector | Question it answers |
|--------|---------------------|
| **IP / ASN / Geo** | Which exit infrastructure are you actually leaving through? |
| **DNS leaks** | Are your resolver queries escaping the tunnel? |
| **IPv6 side-channels** | Is a routable v6 address bypassing your v4-only tunnel? |
| **HTTP header fingerprint** | Do your headers scream *python-httpx* or *Firefox 128*? |
| **TLS (JA3 / JA4) fingerprint** | Does your ClientHello persist across IP rotations? |
| **Browser fingerprint** *(roadmap)* | Canvas, Audio, WebGL, font, WebRTC |

With persisted history, it **correlates scans** and computes a heuristic
linkability score from shared vectors.

## Why it exists

| Approach | Primary scope | Where TraceZero fits |
|----------|---------------|----------------------|
| Browser fingerprint test pages (e.g. BrowserLeaks, CreepJS) | Browser-visible properties | Browser probes are planned here; use dedicated browser tests today |
| IP / DNS test pages | Snapshot of exit or resolver behavior | CLI network probes with transparent endpoints |
| Tor circuit rotation | Requests a fresh circuit | Compare stable network-side vectors across persisted sessions |
| **TraceZero** | Local CLI orchestration and heuristic correlation | Scheduled scans via cron today; `watch` is planned |

The goal is repeatable self-audits, not a claim that other tools lack
correlation or that a high score proves real-world identification.

## Install

Python 3.11+ on Linux, macOS or Windows.

> **Correct package name — read this first.** The PyPI package is **`tracezero-cli`**,
> not `tracezero`. Running `pip install tracezero` downloads a *different, unrelated*
> project. The command this installs is still called `tracezero`.

### Step 1 — Install `pipx` (once)

`pipx` puts the tool on your PATH in its own clean environment. Debian/Ubuntu:

```sh
sudo apt update && sudo apt install -y pipx git
pipx ensurepath          # then close and reopen the terminal once
```

macOS (with Homebrew): `brew install pipx && pipx ensurepath`.
Windows (PowerShell): `py -m pip install --user pipx && py -m pipx ensurepath`.

### Step 2 — Install TraceZero (one command)

```sh
pipx install tracezero-cli
```

Optional browser probes and PDF reports:

```sh
pipx install "tracezero-cli[browser,pdf]"
pipx runpip tracezero-cli playwright install chromium   # browsers for canvas/WebGL probes
```

PDF output uses WeasyPrint, which needs system Pango/GTK libraries (Debian/Ubuntu:
`sudo apt install -y libpango-1.0-0 libpangocairo-1.0-0 libgtk-3-0`). JSON and HTML
reports need nothing extra.

### Step 3 — Check it works

```sh
tracezero --version
tracezero doctor         # reports which probes your machine can run
tracezero scan           # first self-audit
```

Arch / Debian packages and a Homebrew tap are planned for v0.2.

## Platform support

| OS | Status | Notes |
|----|--------|-------|
| **Linux** | ✅ Fully supported | DNS probe reads `/etc/resolv.conf`; ShadowShift integration available. |
| **macOS** | ✅ Supported | DNS probe reads `/etc/resolv.conf`; `--rotate` falls back to `stem` (ShadowShift CLI is Linux-only). |
| **Windows** | ✅ Supported | DNS probe enumerates resolvers via PowerShell (`Get-DnsClientServerAddress`); `--rotate` is a no-op unless Tor + `stem` is installed. |

Python 3.11+ is required on all platforms. The `--pdf` extra (WeasyPrint) on
Windows additionally needs Pango/GTK libraries; JSON and HTML reports have no
extra requirements.

## Usage

### Basic scan

```bash
tracezero scan                # uses profile=default, no persistence
tracezero scan --persist      # save to history for later correlation
tracezero scan --persist --html report.html --pdf report.pdf
```

### Tor + ShadowShift (the flagship workflow)

```bash
tracezero scan --profile tor --rotate --persist
```

- `--profile tor` routes every probe through `socks5h://127.0.0.1:9050`.
- `--rotate` calls `shadowshift rotate` (ShadowShift ≥ 2.0.1, no root needed)
  or falls back to `stem` NEWNYM over the Tor ControlPort (`pip install stem`)
  before scanning. Check the rotation outcome; a new exit is not guaranteed.
- `--persist` records the session so the next scan can be compared to it.

Repeat persisted scans after rotations, respecting Tor's roughly 10-second
NEWNYM limit. A high score suggests stable measured vectors worth investigating;
it does not prove attribution. A NEWNYM request does not guarantee a different exit.

### Scheduled scans

There is no bundled timer yet (`tracezero watch` is on the v0.2 roadmap).
Until then, schedule persisted scans yourself, e.g. with cron:

```bash
# every 30 minutes, appended to history for correlation
*/30 * * * * tracezero scan --profile tor --persist --out ~/.local/state/tracezero-last.json
```

The `thresholds.linkability_alert` value in each profile is reserved for the
upcoming alerting in `tracezero watch`.

### Compare two saved sessions

```bash
tracezero compare 3a1c0f 9b8e2c
```

### See what you're about to hit before scanning

```bash
tracezero scan --list-endpoints
```

Prints every URL the scan will contact. Nothing happens until you run it
again without the flag.

## Configuration

Profiles are YAML files loaded from (in order of precedence):

1. `~/.config/tracezero/profiles/`
2. `<package>/tracezero/profiles/`  (bundled)

Two are shipped: **`default`** and **`tor`**. To add your own:

```bash
mkdir -p ~/.config/tracezero/profiles
cp $(python -c 'import tracezero.config as c; print(c.PKG_PROFILES_DIR)')/tor.yaml \
   ~/.config/tracezero/profiles/vpn-mullvad.yaml
$EDITOR ~/.config/tracezero/profiles/vpn-mullvad.yaml
```

Every profile declares:
- Which probes to run.
- Proxy / Tor controller.
- Per-probe options (`tls_endpoint`, `user_agent`, `expect_ipv6`, …).
- Thresholds (`linkability_alert`).

## Extending

Probes are plugins. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#adding-a-probe)
for the one-interface contract:

```python
from tracezero.probes.base import BaseProbe, ProbeContext
from tracezero.models import ProbeResult


class MyProbe(BaseProbe):
    name = "my_probe"
    endpoints = ("https://echo.example.org/",)

    async def run(self, ctx: ProbeContext) -> ProbeResult:
        r = await ctx.http.get(self.endpoints[0])
        return self.make_result(summary="ok", features=r.json(), stable_key=r.json()["sig"])
```

Register in `src/tracezero/probes/__init__.py::ALL_PROBES` and add the name
to any profile. Done.

## Privacy & ethics

- **Explicit storage.** History is stored with `--persist`; explicit JSON,
  HTML and PDF output paths also write files. Probes contact the listed endpoints.
- **Limits.** Scores are heuristics, not an anonymity or identification guarantee.
- **Zero telemetry.** No analytics, no update checks, no phone-home.
- **Defensive scope.** TraceZero audits *your own client*. It is not a
  reconnaissance tool against third parties, and PRs that turn it into one
  will be rejected.
- **Endpoint transparency.** `tracezero scan --list-endpoints` prints every
  URL before any request is sent, so you can firewall-list them.

Read [SECURITY.md](SECURITY.md) for the reporting policy and hardening
checklist.

## Stack context

TraceZero is the **Verify** layer of a small defensive privacy stack —
*Rotate → Automate → Verify → Prevent*:

| Stage | Project | Role |
|-------|---------|------|
| Rotate | [ShadowShift](https://github.com/SyntaxSouq/ShadowShift) | Tor circuit rotation for testing your own setup |
| Automate | [gnome-extensions](https://github.com/SyntaxSouq/Gnome-Extensions) · [CommitPrint Action](https://github.com/SyntaxSouq/CommitPrint) | Desktop scans and CI audits |
| **Verify** | **TraceZero** *(this repo)* · [CommitPrint](https://github.com/SyntaxSouq/CommitPrint) · [Unvoice](https://github.com/SyntaxSouq/Unvoice) | Network, git-metadata and writing-style linkability |
| Prevent | ClipSentry · TunnelGuard | *Roadmap* |

## Releases

| Version | Highlights | Tag |
|---------|-----------|-----|
| **v0.1.3** *(latest)* | Consolidated repository, rotation fallback and accurate JSON version | [v0.1.3](https://github.com/SyntaxSouq/TraceZero/releases/tag/v0.1.3) |
| v0.1.2 | Windows DNS resolver support, Linux/macOS/Windows CI | [v0.1.2](https://github.com/SyntaxSouq/TraceZero/releases/tag/v0.1.2) |
| v0.1.1 | Resilient DNS-leak probe, HTML/PDF reporters, SOCKS support | [v0.1.1](https://github.com/SyntaxSouq/TraceZero/releases/tag/v0.1.1) |

Pin a specific version with `pipx install tracezero-cli==0.1.2`. Full notes:
[CHANGELOG.md](CHANGELOG.md).

## Roadmap

**v0.1.3** *(current, alpha)* — repository consolidation (`tracezero-v0.1.1`
and `tracezero-v0.1.2` merged into `SyntaxSouq/TraceZero`); `--rotate` falls
back to `stem` when the ShadowShift CLI fails.

**v0.1.2** — Windows support: DNS resolver enumeration via
PowerShell (`Get-DnsClientServerAddress`), `windows-latest` in CI, platform
classifiers, README platform-support matrix.

**v0.1.1** — resilient DNS-leak probe (local resolvers + DoH
control), HTML + PDF reporters (`--html` / `--pdf`), branding assets, SOCKS
proxy support.

**v0.1.0** — initial scaffold: CLI, DuckDB store, correlator v1, ShadowShift
integration, 5 probes, JSON reporter.

**v0.1.x**
- Fuzzy similarity for canvas / audio jitter (MinHash LSH).
- Self-hosted reflection endpoints (JA3/STUN/IP echo) shipped as a Docker Compose.
- Additional profiles: Mullvad, I2P, Qubes, Kicksecure, Whonix.

**v0.2**
- Playwright probes: canvas, audio, WebGL, fonts, WebRTC.
- `tracezero watch` systemd timer + Discord / Slack webhook alerts.
- GitHub Action for CI posture checks.

**v0.3**
- Live React dashboard (`tracezero dashboard`).

**v0.4**
- Enterprise / team mode (shared history, SSO, compliance exports).
- Additional integrations: Qubes OS, Kicksecure, Whonix, I2P.
- Plugin marketplace for community probes.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Probe PRs, correlation-model feedback,
and profile contributions are especially welcome.

## License

Apache-2.0. See [LICENSE](LICENSE).

## Star history

If TraceZero helped you catch a leak, a star is the fastest way to say so
and help the next operator find it too.

[![Star History Chart](https://api.star-history.com/svg?repos=SyntaxSouq/TraceZero&type=Date)](https://star-history.com/#SyntaxSouq/TraceZero&Date)
