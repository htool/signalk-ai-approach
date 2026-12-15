# Goal tracking

Purpose: how the five strategic goals are tracked as GitHub issues, so subgoals can be ranked and the whole set stays visible.

**In scope:** Evergreen parent issues, closable subgoal issues, labels, the Project used for priority and overview, and communication pointers. Strategy text stays in [strategy](./strategy.md).

## Model

- **One evergreen parent issue per strategic goal.** Index only: intent, link to the strategy section, **Success looks like**, communication pointer, and the child subgoals. Do not close it when a wave of work finishes.
- **Subgoals are child issues.** Finite done-when. The goal owner opens and closes them. Implementation PRs and other issues link to the subgoal, not to the parent, unless the work truly spans the whole goal.
- **`goal:*` labels** mark parents, subgoals, and PRs. Do not invent a label per subgoal.
- **Priority lives on the Project**, on subgoal issues only. Parents stay unranked index rows.
- **Discord (or similar) is a pointer**, not the record. Decisions and status stay on GitHub.

## Setup

What must exist before this works. Fill `[VERIFY — fill in]` items; do not invent channel names or people.

### Labels (on every repo that adopts the PR template)

- [ ] `goal:stable-core`
- [ ] `goal:trust`
- [ ] `goal:every-boater`
- [ ] `goal:developer-community`
- [ ] `goal:boater-community`
- [ ] `type:goal-index` — only on the five evergreen parents (so Project views can hide them)

### Evergreen parent issues (×5)

Host where the community expects strategy tracking **`[VERIFY — fill in: org/repo, e.g. SignalK/signalk-server or an org project home]`**.

For each strategic goal, one open issue that:

- [ ] Uses title form `Goal N — …` matching [strategy](./strategy.md#how-well-get-there-five-strategic-goals)
- [ ] Carries the matching `goal:*` label and `type:goal-index`
- [ ] Links to that goal’s section in [strategy](./strategy.md)
- [ ] Copies **Success looks like** from the strategy (update parent when strategy changes)
- [ ] Names a goal owner (assignee or team) who creates and closes subgoals
- [ ] Has a **Talk here** pointer: Discord channel or forum tag **`[VERIFY — fill in per goal, or one shared contributor channel]`**, plus a line that GitHub remains the durable record
- [ ] Is pinned or otherwise easy to find; never closed as “done”

### Subgoals

- [ ] First wave of child issues under each parent, each with a done-when
- [ ] Same `goal:*` as the parent; **not** `type:goal-index`
- [ ] Linked as GitHub sub-issues of that parent

### Project (overview and ranking)

Prefer an **org-level** Project so issues from core, plugins, and this approach repo can share one board. **`[VERIFY — fill in: Project name / URL]`**.

- [ ] Custom field **Priority** (e.g. P0–P3, or a stack-rank number) — used on subgoals only
- [ ] Custom field or filter for **Goal** (`goal:*` or single-select matching the five)
- [ ] Saved view: all open subgoals, grouped by goal, sorted by Priority (hide `type:goal-index`)
- [ ] Saved view or bookmark: the five parents only (`type:goal-index`)

### Communication

- [ ] Agree whether goals share one contributor Discord channel or each gets its own — only create rooms that will be used
- [ ] Put the chosen pointer on each parent’s **Talk here** block
- [ ] Keep [Where to raise a question](./ways-of-working.md#where-to-raise-a-question) in step when the shared channel is named

Until Setup is complete, treat goal tracking as not rolled out. Contribution questions and `goal:*` on PRs can still be used without the Project.
