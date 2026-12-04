# Ways of working

Draft. Not final. An agent and a human should be able to follow the same page. Nothing here is decided until maintainers confirm it.

Direction lives in the [strategy](./strategy.md). The human-facing problem statement is in the [README](../README.md#the-problem). This page is the practice only: how a normal change is done, how scope is captured, and what happens when work would leave that scope.

Places marked **`[VERIFY — fill in]`** are not settled. Do not invent a Discord channel, a person, or a GitHub handle to fill them. Leave the marker, and raise the gap as a docs fix.

Each section says what it is for, then the practice.

## Where to raise a question

Answer from the docs first. Do not contact people by name.

If it is still unclear:

1. Open a GitHub issue on the repository that owns the topic (specification, `signalk-server`, or the plugin). That is the durable record.
2. For a short conversation that is not yet an issue: post in Discord **`[VERIFY — fill in: channel name and link for direction / contributor questions]`**. Server invite: [Signal K Discord](https://discord.gg/uuZrwz4dCS). Do not use `#help` for this (that is support; the invite lands there).

Do not invent the channel. If the marker is still unfilled, open the GitHub issue and say in the issue that the Discord channel for this kind of question still needs to be named in these docs.

## A normal change

Start from what the human wants, and why. Before writing code, work through the [contribution questions in the strategy](./strategy.md#what-this-means-for-your-next-contribution). Answer from the docs first. If still unclear, follow [Where to raise a question](#where-to-raise-a-question).

- Work that would put plugin behaviour into the **core** → [Deviation process (core)](#deviation-process-core).
- Plugin **scope creep or overlap** → [Plugin scope change](#plugin-scope-change).

On the server core, clone the repo, make the change, and open a pull request. The answers are part of the pull request when it is pushed. Help write them. Use [the pull request template](../.github/pull_request_template.md): why, what it solves, scope, and which strategic goals it helps. Apply the matching `goal:*` labels listed in that template (names of the goals are in the [strategy](./strategy.md#how-well-get-there-five-strategic-goals)). If it helps none of them, say so. Do not invent a new goal label.

On a plugin, there is no pull request into the core. The same answers are part of the change when it is pushed. If an existing plugin already covers the job, review and improve that one.

## Capturing scope

It is important to create clarity around scope, to avoid overlap and gaps.

The statement lands in the README. That is where it is written, not the point of the practice. It applies to a plugin and to a core subsystem. Each one states what it does and what it does not do.

For a plugin, the common miss is creating another plugin for the same job. Look at the plugins already in that space. Review and improve one of them. A new plugin, in its own repository, needs a reason.

## Scope ownership

Scope needs ownership. Whenever you go over the boundary of that scope, align through the place that owns it: a GitHub issue on that repository, and CODEOWNERS when the repo has them. Do not route questions to people by name.

What the **core** is for is defined in the [strategy](./strategy.md#the-core-and-the-plugins). New functionality starts in a plugin and earns its way into the core by use. When the docs are not enough, follow [Where to raise a question](#where-to-raise-a-question).

Record ownership as repositories and CODEOWNERS, not as personal names in these docs.

- A plugin: the GitHub repository that publishes it. The repo owner / CODEOWNERS are the contact surface.
- Focused core: issues on [`SignalK/signalk-server`](https://github.com/SignalK/signalk-server). **`[VERIFY — fill in: CODEOWNERS or maintainer team link]`**.
- NMEA 2000 / CANboat: issues on the owning repos. **`[VERIFY — fill in: repo links and CODEOWNERS]`**.
- Each other subsystem: **`[VERIFY — fill in: repo + CODEOWNERS or issue tracker]`**.
- Align GitHub CODEOWNERS with that map once the map is filled.

## Doc map

Each system has a scope: what it covers, and what it does not cover. Without that, one place gets used for work that belongs in another. A chat or a working copy is easy to mistake for the decision.

- This repo covers the source of truth for the AI approach and the landed strategy. It does not cover the live conversation.
- The [strategy](./strategy.md) covers direction for humans. This page, rules, and templates cover clear instructions for people and agents.
- GitHub covers RFCs, pull requests, decisions, and goal labels on pull requests. It does not cover conversation, and it does not replace this repo as the source of truth.
- Discord covers conversation only when the docs are not enough (channel: see [Where to raise a question](#where-to-raise-a-question)). It does not cover the source of truth, RFCs, or decisions.
- The Google Doc covers a working copy of the strategy narrative, round-tripped into [strategy.md](./strategy.md). It does not cover the source of truth once the page has landed.

## Open-ends triage

An unanswered question is not work by itself. Chasing every open end keeps old threads alive and hides the few that actually block.

- Ignore an open end unless it is blocking.
- When it is blocking, revive the RFC or open an issue sized to the question.
- When a question is answered, write the answer in the page that owns it.

## Strategy refresh

Refresh the [strategy](./strategy.md) twice a year. Keep that cadence adjustable.

## Plugin scope change

This is for a plugin that would grow past its README contract, or that would overlap another plugin. It is not the core deviation process.

Stop and verify that the broader scope is the intent. Ask the human clearly: is this meant to widen what this plugin does, or to enter territory another plugin already covers? If it is not the intent, keep the work inside the current README and do not add the extra behaviour.

If it is the intent:

1. Prefer improving the existing plugin that already covers the job, when the overlap is real.
2. Update this plugin’s README in the same change: what it is intended to do, and what it is not intended to do, so the written scope matches the code.
3. Say in the change or pull request that the scope was widened on purpose, and what overlaps were checked.

Do not leave the README behind the code.

## Deviation process (core)

Only for work that ventures into **core** territory (see [strategy: the core and the plugins](./strategy.md#the-core-and-the-plugins)): putting functionality into the server that should stay a plugin, or changing the core contract beyond what the current scope allows. Ordinary plugin scope creep is [Plugin scope change](#plugin-scope-change).

A change into core territory is not work to start yet. The conversation about direction happens first, and it has to stay visible. A private chat disappears. The issue is the record.

A core deviation is a public, trackable GitHub issue on the owning core repo (usually `signalk-server` or the specification). It is not a private chat.

The proposer fills the template before review:

- What the change is.
- Who it is for.
- How large that audience is.
- Why it belongs in the core rather than starting as a plugin.
- Which strategic goals it helps, or why it deviates from them.

Discord is only the asynchronous ping to that issue. Use the channel in [Where to raise a question](#where-to-raise-a-question) once it is filled in. Until then, the GitHub issue is enough.

The maintainer reviews the filled template. The review is not an interrogation.
