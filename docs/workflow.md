# Workflow

Purpose: which approach documents to read, in what order, and the in-scope path after that practice.

**In scope:** Task-shaped load sets; freshness within a session; the catalog diagram; ensuring the approach is current without dumping the server; syncing a fork; docs-then-code; tests as part of the feature; pointing at CI.

What beats what: [Authority](./authority.md).

## What to load for this task

Do not load the whole approach for every change. Start from the row that matches the task. Add a row below only when the task needs it.

| Task | Load |
|---|---|
| Normal plugin or core slice | [Ways of working](./ways-of-working.md#a-normal-change) → [principles](./principles.md) → [rules](./rules.md) → that repo’s [plugin kit](./plugin-kit.md) / `AGENTS.md` |
| Shared path, API, or missing server fact | Above, plus [RFCs](./rfcs.md) / [decisions](./decisions.md) and [Server vs plugin](./server-boundary.md) |
| New plugin, overlap, or scope change | Above, plus [contribution questions](./strategy.md#what-this-means-for-your-next-contribution) and [plugin scope change](./ways-of-working.md#plugin-scope-change) |
| Core territory beyond current contract | [Deviation process (core)](./ways-of-working.md#deviation-process-core); do not start in the PR |
| Direction, goals, or `goal:*` labels | [Strategy](./strategy.md) cheat sheet + [contribution questions](./strategy.md#what-this-means-for-your-next-contribution) — not the full origin narrative unless the human wants it |
| Webapp or other client UI | Same practice as a plugin slice; kit files describe UI → Signal K APIs/paths consumed. Do not dump the server. |

Humans picking a role: [Start here](../README.md#start-here).

## How the documents relate (catalog)

Full catalog order for orientation. For a given task, prefer the table above.

```
this repo                              the repo (core, plugin, or webapp)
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
repo source

shared path or API
  |
  +-- row in rules.md -----------------> follow it
  +-- section in decisions.md ---------> follow the ADR, add the row
  +-- row only in rfcs.md -------------> not a rule
            |
            v
      server-boundary.md                ask the human
```

Authority when these disagree: [Authority](./authority.md).

## 1. Freshness (do not reload the world every task)

Ensure [this approach](https://github.com/htool/signalk-ai-approach) **`main`** is current **once per session** (clone, `git pull`, or read on GitHub). A link in `AGENTS.md` is not a fetch. Do not copy these pages into the plugin tree.

**Reuse** pages already read in this session. Do not re-fetch the whole approach before every small task.

**Re-check** `main` when you switch repos, before a PR that depends on rules or RFCs, if the human asks for a refresh, or if you only have a copy from a **previous** chat.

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
