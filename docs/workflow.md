# Workflow

Purpose: which approach documents to read, in what order, and the in-scope path after that practice.

**In scope:** The read-order diagram; ensuring the approach is current without dumping the server; syncing a fork; docs-then-code; tests as part of the feature; pointing at CI.

## How the documents are read

Humans: use [Start here](../README.md#start-here) on the README. Agents: follow this diagram (same order as [Read in this order](../README.md#read-in-this-order)).

```
this repo                              the repo (core or plugin)
---------                              -----------------------

README                                 idea for people
  |
  v
strategy.md                            direction (humans)
  |
  v
ways-of-working.md                     practice
  |
  v
principles.md                          shape of the code
  |
  v
rules.md                               what to write
  |                                    each line cites
  v                                    decisions.md
AGENTS.md
  |
  +-- architecture.md
  +-- docs/adr/                        this repo only
  +-- features.md                      this slice
  +-- known-gaps.md
  |
  v
plugin source

shared path or API
  |
  +-- row in rules.md -----------------> follow it
  +-- section in decisions.md ---------> follow the ADR, add the row
  +-- row only in rfcs.md -------------> not a rule
            |
            v
      server-boundary.md                ask the human
```

## 1. Ensure the AI approach is current

Before a task, retrieve [this approach](https://github.com/htool/signalk-ai-approach) from **`main`**. Clone or `git pull`, or read it on GitHub — either is fine. Do not use a previous chat’s copy. Do not copy these pages into the plugin tree. A link in `AGENTS.md` is not a fetch.

Do not dump `signalk-server` “for orientation.” Load the [plugin kit](./plugin-kit.md) layers for the repo in front of you. When the unit of work is the server core, load only the part the change needs.

## 2. Sync the fork first

If you work on a GitHub fork, **update it from the parent before you measure your delta.** A fork that is 10 commits behind will mix “already upstream” with your work. That is the expensive mistake.

- Keep unique fork work on a backup branch (and push it) before `gh repo sync --force`.
- Do not add an `upstream` remote if the user forbids git-config changes; fetch the parent by URL or use `gh repo sync`.
- Recode onto current parent `index.js`. Do not cherry-pick old commits onto a tree that grew APIs (`resendAlerts`, v2 routes, …).

## 3. Decide what belongs upstream

Summarize fork-only behaviour vs synced parent. Ask what to reapply. Drop boat-local hacks and `bla` commits. One logical PR per topic.

If a missing contract looks like a **shared** concern, follow [Server vs plugin](./server-boundary.md) before coding the plugin workaround. Check [RFCs](./rfcs.md) and the GitHub search documented there. Add the issue to that list if it is missing. Do not treat the row as the spec.

## 4. Docs commit, then code

On a branch from **synced** `master`/`main`:

1. ADR + features slice (**no plugin code**).
2. Code + **tests** for that slice (`npm test` green).
3. PR to origin. Do not bump `package.json` version (maintainers publish). Then [check CI and review comments](./prs.md#after-you-open-it); update the PR if code must change.

## 5. Tests are part of the feature

Not a later chore. Done-when includes tests. Extract logic that does not need a running server (thresholds, message text, resend gating) into `lib/` so `node --test` (or the plugin’s runner) can run in CI.

Live AIS inject on a boat is useful, not a substitute for `npm test`.

## 6. Then CI on GitHub

See [CI](./ci.md). If tests are not in GitHub Actions, a green local run is invisible on the PR.
