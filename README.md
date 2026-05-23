# project-kickoff

A reusable skill for AI coding agents that bootstraps new project working directories with a consistent structure.

When you start a new project or initiative, you often have a pile of scattered artifacts — emails, screenshots, documents, notes — and need to get organized fast. `project-kickoff` scans what you have, asks a few targeted questions, and creates a standardized set of files that any agent or human can use to understand the project and work effectively within it.

## What it creates

| File | Purpose |
|------|---------|
| `OVERVIEW.md` | Single source of truth — goals, stakeholders, timelines, key facts |
| `LOG.md` | Chronological activity journal, append-only |
| `AGENTS.md` | Operational rules and boundaries for agents working in this directory |
| `CLAUDE.md` | Thin pointer to `AGENTS.md` — gives Claude Code a native entry point |
| `temp/README.md` | Scratch directory for intermediate work products |

## How it works

1. **Scan** — reads everything in the current directory (documents, screenshots, PDFs, emails, whatever you've dropped in)
2. **Interview** — asks 3–5 targeted questions to fill gaps the artifacts don't cover
3. **Write** — generates OVERVIEW.md and reads it back for your approval
4. **Scaffold** — creates LOG.md, AGENTS.md, CLAUDE.md, and temp/ with sensible defaults

The key design principle: **OVERVIEW.md holds what the project is. AGENTS.md holds how to work on it.** They reference each other but never duplicate content. CLAUDE.md is a one-liner that points to AGENTS.md, keeping the operational rules agent-agnostic.

## Pairs with project-briefing

This skill is the **start** of a project. [project-briefing](https://github.com/rocksoup/project-briefing) is the **return** — use it to get back up to speed after time away. Together they form a complete lifecycle: kick off with structure, re-orient with a briefing.

## Install

Copy the inner `project-kickoff/` directory (not the repo root) into your agent's skill directory.

**Claude Code:**
```bash
cp -R project-kickoff/project-kickoff ~/.claude/skills/project-kickoff
```

**Codex / OpenAI:**
```bash
cp -R project-kickoff/project-kickoff ~/.codex/skills/project-kickoff
```

**Project-local (shared with team via version control):**
```bash
cp -R project-kickoff/project-kickoff .claude/skills/project-kickoff
```

Only copy the nested `project-kickoff/` directory — the repo root contains documentation, contribution guidelines, and evaluation materials that are not part of the installable skill.

## Usage

1. Create a new project directory and `cd` into it
2. Optionally drop in any artifacts you already have (documents, screenshots, emails, etc.)
3. Invoke the skill:

```
/project-kickoff
```

Or in natural language:

```
Kick off this project
Set up this working directory
Scaffold this project
```

The skill will scan your artifacts, ask a few questions, and generate the project files.

## Repository structure

```
project-kickoff/
├── README.md                          # This file
├── CONTRIBUTING.md                    # Contribution guidelines
├── evals/
│   └── README.md                      # Evaluation criteria
└── project-kickoff/                   # Installable skill
    ├── SKILL.md                       # Skill definition
    ├── agents/
    │   └── openai.yaml                # OpenAI/Codex agent config
    └── references/
        ├── overview-examples.md       # Example OVERVIEW.md files
        ├── claude-md-template.md      # AGENTS.md template and guidance
        └── log-template.md            # LOG.md template and conventions
```

## Design principles

- **Agent-agnostic** — works with any capable AI coding agent, not locked to a single platform
- **Consistent structure** — every project gets the same foundation, reducing startup friction
- **Separation of concerns** — project knowledge (OVERVIEW.md) and operational rules (AGENTS.md) live in separate files with clear boundaries
- **Scan-first** — the skill works with whatever you've already collected, not a blank slate
- **Concise by default** — generated files are practical and focused, not padded with boilerplate

## License

MIT
