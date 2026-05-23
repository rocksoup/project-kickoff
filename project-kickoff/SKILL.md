---
name: project-kickoff
description: Scaffold a new project working directory with OVERVIEW.md, LOG.md, CLAUDE.md, and temp/. Use when starting a new project, spinning up a working directory, or kicking off a new initiative.
when_to_use: User says "kick off this project", "set up this project", "scaffold this directory", "spin up a working directory", or has created a new directory and dropped artifacts into it.
disable-model-invocation: true
argument-hint: "[optional project name]"
---

# Project Kickoff

Bootstrap a new project working directory with a consistent structure that supports AI-agent workflows and human re-orientation.

## What you create

| File | Purpose |
|------|---------|
| `OVERVIEW.md` | Single source of truth — goals, stakeholders, timelines, key facts |
| `LOG.md` | Chronological activity journal, append-only |
| `AGENTS.md` | Operational rules and boundaries for agents working in this directory |
| `CLAUDE.md` | Thin pointer to `AGENTS.md` — keeps setup agent-agnostic |
| `temp/README.md` | Scratch directory with a README explaining its purpose |

## Workflow

### Step 1 — Scan the directory

Read every file in the current directory. This includes documents, screenshots, emails, PDFs, spreadsheets, and any other artifacts the user has dropped in. Build a mental model of what this project is about from the available evidence.

If the directory is empty, note that and rely entirely on the interview.

### Step 2 — Interview the user

Ask a short series of focused questions to fill gaps that the artifacts don't answer. Typical gaps include:

- What is the goal of this project?
- Who are the key stakeholders and what are their roles?
- What are the timelines or deadlines?
- Are there any constraints, risks, or open questions?
- Is there anything else an agent picking this up cold should know?

Do NOT ask questions that the artifacts already answer. Tailor the interview to what is missing. Keep it to 3–5 questions maximum — this should feel like a quick conversation, not a survey.

### Step 3 — Write OVERVIEW.md

Write a comprehensive overview document using the template in [overview-examples.md](references/overview-examples.md). This file must contain everything a person or agent needs to **understand** the project. It is the single source of truth.

After writing it, read the file back to the user and ask for confirmation or corrections. Revise until approved.

### Step 4 — Write LOG.md

Create the activity log with today's date and a first entry:

```
# [Project Name] — Log

## [Today's Date]
- Project kickoff — overview document created
```

### Step 5 — Write AGENTS.md and CLAUDE.md

Write `AGENTS.md` using the template in [claude-md-template.md](references/claude-md-template.md). This is the canonical operational rules file — it tells agents **how to behave** while working in this directory. It references OVERVIEW.md but never duplicates its content.

If the project context suggests any project-specific rules beyond the defaults (e.g., "all deliverables must be .docx format", "never push to production"), add them to AGENTS.md.

Then write a minimal `CLAUDE.md` that simply points to AGENTS.md:

```markdown
See `AGENTS.md` for project instructions.
```

This keeps the operational rules agent-agnostic — Cursor, Copilot, and other tools can read AGENTS.md directly, and Claude picks it up via its own config file.

### Step 6 — Create temp/

Create `temp/README.md` with a short explanation that this directory is for scratch files, intermediate output, and temporary work products. It should not be committed to version control.

### Step 7 — Confirm

Summarize what was created and confirm the user is satisfied with the setup.

## Separation of concerns

**OVERVIEW.md** holds all project knowledge — goals, status, stakeholders, timelines, specs, key files, decisions. Think: "everything needed to **understand** this project."

**AGENTS.md** holds all operational rules — scope boundaries, file conventions, workflow rules, behavioral guardrails. Think: "everything needed to **behave correctly** while working on this project." This file is agent-agnostic and readable by any tool.

**CLAUDE.md** is a thin pointer to AGENTS.md. It exists so Claude Code picks up the rules via its native config file, but it contains no content of its own.

AGENTS.md references OVERVIEW.md but never duplicates it. If you need to know *what*, read the overview. If you need to know *how to act*, read AGENTS.md.
