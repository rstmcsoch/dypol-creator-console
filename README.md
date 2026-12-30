<div align="center">

<img src="docs/assets/hero-banner.svg" alt="DYPOL Creator Console — Dual-Engine AI YouTube Automation" width="100%" />

<br />

<p>
  <strong>An open-source, tablet-first control center for running two independent AI YouTube production pipelines from any browser — draft, inspect, approve, and publish safely.</strong>
</p>

<p>
  <a href="https://dypol-creator-console.pages.dev">
    <img src="https://img.shields.io/badge/LIVE_CONSOLE-dypol--creator--console.pages.dev-F6D451?style=for-the-badge&logo=cloudflare&logoColor=191814&labelColor=191814" alt="Live Console" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge&labelColor=191814" alt="MIT License" />
  </a>
  <a href="https://github.com/rstmcsoch/dypol-creator-console/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/rstmcsoch/dypol-creator-console/ci.yml?branch=dypol-integration&style=for-the-badge&label=CI&labelColor=191814" alt="CI Status" />
  </a>
  <a href="docs/ARCHITECTURE.md">
    <img src="https://img.shields.io/badge/Cloudflare-Pages%20%C2%B7%20D1%20%C2%B7%20R2-FF7A00?style=for-the-badge&logo=cloudflarepages&logoColor=white&labelColor=191814" alt="Cloudflare Stack" />
  </a>
  <a href="#quick-start">
    <img src="https://img.shields.io/badge/Frontend-Zero_Build_%C2%B7_Vanilla_JS-60A5FA?style=for-the-badge&labelColor=191814" alt="Zero Build Vanilla JS" />
  </a>
</p>

<p>
  <a href="https://dypol-creator-console.pages.dev"><strong>Open Live Console</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#deployment">Deploy</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

</div>

<img src="docs/assets/pulse-divider.svg" alt="" width="100%" />

## Overview

**DYPOL Creator Console** (a **DYPOL LABS** open-source project) gives solo creators and small teams a single, phone- and tablet-friendly dashboard to operate **two AI video-production engines** without touching terminals or exposing API keys.

The workflow is intentionally simple:

> **Make a video → Review it in the browser → Approve & publish to YouTube**

All heavy rendering runs on **GitHub-hosted Actions runners** — never inside the dashboard backend. The console itself runs on **Cloudflare Pages + D1 + R2**, uses **zero frontend build tools**, and ships with self-hosted fonts and `hls.js` so it loads quickly on Android tablets, phones, and desktops.

| Engine | Upstream Repository Pattern | Output |
|---|---|---|
| **Engine A — Gemini YouTube Automation** | `<GITHUB_OWNER>/gemini-youtube-automation` | Long-form educational video (**16:9**) + companion promotional **Short** |
| **Engine B — Verticals v3** | `<GITHUB_OWNER>/youtube-shorts-pipeline` | Research-driven vertical **Shorts (9:16)** with fallback image chain |

---

<h2 id="brand-motion">Brand & Motion Assets</h2>

<table width="100%">
  <tr>
    <td width="160" align="center">
      <img src="docs/assets/dypol-logo-motion.gif" alt="DYPOL Creator Console animated logo" width="136" />
    </td>
    <td>
      <strong>New DYPOL v2.0 Brand Identity &amp; Lottie Animation</strong><br /><br />
      The console, favicons (<code>favicon.ico</code>, <code>16×16</code>, <code>32×32</code>), iOS touch icon, Android maskable icon, and PWA manifest (<code>site.webmanifest</code>) all use the new DYPOL geometric play mark.<br /><br />
      • <strong>Animated GIF preview</strong> (shown left): plays natively inside GitHub READMEs.<br />
      • <strong>Lottie JSON</strong>: <a href="docs/assets/dypol-logo.lottie.json"><code>docs/assets/dypol-logo.lottie.json</code></a> (Bodymovin v5.7.4, 3.8 KB) — ready for Lottie web/mobile players, landing pages, or docs sites. <em>(GitHub Markdown does not execute JavaScript Lottie players inline, so the animated GIF and pure SVG animations provide live motion directly here.)</em><br />
      • <strong>Animated SVGs</strong>: <a href="docs/assets/hero-banner.svg"><code>hero-banner.svg</code></a> · <a href="docs/assets/pipeline-flow.svg"><code>pipeline-flow.svg</code></a> · <a href="docs/assets/safeguards-flow.svg"><code>safeguards-flow.svg</code></a> · <a href="docs/assets/pulse-divider.svg"><code>pulse-divider.svg</code></a>
    </td>
  </tr>
</table>

---

<h2 id="features">Features</h2>

