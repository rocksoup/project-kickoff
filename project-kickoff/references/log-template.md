# LOG.md Template

The activity log is a chronological, append-only journal. Each entry is date-stamped with bullet points covering what happened.

## Template

```markdown
# [Project Name] — Log

## [Date]
- Project kickoff — overview document created
```

## Conventions

- Entries are in reverse chronological order (newest first) or chronological order (oldest first) — either is fine, but be consistent within a project.
- Each date gets an `## [Date]` heading (e.g., `## May 21, 2026`).
- Bullet points under each date describe what happened: actions taken, decisions made, artifacts produced, blockers encountered.
- Keep entries factual and concise — this is a log, not a narrative.
- End with a "Next steps" section when useful, updated as work progresses.

## Example

```markdown
# CAPI — Log

## Apr 2, 2026
- LinkedIn CAPI session call (28 min) — transcript saved
- GTM remediation plan drafted

## Apr 20–21, 2026
- Full implementation completed across all 12 phases
- Web container: added variables, created tags, added trigger
- Server container: installed template, created tag with conversion rule
- End-to-end verified in GTM Preview Mode
- Both containers published

## Apr 22, 2026
- First signal health check: 2 events received, status Active
- Stakeholder confirmed scope expansion to 6 total events

---
*Next steps:*
- Draft Phase 2 implementation guide
- Create LinkedIn conversion rules for remaining events
```
