# /design-panel

A Claude Code skill that runs a multi-persona design review against a live web app. Four UX/UI designer personas review in parallel, then vote on each other's findings to surface the highest-impact changes to ship.

Outputs a ranked report and a machine-readable fix plan. Designed to compose with gstack's `/design-review` skill — you can hand-feed the fix plan to `/design-review` to ship the top findings, but `/design-panel` never modifies `/design-review` and works standalone.

## What it does

Given a URL (or auto-detected local dev server), `/design-panel`:

1. Classifies the app as **LANDING** / **APP_UI** / **HYBRID** via a small heuristic.
2. Captures an evidence pack — screenshots at multiple viewports, key interactions, computed CSS.
3. Picks 4 default personas based on app type (overridable with `--personas`).
4. Dispatches the personas as parallel Claude subagents — each reviews the same evidence pack from its own lens, returns structured findings.
5. Runs a voting round: each persona scores every other persona's findings 0–10 from its own perspective.
6. Ranks findings by `impact_score = mean_cross_score × severity_weight`. Surfaces three views: Top 5 (the ship list), Dissent watch (where the panel disagreed), Persona-only signal (specialist insight that mean-ranking washes out).
7. Writes `report.md` (human-readable) and `fix-plan.md` (machine-readable, schema-versioned).

## Personas

| ID | Name | Lens |
|---|---|---|
| `a11y` | Accessibility Auditor | Contrast, focus order, ARIA, keyboard, touch targets, landmarks |
| `conversion` | Conversion Optimizer | CTA hierarchy, funnel friction, trust signals, form UX |
| `brand` | Brand & Visual Director | Typography, color system, premium feel, AI-slop patterns |
| `motion` | Motion & Interaction Designer | Microinteractions, perceived speed, feedback on action |
| `mobile` | Mobile-First Designer | Thumb zones, viewport, tap targets, horizontal scroll |
| `ia` | Information Architect | Wayfinding, breadcrumbs, page titles, content hierarchy |
| `trust` | Trust & Credibility Reviewer | Social proof, copy honesty, dark patterns, error empathy |
| `power` | Power-User Advocate | Keyboard shortcuts, density, bulk actions, efficiency |

**Default selection (skill picks 4 of 8 based on app type):**

- LANDING → `brand`, `conversion`, `trust`, `mobile`
- APP_UI → `ia`, `a11y`, `power`, `mobile`
- HYBRID → `brand`, `conversion`, `a11y`, `ia`

## Install

```bash
git clone <this-repo-url> ~/repos/design-panel
ln -s ~/repos/design-panel ~/.claude/skills/design-panel
```

Or copy directly:

```bash
mkdir -p ~/.claude/skills/design-panel
cp -r ~/repos/design-panel/* ~/.claude/skills/design-panel/
```

Once installed, Claude Code discovers the skill on next session and `/design-panel` works.

## Invoke

```
/design-panel                            # auto-detect local dev server
/design-panel http://localhost:3000      # explicit URL
/design-panel --personas a11y,brand,mobile,conversion   # explicit roster
/design-panel --personas +motion         # add to defaults
/design-panel --personas -trust          # remove from defaults
/design-panel --deep                     # all 8 personas (confirms before spawning)
/design-panel --report-only              # skip the "next steps" suggestion
/design-panel --yes                      # auto-confirm --deep cost prompt (no AskUserQuestion)
```

## Outputs

Two files in `docs/design-panel/` of the repo where you run the skill:

- `report-YYYY-MM-DD-HHMM.md` — human-readable, with Top 5, Dissent watch, Persona-only signal, full findings collapsed at the bottom.
- `fix-plan-YYYY-MM-DD-HHMM.md` — machine-readable. `schema_version: 1` frontmatter. Each fix has `id`, `severity`, `title`, `where`, `change`, `verify`, plus optional `evidence_path`, `file_hint`, `impact_score`.

## Compose with gstack

`/design-panel` is gstack-flavored — it uses gstack runtime conventions (telemetry, branch detection, AskUserQuestion format, learnings hooks) and the gstack `$B` browse binary if installed. But it's **not part of gstack**. It lives in its own repo and never modifies gstack skills.

If you use gstack, the natural follow-up to `/design-panel` is hand-feeding the fix plan to `/design-review`:

> "Read the fix plan at `docs/design-panel/fix-plan-2026-05-13-1442.md` and run your Phase 8 fix loop against the entries listed there."

`/design-review` will read the plan, locate each fix's source, apply the change, run the verify check, and commit per its standard fix loop. No code change to `/design-review` required.

## Requirements

- **Claude Code** (any recent version). Each persona review is a Claude subagent dispatch.
- **A web app you can reach via HTTP** — local dev server or deployed URL.
- **A browser surface for headless screenshots**, one of:
  - The `$B` browse binary from [gstack](https://github.com/garrytan/gstack) on `PATH`. Recommended if you already use gstack.
  - OR `mcp__browse__*` MCP tools if you use a different browser surface. The skill detects which is available.
- **An Anthropic API key with billing enabled.** A standard run dispatches 8 subagents (4 reviewers + 4 voters); `--deep` dispatches 16. These are billed Claude API calls — cost varies with your account tier but is typically a few cents per run.

`gstack` is recommended but **not required**. The skill's telemetry, learnings-search, and `/setup-browser-cookies` integrations are best-effort — if `gstack-config` and friends aren't on `PATH`, the skill silently falls through to non-gstack paths and still runs. The `$B` browse binary (or an MCP browse equivalent) is the only hard dependency for evidence capture.

## Cost shape

- **Standard run (4 personas):** 8 subagent dispatches across 2 parallel waves. Expected wall-clock: 60–120s. Hard cap: 300s.
- **`--deep` run (8 personas):** 16 dispatches. Expected wall-clock: 180–300s. Hard cap: 600s. Always confirmed via AskUserQuestion unless `--yes`.

Voting prompts are smaller than review prompts (no screenshots, just the findings JSON), so the voting wave is meaningfully cheaper.

## Exit codes

- `0` — clean run, both artifacts written.
- `1` — partial run (some personas/voters failed; report tagged accordingly).
- `2` — aborted (no URL reachable, all subagents failed, or duration cap hit).
- `3` — invalid input (unknown persona id, malformed flag).

## License

[MIT](./LICENSE)
