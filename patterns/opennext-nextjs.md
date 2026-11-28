# OpenNext + Next.js on Workers

**Impact:** HIGH  
**Tags:** opennext, nextjs, workers

Handoff detail lives in `nextjs-specialist` `patterns/deployment-workers.md`. Cloudflare-specific reminders:

> **New projects:** Cloudflare now recommends [vinext](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/) (beta) for new Next.js apps on Workers and positions its OpenNext guide for maintaining existing apps.

## Feature matrix (verify current docs)

| Feature | OpenNext on Workers |
|---------|---------------------|
| App Router | ✅ |
| Server Actions | ✅ |
| `'use cache'` | ✅ (experimental in Next) |
| Image optimization | ✅ via Cloudflare Images binding |
| Node.js Middleware | ⚠️ Experimental since `@opennextjs/cloudflare` 1.20.3 (build warns it is not officially maintained; Cloudflare's guide still lists it as unsupported) |

## Bundle size / cold start

- Stay on a current `@opennextjs/cloudflare` 1.20.x or later (1.3.0 is the old SSRF CVE floor — far behind current)
- v1.2+ reduced bundle size by dropping babel preload of all routes (historical)
- Run `wrangler check startup` on built worker

## Access + Worker

When protecting `*.workers.dev` or custom domain with Access + service tokens, attach Service Auth to the **existing** wildcard Access app — separate per-worker apps can block legitimate traffic ([opennextjs-cloudflare#1171](https://github.com/opennextjs/opennextjs-cloudflare/issues/1171)).

## References

- [Cloudflare Next.js guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)
- [OpenNext Cloudflare](https://opennext.js.org/cloudflare)
- [Full-stack applications](full-stack-applications.md) — rendering strategy, static assets
