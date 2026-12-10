# Post-Merge Rollout & Production Verification Checklist

Use this reference during **Stage 6** of `big-refactor-playbook` immediately after merging any refactor, routing change, or domain cutover PR.

---

## 1. Never Stop at Merge — Confirm Production `READY`

1. Track the actual **Production** CI/CD deployment for the merged commit until it reaches `READY` (a green Preview build does not guarantee Production succeeded — reused build caches or production-only environment variables can still fail).
2. If Production fails a build that passed cleanly in Preview/local:
   - Inspect deployment build logs first to separate real code errors from stale build-cache corruption (e.g., cached font/bundler artifacts).
   - For confirmed stale-cache failures, trigger a clean-cache redeploy and verify the replacement deployment reaches `READY`.

---

## 2. Live Production Smoke Verification

Immediately after Production is `READY`, verify the real live origin with `curl` and/or headless browser checks:

- **Core routes return `200`** (home, login, primary dashboards, key refactored views).
- **Protected routes enforce auth** (unauthenticated requests redirect cleanly to login with expected return path).
- **Static/public routes do not trigger unnecessary auth/DB work** in edge middleware or proxies.
- **Mobile + desktop rendering** shows zero broken assets, missing fonts, console errors, or clipped toolbars.

---

## 3. Domain, Redirect & Auth Cutover Guardrails (When Applicable)

If your refactor includes moving domains, adding a new marketing root, or modifying routing middleware:

1. **Legacy Root → Login (not marketing root):**
   - If returning users have bookmarks to an old app URL and the new domain's `/` is a public landing page, redirect `<legacy-host>/` straight to `https://<canonical-host>/login` (with `Cache-Control: no-store`) so staff land directly on sign-in or auto-enter their workspace, while direct visitors to `<canonical-host>/` see the landing page.
   - Preserve exact paths and query strings for deep links, and exclude `/api/*`, webhooks, `/.well-known/*`, and non-`GET`/`HEAD` requests.
2. **Stale-Tab Client Guard on Login:**
   - Users with an already-open tab on the legacy host can authenticate there, write session cookies onto the old origin, and immediately get redirected to the new host with zero cookies (instant bounce back to login).
   - Add a client-side hostname guard in the login form (on mount + before submit) that redirects to the canonical host *before* credentials can be submitted.
3. **Mobile Input Hygiene:**
   - `.trim()` email/username inputs before authentication (mobile autocomplete frequently appends trailing spaces) and disable autocapitalize/autocorrect on email fields.
4. **Prefetch & Middleware Concurrency:**
   - Verify framework router prefetches (hover/viewport link prefetches) do not trigger storms of concurrent auth/session refresh calls in edge middleware — exclude prefetch headers at the routing/matcher layer as well as in middleware code so expired tokens don't race and log users out.

---

## 4. Evidence-First Post-Rollout Triage Loop

If users report glitches after rollout, never guess:
1. Verify DNS, TLS certificates, and domain routing rules.
2. Pull live production runtime errors and time-sliced runtime logs for the exact deployed build.
3. Check auth/session state (keeping PII out of commits, logs, and PRs) and reproduce live on desktop + mobile.
4. Isolate concrete, log-backed root causes, ship a surgical hotfix PR, and re-run Sections 1–2.
