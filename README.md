# Signal K AI approach

This is a **standalone public repo** (docs only). It is not a plugin and not a fork of `signalk-server`. Point a plugin’s `AGENTS.md` here; do not copy these pages into every plugin tree.

How people and AI agents should build Signal K in the same direction: [strategy](docs/strategy.md) for where we are going, [ways of working](docs/ways-of-working.md) for how to contribute.

## Start here

| You are… | Start with |
|---|---|
| New to the idea | [Strategy](docs/strategy.md) — especially [contribution questions](docs/strategy.md#what-this-means-for-your-next-contribution) |
| Shipping a plugin or webapp change | [Ways of working](docs/ways-of-working.md) → [plugin kit](docs/plugin-kit.md) → [Quick start](#quick-start-for-a-plugin) |
| Opening a core PR or touching a shared API | [Ways of working](docs/ways-of-working.md) → [Server vs plugin](docs/server-boundary.md) → [Rules](docs/rules.md) / [RFCs](docs/rfcs.md) |

What beats what: [Authority](docs/authority.md). What to load for *this* task (not the whole catalog): [Workflow — What to load](docs/workflow.md#what-to-load-for-this-task).

## The problem

AI-assisted development makes shipping easy. On the **core**, that arrives as pull-request volume: low-effort PRs, aligned or not, that burn review time. On **plugins**, the same speed favours a new repo over improving an existing one — sprawl, overlap, and little quality signal for boaters. Neither helps the [strategic goals](docs/strategy.md).

## The approach

- **Direction** (for humans): [strategy](docs/strategy.md) — five goals, what we stand for, contribution questions.
- **Practice** (for developers and agents): [ways of working](docs/ways-of-working.md) — normal change, where to raise a question, plugin scope change, core deviation.
- **This repository** is [Goal 4](docs/strategy.md#goal-4--a-developer-community-that-builds-in-the-same-direction) work: clear instructions so developers and AI agents build in the same direction.

On the core, put why, goals, and scope in the pull request (`goal:*` labels). On a plugin, put the same answers in the change when you push; prefer improving a plugin that already covers the job. Details: [ways of working](docs/ways-of-working.md#a-normal-change).

## Read in this order

Catalog order (orientation). For a given task, use the [load table](docs/workflow.md#what-to-load-for-this-task) instead of re-reading everything.

1. [Strategy](docs/strategy.md) → [ways of working](docs/ways-of-working.md) → [principles](docs/principles.md) → [rules](docs/rules.md)
2. Then the repo in front of you: its `AGENTS.md` and [plugin kit](docs/plugin-kit.md) files
3. For a new plugin setup after that: [Quick start](#quick-start-for-a-plugin)

## Contents

### Direction
1. [Strategy](docs/strategy.md) — where Signal K is going; five goals; what we stand for

### Practice
2. [Ways of working](docs/ways-of-working.md) — developer/AI practice for core and plugins
3. [Workflow](docs/workflow.md) — what to load for this task; freshness; sync, docs commit, code + tests
4. [Authority](docs/authority.md) — spec vs rules vs RFCs vs this approach vs repo kit
5. [Engineering principles](docs/principles.md) — do not wrap friction; specialize when reuse is wrong
6. [Rules](docs/rules.md) — what core and plugins write; each line cites an ADR

### In the repo in front of you
7. [Plugin kit](docs/plugin-kit.md) — six layers; `AGENTS.md`, ADRs, features, gaps, skills; do not dump the server
8. [CI](docs/ci.md) — GitHub Actions on every PR
9. [Pull requests](docs/prs.md) — Signal K PR hygiene; after open, confirm tests passed and read comments
10. [Server vs plugin](docs/server-boundary.md) — ask before treating a missing server API as a plugin-only fact; shared contracts need an RFC

### Settled and open
11. [Decisions](docs/decisions.md) — ADR log: accepted or rejected
12. [RFCs](docs/rfcs.md) — open RFCs, one link each; move a row to Decisions and Rules when it is settled
13. [Goal tracking](docs/goal-tracking.md) — evergreen goal issues, subgoals, Project priority; Setup checklist

## Quick start for a plugin

After the [read order](#read-in-this-order) above:

1. Retrieve [this approach](https://github.com/htool/signalk-ai-approach) from **`main`**. Then copy [templates/AGENTS.md](templates/AGENTS.md) into the plugin as `AGENTS.md`. Fill it for that codebase and **confirm with the human** before it is law. When setting up the rest of the [plugin kit](docs/plugin-kit.md), check other AI-oriented markdown for conflicts.
2. Every **feature slice** includes tests in its done-when. Put testable logic in a small module (e.g. `lib/`) and run `npm test` before the code commit.
3. Add `.github/workflows/signalk-ci.yml` that calls Signal K’s reusable plugin CI (see [CI](docs/ci.md)). Floor: `npm test` on `pull_request`.
4. Open PRs against **upstream** (`sbender9/…`, `SignalK/…`), not only your fork. Sync the fork from parent **before** you treat your commits as the delta.

## For agents

Ensure this approach is current **once per session** — [htool/signalk-ai-approach](https://github.com/htool/signalk-ai-approach) **`main`**. Reuse what you already read; re-check when [Workflow — Freshness](docs/workflow.md#1-freshness-do-not-reload-the-world-every-task) says so. Load only the [task row](docs/workflow.md#what-to-load-for-this-task). Follow [Authority](docs/authority.md) when documents disagree. For how to write a plugin, use the [`signalk-plugin` skill](https://github.com/sailingnaturali/claude-skills) of sailingnaturali/claude-skills; this approach covers where a change belongs. Do not load `signalk-server` source unless a client contract is actually undefined. If a needed fact looks like something the server already probes (App Store, updates), follow [Server vs plugin](docs/server-boundary.md): ask the human; meanwhile workaround and note it in known-gaps.

## Maintaining this repo

[Remaining work](docs/todo.md) tracks unfinished approach docs and proposals. It is for people editing this repository, not part of contributor practice.

## Licence

Apache-2.0, same family as much of Signal K.
