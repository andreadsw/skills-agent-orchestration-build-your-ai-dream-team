# Project Pulse — Implementation Plan

> Owner of this plan: Planner. Coordinated by: Orchestrator. Implemented by: Designer and Coder.
> No agent stages, commits, or pushes. The learner controls all git operations through Copilot CLI.

## 1. Summary

Mona's team needs **Project Pulse**: a small static dashboard that shows each project's name,
owner, status, recent activity, and priority/risk, plus a short summary for contributors. It must
look like a finished dashboard (cards, status badges, clear priority styling, responsive layout),
not a bare HTML page.

Deliverables (exactly four files):

| File | Purpose |
| --- | --- |
| `app/index.html` | Dashboard page. Title "Project Pulse". Links `styles.css`, fetches `project-data.json`, renders one `.project-card` per project with an inline script. |
| `app/styles.css` | Dashboard styling. Hooks `.dashboard` and `.project-card`, with `border-radius`, `box-shadow`, status badges, priority styling, responsive grid. |
| `app/project-data.json` | Data file with a top-level `projects` array. Every project has `name`, `owner`, `status`, `recentActivity`, `priority`. |
| `.vscode/launch.json` | Strict JSON (no comments). One launch configuration named **Run Project Pulse Dashboard**. It serves `app/` on port 5500 and opens `index.html`. |

Key decisions:

- **No extra files.** Rendering logic is an inline `<script>` in `app/index.html`. There is no `app.js`. Tooling also checks
  `index.html` for the literal words `status`, `recentActivity`, `priority`, `project-card`, `styles.css`,
  and `project-data.json`.
- **One owner per file.** The Designer owns `app/styles.css`. The Coder owns `app/index.html`, `app/project-data.json`,
  and `.vscode/launch.json`.
- **This plan defines the shared contract (section 3a).** That lets the Designer and Coder work in parallel without
  reading each other's files.
- **The launch config uses `"type": "node-terminal"`.** It is built into VS Code. The Codespace does not install the Python extension, so
  `debugpy` is not an option. The configuration runs `python3 -m http.server 5500` with `cwd` = `${workspaceFolder}/app`
  and a `serverReadyAction` that opens `http://localhost:%s/index.html`.
- **Do not modify existing tooling:** `.vscode/tasks.json`, `.devcontainer/*`, `scripts/*`, `.github/*`.

## 2. Ordered implementation steps (phases)

| Phase | Step | Agent | Files | Mode |
| --- | --- | --- | --- | --- |
| 0 | Save this plan to `docs/project-pulse-plan.md` | Orchestrator / learner (Planner cannot edit files) | `docs/project-pulse-plan.md` | Sequential (first) |
| 1 | 1A. Style the dashboard to the contract in 3a | Designer | `app/styles.css` | **Parallel** with 1B and 1C |
| 1 | 1B. Write sample data, then build `index.html` that renders it | Coder | `app/project-data.json` → `app/index.html` | **Parallel** with 1A and 1C (sequential within the track) |
| 1 | 1C. Create the launch configuration | Coder (same or a second Coder task) | `.vscode/launch.json` | **Parallel** with 1A and 1B |
| 2 | 2A. Design and accessibility review of the integrated page (read-only on `index.html`) | Designer | edits `app/styles.css` only; sends markup fixes to Orchestrator | Sequential after Phase 1 |
| 2 | 2B. Apply markup and accessibility fixes from 2A (if any) | Coder | `app/index.html` (and `app/project-data.json` if needed) | Sequential after 2A |
| 3 | Validation (section 8) and learner runs **Run Project Pulse Dashboard** | Orchestrator (read-only) + learner | none (read-only) | Sequential, last |

## 3. File assignments

| File | Owner | May read | Must NOT edit |
| --- | --- | --- | --- |
| `app/index.html` | **Coder** | Designer (review in Phase 2) | Designer |
| `app/styles.css` | **Designer** | Coder | Coder |
| `app/project-data.json` | **Coder** | Designer | Designer |
| `.vscode/launch.json` | **Coder** | Everyone | Designer |
| `docs/project-pulse-plan.md` | Orchestrator / learner (Phase 0 save only) | Everyone | All agents after Phase 0 unless the Orchestrator reassigns |

Out of scope for every agent: `.vscode/tasks.json`, `.devcontainer/**`, `scripts/**`, `.github/**`, `README.md`,
`docs/agent-team.md`.

### 3a. Shared contract (markup classes + data schema)

Both agents build against this contract. Changing it requires approval from the Orchestrator.

