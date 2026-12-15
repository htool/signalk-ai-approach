# Agents

This repo (server core or plugin): <!-- one sentence: job, and what it does not do. -->

Follow [Signal K AI approach](https://github.com/htool/signalk-ai-approach). The README explains the idea for people. Ensure that approach is current **once per session** (`main`: clone, `git pull`, or read on GitHub). Reuse what you already read in this session; re-check when [freshness](https://github.com/htool/signalk-ai-approach/blob/main/docs/workflow.md#1-freshness-do-not-reload-the-world-every-task) says so. Do not trust a previous chat’s copy with no check. Do not copy those pages into this tree. Do not load `signalk-server` `src/` unless this repo is the server, or a client contract is undefined.

Load only what the task needs — [What to load for this task](https://github.com/htool/signalk-ai-approach/blob/main/docs/workflow.md#what-to-load-for-this-task). When documents disagree, [Authority](https://github.com/htool/signalk-ai-approach/blob/main/docs/authority.md). Then this file and the kit below.

## Before you create anything

Do this before scaffolding a new plugin, and before adding functionality this repo does not already have. Do not create files, routes, or paths until the human answers.

1. Work through the [contribution questions](https://github.com/htool/signalk-ai-approach/blob/main/docs/strategy.md#what-this-means-for-your-next-contribution). Answer from the docs first. If still unclear, follow [Where to raise a question](https://github.com/htool/signalk-ai-approach/blob/main/docs/ways-of-working.md#where-to-raise-a-question). Do not contact people by name. If a place is marked **`[VERIFY — fill in]`**, leave it and say so.
2. Search for plugins that already do this job (App Store and GitHub). Ask the human what they want, specifically enough to compare. Report the overlap. If an existing plugin covers the job, review and improve that one. A new plugin needs a clear reason.
3. Wait. Do not scaffold until the human chooses.

When a pull request is opened against a repo that uses this approach, fill [the pull request template](https://github.com/htool/signalk-ai-approach/blob/main/.github/pull_request_template.md) and apply the matching `goal:*` labels from that template.

## README

Whenever you create or update `README.md`, check that it has both sections: what this repo is intended to do, and what it is not intended to do. This applies to a plugin and to a core subsystem. This is a hard gate. It is not complete, and not ready to publish, until both are answered. If either is missing or unclear, ask the human and fill it before you finish. Do not invent the answers.

On every interaction, including a code review or a code change, check that those two sections still match the code. If the code has drifted — an agent change or a human change — say so. Do not accept the drift quietly. For a plugin: follow [plugin scope change](https://github.com/htool/signalk-ai-approach/blob/main/docs/ways-of-working.md#plugin-scope-change). For work that ventures into core territory: follow [deviation process (core)](https://github.com/htool/signalk-ai-approach/blob/main/docs/ways-of-working.md#deviation-process-core).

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
