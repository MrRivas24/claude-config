# claude-config

A Claude Code project template that encodes a personal software engineering
methodology: Claude acts as Principal Software Architect and Technical Lead,
coordinates specialized agents, and follows agreed quality, autonomy and
communication rules.

The full methodology (in Spanish) lives in
[SOFTWARE_ENGINEERING_PHILOSOPHY.md](SOFTWARE_ENGINEERING_PHILOSOPHY.md).
It is the source of truth; everything else implements it.

## How to start a new project

1. On GitHub, click **Use this template** → **Create a new repository**.
2. Open the new repository in Claude Code (desktop, CLI or claude.ai/code).
3. Type `/project-definition` and describe your idea.

Claude will interview you, write the definition document, propose 2–3 stack
and architecture alternatives, define the MVP and plan the work. No code is
written until you approve the plan.

## What's inside

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Operating rules loaded in every session: role, priorities, autonomy levels, Definition of Done, summary format |
| `SOFTWARE_ENGINEERING_PHILOSOPHY.md` | Full methodology agreed in the onboarding interview |
| `.claude/agents/` | Seven specialists: `frontend`, `backend`, `database`, `devops`, `qa`, and the read-only `security-reviewer` and `code-reviewer` |
| `.claude/skills/` | Repeatable procedures: `/project-definition`, `/feature-close`, `/adr`, `/bug-fix`, `/scope-change` |
| `.claude/rules/` | Detailed standards: `git` and `security` (always loaded), `code-standards` (source files), `testing` (test files) |
| `.claude/hooks/` | Safety hooks run by Claude Code itself, plus their tests |
| `.claude/settings.json` | Hook registration and permissions (secret files cannot be read) |
| `knowledge/architecture-decisions/` | Architecture Decision Records (ADRs) |
| `knowledge/lessons-learned/` | Reusable lessons, mostly from bugs |

## Safety hooks

| Hook | Blocks | Asks for approval |
|---|---|---|
| `guard-bash.mjs` | Mass deletion (`rm -rf /`, `~`, `*`, `.`), force-push or `reset --hard` on `main`/`master`, reading `.env` and key files from the shell | Production deploys (Vercel, Netlify, Railway, Fly, Firebase, Wrangler, Heroku, Supabase, Terraform, kubectl) and destructive database operations (`DROP`, `TRUNCATE`, `DELETE` without `WHERE`, database resets) |
| `protect-secrets.mjs` | Writing to `.env*` and key files (`.env.example`, `.env.sample`, `.env.template` are allowed) | — |
| `format-file.mjs` | Nothing; formats edited files with the project's own formatter (Prettier, Ruff, Black) when one is installed | — |

Run the hook tests:

```bash
node --test .claude/hooks/tests/hooks.test.mjs
```

Hooks are a safety net, not a guarantee: pattern matching cannot catch every
possible dangerous command. The autonomy rules in `CLAUDE.md` still apply.

## Updating the methodology

Improve the methodology here, in `claude-config`. Projects created from the
template do not update automatically: copy the changed files into each
existing project when you want them there.

When a decision in the methodology changes, update
`SOFTWARE_ENGINEERING_PHILOSOPHY.md` first, then the files that implement it.

## Requirements

- [Claude Code](https://code.claude.com/docs).
- Node.js (already required by Claude Code; the hooks use it).
- Optional: Notion connected to Claude, for definition documents, roadmap and
  tasks. Without it, Claude falls back to `docs/` in the repository.
