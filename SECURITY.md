# Security Policy

## Supported Versions

Security fixes are applied to the latest commit on the default branch (`dypol-integration`).

| Version | Supported |
|---|---|
| 2.x (current) | ✅ Yes |
| 1.x | ❌ No — please upgrade to 2.x |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via **GitHub Security Advisories**:
1. Go to `https://github.com/rstmcsoch/dypol-creator-console/security/advisories/new`
2. Include a clear description, reproduction steps, potential impact, and any suggested fix.

You can expect an acknowledgment within a few days and coordinated disclosure once a fix is ready.

## Security Architecture Highlights

DYPOL Creator Console is designed with defense-in-depth defaults:

- **No secrets in the browser** — GitHub PATs, Gemini API keys, YouTube OAuth credentials, and R2 keys live exclusively in Cloudflare Pages Secrets / GitHub Actions Secrets.
- **Session authentication** — Admin login verifies a PBKDF2 password hash from server secrets and issues HMAC-signed `HttpOnly; Secure; SameSite=Strict` cookies.
- **Protected state-changing routes** — Every mutating API route enforces session authentication; `POST /api/webhooks/github` verifies HMAC-SHA256 signatures against `GITHUB_WEBHOOK_SECRET` using constant-time comparison.
- **Private media storage** — Draft and published videos stored in Cloudflare R2 have no public bucket URL and are served strictly through authenticated `/api/jobs/:id/media` and `/api/hls/*` proxies.
- **Publishing safeguards** — Review-required approval gate, atomic publishing lock, duplicate topic prevention, daily upload cap ledger, and `private` default upload visibility protect every publish path.

## Hardening Checklist for Self-Hosters

- Use a fine-grained GitHub PAT scoped only to your engine forks (`Actions: Read & Write`, `Contents: Read & Write`, minimal metadata).
- Set a strong random `SESSION_SECRET` and generate `ADMIN_PASSWORD_HASH` via `node console/scripts/hash-password.cjs`.
- Always set `GITHUB_WEBHOOK_SECRET` when enabling live GitHub webhooks.
- Keep `review_required` enabled and test new setups with `private` upload visibility.
- Review [docs/SECRETS.md](docs/SECRETS.md) before deploying to production.
