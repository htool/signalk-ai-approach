# Signal K AI approach

This is a **standalone public repo** (docs only). It is not a plugin and not a fork of `signalk-server`. Point a plugin’s `AGENTS.md` here; do not copy these pages into every plugin tree.

**If you are an agent:** first ensure this approach is current — [htool/signalk-ai-approach](https://github.com/htool/signalk-ai-approach) **`main`** (clone, `git pull`, or read on GitHub). This README explains the idea for people. Follow the read order in [Workflow](docs/workflow.md): [strategy](docs/strategy.md), [ways of working](docs/ways-of-working.md), [engineering principles](docs/principles.md), [rules](docs/rules.md), then the plugin’s own `AGENTS.md`. Do not load `signalk-server` source unless a client contract is actually undefined. If a needed fact looks like something the server already probes (App Store, updates), follow [Server vs plugin](docs/server-boundary.md): ask the human; meanwhile workaround and note it in known-gaps.

## The problem

### Core

AI-assisted development makes it very easy to build something and ship it. On the server core, that arrives as a pull request, and maintainers face a flood of low-effort PRs, aligned or not. The volume itself is the problem. Writing code is cheap; review, maintenance, coherence and trust are not. Well-meant work often solves the right problem in the wrong place. That does not help the [strategic goals](docs/strategy.md).

### Plugins

On the plugin side there is no pull request into the core. A plugin lives in its own repository. The same speed makes a new plugin easier than a contribution to an existing one, and the result is plugin sprawl. Anchor alarms alone have several plugins for someone at anchor. The e-ink dashboards are the same idea copied four times. Chart plotters offer half a dozen choices. Some overlap; some quietly stop being maintained. A person who is not a developer has to choose among them, with little signal of quality. That does not help the [strategic goals](docs/strategy.md).

## The approach

This is how we want to work from here, when people and AI agents build Signal K together. It is an explanation for someone new to the idea.

- **Direction** (for humans): [strategy](docs/strategy.md) — five goals, what we stand for, contribution questions.
- **Practice** (for developers and agents on core and plugins): [ways of working](docs/ways-of-working.md) — normal change, where to raise a question, plugin scope change, core deviation.
- **This repository** is [Goal 4](docs/strategy.md#goal-4--a-developer-community-that-builds-in-the-same-direction) work: clear instructions so developers and AI agents build in the same direction.

### Core

On the server core, a change arrives as a pull request. We want why it is needed, which strategic goals it helps, and how far it stays in scope to be part of that pull request, with matching `goal:*` labels so maintainers can filter. Details: [ways of working](docs/ways-of-working.md#a-normal-change).

### Plugins

A plugin lives in its own repository. There is no pull request into the core. We want the same answers when the change is pushed. Where a plugin already does the job, review or improve that one. Scope creep and overlap: [plugin scope change](docs/ways-of-working.md#plugin-scope-change).

## Contents

1. [Strategy](docs/strategy.md) — where Signal K is going; five goals; what we stand for
2. [Ways of working](docs/ways-of-working.md) — developer/AI practice for core and plugins (not strategy maintenance)
3. [Workflow](docs/workflow.md) — which document is read when; then sync, docs commit, code + tests
4. [Engineering principles](docs/principles.md) — do not wrap friction; specialize when reuse is wrong
5. [Rules](docs/rules.md) — what core and plugins write; each line cites an ADR
6. [Retrieve, don’t dump](docs/retrieve.md) — six layers for the repo in front of you
7. [Plugin kit](docs/plugin-kit.md) — `AGENTS.md`, ADRs, features, gaps, skills
8. [CI](docs/ci.md) — GitHub Actions on every PR
9. [Pull requests](docs/prs.md) — Signal K PR hygiene; after open, confirm tests passed and read comments
10. [Server vs plugin](docs/server-boundary.md) — ask before treating a missing server API as a plugin-only fact; shared contracts need an RFC
11. [Decisions](docs/decisions.md) — ADR log: accepted or rejected
12. [RFCs](docs/rfcs.md) — open RFCs, one link each; move a row to Decisions and Rules when it is settled

## Quick start for a plugin

1. Retrieve [this approach](https://github.com/htool/signalk-ai-approach) from **`main`**. Then copy [templates/AGENTS.md](templates/AGENTS.md) into the plugin as `AGENTS.md`. Fill it for that codebase and **confirm with the human** before it is law. When setting up the rest of the [plugin kit](docs/plugin-kit.md), check other AI-oriented markdown for conflicts.
2. Every **feature slice** includes tests in its done-when. Put testable logic in a small module (e.g. `lib/`) and run `npm test` before the code commit.
3. Add `.github/workflows/signalk-ci.yml` that calls Signal K’s reusable plugin CI (see [CI](docs/ci.md)). Floor: `npm test` on `pull_request`.
4. Open PRs against **upstream** (`sbender9/…`, `SignalK/…`), not only your fork. Sync the fork from parent **before** you treat your commits as the delta.

## Proposals

Outside the initial plan. These are proposals to track, not committed work.

### Plugin alignment tracking

Supports [Goal 2](docs/strategy.md#goal-2--earn-trust) (visible quality) and [Goal 3](docs/strategy.md#goal-3--signal-k-for-every-kind-of-boater) (discovery).

A plugin reports the server version it is compatible with and tested against. That number is updated at each release, so the catalog records a point in time when the plugin worked with that server.

The same report says the plugin stays inside the scope boundaries the server core set at that version. It does not keep a duplicate of a resource or data set the core already provides, such as a sail inventory or polar files.

When the core changes — a resource moves from a plugin into the core, an API version bumps, a new resource is added — the next report either confirms alignment or flags the drift. The catalog then shows freshness and fitness.

That makes the choice easier for a person who is not a developer. An agent looking at overlapping plugins can see which one is the most recent and the most aligned, and extend that one instead of building another.

### Rollout sequence

Supports [Goal 4](docs/strategy.md#goal-4--a-developer-community-that-builds-in-the-same-direction).

Open the adoption discussion on the owning core repo (GitHub issue on `signalk-server`, or the Discord channel in [Where to raise a question](docs/ways-of-working.md#where-to-raise-a-question) once filled in). Anyone working on the core, or opening a pull request against it, then picks the approach up.

For plugins, start smaller. Open pull requests for a small set of plugins whose owners want to try this together, and test the whole approach from start to finish.

Only after that, ask other plugins to add the `AGENTS.md` that points at this documentation and starts the same path.

## Licence

Apache-2.0, same family as much of Signal K.
