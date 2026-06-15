# plans/

Approved implementation plans. One file per initiative.

## Rule

A plan file is ONLY created after Ben explicitly approves it.
Trigger words: "approved", "go ahead", "ship it", "let's do it", "green light".

Drafts and ideas go in `backlog/` — not here.

## Template

Copy this when creating a new plan file:

```markdown
# Plan: [Initiative Name]

**Status:** In Progress | Complete | Blocked
**Approved:** YYYY-MM-DD
**Repo(s):** techpulse-frontend, techpulse-lambdas, etc.

## Goal
One sentence: what does done look like?

## Phases

- [ ] **Phase 1: [Name]**
  - [ ] Step 1.1 — [description]
  - [ ] Step 1.2 — [description]

- [ ] **Phase 2: [Name]**
  - [ ] Step 2.1 — [description]

## Definition of Done
- [ ] Criterion 1
- [ ] Criterion 2

## Notes
Blockers, decisions, context for future sessions.
```

## Claude rules for plans

1. Read the relevant plan at session start before writing any code
2. Pick up at the **first unchecked step** (`- [ ]`)
3. Check off steps as they complete (`- [x]`)
4. Update Notes with any blockers or decisions
5. Never create a v2 file — update in place

## Active Plans

| File | Initiative | Status |
|---|---|---|
| *(none yet)* | | |
