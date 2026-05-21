# Overview Examples

Use these examples to calibrate the tone, structure, and depth of OVERVIEW.md files. Adapt sections to fit the project — not every project needs every section, and some projects need sections not shown here.

## Required sections

Every OVERVIEW.md must include at minimum:

- **What** — one or two sentences describing the project scope
- **Status** — current state (just started, in progress, blocked, etc.)
- **Goals** — what success looks like
- **Stakeholders** — people involved and their roles
- **Key facts** — timelines, constraints, technical details, or anything an agent needs to work effectively

## Optional sections

Include these when relevant:

- **Key files** — index of important artifacts in the directory
- **Open questions** — unresolved decisions or unknowns
- **Design principles** — framing that guides future work
- **Phase breakdown** — if work is divided into phases
- **Technical details** — specs, schemas, event maps, architecture notes

---

## Example 1: Event planning project

```markdown
# Annual Customer Conference — Overview

## What
Plan and execute a two-day customer conference for 300 attendees. Covers venue logistics, speaker coordination, sponsor management, and post-event follow-up.

## Status
**Venue confirmed. Speaker lineup 80% finalized. Registration page not yet live — blocked on sponsor tier confirmation.**

## Goals
- 300 registered attendees (250 customers, 50 prospects)
- 8 breakout sessions covering product roadmap, best practices, and customer stories
- 3 sponsor tiers sold (Platinum, Gold, Silver) — 2 of 3 confirmed
- Post-event NPS score above 60

## Stakeholders

| Person | Role |
|--------|------|
| Event Director | Overall planning, budget, venue |
| Content Lead | Speaker recruitment, session abstracts, schedule |
| Marketing Lead | Registration page, email campaigns, social |
| Sponsor Manager | Sponsor sales, deliverables, on-site logistics |
| Operations Lead | AV, catering, signage, day-of coordination |

## Timeline
- June 1: Registration page live
- June 15: Early bird pricing ends
- July 1: Speaker lineup finalized, schedule published
- July 20: Sponsor deliverables due
- August 14–15: Conference dates

## Budget
- Venue + catering: $85K (contracted)
- AV + production: $22K (quoted, not signed)
- Speaker travel: $15K (estimated)
- Sponsor revenue target: $60K (currently $40K confirmed)

## Key Files
- `venue-contract.pdf` — signed venue agreement
- `speaker-tracker.md` — confirmed and pending speakers
- `sponsor-prospectus.pdf` — tier details and pricing
- `run-of-show.md` — draft schedule (not yet published)

## Open Questions
- Will the third sponsor tier sell before the registration page goes live?
- Do we need simultaneous translation for the international track?
- Is the AV vendor available for a site walk-through before July 1?
```

## Example 2: Brand refresh project

```markdown
# Brand Refresh — Overview

## What
Update the company's visual identity — logo, color palette, typography, and core brand guidelines — to reflect a shift from startup positioning to enterprise market presence. Does not include website redesign (separate project, dependent on this one).

## Status
**Discovery complete. Design agency presenting three directions next week.**

## Goals
- Modernize visual identity without losing existing brand recognition
- Establish a scalable design system that works across web, print, and product UI
- Deliver final brand guidelines document and asset kit by end of Q3
- Unblock the website redesign project (waiting on final color palette and type system)

## Stakeholders

| Person | Role |
|--------|------|
| VP Marketing | Final approval on brand direction |
| Creative Director | Day-to-day agency liaison, internal review |
| Design Agency | Logo concepts, type selection, guidelines document |
| Product Design Lead | Ensures brand system works in product UI |
| Legal | Trademark search on new logo candidates |

## Phase Breakdown

| Phase | Status |
|-------|--------|
| Discovery + audit | Complete |
| Concept directions (3) | Presenting June 5 |
| Refinement of selected direction | Not started |
| Guidelines document + asset kit | Not started |
| Internal rollout + training | Not started |

## Constraints
- Logo must work at 16px favicon size and on dark backgrounds
- Color palette must meet WCAG AA contrast ratios
- Typography must include a free/open-source option for external partners who can't license commercial fonts
- Existing brand equity in the wordmark is strong — evolution preferred over revolution

## Key Files
- `brand-audit.pdf` — agency's audit of current identity
- `competitor-landscape.md` — visual positioning of 8 competitors
- `mood-boards/` — three concept directions (shared after June 5 presentation)

## Open Questions
- How aggressively should the logo change? Evolution vs. clean break.
- Does the product UI adopt the new system immediately or phase in over two releases?
```

## Example 3: Software development project

```markdown
# API Migration — Overview

## What
Migrate the internal REST API from v2 to v3, introducing breaking changes to the authentication flow and response envelope format.

## Status
**In progress — core endpoints migrated, auth flow under review.**

## Goals
- Standardize all endpoints on the v3 response envelope
- Replace API key auth with OAuth 2.0 client credentials
- Maintain backward compatibility shim for 90 days post-launch
- Zero downtime migration for production consumers

## Stakeholders

| Person | Role |
|--------|------|
| Tech Lead | Architecture decisions, code review |
| Backend Dev | Endpoint migration |
| DevOps | Deployment, monitoring |
| Partner Team | Primary API consumer, needs migration guide |

## Timeline
- May 15: Auth flow finalized
- May 30: All endpoints migrated
- June 7: Partner team testing window opens
- July 1: v2 deprecation notice sent
- October 1: v2 sunset

## Key Facts
- 47 endpoints total, 31 migrated so far
- Partner team consumes 12 endpoints — these are priority
- Rate limiting changes from 100/min to 500/min in v3
- OpenAPI spec is the contract — generate docs from it, not the other way around

## Key Files
- `openapi-v3.yaml` — source of truth for the API contract
- `migration-tracker.md` — endpoint-by-endpoint status
- `auth-flow-diagram.png` — OAuth 2.0 sequence diagram
```

## Tone and style notes

- Use plain language over jargon
- Be specific — "Phase 1 complete, Phase 2 blocked on vendor" beats "making progress"
- Include concrete details (IDs, dates, counts, names) — vague overviews are useless for re-orientation
- Tables work well for structured data (stakeholders, events, timelines)
- The overview should be readable by someone with zero prior context
