# Design Alignment & Reference-Kit Template

Use this reference during **Stage 1** and **Stage 2** of `big-refactor-playbook` regardless of whether you design in Paper, Figma, Storybook, or an interactive HTML canvas.

---

## 1. Local Reference Kit Structure

Keep every wave's visual research in a scratch folder outside git so design assets stay organized and never pollute commits:

```text
<scratch-dir>/refactor_<wave>_kit/
├── references/             # Curated external UI screenshots (crop attribution footers cleanly)
├── baseline/               # Real 2× current production screenshots (desktop + mobile)
├── brand/                  # Exact SVG marks, wordmarks, and existing token definitions
├── taste-notes.md          # Optional extracted taste spec (e.g., via ibelick/extract-taste)
└── design_brief.md         # Exact scope, archetype list, locked tokens, and acceptance criteria
```

---

## 2. Mandatory Contents of the Design Brief

Before generating Before/After artboards or prototypes, lock these four items in `design_brief.md`:

1. **Archetype Collapse Table:**
   - Map every legacy route/screen into 3–6 concrete archetypes (e.g., *List + Filter Queue*, *Entity Detail*, *Table/Ledger*, *Settings*) so you design reusable patterns instead of 40 one-offs.
2. **Locked Palette & Typography Guardrails:**
   - Define exact tokens (`ground`, `surface`, `surface-subtle`, `ink`, `ink-soft`, `ink-mute`, `line`, `accent`, semantic status colors).
   - Explicitly list **forbidden legacy patterns** (e.g., nested cards inside cards, rainbow KPI borders, loud pastel alert banners, mixed font families).
3. **Unified UX Language Grammar (Spec'd Upfront on Board 01):**
   - **Buttons:** Primary (brand accent solid), Secondary (neutral + hairline border), Ghost/Toolbar, Destructive (clear red semantics).
   - **Filter Bars:** Single aligned horizontal row, uniform control height, consistent search/select/date controls, and uniform Apply/Clear or instant-filter behavior.
   - **Tabs & View Switchers:** One canonical tab style across the entire app (underline tabs or neutral segmented control — never mix dialects).
   - **Data Density & Tables:** Hairline row dividers, muted column headers, `tabular-nums` on every metric/ID/date, borderless KPI summary strip above a single hairline.
4. **Before vs. After Framing Rules:**
   - Keep real legacy clutter strictly inside labeled **BEFORE** frames so reviewers see exact clutter reduction.
   - Every **AFTER** frame must use 100% locked tokens, real domain copy (never Lorem Ipsum), and realistic data lengths to catch truncation early.

---

## 3. Canvas Execution Best Practices

- **Build incrementally:** Create design tokens first, then build one logical panel/section per step rather than dumping an entire complex page in one pass.
- **Self-audit visually before sharing:** Capture screenshots of every full artboard plus zoomed crops of dense headers, sidebars, filter bars, and tables. Fix every overflow, wrap, contrast, or clipping defect before asking stakeholders to review.
- **Harvest comments before coding:** After stakeholder approval, explicitly collect every inline comment or annotation on the design file so zero feedback is lost when transitioning to Stage 3.