**Data schema: `app/project-data.json`**

- Top level: an object with the key `projects` (an array). No other top-level keys are required.
- Each project object:

| Key | Required | Type | Allowed values / notes |
| --- | --- | --- | --- |
| `name` | yes | string | Project name |
| `owner` | yes | string | Person or team |
| `status` | yes | string | One of `on-track`, `at-risk`, `blocked`, `done` |
| `recentActivity` | yes | string | Short sentence with an **absolute** date (e.g. `2026-12-17 — Merged onboarding docs`), never "2 days ago" |
| `priority` | yes | string | One of `high`, `medium`, `low` |
| `summary` | optional | string | One or two sentences for contributors (the brief asks for this) |

- Include 4–6 projects. Together they must use every status value and every priority value, so every badge style is visible.
- UTF-8, 2-space indent, no comments, no trailing commas.

**Markup / CSS class contract: `app/index.html` ↔ `app/styles.css`**

| Element | Class / attribute |
| --- | --- |
| `<main>` page wrapper | `.dashboard` |
| Header block with `<h1>Project Pulse</h1>` + subtitle | `.dashboard__header`, `.dashboard__title`, `.dashboard__subtitle` |
| Optional status count strip | `.dashboard__stats`, `.stat`, `.stat__value`, `.stat__label` |
| Loading / error / empty message (`role="status"`, `aria-live="polite"`) | `.dashboard__message`, modifier `.dashboard__message--error` |
| Card list (`<ul>`) | `.project-grid` (items are `<li>`) |
| Card (`<article>`) | `.project-card`, plus `data-status="<status>"` and `data-priority="<priority>"` |
| Card heading (`<h2>`) | `.project-card__title` |
| Owner line | `.project-card__owner` |
| Summary paragraph | `.project-card__summary` |
| Details list (`<dl>` with `<dt>`/`<dd>`) | `.project-card__meta` |
| Status badge (text label, not color alone) | `.status-badge` + `.status-badge--on-track` / `--at-risk` / `--blocked` / `--done` / `--unknown` |
| Priority badge (text label) | `.priority-badge` + `.priority-badge--high` / `--medium` / `--low` / `--unknown` |
| Screen-reader-only helper | `.visually-hidden` |

Display labels (mapped in the script): `on-track` → "On track", `at-risk` → "At risk", `blocked` → "Blocked",
`done` → "Done"; `high` → "High", `medium` → "Medium", `low` → "Low". Unknown values show the raw text and get the
`--unknown` modifier.

**`.vscode/launch.json` required keys**

| Key | Value |
| --- | --- |
| `version` | `0.2.0` |
| `configurations[0].name` | `Run Project Pulse Dashboard` |
| `configurations[0].type` | `node-terminal` |
| `configurations[0].request` | `launch` |
| `configurations[0].command` | `python3 -m http.server 5500` |
| `configurations[0].cwd` | `${workspaceFolder}/app` |
| `serverReadyAction.pattern` | `Serving HTTP on .* port ([0-9]+)` |
| `serverReadyAction.uriFormat` | `http://localhost:%s/index.html` |
| `serverReadyAction.action` | `openExternally` |

## 4. Responsibilities

### Designer responsibilities

1. Own and write `app/styles.css` only.
2. Make it a polished dashboard: page background with contrasting card surfaces, clear type scale, generous spacing.
3. Include the exact selectors `.dashboard` and `.project-card`. Cards must use `border-radius` and `box-shadow`.
4. Style every class in contract 3a: status badges (one distinct color per status, AA contrast, text always visible),
   priority badges, and a priority accent on the card (e.g. left border via `.project-card[data-priority="high"]`).
5. Responsive layout: CSS Grid for `.project-grid` with `repeat(auto-fill, minmax(~280px, 1fr))`; one column on
   narrow screens (~≤600px); no horizontal scroll at 320px wide.
6. Accessibility: WCAG AA contrast (4.5:1 for text), visible `:focus-visible` styles, never use color alone,
   respect `prefers-reduced-motion`, `overflow-wrap: anywhere` for long names/activity text, `.visually-hidden` utility.
7. Style the loading, error and empty states in `.dashboard__message`.
8. Phase 2: review the integrated page (heading order, landmarks, labels, contrast). Send markup fixes to the Orchestrator for the Coder to apply. Do not edit `index.html`.
9. Report design decisions, tradeoffs, and recommended validation.

### Coder responsibilities

