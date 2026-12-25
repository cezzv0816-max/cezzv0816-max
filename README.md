<p align="center">
  <a href="https://github.com/cezzv0816-max/atlas-risk-cockpit">
    <img src="https://raw.githubusercontent.com/cezzv0816-max/atlas-risk-cockpit/main/web/media/preview-console-en.png" alt="Atlas Risk Guard & Cockpit" width="100%" />
  </a>
</p>

<h2 align="center">Quant Risk Infrastructure &amp; Fail-Closed Execution Systems</h2>

<p align="center">
  <em>Building zero-dependency local pre-trade risk firewalls, verifiable audit trails, and real-time multi-asset observability for live trading bots.</em>
</p>

<p align="center">
  <a href="https://pypi.org/project/atlas-risk-guard/"><img src="https://img.shields.io/pypi/v/atlas-risk-guard?style=flat-square&amp;color=6ce0c2&amp;label=PyPI%20atlas-risk-guard" alt="PyPI" /></a>
  <a href="https://cezzv0816-max.github.io/atlas-risk-cockpit/demo/"><img src="https://img.shields.io/badge/Live%20Demo-V5.2%20Console-ebd197?style=flat-square" alt="Live Demo" /></a>
  <a href="https://cezzv0816-max.github.io/atlas-risk-cockpit/verify/"><img src="https://img.shields.io/badge/90--Day%20Ledger-SHA--256%20Verified-7ec2b1?style=flat-square" alt="Audit Ledger" /></a>
  <a href="https://deepwiki.com/cezzv0816-max/atlas-risk-cockpit"><img src="https://img.shields.io/badge/DeepWiki-Architecture%20Q%26A-4c9aff?style=flat-square" alt="DeepWiki" /></a>
</p>

---

### About

Independent quantitative systems engineer focused on **pre-trade risk controls, execution resilience, and zero-trust local tooling** for 24/7 algorithmic trading (`Freqtrade`, `CCXT`, and custom Python engines).

Core engineering principles:
- **Zero runtime dependencies** where safety matters (`Python 3.10+ stdlib only`, auditable in minutes).
- **Fail-closed by default** — corrupted configs, stale feeds, missing stops, or timeout errors must block entries rather than silently degrade to allow.
- **Pre-registered accountability** — ruleset SHA-256 hashes locked upfront and tracked forward rather than cherry-picking backtests.

---

### Featured Open-Source Project

| Project | Summary | Status |
| --- | --- | --- |
| [**Atlas Risk Guard & Cockpit**](https://github.com/cezzv0816-max/atlas-risk-cockpit) | Strategy-agnostic **local 8-layer Fail-Closed Pre-Trade Risk Firewall** (`pip install atlas-risk-guard`, MIT, `dependencies = []`), `shadow` dry-run mode, Freqtrade `AtlasGuardMixin`, `@atlas_guard`, SHA-256 hash-chained audit logs, Prometheus `/metrics`, V5.2 multi-asset console (`+ Watch` live Binance perps), and native Android `v1.5.3` companion app with home-screen glass HUD widget. | <a href="https://github.com/cezzv0816-max/atlas-risk-cockpit/actions/workflows/ci.yml"><img src="https://github.com/cezzv0816-max/atlas-risk-cockpit/actions/workflows/ci.yml/badge.svg" alt="CI" /></a><br /><a href="https://github.com/cezzv0816-max/atlas-risk-cockpit/actions/workflows/codeql.yml"><img src="https://github.com/cezzv0816-max/atlas-risk-cockpit/actions/workflows/codeql.yml/badge.svg" alt="CodeQL" /></a><br /><a href="https://securityscorecards.dev/viewer/?uri=github.com/cezzv0816-max/atlas-risk-cockpit"><img src="https://api.securityscorecards.dev/projects/github.com/cezzv0816-max/atlas-risk-cockpit/badge" alt="OpenSSF Scorecard" /></a><br /><a href="https://pypi.org/project/atlas-risk-guard/"><img src="https://img.shields.io/pypi/v/atlas-risk-guard?style=flat-square&amp;color=6ce0c2&amp;label=PyPI" alt="PyPI" /></a> |

---

### Tech Stack

| Area | Tools &amp; Architecture |
| --- | --- |
| **Core &amp; SDK** | Python 3.10–3.13 (`stdlib`-only, PEP 561 typed, PEP 740 OIDC PyPI provenance), SQLite WAL |
| **Trading &amp; Risk** | Freqtrade, CCXT, Binance Futures APIs, Fail-Closed Pre-Trade Gates, SHA-256 Audit Chains |
| **Observability &amp; Ops** | Prometheus `/metrics`, Grafana, Linux `systemd` timers &amp; self-healing watchdogs, Docker |
| **Client &amp; Mobile** | Vanilla JS + Lightweight Charts + Pure SVG (strict CSP), PWA, Native Android Java (Keystore AES-GCM &amp; HUD Widgets) |

---

### Links &amp; Verification

- **Interactive Browser Demo (Zero Login)**: https://cezzv0816-max.github.io/atlas-risk-cockpit/demo/
- **Public 90-Day Forward Audit Ledger**: https://cezzv0816-max.github.io/atlas-risk-cockpit/verify/
- **PyPI Package**: https://pypi.org/project/atlas-risk-guard/
- **Project Website**: https://cezzv0816-max.github.io/atlas-risk-cockpit/
