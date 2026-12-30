# Changelog

All notable changes to **DYPOL Creator Console** are documented here.

## [2.0.0] — Open Source Release & Rebrand (2026-12)

### Added
- **New brand identity** — replaced inline SVG placeholders with the new DYPOL Creator Console geometric play logo, multi-size `favicon.ico`, PNG favicons (`16×16`, `32×32`), `apple-touch-icon.png`, maskable icon, and `site.webmanifest` PWA manifest.
- **Open-source governance** — added `LICENSE` (MIT), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `.gitignore`, GitHub issue/PR templates, and a hardened GitHub Actions CI workflow.
- **Redesigned README** — added live deployment link (`https://dypol-creator-console.pages.dev`), architecture explanation, custom animated SVG hero & pipeline diagrams, Lottie animation asset, refreshed v2.0 screenshots, and complete documentation links.
- **Cache headers** — added `Cache-Control` rules for `/assets/img/*` and `/favicon.ico` in `console/_headers`.

### Changed
- **Performance optimizations** — 20 s client GET cache with shared in-flight request deduplication (invalidated on mutations), idle tab warm-up, background engine verdict fetch via `waitUntil`, background storage sweep with 5 min usage cache, 2 min cached Overview GitHub probe capped at 1.5 s, single D1 list read, and paused progress polling when tab is hidden.
- **Review & retention UX** — centered responsive review modal with edge margins and fixed header/footer, Upload to YouTube action row under player, real thumbnails from R2/YouTube, per-click upload visibility selector, and auto-prune retention setting (never deletes from YouTube).
- **Voices & design patterns** — selectable voices and design patterns on Make & Settings with validation and Redo carry-over; fixed "Start with backup" honoring picked video kind.
- **UI v2.0 reskin** — warm cream/charcoal design system with yellow accent (`#F6D451`), self-hosted Sora + Poppins fonts, light/dark theme toggle with no-flash boot, reduced-motion-safe ripple and page transitions, and stale-navigation guard.

### Removed
- Untracked committed Python bytecode files (`__pycache__/*.pyc`) from `engines/`.

## [1.1.0] — Media Streaming, R2 & Live Progress

### Added
- **Cloudflare R2 video storage** (`drafts/` with 30-day lifecycle expiry, `published/` archival) with private authenticated streaming proxies.
- **Custom review player & HLS streaming** — frame step, chapter markers, QC warning markers (`needs_fixes` verdict enforcement), timestamped notes, thumbnail sprites, WebVTT captions, and adaptive 360p/540p/720p playback via self-hosted `hls.js`.
- **GitHub webhook live progress** — HMAC-SHA256 verified `/api/webhooks/github` storing live workflow steps in D1 (migration `003.sql`) with polling fallback and transient 5xx dispatch retries.
- **Safe deletion** — removes D1 rows, GitHub runs/artifacts, and R2 objects without touching YouTube; linked versions stay unchecked by default.
- **Quota & health panel** — D1-cached provider limit parsing (including Wikimedia and NVIDIA FLUX fallback), artifact/cache usage tracking, and 30-day "Keep me signed in" option.

## [1.0.0] — Initial Release (2026-10)

### Added
- Dual-engine AI YouTube automation dashboard for Cloudflare Pages + D1 + GitHub Actions.
- Orchestration modes: Primary with fallback, Alternate engines, Both engines (draft comparison).
- Five-layer publishing safeguards: normalized dedupe, upload registry, atomic publishing lock, daily cap ledger, and review-required gate.
- Engine A (`dypol_control.py`, `uploader.py`, `main.dispatch.yml`) and Engine B (`broll.py` Gemini image API migration, `verticals.workflow.yml`, draft-to-publish handoff) patches.
- In-memory local demo server (`dev/server.js`) and initial automated JS/Python test suite.
