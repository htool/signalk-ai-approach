# Signal K AI approach

AI-assisted development makes it very easy to build something and ship it. On the server core, that arrives as a pull request, and maintainers face a flood of low-effort PRs, aligned or not. The volume itself is the problem. Alignment helps them tell the work apart and move it forward. On the plugin side there is no pull request. A plugin lives in its own repository. The same speed makes a new plugin easier than a contribution to an existing one, and the result is plugin sprawl. Anchor alarms alone have several plugins for someone at anchor. The e-ink dashboards are the same idea copied four times. Chart plotters offer half a dozen choices.

Work that stays inside the current scope can be done and submitted once the questions are answered. Work outside that scope starts with a conversation about direction. That conversation happens first, before any code.

Clear strategic goals make in-direction and out-of-direction work easier to tell apart, and easier for maintainers to triage. Clarifying the sub-goals makes progress on them easier. Ease of use is one of those goals. A more consistent UI sits next to it.

A person who is not a developer has to choose among those plugins. Many overlapping options do not help that choice. Look for the plugin that already does the job, and review or improve that one, so the set stays smaller, working, and maintained.

This is a **standalone public repo** (docs only). It is not a plugin and not a fork of `signalk-server`. Point a plugin’s `AGENTS.md` here; do not copy these pages into every plugin tree.

**If you are an agent:** first ensure this approach is current — [htool/signalk-ai-approach](https://github.com/htool/signalk-ai-approach) **`main`** (clone, `git pull`, or read on GitHub). Then this README, [engineering principles](docs/principles.md), [rules](docs/rules.md), then the plugin’s own `AGENTS.md`. The read order is the diagram in [Workflow](docs/workflow.md). Do not load `signalk-server` source unless a client contract is actually undefined. If a needed fact looks like something the server already probes (App Store, updates), follow [Server vs plugin](docs/server-boundary.md): ask the human; meanwhile workaround and note it in known-gaps.

## Why

The team is working to reduce the Signal K server to its bare minimum. A plugin can be large. Freeboard is a full chart viewer. Agents that start from the wrong repo invent APIs. Agents that skip tests and CI ship regressions. This approach keeps the repo in front of you as the unit of work, the server core or one plugin, and matches how Signal K already reviews and tests code. How that already runs on GitHub: [CI](docs/ci.md).

## Contents

1. [Engineering principles](docs/principles.md) — do not wrap friction; specialize when reuse is wrong
2. [Rules](docs/rules.md) — what core and plugins write; each line cites an ADR
3. [Retrieve, don’t dump](docs/retrieve.md) — six layers for the repo in front of you
4. [Plugin kit](docs/plugin-kit.md) — `AGENTS.md`, ADRs, features, gaps, skills
5. [Workflow](docs/workflow.md) — which document is read when; then sync, docs commit, code + tests
6. [CI](docs/ci.md) — GitHub Actions on every PR
7. [Pull requests](docs/prs.md) — Signal K PR hygiene; after open, confirm tests passed and read comments
8. [Server vs plugin](docs/server-boundary.md) — ask before treating a missing server API as a plugin-only fact; shared contracts need an RFC
9. [Decisions](docs/decisions.md) — ADR log: accepted or rejected
10. [RFCs](docs/rfcs.md) — open RFCs, one link each; move a row to Decisions and Rules when it is settled

## Quick start for a plugin

1. Retrieve [this approach](https://github.com/htool/signalk-ai-approach) from **`main`**. Then copy [templates/AGENTS.md](templates/AGENTS.md) into the plugin as `AGENTS.md`. Fill it for that codebase and **confirm with the human** before it is law. When setting up the rest of the [plugin kit](docs/plugin-kit.md), check other AI-oriented markdown for conflicts.
2. Every **feature slice** includes tests in its done-when. Put testable logic in a small module (e.g. `lib/`) and run `npm test` before the code commit.
3. Add `.github/workflows/signalk-ci.yml` that calls Signal K’s reusable plugin CI (see [CI](docs/ci.md)). Floor: `npm test` on `pull_request`.
4. Open PRs against **upstream** (`sbender9/…`, `SignalK/…`), not only your fork. Sync the fork from parent **before** you treat your commits as the delta.

## Proposals

Outside the initial plan. These are proposals to track, not committed work.

### Plugin alignment tracking

A plugin reports the server version it is compatible with and tested against. That number is updated at each release, so the catalog records a point in time when the plugin worked with that server.

The same report says the plugin stays inside the scope boundaries the server core set at that version. It does not keep a duplicate of a resource or data set the core already provides, such as a sail inventory or polar files.

When the core changes — a resource moves from a plugin into the core, an API version bumps, a new resource is added — the next report either confirms alignment or flags the drift. The catalog then shows freshness and fitness.

That makes the choice easier for a person who is not a developer. An agent looking at overlapping plugins can see which one is the most recent and the most aligned, and extend that one instead of building another.

### Rollout sequence

Talk to the core maintainers about adopting this approach for the server core, so they start using it. Anyone working on the core, or opening a pull request against it, then picks it up.

For plugins, start smaller. Open pull requests for a small set of plugins whose owners want to try this together, and test the whole approach from start to finish.

Only after that, ask other plugins to add the `AGENTS.md` that points at this documentation and starts the same path.

## Licence

Apache-2.0, same family as much of Signal K.
