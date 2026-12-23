# CLAUDE.md

Portfolio frontend (React + Vite + TS), deployed to AWS S3 + CloudFront.

## Domain switching
When the user asks to **switch / change the site's domain** (e.g. "switch to `example.xyz`",
"move to the new domain", "migrate off the old domain"), follow **[DOMAIN-SWITCH.md](DOMAIN-SWITCH.md)**
exactly. It is a complete, parameterized cutover runbook (ACM cert → CloudFront → Route 53 → API
Gateway → repo code → verify) with the fixed AWS infrastructure IDs baked in.

- Current live domain: **sanjaykumarp.in** (migrated from sanjaykumarp.info on 2026-12-23).
- Deploy = merge to `main` → GitHub Actions. Work on `dev`, open a PR; the user merges.
