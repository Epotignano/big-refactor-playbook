# Paper MCP Reference Kit & Design-Model Prompt Template

Use this reference during **Stage 1** and **Stage 2** of `big-refactor-playbook`.

---

## 1. Local Reference Kit Directory Layout

Place every wave's reference kit in a scratch directory outside the git repo:

```text
<scratch-dir>/design_<wave>_kit/
├── mobbin/                     # Downloaded high-res Mobbin PNG/JPG references
├── mobbin_cropped/             # Same references with dark Mobbin bottom footer cropped out
├── baseline/ (or shipped/)     # Real 2× production screenshots (desktop + mobile)
├── brand/                      # Exact inline SVG marks/wordmarks (light + dark variants)
├── extract-taste-skill.md      # Optional copy of extract-taste SKILL.md (https://github.com/ibelick/skills/tree/main/skills/extract-taste)
├── design_prompt.md            # Mission prompt referencing relative paths inside $KIT
└── design_run.log              # Full stdout/stderr log captured from headless design run
```

> **Tip:** Always crop Mobbin's dark bottom attribution strip (`mobbin_cropped/`) before referencing thumbnails on Artboard 01 so the taste board stays spotless.

---

## 2. Running a Headless Design Session Against Paper MCP (`omp`)

Run your frontier design model headlessly via `omp` inside `$KIT` so relative file paths (`./mobbin/`, `./baseline/`, `./brand/`) resolve cleanly and Paper MCP is available automatically:

```bash
# Ensure `omp` is on PATH (e.g., ~/.bun/bin/omp) and Paper MCP is configured in ~/.omp/agent/mcp.json
KIT="<scratch-dir>/design_<wave>_kit"
MODEL="${DESIGN_MODEL:-anthropic/claude-opus-4-6}"

omp \
  -p \
  --cwd "$KIT" \
  --model "$MODEL" \
  --thinking "high" \
  "@${KIT}/design_prompt.md" \
  > "${KIT}/design_run.log" 2>&1
EXIT_CODE=$?
echo "DESIGN_EXIT_CODE=$EXIT_CODE"
tail -n 100 "${KIT}/design_run.log"
exit $EXIT_CODE
```

Run asynchronously and wait for completion rather than polling in a tight loop. (If you are not using `omp`, execute the exact same Paper MCP workflow directly from your primary agent session.)

---

## 3. Mandatory Sections in `design_prompt.md`

Include these exact guardrails in every Paper redesign prompt:

1. **Paper MCP Operating Sequence:**
   - Call `paper:get_guide({ topic: "paper-mcp-instructions" })` first.
   - Open the exact target file (`paper:open_file({ fileId: "<PAPER_FILE_ID>" })`).
   - Verify fonts (`paper:get_font_family_info`) before setting typography.
   - Create real **Paper Design Tokens** (`paper:create_tokens`) matching the locked palette, type scale, spacing, and radii.
   - Build **incrementally** (`write_html` one logical section/panel per call — never dump an entire artboard in one call).
   - Inspect every finished artboard (plus zoomed crops of tables/headers/sidebars) via `paper:get_screenshot` and fix every overflow, clipping, truncation, contrast, or wrapping defect before calling `paper:finish_working_on_nodes`.
2. **Inspect Local Kit First:**
   - Read `./extract-taste-skill.md` (if present), inspect every file in `./baseline/` (or `./shipped/`), and inspect every file in `./mobbin/` before drawing.
3. **Locked Palette, Typography & Unified UX Language Contract:**
   - Spell out exact hex values (`ground`, `surface`, `surface-subtle`, `ink`, `ink-soft`, `ink-mute`, `line`, primary accent, domain semantic accents, alert/warning dots).
   - Explicitly forbid legacy or cross-brand palette bleed (e.g., no rainbow KPI borders, no box-in-box nesting, no loud pastel alert cards).
   - Lock one consistent grammar on Artboard `01` for:
     - **Buttons:** Primary (brand accent solid), Secondary (white + hairline border), Ghost/Toolbar, Destructive (text/subtle red).
     - **Filter Bars:** Single horizontal row, uniform control height (`36px`/`40px`), consistent search/select/date controls + `Apply`/`Clear` pattern.
     - **Tabs / View Switchers:** One canonical tab component (underline tabs or neutral segmented control — never mixing dialects).
     - **Tables & KPI Strips:** Borderless hairline rows, muted uppercase column headers, `tabular-nums` on every metric/ID/date, inline borderless KPI strip above a single hairline divider.
4. **Before vs. After Framing Discipline:**
   - When showing legacy screens side-by-side (`BEFORE · CURRENT` vs `AFTER · UNIFIED`), restrict legacy colors/clutter strictly to the labeled `BEFORE` frame so reviewers see the exact clutter reduction, while every `AFTER` frame obeys 100% strict target tokens and real domain copy (zero Lorem Ipsum or `"Item 1"` placeholders).

---

## 4. Mandatory Coordinator Verification After Design Completes

1. Call `paper/get_basic_info` on `<PAPER_FILE_ID>` to verify all expected artboards exist.
2. Call `paper/get_screenshot` on **every** artboard and inspect every rendered image visually before sharing the Paper URL with stakeholders.
3. After stakeholder review, always call `paper/list_comment_threads` to harvest any inline comments left on specific nodes before starting Stage 3 implementation.
