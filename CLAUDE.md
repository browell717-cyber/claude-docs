# Claude Efficiency System — docs/

This repo is Claude's long-term memory across all projects.
Read this file at the start of every session. It takes 10 seconds. It saves hours.

---

## What this repo is

A shared knowledge base that travels across the polyrepo:
- `techpulse-frontend`, `techpulse-lambdas`, `techpulse-infra`
- `VOLT`, `etsy-ai`, and any future project

Every approved pattern, approved plan, and deferred backlog item lives here.
GitHub URL: https://github.com/browell717-cyber/claude-docs

---

## Session Start Protocol (mandatory)

Before touching any code, run this mental checklist:

1. **`architecture/`** — Is there a pattern file for what I'm about to build? If yes, follow it.
2. **`plans/`** — Is there an approved plan for this initiative? If yes, read it and pick up at first unchecked step.
3. **`backlog/`** — Is the work I'm doing related to a known debt or deferred item? If yes, cross it off when done.

Do NOT propose architecture that contradicts an existing pattern file.
Do NOT start a plan file until Ben explicitly says "approved", "go ahead", or "ship it."

---

## Folder Rules

### architecture/
> A pattern is real when it has been used successfully in 2+ places OR is the established approach for this codebase.

**When to write:** After a design is validated in production — not during exploration.

**File name:** `kebab-case-description.md` (e.g., `lambda-error-handling.md`)

**Required sections:**
```
## Problem
## Solution
## When to use
## When NOT to use
## Example
## Last updated
```

**Claude rule:** Check this folder before proposing any architecture.
If a matching pattern exists → follow it. If none exists → implement, then ask Ben if it should be documented.

---

### plans/
> A plan only lands here after Ben explicitly approves it.

**When to write:** Ben says "approved", "go ahead", "ship it", or similar.

**File name:** `plan-{initiative}.md` (e.g., `plan-stripe-integration.md`)

**Required sections:**
```
## Goal
## Phases
  - [ ] Phase 1: ...
    - [ ] Step 1.1
    - [ ] Step 1.2
  - [ ] Phase 2: ...
## Definition of Done
## Notes
```

**Claude rules:**
- Update in-place. Never create a v2 file.
- Check off steps as they complete: `- [x]`
- At session start for approved work: read the plan, pick up at first unchecked `- [ ]` step.
- Surface blockers in Notes, not in a new file.

---

### backlog/
> Free-form deferred work. Low ceremony.

**When to write:** Any time — during sessions, when bugs are noticed, when ideas come up.

**File name:** `{area}.md` (e.g., `notifications.md`, `tech-debt.md`, `volt-agents.md`)

**Tagging:**
- `[P1]` — critical, must fix soon
- `[P2]` — important, next sprint
- `[P3]` — nice-to-have
- `[DEBT]` — tech debt
- `[IDEA]` — unvalidated, explore later

**Claude rule:** When completing work that touches a backlog item, mark it done with `~~strikethrough~~` or delete the line.

---

## How to reference this repo from a project

Add to any project's `CLAUDE.md`:
```
## Shared Docs
claude-docs repo: https://github.com/browell717-cyber/claude-docs
Read CLAUDE.md there at session start. Check architecture/ before designing. Check plans/ before implementing.
```

Or clone as a submodule:
```bash
git submodule add https://github.com/browell717-cyber/claude-docs docs/shared
```

---

## Maintaining this repo

- Push after every session where a new pattern, plan, or backlog item is added
- Keep files focused — one pattern per file, one plan per initiative, one area per backlog file
- This repo is the source of truth. Individual repo `docs/` folders are mirrors or submodules, not originals.
