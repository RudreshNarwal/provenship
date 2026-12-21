# Changelog

All notable changes to Provenship are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1] - 2026-12-22

### Changed
- **Vendored skills bumped to latest upstream:** `superpowers` `5.1.0` → `7.1.0` (adding
  transitively referenced `writing-skills` to keep reference closure intact) and `frontend-design`
  `ac16ffafcd70` → `30202c767cfa`. Updated `VENDORED.md`, `CLAUDE.md`, and `scripts/sync-vendored.sh`
  defaults.
- **`scripts/install-gstack.sh`:** pass `--pack full` to gstack's `./setup` so Phases 5–6 skills
  (`qa-only`, `browse`, `design-review`, `plan-design-review`, `land-and-deploy`,
  `setup-browser-cookies`) stay linked on gstack releases that default to the Core pack.
- **`scripts/sync-vendored.sh`:** exclude all first-party skills (`provenship`, `website-taste`,
  `update`) from the vendored namespace rewrite.
- **`cost-table.py`:** added Claude 5 (`opus-5-5`, `opus-5`, `sonnet-5`, `haiku-5`) rates to the
  offline static fallback table.
- **`README.md` / `CLAUDE.md`:** updated the README version badge to `0.3.0` and removed obsolete
  pre-launch notes from `CLAUDE.md`.

## [0.3.0] - 2026-11-27

### Added
- **`website-taste` skill** (`provenship:website-taste`, first-party). Invoked when Provenship builds
  or redesigns a product's marketing site, landing page or homepage. It runs a product brief and a
  reference teardown before design, keeps taste tied to the brand, draws the product in code on
  sample data, and closes each wave with a screenshot loop. Every product noun is derived from the
  brief, so it adapts to any product. Includes a dashboards override and an optional intro-video
  and audio section.
- **`claims-check.sh`** honesty gate next to the skill: fails on certification and ROI claims, em
  dashes, internal epic numbers, slop words and stray raster files; per-project rules in
  `.claims-check`.
- A performance, accessibility and SEO budget for site work (LCP, CLS, INP, contrast, focus, meta/OG).

### Changed
- The main skill routes site work to `website-taste` in Phases 1/2, 3 and 5.
- Lint covers the new skill (no personal or product-specific references; `claims-check.sh` parses).

## [0.2.3] - 2026-11-24

### Changed
- Removed Hallmark from frontend design routing. Visual UI tasks now use Untaste when available
  and bundled `frontend-design` otherwise, following the project's established design system.

## [0.2.2] - 2026-11-14

### Changed
- **Load skills only when needed.** Preflight checks names or file existence without reading skill
  bodies. Each phase or task loads only its applicable skills and reuses instructions already in
  context. Frontend routing selects at most one visual-direction skill without preloading
  alternatives; backend, tooling, copy-only, and frontend logic-only tasks skip design skills.
  Design review runs for visual UI changes. Required phase checks remain in place.

## [0.2.1] - 2026-11-14

### Added
- **Optional landing-page-design skill.** New landing, marketing, and brand pages prefer
  `landing-page-design` from `elayadesign/ai-design-skills`, with its install command documented in
  preflight and the README. Missing installs fall back to Hallmark, then bundled `frontend-design`.
  Existing UI continues to use the project's design system, and each task uses one design skill.

## [0.2.0] - 2026-11-11

### Changed
- **Scope gate: brainstorm and `/autoplan` are Big-only.** Work is classified Small/Big before Phase 1
  (Big = new feature/subsystem, risk-list area, multi-layer or >~5 files, or ambiguous). Small skips
  brainstorm and gets a short plan + one self-review; Big runs brainstorm and `/autoplan` once. QA
  loop-backs use a single review lens instead of `/autoplan`.
- **`/office-hours` removed from the default flow.** `/autoplan`'s design-doc check only sees gstack's
  own path, so it offered `/office-hours` on every run; Phase 2 now hands it the spec path and skips
  that offer. Run `/office-hours` only on request.
- **Frontend routing by category (optional skills).** Phase 3 picks one UI skill per task: existing UI →
  the app's own design system; new landing page → `hallmark`; new data dashboard → `dashboard-design`;
  other new app screen → `hallmark --scope app`; chart only → `dataviz`; fallback → bundled
  `frontend-design`. Hallmark and dashboard-design are optional, un-vendored (MIT). BoardUI is named as
  the dashboard visual reference (reference-only on non-React stacks).

### Added
- **`/autoplan` refinement triggers in Phases 1–2.** A spec that's still under-refined after
  brainstorming is flagged so Plan hardens it via gstack `/autoplan`, and interactive mode now
  proactively offers `/autoplan` (one line) when the plan is thin or carries open decisions — no
  longer only on request. The autonomous path is unchanged (it already auto-runs it).
- **Optional `/office-hours` hook in Phase 1 (superseded — see Changed).** When the input is a raw, unvalidated product idea
  (not a defined feature) and gstack is installed, Provenship pressure-tests what's worth building
  via gstack `/office-hours` before brainstorming how. One conditional line, not a new phase —
  Phases 1–4 stay gstack-free on Codex/OpenCode.
