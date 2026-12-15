# Remaining work

Purpose: checklist of unfinished work for this approach, plus proposals that are not committed work yet.

**In scope:** Open checkboxes, who is expected to do each item, pointers to the page that should receive the outcome when it is done, and tracked proposals.

Nothing here is decided until the box is checked and the outcome is written in the page that owns it. The name in brackets is who has to do the item. Empty brackets mean that owner is not settled.

## Sequencing

Land these in SignalK with a real pull request, before discussing how AI should use the docs, so people can confirm they are correct. The items depend on each other. The ways of working in SignalK is a prerequisite for the rest.

- [ ] The ways of working. []
- [ ] The ownership map. []
- [ ] Where writing lives (contributor-facing). []
- [ ] The other core files. []

## Strategy

- [ ] Keep [docs/strategy.md](./strategy.md) in step with the Google Doc working copy. [Hans]

### Goal tracking setup

Checklist and model: [goal tracking](./goal-tracking.md#setup). Nothing below is done until the matching box there is checked and the GitHub side exists.

- [ ] Labels (`goal:*` + `type:goal-index`) on repos that adopt the PR template. []
- [ ] Five evergreen parent issues (index + Success looks like + Talk here). []
- [ ] First-wave subgoal children under each parent. []
- [ ] Org Project with Priority + views (all subgoals by goal; parents only). []
- [ ] Discord / communication pointers filled (no invented channels). []
- [ ] Goal owners create and close subgoals. []

### Plugin selection

Later. Not a prerequisite for rolling out the AI approach. Part of the larger question of how to make plugin selection easier.

- [ ] PR self-scoring. It is a proposal and needs discussion before it is settled. []
- [ ] The agent scores a pull request against the strategy goals. [Hans]
- [ ] A GitHub Action applies those labels through the API when the pull request is opened. []
- [ ] The score is an intermediate value that can filter, sort, and rank pull requests. [Hans]

## Ways of working

- [ ] Write the ways of working so an agent and a human can follow the same page. [Hans]
- [ ] Every plugin README states what the plugin does and what it does not do. That is a written contract. [Hans]

### Deviation process (core only)

- [ ] Core deviation is a public GitHub issue on the owning core repo. It is not a private chat. [Hans]
- [ ] The proposer fills the template before review: what, who it is for, audience size, why core rather than a plugin, and which goals it helps or why it deviates. [Hans]
- [ ] Discord is only the asynchronous ping to that issue. [Hans]
- [ ] The maintainer reviews the filled template. The review is not an interrogation. []

### Plugin scope change

- [ ] Scope creep or overlap: verify intent with the human. If not intended, keep the README contract. [Hans]
- [ ] If intended: prefer improving the existing overlapping plugin when that fits; otherwise update this plugin’s README in the same change. [Hans]

### Ownership map

Record ownership as repos and CODEOWNERS, not people’s names in the docs. Contact surface is GitHub issues / Discord channels marked `[VERIFY — fill in]`.

- [ ] Plugin ownership: the publishing GitHub repo (owner / CODEOWNERS). []
- [ ] Focused core: confirm `SignalK/signalk-server` issues + CODEOWNERS / maintainer team link. **`[VERIFY — fill in]`** []
- [ ] NMEA 2000 / CANboat: confirm owning repos + CODEOWNERS. **`[VERIFY — fill in]`** []
- [ ] Each other subsystem: repo + CODEOWNERS or issue tracker. **`[VERIFY — fill in]`** []
- [ ] Align GitHub CODEOWNERS with that map once filled. []
- [ ] Fill Discord channel for direction / contributor questions in [ways of working](./ways-of-working.md#where-to-raise-a-question). **`[VERIFY — fill in]`** []
- [ ] Fill Discord channel for RFC announce in [server vs plugin](./server-boundary.md). **`[VERIFY — fill in]`** []

### Where writing lives (ways of working — contributors)

- [ ] Documented for developers/AI: strategy / this practice / GitHub / Discord. [Hans]
- [x] The Google Doc is a working copy, round-tripped into [docs/strategy.md](./strategy.md). [Hans]

### Open ends on a change (ways of working — contributors)

- [ ] Ignore an open end unless it blocks this change. []
- [ ] When it blocks, open or revive a GitHub issue or RFC on the owning repo. []
- [ ] When answered, write it where the topic lives — not only in chat. []

### Strategy maintenance (lives in [strategy](./strategy.md), not ways of working)

- [ ] Refresh the strategy twice a year. []
- [ ] Keep that cadence adjustable. []
- [ ] Define format parity between the Google Doc and the repo markdown. []

## Labeling

Its own step, on its own timeline.

- [ ] The RFC index on its own: old RFCs and new RFCs. []

## RFC index

Category not settled. It may be ways of working, or it may be strategy.

- [ ] Archive RFCs that are already decided. [Hans]
- [ ] Label each open RFC as helping the strategy or off the strategy. []
- [ ] Add a freshness mechanism so `docs/rfcs.md` does not silently go stale. [Hans]

## Server v2 APIs

- [ ] Record the v2 APIs missing from `docs/decisions.md`: Course, Resources, Autopilot, Weather, History, Radar. Either as decisions, or as links to the existing v2 discussion. [Hans]
- [x] Record that API v1 stays; there are no plans to deprecate it. Plain v1 deltas carry instrument data. [Hans]
- [ ] Confirm path ownership practice for v2 operations matches the strategy (use the v2 API; do not write those paths directly). Raise on `SignalK/signalk-server` or specification as needed. []

## App Store

Supports Goal 2 (visible quality) and Goal 3 (every kind of boater).

- [ ] Show how a plugin aligns with the strategy. []
- [ ] Group plugins by use case and persona. []
- [ ] Add intent-based entry points. []
- [ ] Allow more than one store model to coexist. []

## Plugin kit

- [ ] Fill one plugin-kit example from `templates/AGENTS.md` through architecture, ADRs, features, known gaps, and skills. [Hans]
- [ ] `templates/AGENTS.md` enforces the README contract on every interaction: create, update, review, and code change. The agent checks that intent and non-goals still match the code, flags scope drift from an agent or a human, warns that the scope is broadening and may overlap an existing plugin, and does not accept the drift quietly. A plugin is not complete or ready to publish until both sections are answered. [Hans]

## Plugin agents.md rollout

Plan only. Not work to start now. A way to push plugin authors toward adopting the AI approach.

- [ ] Plan a background watcher for new versions of plugins on a small opt-in list. []
- [ ] On a new version, check that agents.md contains at least the template pointer to the AI approach, including ways of working and instructions. If it does not, open an automatic pull request to add it. []
- [ ] Track coverage per plugin, so a covered plugin is not checked again on later versions. []
- [ ] Add a plugin to that list when told "now also do it for this plugin." [Hans]
- [ ] Expand to all plugins only once the process is proven and everyone is happy. []

## Proposals

Outside the initial plan. These are proposals to track, not committed work.

### Plugin alignment tracking

Supports [Goal 2](./strategy.md#goal-2--earn-trust) (visible quality) and [Goal 3](./strategy.md#goal-3--signal-k-for-every-kind-of-boater) (discovery).

A plugin reports the server version it is compatible with and tested against. That number is updated at each release, so the catalog records a point in time when the plugin worked with that server.

The same report says the plugin stays inside the scope boundaries the server core set at that version. It does not keep a duplicate of a resource or data set the core already provides, such as a sail inventory or polar files.

When the core changes — a resource moves from a plugin into the core, an API version bumps, a new resource is added — the next report either confirms alignment or flags the drift. The catalog then shows freshness and fitness.

That makes the choice easier for a person who is not a developer. An agent looking at overlapping plugins can see which one is the most recent and the most aligned, and extend that one instead of building another.

### Rollout sequence

Supports [Goal 4](./strategy.md#goal-4--a-developer-community-that-builds-in-the-same-direction).

Open the adoption discussion on the owning core repo (GitHub issue on `signalk-server`, or the Discord channel in [Where to raise a question](./ways-of-working.md#where-to-raise-a-question) once filled in). Anyone working on the core, or opening a pull request against it, then picks the approach up.

For plugins, start smaller. Open pull requests for a small set of plugins whose owners want to try this together, and test the whole approach from start to finish.

Only after that, ask other plugins to add the `AGENTS.md` that points at this documentation and starts the same path.
