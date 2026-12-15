# Ways of working

Purpose: practice for developers and AI agents working on the server core and on plugins.

**In scope:** Where to raise a question; a normal change; capturing scope; scope ownership; where writing lives when you contribute; blocking open ends on a change; plugin scope change; core deviation process.

**Not this page:** Maintaining or refreshing the strategy narrative — that lives in [strategy](./strategy.md).

**Draft.** Maintainers have not confirmed every section yet. Markers like **`[VERIFY — fill in]`** are intentional gaps (Discord channel, CODEOWNERS links). They are not abandoned edits. Do not invent a Discord channel, a person, or a GitHub handle to fill them. Leave the marker, raise a docs fix, or open a GitHub issue that notes the gap.

Each section says what it is for, then the practice.

## Where to raise a question

Answer from the docs first. Do not contact people by name.

If it is still unclear:

1. Open a GitHub issue on the repository that owns the topic (specification, `signalk-server`, or the plugin). That is the durable record.
2. For a short conversation that is not yet an issue: post in Discord **`[VERIFY — fill in: channel name and link for direction / contributor questions]`**. Server invite: [Signal K Discord](https://discord.gg/uuZrwz4dCS). Do not use `#help` for this (that is support; the invite lands there).

If the Discord marker is still unfilled, open the GitHub issue and say there that the channel still needs naming in these docs.

## A normal change

Start from what the human wants, and why. Work through the [contribution questions](./strategy.md#what-this-means-for-your-next-contribution) before writing code. Answer from the docs first. If still unclear, follow [Where to raise a question](#where-to-raise-a-question).

- Work that would put plugin behaviour into the **core** → [Deviation process (core)](#deviation-process-core).
- Plugin **scope creep or overlap** → [Plugin scope change](#plugin-scope-change).

**Core:** clone, change, open a pull request. Put the answers in the PR. Use [the pull request template](../.github/pull_request_template.md): why, what it solves, scope, and which strategic goals it helps. Apply the matching `goal:*` labels (names in the [strategy](./strategy.md#how-well-get-there-five-strategic-goals)). If it helps none of them, say so. Do not invent a new goal label.

**Plugin:** there is no PR into the core. Put the same answers in the change when it is pushed. If an existing plugin already covers the job, review and improve that one.

## Capturing scope

State what the thing does and what it does not do. Write that in the README — for a plugin or a core subsystem.

For plugins, the common miss is another repo for the same job. Look at what already exists. Prefer improve over invent. A new plugin needs a reason.

## Scope ownership

When you cross a scope boundary, align on the place that owns it: a GitHub issue on that repository, and CODEOWNERS when the repo has them. Do not route questions to people by name.

What the **core** is for is in the [strategy](./strategy.md#the-core-and-the-plugins). New functionality starts in a plugin and earns its way into the core by use. When the docs are not enough, follow [Where to raise a question](#where-to-raise-a-question).

Record ownership as repositories and CODEOWNERS, not personal names in these docs.

- A plugin: the GitHub repository that publishes it. The repo owner / CODEOWNERS are the contact surface.
- Focused core: issues on [`SignalK/signalk-server`](https://github.com/SignalK/signalk-server). **`[VERIFY — fill in: CODEOWNERS or maintainer team link]`**.
- NMEA 2000 / CANboat: issues on the owning repos. **`[VERIFY — fill in: repo links and CODEOWNERS]`**.
- Each other subsystem: **`[VERIFY — fill in: repo + CODEOWNERS or issue tracker]`**.
- Align GitHub CODEOWNERS with that map once the map is filled.

## Where writing lives

When you contribute, do not treat chat as the record.

- Direction for humans: [strategy](./strategy.md).
- Practice for core and plugins: this page, [rules](./rules.md), and the templates.
- RFCs, pull requests, decisions, and `goal:*` labels: GitHub.
- Short conversation when the docs are not enough: Discord (see [Where to raise a question](#where-to-raise-a-question)). Not the place for the durable decision.

## Open ends on a change

An unanswered question is not work by itself. Do not chase every open end while building a feature.

- Ignore an open end unless it blocks this change.
- When it blocks, open or revive a GitHub issue or RFC sized to that question on the owning repo.
- When it is answered, write the answer where that topic lives (README scope, plugin ADR, or a settled decision/rule) — not only in the chat thread.

## Plugin scope change

For a plugin that would grow past its README contract, or overlap another plugin. Not the core deviation process.

Stop and check intent with the human: widen this plugin, or enter territory another plugin already covers? If not the intent, keep the work inside the current README.

If it is the intent:

1. Prefer improving the existing plugin that already covers the job, when the overlap is real.
2. Update this plugin’s README in the same change so written scope matches the code.
3. Say in the change or pull request that the scope was widened on purpose, and what overlaps were checked.

Do not leave the README behind the code.

## Deviation process (core)

Only for work that ventures into **core** territory (see [strategy: the core and the plugins](./strategy.md#the-core-and-the-plugins)): putting functionality into the server that should stay a plugin, or changing the core contract beyond current scope. Ordinary plugin scope creep is [Plugin scope change](#plugin-scope-change).

Do not start coding yet. Direction first, in public. A private chat disappears; the issue is the record.

Open a trackable GitHub issue on the owning core repo (usually `signalk-server` or the specification). The proposer fills this before review:

- What the change is.
- Who it is for.
- How large that audience is.
- Why it belongs in the core rather than starting as a plugin.
- Which strategic goals it helps, or why it deviates from them.

Discord is only an asynchronous ping to that issue. Use the channel in [Where to raise a question](#where-to-raise-a-question) once it is filled in. Until then, the GitHub issue is enough.

The maintainer reviews the filled template. The review is not an interrogation.
