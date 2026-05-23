# Evaluations

Criteria for evaluating the quality of project-kickoff output.

## OVERVIEW.md quality

A good overview:

- [ ] Answers "what is this project?" in the first two sentences
- [ ] Includes concrete goals, not vague aspirations
- [ ] Names stakeholders with their roles
- [ ] States timelines or deadlines if they exist
- [ ] Contains enough detail for a cold-start agent to begin working
- [ ] Does not pad with generic boilerplate
- [ ] Uses tables for structured data where appropriate
- [ ] Reflects what was actually in the artifacts and interview, not hallucinated context

A poor overview:

- Restates the artifacts without synthesis
- Uses vague language ("making progress", "various stakeholders")
- Misses key facts that were available in the artifacts
- Includes information that belongs in AGENTS.md (operational rules)

## AGENTS.md quality

A good AGENTS.md:

- [ ] Contains the default operational rules (scope, temp/, log)
- [ ] References OVERVIEW.md without duplicating its content
- [ ] Adds project-specific rules only when the context warrants them
- [ ] Is under 200 lines
- [ ] Uses specific, verifiable language

A good CLAUDE.md:

- [ ] Is a single line pointing to AGENTS.md

A poor AGENTS.md:

- Copies stakeholder names, goals, or timelines from the overview
- Includes rules that don't prevent any real problem
- Is verbose or padded

## Interview quality

A good interview:

- [ ] Only asks questions the artifacts don't answer
- [ ] Asks 3–5 questions maximum
- [ ] Covers goals, stakeholders, timelines, and constraints
- [ ] Feels like a quick conversation, not a survey

## Scaffold quality

- [ ] All five outputs created (OVERVIEW.md, LOG.md, AGENTS.md, CLAUDE.md, temp/README.md)
- [ ] LOG.md has correct date and first entry
- [ ] temp/README.md explains the directory's purpose
- [ ] No files created outside the project directory

## Test scenarios

1. **Rich artifacts** — directory full of documents, screenshots, emails. The skill should extract most of the overview from scanning, with minimal interview.
2. **Empty directory** — nothing provided. The skill should rely entirely on the interview.
3. **Mixed signals** — artifacts that suggest conflicting information. The skill should surface the conflict in the overview rather than picking a side silently.
4. **Non-technical project** — design, marketing, or operational project with no code. The skill should adapt section choices accordingly.
