# Plugin kit

Purpose: which files a plugin (or core repo) keeps so the next agent can work without dumping the server.

**In scope:** The kit layout; the six layers to load for the repo in front of you; how to start from [templates/AGENTS.md](../templates/AGENTS.md). A core repo uses the same scope and README habit. A webapp uses the same habit; its map is UI → APIs/paths consumed, not server internals.

Keep files short. They are for the next agent, not a blog.

Do not load `signalk-server` into the agent context “for orientation.” A plugin’s contract is paths, deltas, and maybe NMEA via converters — not the server’s Express internals. When the task is the server core, that repo is the unit of work: load only the part the change needs. The core is a focused contract ([strategy](./strategy.md#the-core-and-the-plugins)); a plugin can be large.

Fetch [this approach](https://github.com/htool/signalk-ai-approach) from **`main`** once per session; reuse in-session ([workflow freshness](./workflow.md#1-freshness-do-not-reload-the-world-every-task)). A link in `AGENTS.md` is not a fetch. Read [Rules](./rules.md) before these layers when the task writes paths or deltas. Project kit cannot override [Authority](./authority.md) layers 1–2.

## Minimum

A plugin adopts this approach with two things: an `AGENTS.md` that links here, and a README that says what the plugin does and what it does not do. That is enough for a small plugin. Add the other layers when the plugin grows to need them, not up front.

A plugin that already has an `AGENTS.md` with its module map, contracts and gotchas has layers 1 to 3 in one file. Add the link to this approach there; do not split it into the kit layout.

## Six layers

| Layer | In the plugin | Role |
|---|---|---|
| 1. Index | `AGENTS.md` | What to read first. Link this approach. No server `src/`. |
| 2. Map | `docs/architecture.md` | Config → subscribe → Signal K paths → outputs |
| 3. Contract | README scope card | Job, in, out, not. v1 deltas for instrument data; v2 API when the operation is covered |
| 4. Decisions | `docs/adr/*` | Locked choices (units, encodings, option gating) |
| 5. Gaps | `docs/known-gaps.md` | Bugs and out of scope. Do not “fix” these in the current slice |
| 6. Skills | `skills/*/SKILL.md` | How to change this domain without breaking clients. Only what is specific to this plugin; general plugin authoring is in [claude-skills](#general-skills) |

If the agent cannot implement a slice from those files, **fix the docs** — do not grow the prompt or paste the server. Growing `AGENTS.md` to hide a thin map is the same mistake as [wrapping friction in a new abstraction](./principles.md).

If the slice needs a **server** behaviour that is not a documented path or `app.*` method, follow [Server vs plugin](./server-boundary.md). Ask the human; do not dump `signalk-server`. Do not crawl the plugin registry by keyword.

Instrument data uses v1 deltas (`app.handleMessage`). For v1 vs v2 operations, follow the [strategy](./strategy.md#v1-and-v2). Plugins do not emit NMEA unless they are a converter (e.g. `signalk-to-nmea2000`) or they emulate a bus address (`simpleCan`). HEX PGN is last resort when fields are unknown.

## Files to add

| File | Role |
|---|---|
| `AGENTS.md` | Index. Link [the approach](https://github.com/htool/signalk-ai-approach); retrieve `main` before a task. Follow the [workflow](https://github.com/htool/signalk-ai-approach/blob/main/docs/workflow.md) read order. Copy from [templates/AGENTS.md](../templates/AGENTS.md). |
| `README.md` | Human + agent scope card: job, in, out, not |
| `docs/architecture.md` | Current behaviour (update when code lands) |
| `docs/adr/00N-….md` | One decision per file, for this plugin. Status: accepted → implemented. Shared do/don’t lines are [rules](https://github.com/htool/signalk-ai-approach/blob/main/docs/rules.md), citing [decisions](https://github.com/htool/signalk-ai-approach/blob/main/docs/decisions.md). Open items stay in [rfcs](https://github.com/htool/signalk-ai-approach/blob/main/docs/rfcs.md). Do not copy them here. |
| `docs/features.md` | Ordered slices. Done-when. **Tests on every feature slice.** |
| `docs/known-gaps.md` | Honest leftovers. Include workarounds that wait on a `signalk-server` decision, and that the next agent must check. |
| `skills/<domain>/SKILL.md` | Do / do not for this plugin |

Docs-only slices (the kit itself) do not change `index.js`. Feature slices do, and they include tests.

## General skills

How to write any Signal K plugin (the `@signalk/server-api` patterns, ESM, TypeBox schemas, metadata, PropertyValues between plugins, readonly routes, worker threads, publishing) is in the [sailingnaturali/claude-skills](https://github.com/sailingnaturali/claude-skills) marketplace, which the server's plugin documentation links. Its `signalk-plugin` skill starts with what to check before writing a plugin and links to this approach. A plugin's own `skills/` covers only that plugin's domain; it does not copy those.