| Capability | What it does |
|---|---|
| **Tablet-First UI v2.0** | Clean bottom tab bar (**Home · Videos · Make · Settings**) on phones/tablets and a slim desktop sidebar with **Advanced** tools (*Video makers, Calendar, Technical history, Channel stats*). |
| **Light & Dark Themes** | Warm cream & charcoal design system with `#F6D451` accent, self-hosted **Sora + Poppins** fonts, no-flash theme boot, and `prefers-reduced-motion` support. |
| **Custom Review Player & HLS** | Zero-framework review player with frame-by-frame stepping (`,` / `.`), chapter markers, amber QC-warning markers (`needs_fixes`), timestamped notes (pre-fills Reject/Redo feedback), thumbnail sprites, WebVTT captions, full-quality switching, and adaptive **360p / 540p / 720p HLS** streaming via self-hosted `hls.js`. |
| **Private Cloudflare R2 Storage** | Engines upload drafts to a private R2 bucket (`drafts/<job_id>/`, 30-day auto-expiry). Published videos move to `published/<job_id>/`. Every byte is served through authenticated API proxies — never public URLs. |
| **Live GitHub Webhook Progress** | HMAC-SHA256 verified `/api/webhooks/github` ingests `workflow_run` and `workflow_job` events into D1 for live step-by-step progress, with throttled API polling fallback. |
| **Voices & Design Patterns** | Selectable narrator voices (including custom voices and blends) and visual design patterns on **Make** and **Settings**, with validation and automatic carry-over on **Redo**. |
| **Auto-Retention & Safe Delete** | Optional auto-pruning removes older jobs from D1, R2, and GitHub artifacts after review. Deleting **never** touches YouTube, and linked versions remain unchecked unless explicitly selected. |
| **Quota & Health Monitoring** | D1-cached provider quota parsing (including Wikimedia and NVIDIA FLUX fallbacks), GitHub artifact/cache usage tracking, and graceful error messages telling you what to do next. |
| **Fast Tab Switching** | 20 s client GET cache with shared in-flight request deduplication (invalidated on any mutation), idle warm-up, background `waitUntil` verdict fetches, and paused polling in background tabs. |
| **Installable PWA** | Ships with `site.webmanifest`, multi-size favicons, `apple-touch-icon.png`, and Android maskable icon so it installs cleanly on tablets and phones. |

<img src="docs/assets/pulse-divider.svg" alt="" width="100%" />

<h2 id="architecture">Architecture</h2>

<p align="center">
  <img src="docs/assets/pipeline-flow.svg" alt="DYPOL Creator Console End-to-End Dual-Engine Architecture" width="100%" />
</p>

### How the pieces fit together

1. **Creator Console (`console/`)** — Vanilla ES-module SPA served from Cloudflare Pages. Zero build step, zero runtime npm packages, self-hosted fonts and `hls.js`.
2. **Backend API (`console/functions/api/`)** — Cloudflare Pages Functions connected to **D1** (jobs, runs, uploads, settings, locks, daily cap ledger, activity) and **R2** (`MEDIA` binding for private draft/published video storage).
3. **Production Engines (`engines/`)** — Two independent GitHub repositories triggered via `workflow_dispatch`. Every run can write a `dypol-results/<run>.json` record, upload R2 review copies/sprites/captions, and stream live step status back via signed webhooks.
4. **Human-in-the-Loop Gate** — Under default settings, `full` dispatches are demoted to `draft`. Nothing uploads to YouTube until you review the rendered video and explicitly approve it.

### Orchestration Modes

1. **Primary with fallback** — Runs **Engine A** first; triggers **Engine B** only after a genuine primary failure (and only when nothing was uploaded to YouTube).
2. **Alternate engines** — Balances output by alternating between Engine A and Engine B across days or run indices.
3. **Both engines (draft mode)** — Produces two candidates side-by-side so you can compare and publish the winner.

### Five-Layer Publishing Safeguards

<p align="center">
  <img src="docs/assets/safeguards-flow.svg" alt="Five-Layer Publishing Safeguards" width="100%" />
</p>

1. **Topic Dedupe** — Normalized title matching blocks duplicate videos across both engines.
2. **Upload Registry** — Re-syncs known YouTube video IDs instead of re-uploading finished work.
3. **Atomic Publishing Lock** — Prevents double-clicks or overlapping publish calls from colliding.
4. **Daily Cap Ledger** — Enforces a hard daily upload limit (`cap_ledger` persists even if a job is deleted).
5. **Review Gate & Private Default** — Requires explicit approval (plus QC acknowledgment if `needs_fixes` is flagged) and defaults new uploads to `private` visibility.

<img src="docs/assets/pulse-divider.svg" alt="" width="100%" />

<h2 id="screenshots">Screenshots</h2>

