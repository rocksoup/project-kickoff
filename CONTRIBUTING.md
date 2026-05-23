# Contributing to project-kickoff

This repository is a shared resource for bootstrapping project working directories with consistent structure. Contributions should keep the skill generic, agent-agnostic, and broadly useful.

## Principles

- **Keep the installed skill agent-agnostic.** Instructions should work with any capable AI coding agent, not just one platform.
- **Preserve the file structure convention** (OVERVIEW.md, LOG.md, AGENTS.md, CLAUDE.md, temp/) unless there is a strong reason to change it.
- **Maintain separation of concerns.** OVERVIEW.md holds project knowledge. AGENTS.md holds operational rules. CLAUDE.md is a pointer to AGENTS.md. Don't blur the boundary.
- **Prefer generic patterns over project-specific special cases.** The skill should work for a marketing project, a software build, a design initiative, or a research effort.

## Where to make changes

| What | Where |
|------|-------|
| Core workflow and skill logic | `project-kickoff/SKILL.md` |
| Example overviews, templates, guidance | `project-kickoff/references/` |
| OpenAI/Codex agent config | `project-kickoff/agents/openai.yaml` |
| Evaluation criteria and test prompts | `evals/` |
| Repo docs, install instructions | `README.md` |

## Adding examples

New examples in `references/overview-examples.md` should:

- Cover a different project type than existing examples
- Use realistic but anonymized content (no real names, companies, or internal details)
- Demonstrate the required sections (What, Status, Goals, Stakeholders, Key facts)
- Show how optional sections flex for different project types

## Adding AGENTS.md rules

New rule examples in `references/claude-md-template.md` should:

- Address a real pattern that causes agent misbehavior
- Be specific and verifiable — vague rules get ignored
- Not duplicate what belongs in OVERVIEW.md

## Quality bar

Each change should improve the skill's ability to:

- Produce useful OVERVIEW.md files from varied artifact types
- Ask the right interview questions (targeted, not redundant with artifacts)
- Generate AGENTS.md rules that agents actually follow
- Work across different project types (technical, creative, operational)
