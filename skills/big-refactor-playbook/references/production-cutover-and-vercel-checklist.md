# Production Cutover & Vercel Verification Checklist

Use this reference during **Stage 6** of `big-refactor-playbook` after merging any refactor, routing change, or domain cutover PR.

---

## 1. Never Stop at `gh pr merge` — Verify Production `READY`

1. Immediately after merging to the default branch, query Vercel production deployments (`list_deployments` with `target: "production"`) and track the new commit's deployment ID (`get_deployment`) until `readyState === "READY"`.
2. **Recovering Transient Build Cache Failures (e.g., Next.js 16 Turbopack Font Cache):**
   - A PR Preview can pass cleanly while Production fails with a reused-cache error such as:
     `next/font/google queries have exactly one entry` or `Module not found: Can't resolve '@vercel/turbopack-next/internal/font/google/font'`.
   - When `readyState === "ERROR"`, inspect `list_deployment_events` to confirm whether it is a code error vs. a stale cache failure.
   - For transient cache failures, immediately trigger a clean-cache redeploy (`create_deployment` with `forceNew: "1"` targeting production) and verify the replacement deployment reaches `READY`.

---

## 2. Legacy-Host → Canonical-Domain Redirect Guardrails

When redirecting an existing authenticated web app (e.g., `<old>.vercel.app`) to a new canonical domain (`https://www.<new-domain>`) whose root `/` is a public marketing site:

1. **Legacy Root `/` → `/auth/login` (not marketing `/`):**
   - Returning user bookmarks hitting `https://<legacy-host>/` should `307`-redirect directly to `https://<canonical-host>/auth/login` (preserving query params). Already-authenticated users on `<canonical-host>` are immediately forwarded into their workspace by `/auth/login`, while new visitors hitting `<canonical-host>/` still see the marketing page.
   - Preserve exact paths and query strings for `/admin/*`, `/auth/*`, and other app routes.
   - Exclude `/api/*`, `/.well-known/*`, `/_next/*`, `/robots.txt`, `/sitemap.xml`, `/icon.svg`, `/opengraph-image*`, and non-`GET`/`HEAD` requests.
   - Set `Cache-Control: no-store` on the `307` redirect response so browsers never serve stale cached legacy pages.
2. **Client-Side Stale-Tab Guard on `LoginForm`:**
   - Users with an already-open tab on `<legacy-host>/auth/login` can submit credentials directly to the auth provider, write the session cookie onto `<legacy-host>`, and then get `307`-redirected to `<canonical-host>/admin/...` with **zero cookies** (causing an instant bounce back to an empty login form).
   - Guard against this in `LoginForm` both in `useEffect` on mount **and** at the top of `handleSubmit`: if `window.location.hostname === LEGACY_HOST`, immediately call `window.location.replace(canonicalUrl)` before credentials can ever be submitted.
3. **Mobile Login Ergonomics:**
   - Always `.trim()` the email before calling `signInWithPassword` (mobile autocomplete frequently appends a trailing space).
   - Add `autoCapitalize="none" autoCorrect="off" spellCheck={false}` on the email `<Input>`.

---

## 3. Next.js Middleware + Vercel Edge Prefetch Protection

Vercel's Edge routing layer strips internal Next.js prefetch headers (`next-router-prefetch`, `rsc`) *before* `middleware.ts` runs. Checking `request.headers.get('next-router-prefetch')` only inside `middleware.ts` fails in production and lets every `<Link>` viewport prefetch fire concurrent auth session checks (7×–42× per page load), creating refresh-token rotation races (`refresh_token_already_used` → sudden logouts).

1. **Exclude prefetches at the routing layer (`config.matcher` `missing`):**
   ```ts
   export const config = {
     matcher: [
       {
         source:
           '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp|ico)$).*)',
         missing: [
           { type: 'header', key: 'next-router-prefetch' },
           { type: 'header', key: 'next-router-segment-prefetch' },
           { type: 'header', key: 'purpose', value: 'prefetch' },
           { type: 'header', key: 'sec-purpose', value: 'prefetch' },
         ],
       },
     ],
   }
   ```
   Keep the in-code `isPrefetchRequest()` check as defense-in-depth for local dev, while ensuring real non-prefetch RSC clicks (`rsc: 1` without prefetch headers) still hit middleware.
2. **Skip session lookups on public non-auth routes:**
   - Bypass session validation in middleware for static/public routes that never require auth (`/`, `/.well-known/*`, `/opengraph-image*`, `/robots.txt`, `/sitemap.xml`, public kiosk endpoints).

---

## 4. Live HTTP Smoke Verification Matrix

Run immediately after the production deployment reaches `READY`:

```bash
# 1. Legacy root redirects straight to canonical login with no-store
curl -sI "https://<legacy-host>/" | grep -iE "^(HTTP/|location:|cache-control:)"

# 2. Legacy deep paths preserve exact pathname + query
curl -sI "https://<legacy-host>/admin/<sample-route>" | grep -iE "^(HTTP/|location:|cache-control:)"

# 3. Canonical root serves marketing page (200)
curl -sI "https://www.<canonical-domain>/" | grep -iE "^(HTTP/|location:|x-vercel-cache:)"

# 4. Canonical apex redirects cleanly to www (308)
curl -sI "https://<canonical-domain>/" | grep -iE "^(HTTP/|location:)"

# 5. Canonical login page renders cleanly (200)
curl -sI "https://www.<canonical-domain>/auth/login" | grep -iE "^(HTTP/|location:)"

# 6. Next.js prefetch bypasses middleware (no middleware 307 redirectTo)
curl -sD - -o /dev/null \
  -H "rsc: 1" -H "next-router-prefetch: 1" -H "next-router-segment-prefetch: /_tree" \
  "https://www.<canonical-domain>/admin/dashboard" | grep -iE "^(HTTP/|location:|x-matched-path:)"

# 7. Normal unauthenticated admin request is still protected by middleware (307 -> /auth/login?redirectTo=...)
curl -sI "https://www.<canonical-domain>/admin/dashboard" | grep -iE "^(HTTP/|location:)"
```

---

## 5. Evidence-First Post-Deploy Triage Loop

If users report entry or runtime glitches after cutover:
1. Check DNS + TLS certificates (`dig` + `openssl s_client`) and domain configuration (`get_domain_config`).
2. Inspect production runtime errors (`get_runtime_errors`) and time-sliced runtime logs (`get_runtime_logs`) for the live deployment ID.
3. Cross-check database auth/session state (zero PII in commits/PRs/logs) and reproduce live via `curl` and Playwright (desktop + mobile viewports).
4. Isolate concrete, log-proven root causes before writing a surgical hotfix PR, then repeat Sections 1–4.
