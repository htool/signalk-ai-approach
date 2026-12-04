# Signal K AI approach

This is a **standalone public repo** (docs only). It is not a plugin and not a fork of `signalk-server`. Point a plugin’s `AGENTS.md` here; do not copy these pages into every plugin tree.

**If you are an agent:** first ensure this approach is current — [htool/signalk-ai-approach](https://github.com/htool/signalk-ai-approach) **`main`** (clone, `git pull`, or read on GitHub). This README explains the idea for people. Follow the [ways of working](docs/ways-of-working.md). Then [engineering principles](docs/principles.md), [rules](docs/rules.md), then the plugin’s own `AGENTS.md`. The read order is the diagram in [Workflow](docs/workflow.md). Do not load `signalk-server` source unless a client contract is actually undefined. If a needed fact looks like something the server already probes (App Store, updates), follow [Server vs plugin](docs/server-boundary.md): ask the human; meanwhile workaround and note it in known-gaps.

## The problem

### Core

AI-assisted development makes it very easy to build something and ship it. On the server core, that arrives as a pull request, and maintainers face a flood of low-effort PRs, aligned or not. The volume itself is the problem. Writing code is cheap; review, maintenance, coherence and trust are not. Well-meant work often solves the right problem in the wrong place. That does not help the [strategic goals](docs/strategy.md).

### Plugins

On the plugin side there is no pull request into the core. A plugin lives in its own repository. The same speed makes a new plugin easier than a contribution to an existing one, and the result is plugin sprawl. Anchor alarms alone have several plugins for someone at anchor. The e-ink dashboards are the same idea copied four times. Chart plotters offer half a dozen choices. Some overlap; some quietly stop being maintained. A person who is not a developer has to choose among them, with little signal of quality. That does not help the [strategic goals](docs/strategy.md).

## The approach

This is how we want to work from here, when people and AI agents build Signal K together. It is an explanation for someone new to the idea. Direction is in the [strategy](docs/strategy.md). Clear instructions for developers and AI agents are in the [ways of working](docs/ways-of-working.md).

This repository is Goal 4 work: a developer community that builds in the same direction.

### Core

On the server core, a change arrives as a pull request. We want a few answers to be part of that pull request when it is pushed: why the change is needed, which [strategic goals](docs/strategy.md) it helps, and how far it stays inside the current scope. The agent knows those answers belong there, and helps write them. The pull request also gets a GitHub label for each goal it helps, so maintainers can filter. When the pull request lands, the information is already in it.

The work starts from what is wanted, and why. From there the agent guides the developer. Read the docs in this approach first. If the change conflicts with the existing data model, well-known paths, or a v2 API, the agent says so before the work is done. If the docs still leave the question open, raise it in the Discord channel that ambassadors monitor.

### Plugins

A plugin lives in its own repository. There is no pull request into the core. We want the same answers to be part of the change when it is pushed: why it is needed, which strategic goals it helps, and how far it stays inside scope. Where a plugin already does the job, we want that one reviewed and improved, so the set stays smaller, working, and maintained.

The work starts from what is wanted, and why. If the change conflicts with the existing data model, well-known paths, or a v2 API, the agent says so before the work is done. If the docs still leave the question open, raise it in the Discord channel that ambassadors monitor.

## Contents

1. [Strategy](docs/strategy.md) — where Signal K is going; five goals; what we stand for
2. [Engineering principles](docs/principles.md) — do not wrap friction; specialize when reuse is wrong
3. [Rules](docs/rules.md) — what core and plugins write; each line cites an ADR
4. [Retrieve, don’t dump](docs/retrieve.md) — six layers for the repo in front of you
5. [Plugin kit](docs/plugin-kit.md) — `AGENTS.md`, ADRs, features, gaps, skills
6. [Workflow](docs/workflow.md) — which document is read when; then sync, docs commit, code + tests
7. [CI](docs/ci.md) — GitHub Actions on every PR
8. [Pull requests](docs/prs.md) — Signal K PR hygiene; after open, confirm tests passed and read comments
9. [Server vs plugin](docs/server-boundary.md) — ask before treating a missing server API as a plugin-only fact; shared contracts need an RFC
10. [Decisions](docs/decisions.md) — ADR log: accepted or rejected
11. [RFCs](docs/rfcs.md) — open RFCs, one link each; move a row to Decisions and Rules when it is settled
12. [Ways of working](docs/ways-of-working.md) — practice for a normal change, scope, and deviation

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

Talk to the core maintainers about adopting this approach for the server core, so they start using it. Anyone working on the core, or opening a pull request against it, then picks it up.

For plugins, start smaller. Open pull requests for a small set of plugins whose owners want to try this together, and test the whole approach from start to finish.

Only after that, ask other plugins to add the `AGENTS.md` that points at this documentation and starts the same path.

## Licence

Apache-2.0, same family as much of Signal K.
