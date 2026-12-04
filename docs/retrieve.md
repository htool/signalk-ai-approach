# Retrieve, don’t dump

Do not load `signalk-server` into the agent context “for orientation.” A plugin’s contract is paths, deltas, and maybe NMEA via converters — not the server’s Express internals. When the task is the server core, that repo is the unit of work. Load the part the change needs. The server is being reduced to its bare minimum, and a plugin can be large.

**First:** retrieve [this approach](https://github.com/htool/signalk-ai-approach) from **`main`** (clone, `git pull`, or read on GitHub). A link in `AGENTS.md` is not a fetch. Do not use a previous chat’s copy.

Where this sits next to the other documents is the diagram in [Workflow](./workflow.md). Read [Rules](./rules.md) before these layers. The six layers are the plugin:

| Layer | In the plugin | Role |
|---|---|---|
| 1. Index | `AGENTS.md` | What to read first. Link this approach. No server `src/`. |
| 2. Map | `docs/architecture.md` | Config → subscribe → Signal K paths → outputs |
| 3. Contract | README scope card | Job, in, out, not. v1 deltas for instrument data; v2 API when the operation is covered |
| 4. Decisions | `docs/adr/*` | Locked choices (units, encodings, option gating) |
| 5. Gaps | `docs/known-gaps.md` | Bugs and out of scope. Do not “fix” these in the current slice |
| 6. Skills | `skills/*/SKILL.md` | How to change this domain without breaking clients |

If the agent cannot implement a slice from those files, **fix the docs** — do not grow the prompt or paste the server. Growing `AGENTS.md` to hide a thin map is the same mistake as [wrapping friction in a new abstraction](./principles.md).

If the slice needs a **server** behaviour that is not a documented path or `app.*` method, follow [Server vs plugin](./server-boundary.md). Ask the human; do not dump `signalk-server`. Do not crawl the plugin registry by keyword.

v1 Signal K is the data model for instrument data. Plugins write deltas (`app.handleMessage`). API v1 stays; there are no plans to deprecate it. If a plugin performs an operation that a v2 API covers, use that API instead of writing those paths directly. Plugins do not emit NMEA unless they are a converter (e.g. `signalk-to-nmea2000`) or they emulate a bus address (`simpleCan`). HEX PGN is last resort when fields are unknown.