- **Multi-harness install adapters (Codex + OpenCode).** Provenship now ships a `.codex-plugin/plugin.json`
  (Codex reuses the same `skills/`) and an `opencode.json` + `.opencode/plugins/provenship.mjs` (a thin
  plugin that runs the gstack preflight on session start). The README gains a Codex/OpenCode install
  section and a **capability matrix**: Phases 1–4 run on both, while gstack browser-QA/ship and
  `cost-table.py` stay Claude-Code-only. Lightweight adapters only — the end-to-end run on Codex/OpenCode
  is unverified, as the matrix states. `scripts/lint.sh` now validates the two new manifests and
  `node --check`s the plugin.
- **One-command gstack bootstrapper + auto-detect.** `scripts/install-gstack.sh` now installs the whole
  chain — **Bun** (if missing), the **gstack** clone + `./setup`, and **Playwright's Chromium** — and
  takes `--yes` for unattended runs. A new `SessionStart` hook (`hooks/hooks.json` →
  `scripts/preflight-gstack.sh`) auto-detects gstack on session start: silent when present, a one-line
  install message when missing, and an opt-in background install when `PROVENSHIP_AUTO_INSTALL_GSTACK=1`
  is set (opt-in by design — it pulls ~1 GB plus a browser, so it isn't silent by default).
- **Branded pipeline diagram.** `assets/flow.svg` now carries the Provenship logo lockup (hull→checkmark
  mark + wordmark + tagline) over the brand-palette flow.
- **Minimal-code build ladder in the Build phase.** Each implementer subagent is now given an explicit
  ladder to run before writing code (does this need to exist → stdlib → native platform feature →
  already installed → one line → only then a minimal solution), with a guardrail never to trade away
  security/accessibility/data-loss safety for brevity. Inspired by
  [ponytail](https://github.com/DietrichGebert/ponytail) (MIT); complements the bundled karpathy rules
  rather than restating them. Credited in the README (inspiration, not vendored).
- **Benchmark harness (`benchmarks/`).** A control-vs-treatment harness that measures the build
  discipline's effect on generated code — same model and tasks, with the discipline injected into the
  treatment arm only. Captures exact LOC/files/deps/tokens (reusing `cost-table.py`) and a flagged
  dollar estimate, reports medians with spread and pass-rates, and enforces an honest publish gate
  (N≥10 across ≥5 tasks, matched pass-rates) before any number may reach the README.
- **README sections** — *How it works*, *Before / after* (narrative, no fabricated metrics), *Numbers*
  (honest placeholder pending real benchmark runs), and an *FAQ* including an opencode / other-tool
  compatibility note (Phases 1–4 likely workable on opencode; gstack and the transcript cost table are
  the blockers).
- **Dynamic per-model cost pricing in `cost-table.py`.** Rates are now looked up per model from
  LiteLLM's community price list (the source `ccusage` uses), fetched once and cached 24h under
  `~/.cache/provenship/`. Any model missing from the live data falls back to the bundled static table;
  `--offline` forces the bundled rates and `--refresh` busts the cache. The report header now states
  which pricing source was used per model (live vs bundled fallback) and reminds that token counts are
  exact while dollar costs are estimates. Removes the stale hand-maintained-only pricing.
- **Phase 5 QA escalation / loop-back.** QA findings bigger than a local fix are now triaged
  (architecture → re-plan, design → re-design, scope → re-scope) and loop back to the right earlier
  phase for the affected slice only. Interactive mode asks for confirmation first; autonomous mode
  loops back automatically, except a product/scope redefinition stops and surfaces.
- **`frontend-design` is now vendored** (Apache-2.0 © Anthropic, pinned commit `ac16ffafcd70`) under
  `provenship:frontend-design`, so UI work needs nothing extra installed. Its license is preserved at
  `licenses/frontend-design.LICENSE`.
- **Brand & visual identity** — SVG logo (hull-that-resolves-into-a-checkmark), light/dark lockups,
  square icon, and README badges.
- Open-source launch files: `SECURITY.md`, `CHANGELOG.md`, and a pull-request template.

### Changed
- **README pipeline diagram is now dark-themed.** `assets/flow.svg` was recolored (same geometry,
  colors only) so it reads on GitHub dark mode, where the light version's slate header/wordmark
  vanished. Badge numbers and the end pill flipped to dark slate for contrast on the brighter
  teal→green gradient (matching `logo-dark.svg`).

## [0.1.0] - 2026-06-13

### Added
- Initial Provenship plugin: the six-phase pipeline (Brainstorm → Plan → Build → Review → QA →
  Finalize+Ship) with a Phase-0 preflight and a single autonomy gate.
- Vendored MIT skills from superpowers (v5.1.0) and andrej-karpathy-skills (v1.0.0), re-namespaced to
  `provenship:`.
- gstack declared as a runtime dependency with `scripts/install-gstack.sh`.
- `cost-table.py` per-stage token/cost attribution, vendoring sync + lint scripts, CI, and docs.

[Unreleased]: https://github.com/RudreshNarwal/provenship/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/RudreshNarwal/provenship/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/RudreshNarwal/provenship/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/RudreshNarwal/provenship/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/RudreshNarwal/provenship/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/RudreshNarwal/provenship/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/RudreshNarwal/provenship/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/RudreshNarwal/provenship/releases/tag/v0.1.0
