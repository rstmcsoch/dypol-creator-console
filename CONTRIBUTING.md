# Contributing to DYPOL Creator Console

Thank you for your interest in contributing! DYPOL Creator Console is an open-source, dual-engine AI YouTube automation dashboard maintained by **DYPOL LABS**.

## Ways to Contribute

- **Bug reports** — report unexpected behavior, UI glitches, or safeguard gaps using the Bug Report issue template.
- **Feature requests** — suggest improvements to the review player, orchestration modes, voices, or creator workflow.
- **Documentation** — clarify setup steps, Cloudflare/GitHub configuration, or engine patch guides.
- **Code & tests** — fix bugs, improve performance, add voice presets, or tighten test coverage.

## Local Development Setup

You only need **Node.js 20+** and **Python 3.11+** (no `npm install` is required to run the demo console or JS tests).

```bash
# 1. Fork & clone the repository
git clone https://github.com/<your-username>/dypol-creator-console.git
cd dypol-creator-console

# 2. Run the local demo console (in-memory backend, zero external keys)
node dev/server.js
# Open http://localhost:8788  →  password: dypol-demo
```

## Running Checks & Tests

Before opening a pull request, make sure every relevant check passes:

```bash
# Run all JavaScript tests (Node built-in test runner)
node --test tests/*.test.js

# Verify Cloudflare Pages deploy directory completeness
npm --prefix console run preflight

# Syntax check JS files
find console/assets/js console/functions dev -name '*.js' -print0 | xargs -0 -n1 node --check

# Syntax check Python engine patches
python3 -m py_compile engines/engine-a-patches/*.py engines/engine-b-patches/*.py

# Run Python engine tests (requires requests + pyyaml + pillow)
pip install requests pyyaml pillow
python3 tests/engine_a_phase.test.py
python3 tests/engine_b_handoff.test.py
python3 tests/workflow_checks.test.py
python3 tests/broll_migration.test.py
```

## Coding Guidelines

- **Zero frontend build step & zero runtime dependencies** — keep `console/` plain HTML, CSS, and ES modules so it deploys directly to Cloudflare Pages.
- **Safety first** — never bypass review-required gates, duplicate detection, publishing locks, daily caps, or `private` default upload visibility.
- **No secrets in git** — never commit real API keys, GitHub tokens, OAuth credentials, or `.env` / `.dev.vars` files.
- **Keep docs honest** — label simulated tests as simulated, and update docs when changing workflows, settings, or API routes.
- **Accessibility & responsiveness** — verify changes work cleanly across phone (`390×844`), tablet (`820×1180` / `1280×800`), and desktop (`1440×900`), in both light and dark themes, and respect `prefers-reduced-motion`.
- **Self-hosted assets** — keep fonts and vendor scripts self-hosted inside `console/assets/`.

## Submitting a Pull Request

1. Create a feature branch from the default branch (`dypol-integration`):
   ```bash
   git checkout -b feat/short-descriptive-name
   ```
2. Make focused, well-scoped commits with clear messages.
3. Add or update unit/regression tests under `tests/`.
4. Open a pull request describing what changed, why it matters, and how you tested it (attach screenshots for UI changes).

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
