# Custom CMS — TypeScript / Node

Next.js 16 + Payload 3 or NestJS: typed content apps where access control is part of the product.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** CMS اختصاصی تایپ‌اسکریپت: Next.js و Payload یا NestJS با کنترل دسترسی سمت سرور.

## Why this exists

A TypeScript CMS is not a WordPress replacement by default. It wins when content modeling and access control are part of the product, when the frontend is React, or when the CMS is a feature inside a larger app. It loses when a non-technical editor needs revisions, preview, media, roles, and a page builder next week.

## When to use it

- Building a bespoke CMS, admin panel, headless content API, or SaaS back office in TypeScript.
- Choosing between Payload, Directus, Strapi, a custom Next.js app, or WordPress.
- Adding a CMS backend to an existing Next.js/NestJS/Fastify product.
- Auditing access control, multi-tenancy, uploads, CSP, caching, or deployment.
- Packaging a vertical CMS as a product for RastChin, Zhaket, agencies, or direct clients.

## What it covers

- Non-negotiables
- Stack and version baseline
- Architecture and folder structure
- Content modeling
- Auth and authorization
- Security checklist
- Performance
- Persian / RTL and i18n
- Deployment and operations
- Admin panel / editor UX
- Build vs buy
- Marketplace / productization notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Content model documented: types, fields, relations, validation, owners, lifecycle.
- [ ] Roles and permissions mapped to real people; second-tenant tests pass for read, update, delete.
- [ ] Every mutation validated server-side with Zod; mass assignment tests pass.
- [ ] Admin separated, 2FA enforced, login/reset rate-limited, no public signup.
- [ ] Sessions have HttpOnly/Secure/SameSite/`__Host-`, rotate on login, revoke on reset.
- [ ] Uploads are presigned, size/type limited, re-encoded, private, and served safely.
- [ ] Rich text is structured or sanitized; CSP and XSS tests pass.
- [ ] CSRF/Origin checks on cookie-auth mutations; webhooks signed and replay-safe.
- [ ] Tenant scoping proven by tests; cache tags and storage keys are tenant-prefixed.
- [ ] DB indexes and keyset pagination on every list; no N+1 on the top pages.
- [ ] Migrations run in a release job; rollback and backup restore tested.
- [ ] Public pages cached and purged on publish; images responsive.
- [ ] Persian/RTL verified with real content; Shamsi dates and numbers correct.
- [ ] Admin UX: revisions, preview, schedule, media alt text, publish checklist.
- [ ] Audit log, error tracking, uptime, and alerting live.
- [ ] `pnpm audit`, `tsc --noEmit`, tests, and a production build pass in CI.
- [ ] Docs: install, env, admin guide, editor guide, upgrade, backup, incident contacts.
- [ ] If sold: Docker/demo, license, changelog, support SLA, no secrets in the package.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/custom-cms-typescript.git ~/.agents/skills/custom-cms-typescript

# Claude Code
git clone https://github.com/navidamirnejat-design/custom-cms-typescript.git ~/.claude/skills/custom-cms-typescript
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/custom-cms-typescript pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک بک‌اند headless تایپ‌اسکریپت برای این محصول بساز
- کنترل دسترسی این پنل Next.js را سمت سرور پیاده کن
- بین Payload و NestJS برای این پروژه کدام را انتخاب کنم؟

Or name it explicitly: *"Use the `custom-cms-typescript` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`payload-cms-engineering`](https://github.com/navidamirnejat-design/payload-cms-engineering) — Payload CMS Engineering
- [`directus-engineering`](https://github.com/navidamirnejat-design/directus-engineering) — Directus Engineering
- [`custom-cms-php-laravel`](https://github.com/navidamirnejat-design/custom-cms-php-laravel) — Custom CMS — PHP / Laravel

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
