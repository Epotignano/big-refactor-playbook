---
name: big-refactor-playbook
description: >-
  Standard 7-stage operating playbook for large UI, design-system, and multi-module app refactors:
  baseline clutter audit, Mobbin taste research + local reference kit, Before/After design
  artboards in Paper MCP, shared primitives + unified UX language contract, disjoint parallel
  subagent waves, preview-driven cross-app consistency sweep, and post-merge live production
  verification. Use whenever the user asks for a big refactor, full-app redesign, legacy view
  unification, or multi-module overhaul.
---

# Big Refactor Playbook (`big-refactor-playbook`)

Standard end-to-end operating model for large refactors, full-app redesigns, and multi-module legacy unifications. Combines visual-first alignment in Paper with conflict-free parallel implementation and verified production rollouts.

> **Composes with:** [`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste) by Julien Thibeaut (`@ibelick`), Mobbin's `search` skill, and any installed multi-agent swarm or Release Candidate PR skills.

---

## Non-Negotiable Operating Principles

1. **Wave, never big-bang:** Split large scopes into **Wave 1** (shell, navigation, tokens, hero/highest-traffic views) and **Wave 2+** (remaining legacy modules collapsed into 3–6 reusable screen archetypes). Ship and validate Wave 1 before starting Wave 2.
2. **Design & taste gate before code:** Never rewrite dozens of screens blind. Align on audit + Mobbin picks, then inspect high-fidelity Before/After artboards in Paper before touching app code.
3. **One UI dialect everywhere:** Lock shared workbench primitives and a single semantic grammar for buttons, filter bars, tabs, badges, KPI strips, and tables *before* fanning out — and audit for drift across every route before Preview.
4. **Disjoint ownership in parallel waves:** Zero two parallel workers may edit the same file. Subagents never run heavy full-app builds; the coordinator integrates and builds once.
5. **Post-merge is not done:** A refactor is done only when Production reaches `READY` and live HTTP/browser smoke checks confirm zero regressions.

---

## The 7-Stage Pipeline

### Stage 0 · Baseline Evidence & Wave Inventory
1. Capture or inspect real current-production 2× screenshots (desktop + mobile) of the target surfaces.
2. Inventory every route/component in scope and collapse legacy pages into **named screen archetypes** (e.g., *List + Filter Queue*, *68/32 Entity Detail*, *Ledger/Table Workbench*, *Settings & Access*, *Executive Wallboard*).
3. Produce a concise **Clutter / Drift Audit** (concrete defects: nested boxes, inconsistent button/filter/tab styles, truncation, legacy color bleed) plus explicit **Palette & Non-Regression Guardrails** (brand boundaries, what must stay untouched such as field mobile ergonomics or RBAC/API contracts).

### Stage 1 · External Taste Research (`Mobbin`) + Local Reference Kit
1. Read Mobbin's `search` skill (if installed), then pull high-signal operational references via Mobbin MCP (`search_screens` / `search_sections`) matching the exact screen archetypes in scope.
2. Present the **Clutter Audit + Mobbin Taste Picks + Wave Scope** and get a quick stakeholder thumbs-up before running high-fidelity design.
3. Assemble `<scratch-dir>/design_<wave>_kit/` with:
   - `mobbin/` (downloaded high-res Mobbin PNGs; crop dark Mobbin footers before embedding)
   - `baseline/` or `shipped/` (current production screenshots so After frames stay continuous with live chrome)
   - `brand/` (exact inline SVG marks/logos)
   - `extract-taste-skill.md` (from [`ibelick/skills`](https://github.com/ibelick/skills/tree/main/skills/extract-taste), if installed)
   - `design_prompt.md` (see [paper-design-prompt-template.md](./references/paper-design-prompt-template.md))

### Stage 2 · Before/After Design Specs in Paper MCP
1. Create a dedicated Paper file in the project's Paper folder via `paper/create_file`.
2. Run your frontier design model against Paper MCP (e.g., headlessly via `omp` using [paper-design-prompt-template.md](./references/paper-design-prompt-template.md), or directly via Paper MCP tools):
   - Artboard `01`: Extracted Taste, real Paper Design Tokens (`paper:create_tokens`), and explicit **Unified UX Language Spec** (primary/secondary/destructive buttons, filter bar anatomy, segmented/underline tabs, KPI strip, hairline tables, semantic dots).
   - Artboards `02..N`: Side-by-side **Before (actual legacy clutter) → After (unified system)** frames for every archetype, using real domain copy and zero placeholders.
3. **Agent Visual QA Gate (mandatory before presenting):** Call `paper/get_basic_info` + `paper/get_screenshot` on every artboard. Inspect every image for overflow, text truncation, clipped rails, contrast, or token bleed; fix defects before sharing the Paper link.
4. **Comment Harvest Gate:** Right after stakeholder approval, call `paper/list_comment_threads` on the Paper file so no inline comments are missed.

### Stage 3 · Shared Primitives & UX Language Lock (Coordinator Solo)
Before spawning parallel implementation workers, the coordinator commits the wave's foundation on a clean feature branch:
1. Shared layout shell, CSS tokens, and reusable workbench primitives (page header, filter toolbar, button variants, tab/segmented switcher, table shell, KPI strip, status badge, sub-nav).
2. A written **UX Language Contract** included verbatim in every subagent brief:
   - Exact button hierarchy (`Primary`, `Secondary/Outline`, `Ghost`, `Destructive`) — zero ad-hoc colored buttons.
   - Exact filter bar layout (single horizontal bar, consistent control heights, `Apply` / `Clear` or instant-filter semantics).
   - Exact tab/switcher component (no mixing colored pills, boxed tabs, and underline tabs).
   - Exact spacing/border/radius tokens (zero box-in-box nesting, zero hardcoded legacy hex/rainbow KPI borders).

### Stage 4 · Disjoint Parallel Execution Waves
1. Partition remaining modules into **3–5 disjoint vertical slices** with an explicit **Strict File Ownership** glob list per slice (zero overlap).
2. Delegate slices in parallel via subagents (or your swarm workflow when explicitly requested). Coordinator owns the highest-touch core slice + any shared files.
3. Every worker brief must enforce:
   - Read the locked shared primitives first and reuse them directly.
   - Preserve 100% of business logic, query params, API calls, RBAC guards, and existing tests.
   - Report any needed edit outside owned paths back to the coordinator — never edit shared files uncoordinated.
   - Run targeted tests/typechecks only; leave full production builds to the coordinator.
4. **Mandatory Cross-App UX Language Sweep (before PR):** Once all workers finish, grep across the refactored paths for rogue button classes, raw unstyled filter controls, legacy hex codes, and mixed tab patterns. Unify outliers systematically across the entire app (never patch only one screen).

### Stage 5 · Gate-First Preview & Iterative Visual Polish
1. Run the full verification suite once on the integrated branch: unit/integration tests, linter on touched files, and full production build (`npm run build`). Check `git status` so unrelated untracked files are never staged.
2. Push branch, open PR, and watch CI + Preview deployment (`gh pr checks <pr> --watch`).
3. Share direct clickable **Preview URLs** for the key refactored routes (plus local Playwright QA screenshots if auth-gated).
4. If stakeholder review spots a UI inconsistency on one preview screen, treat it as a **systemic pattern sweep** across all sibling views, push the unified fix to the same PR, re-verify preview checks green, and merge only on explicit approval.

### Stage 6 · Post-Merge Production Verification & Surgical Hotfix Loop
Follow [production-cutover-and-vercel-checklist.md](./references/production-cutover-and-vercel-checklist.md) immediately after every merge:
1. Watch the **Production** deployment until `readyState === "READY"`. If Production fails a build that passed Preview (e.g., transient Next.js/Turbopack font/build cache error), inspect deployment build logs and trigger a clean-cache redeploy (`forceNew: "1"`).
2. Run live `curl -sI` / Playwright checks against production URLs (status codes, redirects, `Cache-Control`, auth guards, prefetch behavior).
3. If users report post-cutover glitches: correlate **production runtime logs** + **DB/auth state** + **live `curl`/Playwright repro** to isolate root causes with evidence, then ship a surgical hotfix PR and re-verify live.
