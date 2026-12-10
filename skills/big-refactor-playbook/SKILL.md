---
name: big-refactor-playbook
description: >-
  Framework-agnostic 7-stage operating playbook for large UI, design-system, and multi-module
  refactors: baseline clutter audit, visual taste research, Before/After design alignment,
  shared primitives + unified UX language contract, disjoint parallel implementation waves,
  cross-app consistency sweep, preview gate, and post-merge live rollout verification. Use
  whenever the user asks for a big refactor, full-app redesign, legacy view unification, or
  multi-module overhaul.
---

# Big Refactor Playbook (`big-refactor-playbook`)

A repeatable, framework-agnostic operating model for large refactors, full-app redesigns, and multi-module legacy unifications. Combines visual-first alignment before code, strict UX language consistency, conflict-free parallel execution, and verified production rollouts.

> **Pairs well with:** [`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste) by Julien Thibeaut (`@ibelick`) for capturing visual taste from references, plus any design canvas (Paper, Figma, Storybook, HTML prototype) and multi-agent subagent/worktree workflow.

---

## Non-Negotiable Operating Principles

1. **Wave, never big-bang:** Split large scopes into **Wave 1** (shell, navigation, tokens, core/highest-traffic views) and **Wave 2+** (remaining legacy modules collapsed into 3–6 reusable screen archetypes). Ship and validate Wave 1 before starting Wave 2.
2. **Visual & contract alignment before code:** Never rewrite dozens of screens blind. Align on the baseline audit, visual taste picks, and Before/After specs before touching production code.
3. **One UI dialect everywhere:** Lock shared primitives and a single semantic grammar for buttons, filter bars, tabs, badges, KPI strips, and tables *before* fanning out — and audit for drift across every route before review.
4. **Disjoint ownership in parallel waves:** Zero two parallel workers may edit the same file. Parallel workers run scoped checks only; the coordinator integrates and runs the full build once.
5. **Merged is not done:** A refactor is done only when production reaches `READY` and live smoke checks confirm zero regressions.

---

## The 7-Stage Pipeline

### Stage 0 · Baseline Audit & Wave Inventory
1. Capture or inspect real current screenshots (desktop + mobile) of the target surfaces.
2. Inventory every route, screen, or module in scope and collapse legacy views into **3–6 named screen archetypes** (e.g., *List + Filter Queue*, *Entity Detail + Side Rail*, *Data Table Workbench*, *Settings & Access*, *Executive Dashboard*).
3. Produce a concise **Clutter / Drift Audit** (concrete defects: nested boxes, inconsistent buttons/filters/tabs, truncated labels, legacy color bleed) plus explicit **Non-Regression Guardrails** (what must stay untouched: business logic, URL params, auth/permissions, mobile ergonomics, API contracts).

### Stage 1 · Visual Taste Research & Reference Kit
1. Gather real-world visual references matching each screen archetype (via Mobbin, live product captures, curated screenshots, or [`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste)).
2. Present the **Clutter Audit + Taste Picks + Wave Scope** and get quick stakeholder alignment before producing high-fidelity specs.
3. Assemble a scratch reference kit outside git (see [design-alignment-template.md](./references/design-alignment-template.md)) with current Before screenshots, curated references, brand marks, and locked palette/type rules.

### Stage 2 · Before / After Design Alignment Gate
1. Create a visual alignment artifact in your preferred canvas (Paper, Figma, Storybook, or interactive HTML prototype) following [design-alignment-template.md](./references/design-alignment-template.md):
   - **System / Taste Board:** Locked palette, typography scale, spacing/radii, and an explicit **Unified UX Language Spec** (buttons, filter bar, tabs, tables, KPI strip, status indicators).
   - **Before → After Pairs:** Side-by-side comparisons for each archetype using real domain copy (zero Lorem Ipsum or generic placeholders).
2. **Agent Visual QA Gate:** Inspect screenshots of every artboard/view yourself for overflow, clipping, truncation, contrast, or legacy style bleed — fix defects before asking the stakeholder to review.
3. **Comment Harvest:** Right after stakeholder approval, harvest all inline design comments/notes before writing implementation code.

### Stage 3 · Shared Primitives & UX Language Lock (Coordinator Solo)
Before spawning parallel workers, build and commit the wave foundation on a clean feature branch:
1. Shared layout shell, design tokens, and reusable primitives (page header, filter toolbar, button variants, tab/view switcher, table shell, KPI strip, status badge, sub-nav).
2. A written **UX Language Contract** included verbatim in every worker brief:
   - Exact button hierarchy (`Primary`, `Secondary/Outline`, `Ghost`, `Destructive`) — zero ad-hoc colored buttons.
   - Exact filter bar layout (single horizontal row, uniform control heights, consistent apply/clear or live-filter behavior).
   - Exact tab/switcher component (never mix pills, boxed tabs, and underline tabs).
   - Exact border/surface/radius rules (no box-in-box nesting, no rainbow KPI borders or loud legacy badges).

### Stage 4 · Disjoint Parallel Waves & Consistency Sweep
1. Partition remaining modules into **3–5 disjoint vertical slices** with an explicit **Strict File Ownership** path list per worker (zero overlap).
2. Delegate slices in parallel via subagents or isolated worktrees. Coordinator owns the highest-touch core slice and all shared files.
3. Every worker brief must enforce:
   - Read and reuse the locked shared primitives directly.
   - Preserve 100% of business logic, query parameters, API calls, permissions, and tests.
   - Escalate any needed change outside owned paths to the coordinator — never edit shared files uncoordinated.
   - Run targeted checks/tests only; leave full-repo builds to the coordinator.
4. **Mandatory Cross-App UX Language Sweep (before PR):** After all workers finish, search across all touched modules for rogue button styles, raw unstyled filter controls, legacy hex colors, and mixed tab dialects. Unify outliers systematically across the entire codebase.

### Stage 5 · Gate-First PR & Preview Polish
1. Run the full verification suite once on the integrated branch (unit/integration tests, linter, typecheck, production build). Verify `git status` so unrelated files are never staged.
2. Open the PR, wait for CI + Preview build to go green, and share direct clickable **Preview URLs** (or local QA screenshots for auth-gated routes).
3. If stakeholder review spots a visual inconsistency on one screen, treat it as a **systemic pattern sweep** across all sibling screens, push the unified fix to the same PR, re-verify CI/Preview green, and merge only on explicit approval.

### Stage 6 · Post-Merge Rollout Verification
Follow [rollout-verification-checklist.md](./references/rollout-verification-checklist.md) immediately after merge:
1. Track the actual **Production** build/deploy until `READY` (never assume Preview green guarantees Production green — recover stale build-cache errors cleanly if they occur).
2. Run live smoke checks on production routes (HTTP status codes, redirects, auth/session entry, mobile layout, key user flows).
3. If users report post-rollout glitches, correlate **live runtime logs + auth/DB state + concrete reproduction** before shipping a surgical hotfix PR and re-verifying live.
