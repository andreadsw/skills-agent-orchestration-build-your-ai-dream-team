# Project Pulse — Final Handoff

> Prepared by the Orchestrator after reviewing [agent-team.md](./agent-team.md), [project-pulse-plan.md](./project-pulse-plan.md),
> the files in `app/`, and `.vscode/launch.json`. All git operations were performed by the learner through Copilot CLI;
> no agent staged, committed, or pushed.

## 1. Summary

Mona's team asked for **Project Pulse**: a small static dashboard that shows each project's name, owner, status,
recent activity, and priority, and looks like a finished product rather than a bare HTML page. The dashboard is
complete, validated, and committed on `main`.

| Commit | Message | Contents |
| --- | --- | --- |
| `b020a6b` | Document the Project Pulse agent team | `docs/agent-team.md` |
| `b304d90` | Plan the Project Pulse dashboard | `docs/project-pulse-plan.md` |
| `2754b96` | Build the Project Pulse dashboard | `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json` |

## 2. Agent team and who did what

The team is defined in `.github/agents/` and described in [agent-team.md](./agent-team.md). The work followed the phases in
[project-pulse-plan.md](./project-pulse-plan.md).

| Agent | Role in this delivery | Files owned |
| --- | --- | --- |
| **Orchestrator** | Split the plan into phases, assigned exclusive file scopes, ran the Designer and Coder in parallel for Phase 1, ran the Phase 2 review → fix loop, and performed the read-only validation in section 4. Wrote no application code. | `docs/final-handoff.md` (this file) |
| **Planner** | Researched the repository and wrote the implementation plan: deliverables, ordered phases, file ownership, the shared markup/data contract (plan §3a), dependencies, parallel vs. sequential decisions, edge cases, and validation expectations. | `docs/project-pulse-plan.md` (saved by the learner) |
| **Designer** | Owned visual design and accessibility. Built the stylesheet to the shared contract: palette with WCAG AA contrast, type scale, responsive CSS Grid, status and priority badges with text labels, priority accent stripe, loading/error/empty states, `:focus-visible`, `prefers-reduced-motion`, dark mode, forced-colors, and print styles. Ran the Phase 2 accessibility review of the integrated page. | `app/styles.css` |
| **Coder** | Owned data, markup, rendering logic, and the launch configuration. Wrote the sample data, the HTML page with its inline renderer (DOM built with `createElement`/`textContent`, never `innerHTML`), and the strict-JSON launch configuration. Applied the one markup enhancement requested by the Designer's review. | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` |

### Orchestration flow

1. **Phase 0** — The learner saved the Planner's plan to `docs/project-pulse-plan.md` and committed it.
2. **Phase 1 (parallel)** — Designer wrote `app/styles.css` while the Coder wrote `app/project-data.json`, then
   `app/index.html`, then `.vscode/launch.json`. The two tracks never touched the same file; both built against the
   contract in plan §3a, so neither had to wait for the other.
3. **Phase 2 (sequential)** — Designer reviewed the integrated page (read-only on `index.html`), tightened
   `app/styles.css` (removed a dead `display: contents` rule, added per-status accents on the stats strip, added a
   `forced-colors` block), and requested one additive markup change. The Coder applied it: `role="group"
   aria-label="Project counts by status"` on the stats container.
4. **Phase 3** — Orchestrator validation (section 4), then the learner committed and pushed.

## 3. Deliverables

| File | Purpose | Key facts |
| --- | --- | --- |
| `app/index.html` | Dashboard page | `<title>Project Pulse</title>`; `<html lang="en">`, charset and viewport meta; links `styles.css`; `<main class="dashboard">` with one `<h1>`; inline script fetches `project-data.json`, validates `response.ok` and the `projects` array, and renders one `<article class="project-card">` per project with an `<h2>` title, owner line, optional summary, and a `<dl>` showing **Status**, **Recent activity** (`recentActivity`), and **Priority** badges. Loading, empty, and error states use `role="status" aria-live="polite"`; the error message tells the user to use **Run Project Pulse Dashboard** because `file://` blocks `fetch`. |
| `app/styles.css` | Dashboard styling | Selectors `.dashboard` and `.project-card` (plus every class in plan §3a). Cards use `border-radius` and `box-shadow`, a priority left-border accent via `[data-priority]`, and a hover lift that is disabled under `prefers-reduced-motion`. `.project-grid` uses `repeat(auto-fill, minmax(min(280px, 100%), 1fr))`, collapses to one column at ≤600px, and never scrolls horizontally at 320px. All badge text/background pairs are ≥ 4.5:1 in light and dark modes. |
| `app/project-data.json` | Data | Strict JSON with a top-level `"projects"` array of 5 fictional projects. Each has `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`. Together they cover every status (`on-track`, `at-risk`, `blocked`, `done`) and every priority (`high`, `medium`, `low`). `recentActivity` always starts with an absolute `YYYY-MM-DD` date. |
| `.vscode/launch.json` | Runnable app | Strict JSON, no comments. One configuration named **Run Project Pulse Dashboard** (`type: node-terminal`) that runs `python3 -m http.server 5500` with `cwd` = `${workspaceFolder}/app` and a `serverReadyAction` that opens `http://localhost:%s/index.html` externally — so the browser lands on the dashboard, not a directory listing. |

