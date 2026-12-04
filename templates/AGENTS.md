# Agents

This repo (server core or plugin): <!-- one sentence: job, and what it does not do. -->

Follow [Signal K AI approach](https://github.com/htool/signalk-ai-approach). The README explains the idea for people. Direction is in the [strategy](https://github.com/htool/signalk-ai-approach/blob/main/docs/strategy.md). Follow the [ways of working](https://github.com/htool/signalk-ai-approach/blob/main/docs/ways-of-working.md), the [engineering principles](https://github.com/htool/signalk-ai-approach/blob/main/docs/principles.md), and the [rules](https://github.com/htool/signalk-ai-approach/blob/main/docs/rules.md). **Before a task**, ensure that approach is current (`main`: clone, `git pull`, or read on GitHub). Do not use a previous chat’s copy. Do not copy those pages into this tree. Do not load `signalk-server` `src/` unless this repo is the server, or a client contract is undefined. The read order is the diagram in [workflow](https://github.com/htool/signalk-ai-approach/blob/main/docs/workflow.md).

## Before you create anything

Do this before scaffolding a new plugin, and before adding functionality this repo does not already have. Do not create files, routes, or paths until the human answers.

Agentic workflows make it very easy to build a plugin and ship it from its own repository. There is no pull request into the core. That same speed makes a new plugin easier than improving an existing one, and the result is plugin sprawl. A person who is not a developer then has to choose among them. Prefer a smaller set of plugins that work and are maintained.

Work through the contribution questions in the [strategy](https://github.com/htool/signalk-ai-approach/blob/main/docs/strategy.md#what-this-means-for-your-next-contribution). Answer from the docs first. If the docs still leave a question open, guide the human to raise it in the Discord channel that ambassadors monitor.

1. Search for plugins that already do this job. An anchor alert means look for existing anchor-alert plugins, in the App Store and on GitHub.
2. Ask the human what they want this to do, specifically enough to compare with those plugins.
3. Report the overlap. If an existing plugin covers the job, review and improve that plugin. A new plugin, in its own repository, needs a clear reason. Say how much is already done.
4. Prefer starting in a plugin when in doubt. Use well-known paths and SI units. Use a v2 API for operations it covers; do not write those paths directly.
5. If a new path is needed, propose one that generalises beyond this boat and this device.
6. Request only the access needed. Handle missing and stale data. Do not expose the boat to the network without the boater’s explicit choice.
7. The README must say what it does, who it is for, and how to configure it. If the author will not maintain it, say so.
8. Wait. Do not scaffold until the human chooses.

When a pull request is opened against a repo that uses this approach, fill the strategy answers and apply the matching `goal:*` labels (`goal:stable-core`, `goal:trust`, `goal:every-boater`, `goal:developer-community`, `goal:boater-community`).

## README

Whenever you create or update `README.md`, check that it has both sections: what this repo is intended to do, and what it is not intended to do. This applies to a plugin and to a core subsystem. This is a hard gate. It is not complete, and not ready to publish, until both are answered. If either is missing or unclear, ask the human and fill it before you finish. Do not invent the answers.

On every interaction, including a code review or a code change, check that those two sections still match the code. If the code has drifted — an agent change or a human change — say so. Do not accept the drift quietly. Tell the human they are overstepping or broadening the scope, that the README may need an update, and that this may enter the scope of an existing plugin or a core subsystem. Raise it as something to address.

## Fill this file

Read the approach, then **this** repo. Replace the placeholders with facts about this codebase. Do not invent APIs, overlaps, or bans.

Show the filled `AGENTS.md` to the human. **Wait for confirmation** before treating it as law.

## Then the rest of the kit

After this index is confirmed, add the other files from [plugin kit](https://github.com/htool/signalk-ai-approach/blob/main/docs/plugin-kit.md) (`docs/architecture.md`, `docs/adr/`, `docs/features.md`, `docs/known-gaps.md`, `skills/…`) the same way: draft from this repo, show the human, wait.

**Also check** the tree for other AI-oriented markdown (`CLAUDE.md`, `GEMINI.md`, `llms.txt`, extra `AGENTS.md`, `.cursorrules`, `.cursor/rules/**`, `.github/copilot-instructions.md`, skill dumps). If any of those conflict with this index or the approach (dump the server, skip tests, a second growing prompt), **ask the human** before you add or rewrite kit files. Do not silently merge, delete, or prefer the other file.

Keep this file an index. Detail lives in `docs/` and skills, loaded on demand.

## Read first

1. [README.md](README.md) — scope card (job, in, out)
2. [docs/architecture.md](docs/architecture.md)
3. [docs/adr/](docs/adr/) — locked decisions for this plugin. Shared do/don’t lines are [rules](https://github.com/htool/signalk-ai-approach/blob/main/docs/rules.md). Open RFCs are not rules.
4. [docs/features.md](docs/features.md) — next pending slice only
5. [docs/known-gaps.md](docs/known-gaps.md) — do not invent these here
6. Then plugin source — never import `signalk-server` `src/`

## Overlap

| Repo | Role |
| --- | --- |
| This repo | <!-- what this repo owns --> |
| <!-- neighbour --> | <!-- what it owns instead --> |

If a slice cannot be done from these files, fix the docs. Do not grow the prompt.