1. Own `app/project-data.json`, `app/index.html`, `.vscode/launch.json`.
2. `app/project-data.json`: valid strict JSON matching the schema in 3a; 4–6 realistic projects covering all statuses/priorities.
3. `app/index.html`:
   - `<!DOCTYPE html>`, `<html lang="en">`, `<meta charset="utf-8">`, viewport meta, `<title>Project Pulse</title>`.
   - `<link rel="stylesheet" href="styles.css">` (relative path).
   - `<main class="dashboard">` with an `<h1>` reading "Project Pulse" and a subtitle.
   - Inline script that runs `fetch("project-data.json")` with a relative path. It checks `response.ok`, checks that `projects` is an
     array, and renders one `<article class="project-card">` per project showing `name`, `owner`, `status`,
     `recentActivity`, `priority` (and `summary` if present).
   - Build the DOM with `textContent` / `createElement`. Do not use `innerHTML` with data values.
   - Show clear loading, error and empty messages in `.dashboard__message`. The error text should say to use
     **Run Project Pulse Dashboard**, because opening the file directly (`file://`) blocks `fetch`.
   - Use only the classes and attributes in contract 3a.
4. `.vscode/launch.json`: strict JSON, no comments, exactly the keys in 3a; deterministic name/port/cwd/URL.
5. Phase 2: apply the Designer's markup fixes in files the Coder owns.
6. Run the Coder-side validation checks (section 8) and report what changed, what was validated, and remaining risks.
7. Never edit `app/styles.css`, `.vscode/tasks.json`, or anything else outside the assigned scope.

## 5. Dependencies between steps

| Step | Depends on | Why |
| --- | --- | --- |
| Phase 0 (save plan) | none | Every later phase reads the plan file. |
| 1A Designer `styles.css` | Phase 0 (contract 3a) | Styles target the agreed class names, not the Coder's output. |
| 1B Coder `project-data.json` | Phase 0 (schema 3a) | The schema is fixed by the plan. |
| 1B Coder `index.html` | `project-data.json` (same track) + contract 3a | The renderer reads the data keys. Writing the data first lets the Coder test against real values. |
| 1C Coder `launch.json` | Phase 0 only | Needs only the `app/` path and the port. It does not need the file contents. |
| 2A Designer review | 1A + 1B complete | Reviewing needs the page to render with real data. |
| 2B Coder fixes | 2A findings | Fixes come from the review. |
| 3 Validation | All earlier phases | Checks the combined result. |

## 6. Parallel work decisions

**Can run in parallel (Phase 1):**

- **1A (Designer → `app/styles.css`) ∥ 1B (Coder → `app/project-data.json`, `app/index.html`) ∥ 1C (Coder → `.vscode/launch.json`).**
  - The file scopes don't overlap. Each file has exactly one writer.
  - Neither side needs the other's output. Both build to contract 3a. If the stylesheet is missing, `index.html` still works; it just looks plain until 1A lands.
  - 1C doesn't depend on any app file contents. If only one Coder runs, 1C can run before or after 1B.

**Must run sequentially:**

- **Phase 0 before everything**, because the contract has to exist before parallel work starts.
- **Within 1B: `project-data.json` before `index.html`**, so the renderer is written against real field values.
- **Phase 2 after Phase 1**, because the review needs the combined page.
- **2B after 2A**, because the review findings decide the edits. 2A (Designer, `styles.css`) and 2B (Coder, `index.html`) touch
  different files. The order exists because 2B depends on 2A's findings, not because the files overlap.
- **Phase 3 last.** Validation is read-only and must see the final files.

**Never parallel:** two agents editing the same file. Any change to contract 3a halts parallel work until the
Orchestrator re-issues scopes.

## 7. Edge cases to handle

