# big-refactor-playbook

A battle-tested **7-stage operating playbook** (Agent Skill) for executing large UI, design-system, and multi-module application refactors with coding agents — from visual baseline audit and taste research through Paper design review, conflict-free parallel implementation waves, and verified production cutover.

Built from real multi-wave production refactors (hundreds of files across operational apps, executive dashboards, and legacy views) so agents never rewrite dozens of screens blind, never ship mixed UI dialects, and never stop at `gh pr merge`.

```bash
npx skills add Epotignano/big-refactor-playbook
```

---

## Why This Playbook Exists

Large AI-driven refactors usually fail in predictable ways:
- **Big-bang rewrites** produce unreviewable diffs and break working flows.
- **No visual alignment upfront** leads to generic UI slop or drift from real product density.
- **Shared shells without a UX language contract** leave legacy pages speaking different dialects (ad-hoc button colors, mixed tab styles, inconsistent filter bars).
- **Uncoordinated parallel agents** cause merge conflicts and run competing heavy builds.
- **Stopping at green Preview / PR merge** misses real production hazards (stale build caches, legacy-host login cookie bounces, and Vercel Edge stripping Next.js prefetch headers before middleware runs).

`big-refactor-playbook` turns the entire lifecycle into one repeatable skill.

---

## The 7-Stage Pipeline

```text
Stage 0 · Baseline Evidence & Wave Inventory
   │   Real 2x prod screenshots + route inventory collapsed into 3-6 screen archetypes
   ▼
Stage 1 · External Taste Research (Mobbin) + Local Reference Kit
   │   Curated real-app references + local kit (mobbin/, baseline/, brand/, extract-taste)
   ▼
Stage 2 · Before / After Artboards in Paper MCP (Design Model via omp)
   │   Paper Design Tokens + side-by-side Before/After specs + Agent Visual QA + Comment Harvest
   ▼
Stage 3 · Shared Primitives & UX Language Contract Lock (Coordinator Solo)
   │   Lock shell, tokens, buttons, filter bars, tabs, tables & KPI strips BEFORE fanning out
   ▼
Stage 4 · Disjoint Parallel Execution Waves
   │   3-5 parallel subagents with strict non-overlapping file locks + cross-app UX dialect sweep
   ▼
Stage 5 · Gate-First Preview & Iterative Visual Polish
   │   Single full build/lint/test -> PR -> Vercel Preview -> systemic pattern fixes (not 1-page patches)
   ▼
Stage 6 · Post-Merge Production Verification & Surgical Hotfix Loop
       Verify Production READY -> clean-cache redeploy if needed -> live curl/auth/prefetch smoke checks
```

---

## What's Included

```text
skills/big-refactor-playbook/
├── SKILL.md                                             # Main 7-stage agent runbook
└── references/
    ├── paper-design-prompt-template.md                  # Reference-kit layout, omp CLI & Paper MCP workflow
    └── production-cutover-and-vercel-checklist.md       # Prod READY gate, host redirects & Next.js middleware prefetch fix
```

### Progressive Disclosure
The main `SKILL.md` stays lightweight (~85 lines) so it loads fast and only pulls in the detailed `references/*.md` templates when your agent reaches Stage 2 (Paper design) or Stage 6 (Production cutover).

---

## Installation

### Via `skills` CLI (Antigravity, Claude Code, Codex, Cursor, OpenCode, etc.)
```bash
npx skills add Epotignano/big-refactor-playbook
```

### Manual Installation
Clone or copy `skills/big-refactor-playbook/` into your global or project skills folder:
```bash
# Global (all repos)
cp -r skills/big-refactor-playbook ~/.agents/skills/big-refactor-playbook

# Or project-local
cp -r skills/big-refactor-playbook .agents/skills/big-refactor-playbook
```

---

## Optional Companion Tools & Skills

The playbook works out of the box and composes cleanly with:
- **[Paper MCP](https://paper.design)** — programmable canvas for Design Tokens, Before/After artboards, screenshots, and stakeholder comments.
- **[Mobbin MCP](https://mobbin.com)** — real-world production UI pattern search.
- **[`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste)** by **Julien Thibeaut** ([@ibelick](https://x.com/ibelick) · [`ibelick/skills`](https://github.com/ibelick/skills)) — structured visual taste extraction (`npx skills add ibelick/skills --skill extract-taste`).
- **`omp` CLI** — headless design-model execution against Paper MCP (configure your preferred frontier model via `DESIGN_MODEL`).
- **Vercel + GitHub CLI (`gh`)** — preview checks, production deployment verification, and runtime log triage.

---

## License

[MIT](./LICENSE) © 2026 Emiliano Potignano
