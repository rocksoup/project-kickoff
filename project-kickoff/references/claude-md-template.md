# AGENTS.md Template

Use this as the base template for every project's AGENTS.md file. Include the default operational rules, then add project-specific rules if the context warrants them.

## Default template

```markdown
# Agent Instructions

## Project Context
Read `OVERVIEW.md` for full project background, goals, stakeholders, and key facts.
Read `LOG.md` for chronological activity history.

## Operational Rules

### Scope
- All work stays inside this directory. Do not create, modify, or reference files outside this project directory.
- Use `temp/` for scratch files, intermediate output, drafts, and temporary work products.
- Do not commit the contents of `temp/` unless explicitly asked.

### Activity Log
- Append progress to `LOG.md` with a date-stamped entry when completing meaningful work.
- Log entries should note what was done, what was decided, and what was produced.
- **Proactive logging:** Update LOG.md frequently throughout the session — after completing each distinct step, decision, or deliverable. Do not wait until the end of the session or for a prompt. Sessions can end unexpectedly (token limits, disconnects, timeouts), and the log is the primary recovery mechanism. If the session stops mid-task, the log should reflect everything completed up to that point.

### Working Style
- Read OVERVIEW.md before starting any task if you haven't already in this session.
- Ask before taking actions that are difficult to reverse.
- Create follow-up notes for out-of-scope discoveries instead of silently expanding scope.
```

## CLAUDE.md template

After writing AGENTS.md, always create a minimal CLAUDE.md that simply points to it:

```markdown
See `AGENTS.md` for project instructions.
```

This keeps operational rules in a neutral, agent-agnostic file while still giving Claude Code a native entry point.

## When to add project-specific rules

Add rules beyond the defaults when the project context suggests them. Examples:

**Output format constraints:**
```markdown
### Deliverables
- All client-facing deliverables must be exported as .docx format.
- Use the template in `templates/client-doc.docx` as a starting point.
```

**Access or environment boundaries:**
```markdown
### Environment
- Do not access production systems directly.
- All testing happens in the staging environment.
- WebFetch is permitted for `docs.example.com` only.
```

**Collaboration rules:**
```markdown
### Stakeholder Communication
- Do not draft external communications without user review.
- Flag any decisions that affect timeline or budget for user approval.
```

**Technical constraints:**
```markdown
### Technical
- This project uses GTM server-side containers — do not modify client-side tags without confirming the change won't break server-side event flow.
- All API calls must use the v3 endpoint format documented in `openapi-v3.yaml`.
```

## Rules for writing AGENTS.md

1. **Never duplicate OVERVIEW.md content.** Point to it, don't copy from it.
2. **Keep it under 200 lines.** This is loaded into every session — concise rules get followed, verbose ones get ignored.
3. **Be specific and verifiable.** "Use `temp/` for scratch files" beats "keep things organized."
4. **Only add rules that matter.** Every rule is a tax on attention. If it doesn't prevent a real problem, leave it out.