| Area | Edge case | Expected handling (owner) |
| --- | --- | --- |
| Data loading | Page opened via `file://` (fetch blocked) | `.dashboard__message--error` text tells the user to use **Run Project Pulse Dashboard** (Coder) |
| Data loading | `project-data.json` missing / 404 / invalid JSON | Check `response.ok` and catch parse errors; show the error message instead of a blank page (Coder) |
| Data shape | `projects` missing or not an array | Treat as an error with a clear message (Coder) |
| Data shape | Empty `projects` array | Show an empty-state message, not an empty grid (Coder + Designer styling) |
| Data values | Missing optional `summary` | Don't render an empty paragraph (Coder) |
| Data values | Missing required field | Show "Not set" placeholder; never print `undefined` (Coder) |
| Data values | Unknown `status`/`priority` token or different case | Lower-case and trim before mapping; fall back to the `--unknown` modifier and show the raw text (Coder + Designer) |
| Data values | HTML-like text in data | Rendered as text via `textContent` (Coder) |
| Layout | Very long names / activity text | Wrap without overflow (Designer) |
| Layout | 1 card vs. many cards; 320px–1440px+ widths | Grid stays balanced; single column on mobile; no horizontal scroll (Designer) |
| Accessibility | Color-only status signaling | Badges always include text labels (Designer + Coder) |
| Accessibility | Keyboard / focus | Visible `:focus-visible`; logical heading order h1 → h2 (Designer + Coder) |
| Freshness | Relative dates going stale | Use absolute dates in `recentActivity` (Coder) |
| Launch | Port 5500 already in use (previous run still alive) | Documented: stop the previous session or terminal and rerun. The port stays fixed for consistency (Coder reports it) |
| Launch | Opens a directory listing | Prevented by `cwd` = `${workspaceFolder}/app` + `uriFormat` ending in `/index.html` (Coder) |
| Launch | Codespaces port forwarding | `openExternally` on `localhost` is auto-forwarded by Codespaces; if the browser doesn't open, use the Ports panel (learner) |
| JSON strictness | Comments/trailing commas in `launch.json` | Forbidden; VS Code accepts JSONC but the grader uses `python3 -m json.tool` (Coder) |

## 8. Validation expectations

Run these after Phase 3 (Orchestrator, read-only) and before the learner commits.

**Files exist**

- `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json` all exist. No extra app files are required.

**JSON validity (strict, comment-free)**

- `python3 -m json.tool app/project-data.json` exits 0.
- `python3 -m json.tool .vscode/launch.json` exits 0. This strict parser also rejects comments and trailing commas.
- Every entry in `projects` has non-empty `name`, `owner`, `status`, `recentActivity`, `priority`. A short
  `python3 -c` check that loads the file and asserts the keys is enough.

**Content checks (mirror the Step 3 grader)**

- `app/index.html` contains: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`,
  `recentActivity`, `priority`.
- `app/styles.css` contains: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` contains: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
- `.vscode/launch.json` contains: `Run Project Pulse Dashboard`, `index.html`, `"cwd": "${workspaceFolder}/app"`,
  `python3 -m http.server 5500`, `http://localhost:%s/index.html`.

**Runtime (learner + Orchestrator)**

- Run and Debug → **Run Project Pulse Dashboard** → the browser opens `/index.html`, showing the Project Pulse dashboard,
  **not** a "Directory listing for /" page.
- Optional terminal check while the server is running:
  `curl -s -o /dev/null -w "%{http_code}" http://localhost:5500/index.html` returns `200`, and the same check for
  `/project-data.json` and `/styles.css` also returns `200`.
- Number of rendered `.project-card` elements = length of `projects`. Each card shows status, recent activity and priority.
- No errors in the browser DevTools console.

**Responsive and accessibility basics**

- Check at roughly 375px, 768px, and 1280px: 1 column on mobile, multiple columns on wide screens, no horizontal scroll.
- `lang="en"`, viewport meta, a single `<h1>`, `<h2>` per card, a `<main>` landmark.
- Badges have text; contrast meets AA; Tab shows visible focus; error and empty states are announced (`aria-live`).

**Do not use** `scripts/validate-exercise.sh` to check this work. It checks the template itself, and its rule "Learner answer
files are not tracked" will fail once these files are committed.

**Scope check**

- `git status` shows changes only in the four assigned files (plus `docs/project-pulse-plan.md`).
  `.vscode/tasks.json` is unchanged.

## 9. Open questions

1. **Launch type:** this plan uses `node-terminal` because the Python extension isn't installed in the Codespace. If the
   learner prefers `debugpy` (Python extension), the `type` and `command` keys change. Confirm before Phase 1C.
2. **`serverReadyAction` action:** `openExternally` opens a browser tab. `debugWithChrome` / `debugWithEdge` need a local
   browser debugger and are less reliable in Codespaces. Keep `openExternally` unless the learner says otherwise.
3. **Ordering:** cards follow the JSON order. Should the dashboard sort by priority (high first) or add filters? Not
   required by the brief; excluded for now to keep scope small.
4. **Dark mode:** optional `prefers-color-scheme: dark` support. Designer may add it if contrast stays AA in both modes.
5. **Summary stats strip** (`.dashboard__stats` counts per status): nice to have. Include it only if the Designer and Coder both
   agree within Phase 1 without changing the contract.
6. **Data realism:** should project names and owners use real team members, or fictional names like Mona/Octocat? Default: fictional.
