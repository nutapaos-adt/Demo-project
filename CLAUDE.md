# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repository currently contains **no application code** — only a documentation vault (Obsidian) for planning a project called "my-coffee-store". There is no package.json, build system, linter, or test suite yet. Do not assume a tech stack; none has been chosen or documented so far. When the user asks to scaffold the actual application, check the docs under `docs/02-design/02-technical/` first for any technical decisions that may have been recorded since this file was written.

## Documentation structure

The `docs/` folder is an Obsidian vault (see `.obsidian/`) organized as a numbered pipeline that mirrors the project lifecycle. All content is written in Thai. Each folder has an `index.md` explaining its purpose and linking (via `[[wikilink]]` syntax) to upstream/downstream folders:

- `docs/01-requirements/` — requirements, flowing from spec → plan → task
  - `01-spec/` — source-of-truth feature requirements, user stories, business rules, scope
  - `02-plan/` — roadmap, phases/milestones, priorities derived from spec
  - `03-task/` — concrete task breakdown derived from the plan
- `docs/02-design/` — design, derived from requirements
  - `01-prototypes/` — UI/UX wireframes, mockups, user flows
  - `02-technical/` — architecture, database schema, API design, technology choices
- `docs/03-testing/` — testing, derived from design
  - `01-test-plan/` — test cases/scenarios written before testing
  - `02-test-result/` — actual pass/fail results and bugs found
- `docs/04-retrospectives/` — lessons learned per phase/sprint, informed by test results and the log
- `docs/05-log/` — chronological changelog and decision log
- `docs/00-archived/` — superseded documents; **never delete docs from the vault, move them here instead** to preserve decision history

When adding or editing documentation, follow the existing flow direction (spec → plan → task → design → testing → retrospectives) and update the relevant `index.md` links rather than creating disconnected files. Keep new docs in Thai to match the existing vault.
