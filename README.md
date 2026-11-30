# AI Workflow Kit

A governed AI development workflow for Claude Code. It is installed into a project and kept in sync from tagged releases.

> **Status:** the source repository is private. This page describes the design and the results. A walkthrough of the code is available on request.

AI coding agents are fast, but left alone they drift: they edit files nobody asked them to touch, mark their own work as done, merge without checks and repeat yesterday's mistakes. The kit turns an agent session into an engineering process with the guarantees a good team has.

## Principles

- **Every change starts from a plan.** A plan has a written goal, tagged success criteria (`[auto]` for machine checks, `[human]` for what only a person can judge) and a read-write scope.
- **Guards enforce the plan in code, not in a prompt.** Hooks block an edit outside the plan's scope, a write on `main`, a write to secrets and an unapproved merge, so the model cannot talk its way around them.
- **Nothing is "done" until it is proven.** Automatic checks need exact command output. Everything else is handed to a person as short, numbered click-and-see validation cards, with the servers already running.
- **The project remembers.** Architecture invariants, decisions, gotchas and lessons live in the repository (the "project brain") and are read before the next plan is written.

## What is in it

| Part | What it does |
|---|---|
| **Plan Contracts** | `/plan` writes a plan from a fixed template and runs an Architect and Product Manager review before saving it. |
| **Planner and Worker slots** | One folder plans. Numbered git worktrees build plans in parallel, each with its own ports, database and dev servers. |
| **Orchestrator** | Builds a set of plans unattended, in dependency order, into one run branch: builder, gate, reviewer, merge. It has fix rounds, parking of blocked plans, an advisor that decides low-risk questions by itself, and a run report. |
| **`/ship` pipeline** | Build, lint and test gate, then a review by three finders and a verifier, then commit approval, push, pull request and a merge gate. |
| **Guards and hooks** | Scope guard, branch guard, secret scan before commit, and a leak check that stops project names and paths from entering the shared kit. |
| **Project brain** | Invariants with a gate, decision records, gotchas, patterns and per-role lessons, captured after each job. |
| **Local CI** | When hosted CI minutes run out, the same checks run on the developer's machine and post a commit status. |
| **Stack packs** | Angular, React with Vite, and Node with Express. Only the pack that fits the stack is installed. |
| **Mods** | Optional Claude Code plugins served from the repository. |

## How it works

```mermaid
flowchart LR
  H([Human]) -->|idea| P["/plan<br/>Architect + PM review"]
  P -->|plans/NNN.plan.md| W["Worker slot<br/>or orchestrator run"]
  W -->|gate, review| S["/ship<br/>build, lint, test, checkers"]
  S -->|validation cards| H
  H -->|merge| M[(main)]
  M -->|lessons, decisions| B[project brain]
  B -.->|read before the next plan| P
```

The kit is plain files: Markdown instructions for the agent (commands, skills, agents, standards), Node scripts for everything that must be exact (guards, gates, scope checks, the orchestrator), and CI workflows. An installer renders them into a project from its configuration, and a sync tool brings later releases in with a three-way merge that never overwrites a file the project changed.

## By the numbers

- Current release: **v3.11.0**, with versioned releases and a changelog that states what a project must do when upgrading.
- **11** specialised agents, **27** slash commands and **10** skills.
- The kit is developed with itself: its own work is tracked as Plan Contracts, with more than a hundred of them in its history.
- Each release is checked by 11 commands (build, lint, tests, drift check, leak check, secret scan) and by an end-to-end orchestrator validation, which passed 5 of 5 cases on the latest release.
- Installs on Windows, macOS and Linux.

## Built with

Node.js scripts, Markdown-based agent instructions, Claude Code hooks, git worktrees and GitHub Actions.

## Author

Dan Weibren. [LinkedIn](https://www.linkedin.com/in/dan-weibren-2bb987239/) · [GitHub](https://github.com/WDD-CODER)
