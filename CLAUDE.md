# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

A Preact tool that runs inside `www.instagram.com` (pasted into the browser console, or as a userscript) and ranks who likes your recent posts. No backend: it calls Instagram's private web endpoints with the signed-in session. Landing page and demo at https://sagargupta.online/InstagramLikesLeaderboard/.

## Run and check

```
npm ci
npm run dev
npm run check
npm audit --omit=dev --audit-level=high
```

`npm run check` is lint, typecheck, tests and generated-bundle parity. CI runs it and the audit on every PR and before each Pages deploy. Node version: `.nvmrc`.

## Not visible in the code

- `public/index.html` carries the built bundle between two markers. After a change to `src/`, run `npm run build` and commit that file; `check` fails on a stale bundle. Never edit between the markers by hand.
- `public/demo.js`, `*.user.js` and `*.meta.js` are gitignored build output that the Pages workflow builds before upload.
- `docs/screenshots/` and `public/og-card.png` come from `scripts/capture-screenshots.py` (`uv run`, against a served `public/`).

## Request rules

These protect the user's Instagram account, so change one only when asked.

- Tests and CI never call Instagram.
- All traffic goes through `createIgRequester()`, one request at a time, inside `REQUEST_POLICY` (`src/constants/constants.ts`). The pause gate sits right before every fetch and retry, and Stop aborts delays and requests in flight.
- Only network errors and HTTP 408, 500, 502, 503 and 504 get one retry. Auth, challenge or checkpoint, rate-limit or feedback, timeout, Stop, bounds and invalid-response errors never do. A rate limit's retry time is persisted so it outlasts a reload or a second paste.
- No UI or doc text promises to avoid throttling or account enforcement; nothing can.

## Scan and data rules

- A required request that fails fails the scan: never catch an error to carry on with partial data. Malformed or repeated pagination is fatal. No liker pagination without documented, reviewed endpoint behaviour.
- Leaderboard counts use only the identities the liker endpoint returns, so they can fall short of a post's like total.
- A scan is saved only when it is complete or stopped at the post limit, and is checked against the owner ID when loaded. It is reused for under 24 hours, before any request, and only when the following and follower lists in it are complete. Never persist or merge relationship cursors; no migration framework unless asked.

## Rules here

- Demo code (`src/demo/`) stays out of `dist/dist.js` and the userscript.
- The userscript only adds a launcher button and never starts a scan by itself.
- The landing page takes no analytics, external fonts, raw bundle previews or unchecked clipboard fallbacks.
- Keep Preact, Webpack, SCSS, the single embedded bundle and npm (an exception to the pnpm default).
