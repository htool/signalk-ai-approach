# Authority

Purpose: which guidance wins when documents disagree, and what is settled versus proposed.

**In scope:** The authority ladder from Signal K specification through this approach to a single repo’s kit. Conflict resolution. Not the full text of any layer — each layer keeps its own page.

## Ladder (highest first)

| Layer | Where | Force |
|---|---|---|
| 1. Specification and published APIs | Signal K schema, documented server/API contracts | **Must follow.** |
| 2. Settled decisions → rules | [Decisions](./decisions.md), [Rules](./rules.md) | **Must follow.** Each rule cites an ADR. |
| 3. Open RFCs | [RFCs](./rfcs.md) and the GitHub issue | **Not a rule.** Do not treat as decided. |
| 4. This approach | Strategy, [ways of working](./ways-of-working.md), [principles](./principles.md), [goal tracking](./goal-tracking.md), … | **Community practice.** Draft and `[VERIFY — fill in]` are not settled. Nothing here overrides layers 1–2. |
| 5. Repo kit | That repo’s `AGENTS.md`, README scope, ADRs, known-gaps, skills | **Project-specific.** Cannot override layers 1–2. Cannot invent a shared contract that belongs in an RFC. |

## Conflicts

- Higher layer wins.
- A plugin or webapp ADR that contradicts a rule or the specification is wrong; fix the ADR or raise an RFC / ask — do not “local override.”
- An open RFC and a local workaround: follow [Server vs plugin](./server-boundary.md); do not pretend the RFC row is the spec.
- This approach vs a filled `AGENTS.md`: for how to behave as a contributor, prefer this approach; for facts about *this* codebase, prefer the kit (after the human confirmed it).
- Still unclear → [Where to raise a question](./ways-of-working.md#where-to-raise-a-question). Do not invent the answer.

## What to load

Load only the layers the task needs — see [What to load for this task](./workflow.md#what-to-load-for-this-task). Authority still applies to anything you *do* load.
