# big-refactor-playbook

A **framework-agnostic 7-stage Agent Skill** for executing large UI, design-system, and multi-module refactors with AI coding agents — from baseline clutter audit and visual taste alignment through shared primitives, conflict-free parallel waves, and verified production rollout.

Built from real multi-wave production refactors across hundreds of files so coding agents never rewrite dozens of screens blind, never ship mixed UI dialects, and never stop at merging the PR.

```bash
npx skills add Epotignano/big-refactor-playbook
```

---

## Why Large AI Refactors Usually Fail

- **Big-bang rewrites** produce unreviewable diffs and quietly break working logic.
- **Skipping visual alignment** leads to generic UI defaults or loss of real operational density.
- **Shared shells without a UX language contract** leave pages speaking different dialects (ad-hoc button variants, mismatched filter bars, mixed tab styles).
- **Uncoordinated parallel agents** step on the same files and fight over heavy full-app builds.
- **Stopping at green Preview / PR merge** misses real production rollout issues (stale deploy caches, redirect/session edge cases, broken deep links).

`big-refactor-playbook` turns the entire lifecycle into one repeatable, stack-agnostic operating standard.

---

## The 7-Stage Pipeline

```text
Stage 0 · Baseline Audit & Wave Split
   │   Real screenshots + route inventory collapsed into 3-6 reusable screen archetypes
   ▼
Stage 1 · Taste Research & Reference Kit
   │   Real-world UI references + local reference kit + quick alignment before designing
   ▼
Stage 2 · Before / After Design Gate
   │   Side-by-side Before/After specs + tokens + agent visual QA + stakeholder review
   ▼
Stage 3 · Shared Primitives & UX Language Contract (Coordinator Solo)
   │   Lock shell, tokens, buttons, filter bars, tabs, tables & KPIs BEFORE fanning out
   ▼
Stage 4 · Disjoint Parallel Waves + Cross-App Consistency Sweep
   │   3-5 parallel workers with strict non-overlapping file locks + repo-wide dialect sweep
   ▼
Stage 5 · Gate-First PR & Preview Polish
   │   Single integrated build/lint/test -> PR -> preview links -> systemic pattern fixes
   ▼
Stage 6 · Post-Merge Production Verification
       Confirm production deploy READY -> live smoke checks -> evidence-first hotfix loop
```

---

## Bring Your Own Stack

The playbook is **100% framework- and tool-agnostic** — it works with React, Vue, Svelte, Rails, mobile apps, or design-system monorepos, and with any coding agent (Claude Code, Codex, Cursor, Antigravity, OpenCode, Windsurf).

| Stage | Optional Plug-In Tools |
| :--- | :--- |
| **Taste Research** | [Mobbin](https://mobbin.com), [`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste) by **Julien Thibeaut** ([@ibelick](https://x.com/ibelick)), live app captures, or curated screenshots |
| **Design Alignment** | [Paper](https://paper.design), [Figma](https://figma.com), Storybook, or an interactive HTML/CSS prototype |
| **Parallel Execution** | Native subagents, git worktrees, or your preferred multi-agent swarm |
| **Preview & Rollout** | Any CI/CD preview environment and hosting platform |

---

## What's Included

```text
skills/big-refactor-playbook/
├── SKILL.md                                       # Main 7-stage refactoring playbook (~85 lines)
└── references/
    ├── design-alignment-template.md               # Reference-kit layout, Before/After spec rules & visual QA checklist
    └── rollout-verification-checklist.md          # Post-merge deploy READY gate, live smoke checks & triage loop
```

`SKILL.md` uses progressive disclosure — it stays lightweight in context and loads the detailed `references/` checklists only when your agent reaches design alignment or rollout verification.

---

## Installation

### Via `skills` CLI
```bash
npx skills add Epotignano/big-refactor-playbook
```

### Optional Companion: `extract-taste`
Pairs especially well with [`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste) by Julien Thibeaut ([@ibelick](https://x.com/ibelick) · [`ibelick/skills`](https://github.com/ibelick/skills)):
```bash
npx skills add ibelick/skills --skill extract-taste
```

### Manual Installation
```bash
# Global (all repos)
cp -r skills/big-refactor-playbook ~/.agents/skills/big-refactor-playbook

# Or project-local
cp -r skills/big-refactor-playbook .agents/skills/big-refactor-playbook
```

---

## License

[MIT](./LICENSE) © 2026 Emiliano Potignano