## 4. Results of validation

All checks from plan §8 were run by the Orchestrator on 2026-12-20 against commit `2754b96`.

### Files and JSON strictness

| Check | Result |
| --- | --- |
| `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json` exist; no extra app files | ✅ |
| `python3 -m json.tool app/project-data.json` exits 0 | ✅ |
| `python3 -m json.tool .vscode/launch.json` exits 0 (strict parser rejects comments and trailing commas) | ✅ |
| Every project has non-empty `name`, `owner`, `status`, `recentActivity`, `priority`; only top-level key is `projects` | ✅ 5 projects |
| Data covers all four statuses and all three priorities | ✅ |

### Content checks (grader literals)

| File | Required literals | Result |
| --- | --- | --- |
| `app/index.html` | `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority` | ✅ all present |
| `app/styles.css` | `.dashboard`, `.project-card`, `border-radius`, `box-shadow` | ✅ all present |
| `app/project-data.json` | `projects`, `name`, `owner`, `status`, `recentActivity`, `priority` | ✅ all present |
| `.vscode/launch.json` | `Run Project Pulse Dashboard`, `index.html`, `"cwd": "${workspaceFolder}/app"`, `python3 -m http.server 5500`, `http://localhost:%s/index.html` | ✅ all present |

### Runtime

| Check | Result |
| --- | --- |
| **Run Project Pulse Dashboard** launched from Run and Debug starts `python3 -m http.server 5500` in a VS Code terminal | ✅ confirmed running during validation |
| `curl http://localhost:5500/index.html` / `styles.css` / `project-data.json` | ✅ `200` for all three |
| `GET /` returns the dashboard, not a "Directory listing for /" page | ✅ |
| `serverReadyAction.pattern` matches the real `Serving HTTP on … port 5500` banner | ✅ |
| Headless execution of the inline script against the real data (Node + minimal DOM shim) | ✅ 5 `.project-card` elements = `projects.length`; each card shows a status badge, recent activity text, and a priority badge; stats strip reads `2 On track, 1 At risk, 1 Blocked, 1 Done`; loading message hidden |
| Edge cases (Coder's harness): unknown/mixed-case tokens → `--unknown` modifier with raw text; missing fields → "Not set"; empty array → empty state; 404 / bad JSON / missing `projects` → styled error with launch guidance; HTML-like data rendered as text | ✅ |

### Responsive and accessibility (Designer review, from source)

| Check | Result |
| --- | --- |
| `lang="en"`, viewport meta, single `<h1>`, `<h2>` per card, `<main>` landmark | ✅ |
| Badges always carry text (never color alone); priority stripe reinforced by the priority badge | ✅ |
| Text/background contrast ≥ 4.5:1 (AA) in light and dark modes | ✅ (5.5:1 – 8.9:1) |
| Visible `:focus-visible` ring; `prefers-reduced-motion` disables transitions and hover lift | ✅ |
| 1 column ≤ 600px, 2–4 columns at 768–1440px, no horizontal scroll at 320px (`overflow-wrap: anywhere`, `minmax(min(280px, 100%), 1fr)`) | ✅ |
| Loading / empty / error states announced via `aria-live="polite"`; stats strip labelled as a group | ✅ |

### Scope

| Check | Result |
| --- | --- |
| Only the four deliverables plus `docs/` changed; `.vscode/tasks.json`, `.devcontainer/**`, `scripts/**`, `.github/**` untouched | ✅ |
| No agent ran git commands | ✅ |

## 5. How to run

1. In VS Code, open **Run and Debug** and choose **Run Project Pulse Dashboard** (defined in `.vscode/launch.json`).
2. A terminal starts `python3 -m http.server 5500` from the `app/` directory; when the server banner appears, VS Code
   opens `http://localhost:5500/index.html` in the browser.
3. In a Codespace, `localhost:5500` is auto-forwarded. If no tab opens, use the **Ports** panel and open the forwarded
   address for port 5500, appending `/index.html`.
4. Optional terminal check while it runs: `curl -s -o /dev/null -w "%{http_code}" http://localhost:5500/index.html` → `200`.

## 6. Known limitations and follow-ups

- **Port 5500 is fixed.** If a previous debug session is still alive, the new launch fails with "Address already in use".
  Stop the earlier terminal/session and relaunch.
- **`file://` is unsupported by design.** Browsers block `fetch` from `file://`, so opening `index.html` directly shows the
  styled error panel directing the user to the launch configuration.
- **Not in scope (plan §9):** sorting or filtering cards, real team data (fictional names used), and a build step. Cards
  render in JSON order. These can be added later without changing the data contract.
- **Do not use `scripts/validate-exercise.sh`** on this work; it validates the template and expects learner files to be
  untracked.

## 7. Final handoff checklist

- [x] Plan committed (`docs/project-pulse-plan.md`)
- [x] `app/index.html`, `app/styles.css`, `app/project-data.json` committed and validated
- [x] `.vscode/launch.json` with **Run Project Pulse Dashboard** committed and confirmed to open the dashboard
- [x] Phase 2 design/accessibility review completed; requested fix applied
- [x] Strict JSON, grader literals, runtime, and scope checks all pass
- [ ] Learner commits this handoff (`docs/final-handoff.md`) via Copilot CLI
