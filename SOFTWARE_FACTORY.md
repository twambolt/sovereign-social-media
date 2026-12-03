# SOFTWARE_FACTORY.md — how agents generate software in this repo

This repo is a small **software factory**: agents (and humans) add capabilities by following a
fixed recipe, so output stays consistent, private, and testable. If you are an agent asked to
"generate X" in this repo, produce exactly the layers below, in one branch/PR.

Guiding principles live in [AGENTS.md](./AGENTS.md) — read them first. Non-negotiables:
zero npm dependencies, no client-side JS, escaped HTML, CSRF on every POST, privacy-first,
members-only by default.

## The recipe for any new feature

1. **Data layer** (`src/db.js`)
   - New table: `CREATE TABLE IF NOT EXISTS ...` inside `openDb` (with foreign keys + `ON DELETE
     CASCADE` where appropriate).
   - New column on `users`: add to the `ALTER TABLE` try/catch list (idempotent migrations).
   - New store methods in `createStore`: prepared statements in `q`, thin wrappers in the
     returned object.
2. **Routes + handlers** (`src/server.js`)
   - Add entries to the `routes` table: `['GET'|'POST', /^\/path$/, handler]`.
   - Handler signature: `async function hX(req, res, m, url, form)`.
   - Access control: anonymous → public handler; member → `requireApproved(req, res)`;
     owner → `requireOwner(req, res)`. Decide explicitly whether a route is public; when in
     doubt, members-only.
   - POSTs: always `postLimiter(clientIp(req))` + `checkCsrf(req, session, form.fields)`;
     bodies come from `parseForm` (urlencoded or multipart); size limits already wired
     (`maxBytes` per route — extend for uploads).
   - Redirects with `redirect(req, res, '/path?msg=' + encodeURIComponent(...))`; errors via
     `deny(req, res, msg, status)` or the landing `?error=` param.
   - Slugs/handles: validate with `validSlug` + `RESERVED_SLUGS`.
3. **Views** (`src/views.js`)
   - One exported page function per screen, built with `page(ctx, title, bodyHtml)` (or
     `layout` with `headExtra` for RSS autodiscovery links). All interpolation through `esc()`.
   - Add nav links in `layout()` when the page is top-level.
   - Forms: plain HTML, `method="post"`, hidden `csrf` input, multipart only when uploading.
4. **Styles** (`public/style.css`) — classes only; theming stays in the dynamic `/theme.css`
   (owner-editable accent/theme via `/admin/site`). Never inline styles (CSP).
5. **RSS** — if the feature publishes content, add/extend a feed in `src/rss.js` usage
   (`rssFeed`, `postToRssItem`) and link it with `<link rel="alternate" type="application/rss+xml">`.
6. **Feed algorithm** — if the feature is content that lands in `/feed`, it must be scoreable:
   extend `scoreFeed` in `src/feed.js` only through the existing weights/interests model, and
   expose the knob in `/feed/settings`.
7. **Config** — new env vars: add to `src/config.js` + `.env.example` + README table. Secrets
   never hardcoded.
8. **Tests** (`scripts/smoke.mjs`) — every behavior gets checks using the mock provider
   (`/login/mock?as=...`), cookie-jar `fetch` with `redirect: 'manual'`, CSRF scraped via
   `csrfOf()`. Cover: happy path, authz negative (anon/pending), CSRF negative, and any
   injection negative (XSS/`javascript:`/path traversal) the feature touches. `npm run smoke`
   must be 100% green.
9. **Docs** — README gets a section (feature, visibility, env vars if any); update the
   Concepts table and project layout. Keep a non-developer quick path in mind.
10. **Delivery** — branch `vibe/<slug>-090d64`, PR to `main` (PR #1 while it's open), focused
    commits, then confirm the remote tree matches the local tested tree (git blob SHA diff).

## Anti-patterns (do not do)

- Adding any npm dependency, client-side JS, external font/CDN/analytics.
- Storing raw session tokens, IPs, or secrets in the DB or logs; printing tokens anywhere.
- Public-by-default routes for member content; weakening CSP/headers.
- Passwords or credential storage of any kind — OAuth providers only.
- Features without smoke checks, or PRs without a passing `npm run smoke`.
- Committing `.env`, `data/`, or generated uploads.

## Example generation loop

"Add reactions (emoji) to posts" would produce: `reactions` table + store methods →
`POST /posts/:id/react` (CSRF, approved) + route → reaction buttons in `postCard` →
reaction counts included in engagement scoring → smoke checks (react, unreact, anon blocked,
CSRF blocked) → README section. That is the expected shape of every generated feature.
