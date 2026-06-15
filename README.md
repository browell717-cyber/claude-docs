# claude-docs

Shared knowledge base for all Ben Rowell projects. Cross-session, cross-repo, GitHub-accessible.

## Structure

```
claude-docs/
├── CLAUDE.md          ← Claude reads this first every session
├── architecture/      ← Validated patterns (write after production use)
├── plans/             ← Approved plans only (Ben must approve before creating)
└── backlog/           ← Deferred work, debt, ideas (free-form, any time)
```

## Projects using this repo

| Repo | How referenced |
|---|---|
| techpulse-frontend | submodule or direct clone |
| techpulse-lambdas | submodule or direct clone |
| techpulse-infra | submodule or direct clone |
| VOLT | submodule or direct clone |
| etsy-ai | submodule or direct clone |

## Quick start (add to an existing repo)

```bash
git submodule add https://github.com/browell717-cyber/claude-docs docs/shared
```

Then add to your repo's `CLAUDE.md`:
```
## Shared Docs
Read docs/shared/CLAUDE.md at session start.
```

## Updating

```bash
cd claude-docs
git add .
git commit -m "docs: <what changed>"
git push origin main
```

To pull latest in a project using submodule:
```bash
git submodule update --remote
```