> Captured from the v2.0 UI running locally in demo mode with the new DYPOL logo.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/preview-home-light.png" alt="DYPOL Creator Console Home (Light Mode)" width="100%" /><br />
      <sub><strong>Home — Light Theme (Desktop)</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/preview-home-dark.png" alt="DYPOL Creator Console Home (Dark Mode)" width="100%" /><br />
      <sub><strong>Home — Dark Theme (Desktop)</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/preview-make-dark.png" alt="DYPOL Creator Console Make a Video" width="100%" /><br />
      <sub><strong>Make a Video (Voices &amp; Patterns)</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/preview-login.png" alt="DYPOL Creator Console Sign In" width="100%" /><br />
      <sub><strong>Sign In Screen (New Brand Badge)</strong></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/preview-mobile.png" alt="DYPOL Creator Console Mobile View" width="280" /><br />
  <sub><strong>Mobile / Tablet Tab Bar (390×844)</strong></sub>
</p>

<img src="docs/assets/pulse-divider.svg" alt="" width="100%" />

<h2 id="quick-start">Quick Start (Local Demo Mode)</h2>

No API keys, no database setup, and no `npm install` needed to explore the console locally:

```bash
git clone https://github.com/rstmcsoch/dypol-creator-console.git
cd dypol-creator-console

node dev/server.js
# Open http://localhost:8788  →  password: dypol-demo
```

Demo mode uses an **in-memory backend** implementing the exact same API contract as Cloudflare Pages Functions. Every simulated record is clearly labeled `DEMO` in the UI.

<h2 id="deployment">Production Deployment (Cloudflare Pages Free Tier)</h2>

> ⚠️ Always deploy **`console/`** — never the repository root (`pages_build_output_dir = "."` inside `console/wrangler.toml`).

```bash
cd console

# 1. Create the D1 database and apply the schema
npm run db:create
npm run db:schema
# (upgrading an older database? also run migrations/002.sql through 007.sql sequentially)
# (update database_id in console/wrangler.toml with your own D1 database UUID)

# 2. Generate your PBKDF2 admin password hash
npm run hash-password

# 3. Verify completeness & deploy to Cloudflare Pages
npm run deploy
```

Then:
1. Bind your private R2 bucket (`MEDIA` → `dypol-media`) with a 30-day lifecycle rule on `drafts/`.
2. Configure server-side secrets via `npx wrangler pages secret put <NAME>` (see [docs/SECRETS.md](docs/SECRETS.md)).
3. Fork both engine repositories and apply the patches under [`engines/`](engines/README.md).
4. Point the console to your forks in **Settings → Video makers** and test with a `draft` run and `private` visibility.

Full guides: **[docs/SETUP.md](docs/SETUP.md)** · **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** · **[docs/SECRETS.md](docs/SECRETS.md)**.

---

## Repository Layout

```text
dypol-creator-console/
├── console/                      # ← Deploy THIS folder to Cloudflare Pages
│   ├── index.html                # SPA shell, favicons, OG metadata, login screen
│   ├── favicon.ico               # Multi-resolution favicon (16/32/48)
│   ├── site.webmanifest          # PWA manifest (Android/tablet installable)
│   ├── _headers                  # Cache-Control headers for fonts, vendor, images
│   ├── wrangler.toml             # Cloudflare Pages, D1 & R2 bindings
│   ├── schema.sql                # D1 schema (jobs, runs, uploads, locks, settings)
│   ├── migrations/               # Incremental D1 migrations (002–007)
│   ├── config/voices.json        # Supported narrator voice catalog
│   ├── scripts/hash-password.cjs # PBKDF2 password hash generator
│   ├── assets/
│   │   ├── css/                  # Design system (app.css, reskin.css)
│   │   ├── fonts/                # Self-hosted Sora & Poppins woff2 fonts
│   │   ├── img/                  # DYPOL logo, favicons, touch & maskable icons
│   │   ├── js/                   # Vanilla ES modules (router, player, pages, cache)
│   │   └── vendor/               # Self-hosted hls.light-1.7.4.min.mjs (Apache-2.0)
│   └── functions/api/            # Cloudflare Pages Functions API & _lib/
├── dev/server.js                 # Local in-memory demo server (same API contract)
├── engines/
│   ├── engine-a-patches/         # Engine A workflow + phase/upload control patches
│   └── engine-b-patches/         # Engine B image-gen fix + draft→publish handoff
├── docs/
│   ├── assets/                   # Animated SVGs, Lottie JSON, motion GIF, previews
│   └── *.md                      # Setup, deployment, architecture, security, limits
├── tests/                        # Automated Node.js & Python test suites
├── .github/                      # Hardened CI workflow, Dependabot, issue/PR templates
├── LICENSE                       # MIT License
├── THIRD_PARTY_NOTICES.md        # Third-party attributions (hls.js, fonts)
├── CONTRIBUTING.md               # Contributor workflow & guidelines
├── CODE_OF_CONDUCT.md            # Contributor Covenant v2.1
├── SECURITY.md                   # Responsible disclosure & hardening checklist
└── CHANGELOG.md                  # Release history
```

