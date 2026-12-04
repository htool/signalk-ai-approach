# Remaining interview work

Checklist from the strategy interviews. Nothing here is decided until the box is checked and the outcome is written in the page that owns it.

The name in brackets is who has to do the item. Empty brackets mean that owner is not settled.

## Sequencing

Land these in SignalK with a real pull request, before discussing how AI should use the docs, so people can confirm they are correct. The items depend on each other. The ways of working in SignalK is a prerequisite for the rest.

- [ ] The ways of working. []
- [ ] The ownership map. []
- [ ] The doc map. []
- [ ] The other core files. []

## Strategy

- [ ] Keep [docs/strategy.md](./strategy.md) in step with the Google Doc working copy. [Hans]
- [ ] Create the five `goal:*` labels on repos that adopt the PR template (`goal:stable-core`, `goal:trust`, `goal:every-boater`, `goal:developer-community`, `goal:boater-community`). []

### Sub-goals

- [ ] Break each long-term strategy goal into short-term sub-goals. []
- [ ] The owner of a goal creates its sub-goals and closes them. []

### Plugin selection

Later. Not a prerequisite for rolling out the AI approach. Part of the larger question of how to make plugin selection easier.

- [ ] PR self-scoring. It is a proposal and needs discussion before it is settled. []
- [ ] The agent scores a pull request against the strategy goals. [Hans]
- [ ] A GitHub Action applies those labels through the API when the pull request is opened. []
- [ ] The score is an intermediate value that can filter, sort, and rank pull requests. [Hans]

## Ways of working

- [ ] Write the ways of working so an agent and a human can follow the same page. [Hans]
- [ ] Every plugin README states what the plugin does and what it does not do. That is a written contract. [Hans]

### Deviation process

- [ ] A deviation is a public, trackable GitHub issue. It is not a private chat. [Hans]
- [ ] The proposer fills the template before review: what the change is, who it is for, how large that audience is, and whether it helps the strategy or deviates from it. [Hans]
- [ ] Discord is only the asynchronous ping to that issue. [Hans]
- [ ] The maintainer reviews the filled template. The review is not an interrogation. []

### Ownership map

- [ ] The plugin creator, the GitHub owner, is the de facto owner of that plugin. []
- [ ] Record that Teppo heads the focused core: connection management, data model management, APIs, plugin and webapp management, authentication and access. [Teppo]
- [ ] Record that Kees owns NMEA 2000 and CANboat. [Kees]
- [ ] Name an owner for each other subsystem. []
- [ ] Align the GitHub configuration (CODEOWNERS and related settings) with that map. []

### Doc map

- [ ] This repo is the source of truth. [Hans]
- [ ] GitHub holds RFCs, pull requests, and decisions. [Hans]
- [ ] Discord is conversation only. [Hans]
- [x] The Google Doc is a working copy, round-tripped into [docs/strategy.md](./strategy.md). [Hans]
- [ ] Define format parity between the Google Doc and the repo markdown. []

### Open-ends triage

- [ ] Ignore an open end unless it is blocking. []
- [ ] When it is blocking, revive the RFC or open an issue sized to the question. []
- [ ] When a question is answered, write the answer in the page that owns it. []

### Strategy refresh

- [ ] Refresh the strategy twice a year. []
- [ ] Keep that cadence adjustable. []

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
- [ ] Confirm path ownership practice for v2 operations matches the strategy (use the v2 API; do not write those paths directly). [Teppo]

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
