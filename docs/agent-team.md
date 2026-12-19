# Agent team

This document summarizes the custom agent team used to build Mona's Project Pulse dashboard. All agent definitions live in the repository agent folder, `.github/agents/`, and the work is orchestrated with **GitHub Copilot CLI running in a GitHub Codespace**.

## Team overview

| Agent | Target model | Responsibility | Definition file |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the request into tasks, delegates to the Planner, Coder, and Designer, assigns explicit file scopes, runs phases in parallel or sequence, and reports results. Does not implement code itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the codebase and documentation, then produces an ordered implementation plan with file assignments, dependencies, parallel vs. sequential work, edge cases, and validation expectations. Does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Writes code, fixes bugs, and implements logic within the assigned file scope. Creates runnable-app support files such as `.vscode/launch.json` for Project Pulse when assigned. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, information architecture, interaction flow, and visual design. Delivers a polished, responsive Project Pulse dashboard with project cards, status badges, and deterministic CSS hooks such as `.dashboard` and `.project-card`. | `.github/agents/designer.agent.md` |

## How the team works together

1. The **Orchestrator** asks the **Planner** for an implementation plan.
1. The Orchestrator splits the plan into phases based on file ownership and dependencies.
1. The **Coder** and **Designer** run in parallel when their file scopes do not overlap, and sequentially when work depends on earlier output.
1. The Orchestrator verifies the integrated result and reports the outcome.

## Shared rules

- Every specialist stays within the files assigned by the Orchestrator.
- No agent stages, commits, or pushes changes. All git operations are controlled by the learner through Copilot CLI prompts.

## Orchestration environment

The team is orchestrated using **GitHub Copilot CLI inside a GitHub Codespace**. The Orchestrator agent is invoked from the CLI and delegates to the specialist agents defined in `.github/agents/`.