---

## Testing & CI

Every push and pull request runs automated checks via [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (SHA-pinned actions, least-privilege `contents: read` permissions):

```bash
# JavaScript tests (223 checks, zero external deps)
node --test tests/*.test.js

# Deployment completeness check
npm --prefix console run preflight

# JS syntax check
find console/assets/js console/functions dev -name '*.js' -print0 | xargs -0 -n1 node --check

# Python engine patch tests (requires requests + pyyaml + pillow)
python3 -m pip install requests pyyaml pillow
for f in tests/*.test.py; do python3 "$f"; done
```

See [docs/TESTING.md](docs/TESTING.md) for the breakdown between unit/simulated checks and live-credential manual verification.

---

## Security & Free-Tier Notes

- **Security model**: Admin login checks a PBKDF2 hash from server secrets and issues HMAC-signed `HttpOnly; Secure; SameSite=Strict` cookies. Every mutating route requires authentication; webhooks verify `X-Hub-Signature-256` in constant time. The browser only ever sees `configured / not configured` flags — never raw secrets. Read [SECURITY.md](SECURITY.md) for details.
- **Engine fixes included**:
  - **Engine B `broll.py`** — replaces retired `gemini-2.0-flash-exp-image-generation` with `gemini-nano-banana-2.1` (`generateContent`, `responseModalities: ["TEXT", "IMAGE"]`, `imageConfig`), retries, timeouts, Pexels/gradient fallback, and `broll_manifest.json` provenance.
  - **Engine A** — migrates retired `gemini-2.5-flash` to `gemini-3.6-flash`, defaults uploads to `private` via `YOUTUBE_PRIVACY_STATUS`, and preserves both long-form and Short YouTube IDs separately.
- **Free-tier reality check**: Cloudflare Pages, D1, R2 (10 GB), and GitHub Actions have generous free tiers — see [docs/FREE_TIER.md](docs/FREE_TIER.md) for exact limits. Gemini API usage is **not** unlimited-free beyond free-tier quotas.

---

<h2 id="documentation">Documentation</h2>

| Document | Contents |
|---|---|
| [docs/SETUP.md](docs/SETUP.md) | Local demo run and first production deployment |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Step-by-step Cloudflare Pages, D1 & R2 setup |
| [docs/SECRETS.md](docs/SECRETS.md) | All server/engine secrets & YouTube OAuth setup |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System design, API routes, and data flow |
| [docs/ORCHESTRATION.md](docs/ORCHESTRATION.md) | Execution modes, dedupe, locks, caps, and retries |
| [docs/UI-V2.md](docs/UI-V2.md) | UI v2.0 layout, review player, R2 storage, and Delete UX |
| [docs/ADDING-VOICES.md](docs/ADDING-VOICES.md) | Adding narrator voice presets & custom blends |
| [docs/DESIGN-PATTERNS.md](docs/DESIGN-PATTERNS.md) | Configuring visual design patterns |
| [docs/FREE_TIER.md](docs/FREE_TIER.md) | Verified platform limits & cost caveats |
| [docs/TESTING.md](docs/TESTING.md) | Automated vs. manual verification matrix |
| [docs/LIMITATIONS.md](docs/LIMITATIONS.md) | Honest limitations and trade-offs |
| [AUDIT.md](AUDIT.md) | Full technical audit & pre-deployment repair report |
| [REPORT.md](REPORT.md) | Initial completion report (works / incomplete / manual) |

---

## Contributing & Open Source

Contributions, bug reports, documentation improvements, and feature ideas are welcome!

- Read **[CONTRIBUTING.md](CONTRIBUTING.md)** to get started.
- Please follow our **[Code of Conduct](CODE_OF_CONDUCT.md)**.
- Found a security issue? Report it privately per **[SECURITY.md](SECURITY.md)**.
- Track releases in **[CHANGELOG.md](CHANGELOG.md)**.

## License

Licensed under the **[MIT License](LICENSE)** © 2026 **DYPOL LABS**.
Third-party components and font attributions are listed in **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**.

<img src="docs/assets/pulse-divider.svg" alt="" width="100%" />

<div align="center">
  <strong>DYPOL LABS</strong> · Build · Automate · Create<br />
  <a href="https://dypol-creator-console.pages.dev">dypol-creator-console.pages.dev</a>
</div>
