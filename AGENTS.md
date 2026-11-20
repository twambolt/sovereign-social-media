# AGENTS.md — guiding principles for sovereign-social-media

Read this before changing anything. It is the contract for humans and AI agents alike.
The full "how to generate new features" spec is in [SOFTWARE_FACTORY.md](./SOFTWARE_FACTORY.md).

## What this project is

A privacy-focused, members-only social platform. Every approved member gets a public **hub**
(`/u/<handle>`) with a link tree to their sites and posts published as **RSS**
(`/u/<handle>/feed.xml`, plus global `/rss.xml`). Visitors sign in with **Instagram** or
**Substack** OAuth; every new identity is **pending** until the owner approves it in `/admin`.
Zero npm dependencies (Node.js >= 22.5 built-ins only, SQLite via `node:sqlite`).

## Guiding principles (in priority order)

1. **Privacy first.** No analytics, ads, trackers, pixels, third-party scripts/fonts/CDNs. The
   only outbound call is to the OAuth provider during login. Collect the minimum (provider id +
   handle; name/email/avatar only if granted). Sessions are random tokens stored only as SHA-256,
   in `HttpOnly; SameSite=Lax` cookies. IPs are used in-memory for rate limiting and never
   persisted. Members can export (`/me/export`) or delete (`/me/delete`) all their data.
   The public `/privacy` page must stay truthful — update it when behavior changes.
2. **Gatekeeping by default.** Nothing is visible to anonymous visitors except deliberately
   public surfaces (public hubs, hub directory, RSS, landing, `/privacy`, `/theme.css`).
   Members-only hubs 404 for anonymous users. New sign-ins are `pending` until the owner decides.
   Owner identity comes only from `OWNER_IDS` / `OWNER_EMAILS` in `.env`.
3. **Zero dependencies, zero build step.** Do not add npm packages. Node >= 22.5 built-ins only.
   No bundler, no client-side JavaScript (`script-src 'none'` is enforced by CSP on purpose —
   use plain HTML forms), no external assets.
4. **Approachable for non-developers.** Anything user-facing (site name, tagline, accent color,
   theme, hub content, feed weights) is editable in the UI with no code. Only secrets
   (`INSTAGRAM_CLIENT_ID/SECRET`, optional Substack credentials) and `PUBLIC_URL`/`OWNER_IDS`
   live in `.env` (gitignored; document new vars in `.env.example`). README must have sections a
   non-developer can follow.
5. **Security defaults, not options.** CSP (`default-src 'self'`, `script-src 'none'`,
   `frame-ancestors 'none'`), `nosniff`, HSTS on HTTPS; every HTML output escaped; every POST
   requires a per-session CSRF token + same-origin check; OAuth `state` single-use and expiring,
   PKCE (S256) for Substack; uploads magic-byte sniffed, random filenames, size-capped; rate
   limits on login/callback/media/RSS; link-tree and avatar URLs restricted to http(s); no
   passwords ever. Do not weaken any of these to make a feature easier.
6. **RSS-first sharing.** Anything a member publishes should be subscribable: hub feeds are the
   contract; keep them valid RSS 2.0 and publicly reachable (unless the hub is members-only).
7. **Feeds are user-tailorable.** The subscriptions feed ranks by per-user settings
   (mode, freshness/engagement/interest weights, interest tags) editable at `/feed/settings`.
   Keep the scoring transparent and documented in the README.
8. **Test discipline.** Every feature extends `scripts/smoke.mjs` (mock provider, no external
   network) and all checks must pass (`npm run smoke`) before a PR is updated. Verify the pushed
   branch tree matches the tested local tree (compare git blob SHAs).
9. **Small, auditable diffs.** One concern per commit; never commit `.env`, `data/`, secrets, or
   tokens. PRs go to `main` from a `vibe/<slug>-090d64` branch.

## How to work here

- `npm start` runs the server; `npm run smoke` runs the end-to-end suite (uses `MOCK_OAUTH=1`
  `/login/mock?as=name`, refused in production).
- File map: `src/config.js` (env), `src/db.js` (schema + store), `src/security.js` (tokens/CSRF/
  rate limits), `src/providers.js` (Instagram / Substack DCR+PKCE / mock), `src/feed.js`
  (feed scoring), `src/rss.js` (RSS builder), `src/markdown.js` (safe Markdown), `src/multipart.js`,
  `src/views.js` (all HTML pages), `src/server.js` (HTTP server + routes), `public/` (static),
  `scripts/smoke.mjs` (tests).
- Delivery: changes go to the current PR branch (`vibe/gatehouse-090d64` → PR #1) unless told
  otherwise.
