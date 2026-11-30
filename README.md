# OPECLAX Pages Preview

Static GitHub Pages review surface for the **OPECLAX × OKK connected developer ecosystem**.

- **OPECLAX** — central Control Plane and ecosystem orchestrator.
- **OKK** — managed developer platform within the same ecosystem.
- **OPECLAX-PAGES-PREVIEW** — static review/presentation surface only.
- **docs-developer-toôls** — supporting developer documentation and tools.

## Preview contents

- index.html — responsive static ecosystem overview.
- ECOSYSTEM-RULES.md — persistent cross-repository architecture, naming, security, and deployment guardrails.

## GitHub Pages

The site is prepared on the isolated branch **preview/pages-foundation**. Configure Pages to publish from that branch's root folder only after confirming this repository's visibility/plan supports Pages. Do not change repository visibility or billing settings without explicit approval.

Expected URL format after Pages is enabled and deployment succeeds:

https://zskbot.github.io/OPECLAX-PAGES-PREVIEW/

This is an expected URL pattern, **not a claim that Pages is currently published**.

## Important limitations

This repository is a static site. It does not run Next.js server routes, authentication, APIs, databases, or privileged operations. It contains no runtime secrets. The site must not be used as a backend or as the source of truth for product logic.

## Change-control policy

Read [ECOSYSTEM-RULES.md](ECOSYSTEM-RULES.md) before cross-repository changes. Preview first; no Production deployment, DNS/custom-domain changes, database migrations, secret changes, or branch merges without explicit approval.

## Source repositories

- [zskbot/OPECLAX](https://github.com/zskbot/OPECLAX)
- [zskbot/okk.ai](https://github.com/zskbot/okk.ai)
- [zskbot/OPECLAX-PAGES-PREVIEW](https://github.com/zskbot/OPECLAX-PAGES-PREVIEW)
- [zskbot/docs-developer-tools](https://github.com/zskbot/docs-developer-to%C3%B4ls)
