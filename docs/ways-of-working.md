# Ways of working

Draft for discussion with Teppo. Not final. An agent and a human should be able to follow the same page. Nothing here is decided until that discussion says so.

Direction lives in the [strategy](./strategy.md). This page is the practice: how a normal change is done, how scope is captured, and what happens when work would leave that scope.

Vibe coding and copilot-style contribution make it very easy to build something and ship it. On the server core, that arrives as a pull request, and the volume itself is the problem: a flood of low-effort PRs reaches the maintainers, aligned or not. On the plugin side there is no pull request into the core. A plugin lives in its own repository. The same speed makes a new plugin easier than a contribution to an existing one, and the result is plugin sprawl. A person who is not a developer then has to choose among them. Steer that work toward reviewing and improving an existing plugin, so the set stays smaller, working, and maintained.

Start from what the human wants, and why, and guide the work from there. Answer what you can from the markdown in this approach and in the repo in front of you. If a change conflicts with the existing data model, well-known paths, or a v2 API, say so before doing the work. If the docs still leave the question open, guide the developer to raise it in the Discord channel that ambassadors monitor. When the change is pushed, the submission includes why it is needed, which strategic goals it helps, and how far it stays inside scope. Help write those answers so they are there when it lands. On GitHub, apply the goal label for each goal the change helps, so maintainers can filter.

Each section says what it is for, then the practice.

## A normal change

Start from what the human wants, and why. Guide the developer from there. Before writing code, work through the contribution questions in the [strategy](./strategy.md#what-this-means-for-your-next-contribution):

1. Does this already exist?
2. Where does it belong?
3. Does it use the shared vocabulary?
4. Does a new path generalise?
5. Is it safe?
6. Will a boater understand it?
7. Will it be maintained?

Answer from the docs first. If a change conflicts with the existing data model, well-known paths, or a v2 API, say so before doing the work. If the answer is still unclear, raise it in the Discord channel that ambassadors monitor. That direction conversation is the deviation process at the end of this page when the work would leave the current scope.

On the server core, clone the repo, make the change, and open a pull request. The answers are part of the pull request when it is pushed. Help write them. The body uses [the pull request template](../.github/pull_request_template.md). It asks:

- Why this change is needed.
- What it is solving.
- How far this stays inside the current scope, and whether it conflicts with the existing data model, well-known paths, or a v2 API.
- Which strategic goals it helps (see labels below).

Apply the matching GitHub labels so the pull request is easy to filter:

| Goal | Label |
|---|---|
| A stable core, a thriving edge | `goal:stable-core` |
| Earn trust | `goal:trust` |
| Signal K for every kind of boater | `goal:every-boater` |
| A developer community that builds in the same direction | `goal:developer-community` |
| A boater community that helps itself | `goal:boater-community` |

If it helps none of them, say so in the pull request body. Do not invent a new goal label.

On a plugin, there is no pull request into the core. The plugin lives in its own repository. The same answers are part of the change when it is pushed. If an existing plugin already covers the job, review and improve that one.

## Capturing scope

It is important to create clarity around scope, to avoid overlap and gaps.

The statement lands in the README. That is where it is written, not the point of the practice. It applies to a plugin and to a core subsystem. Each one states what it does and what it does not do.

For a plugin, the common miss is plugin sprawl. It is easy to create another plugin that does the same job, in all kinds of ways. A person who is not a developer then has to choose among them. Look at the plugins already in that space. Review and improve one of them. A new plugin, in its own repository, needs a reason.

## Scope ownership

Scope needs ownership. Whenever you go over the boundary of that scope, you need to align with the person who is responsible for that scope. The map says what each part of Signal K is for, and who heads it, so a new piece of work can be checked against that part instead of against whoever happens to reply. A plugin does not need a separate appointment: the person who created it, and who owns the GitHub repo, is the owner. Core subsystems are named because they are not one person's repo. GitHub should follow the same map, or the written owners and the reviewers drift apart.

The [strategy](./strategy.md#the-core-and-the-plugins) lists what the core is for: connection management, data model management, APIs, plugin and webapp management, and authentication and access. The core is a focused contract, not a feature list. New functionality starts in a plugin and earns its way into the core by use. Ambassadors help people find the right place when the docs are not enough; raise those questions in the Discord channel they monitor.

Record who heads each part of Signal K.

- The plugin creator, the GitHub owner, is the de facto owner of that plugin.
- Teppo heads the focused core: the contract above, not every feature.
- Kees owns NMEA 2000 and CANboat.
- Name an owner for each other subsystem.
- Align the GitHub configuration (CODEOWNERS and related settings) with that map.

## Doc map

Each system has a scope: what it covers, and what it does not cover. Without that, one place gets used for work that belongs in another. A chat or a working copy is easy to mistake for the decision.

Where each kind of writing lives, and what it does not cover.

- This repo covers the source of truth for the AI approach and the landed strategy. It does not cover the live conversation.
- The [strategy](./strategy.md) covers direction for humans. The ways of working, rules, and templates cover clear instructions for people and agents.
- GitHub covers RFCs, pull requests, decisions, and goal labels on pull requests. It does not cover conversation, and it does not replace this repo as the source of truth.
- Discord covers conversation only, including questions that ambassadors monitor when the docs are not enough. It does not cover the source of truth, RFCs, or decisions.
- The Google Doc covers a working copy of the strategy narrative, round-tripped into [strategy.md](./strategy.md). It does not cover the source of truth once the page has landed.

## Open-ends triage

An unanswered question is not work by itself. Chasing every open end keeps old threads alive and hides the few that actually block. A blocking question gets an RFC or an issue sized to that question. The answer is written on the page that owns the topic, so it does not stay only in the thread.

- Ignore an open end unless it is blocking.
- When it is blocking, revive the RFC or open an issue sized to the question.
- When a question is answered, write the answer in the page that owns it.

## Strategy refresh

A strategy that nobody rereads stops matching the work. A fixed look, twice a year, is the start. The cadence stays adjustable so the rhythm can change without a new argument about whether to look at all.

Refresh the strategy twice a year. Keep that cadence adjustable.

## Deviation process

A change that leaves the current scope is not work to start yet. The conversation about direction happens first, and it has to stay visible. A private chat disappears, and the next person cannot see what was proposed or why it was allowed. The issue is the record. The template is filled first so the review starts from a complete proposal, not from a hunt for the missing facts. Discord only points at that issue, so the conversation does not become a second copy.

A deviation is a public, trackable GitHub issue. It is not a private chat.

The proposer fills the template before review:

- What the change is.
- Who it is for.
- How large that audience is.
- Which strategic goals it helps, or why it deviates from them.

Discord is only the asynchronous ping to that issue. Prefer the channel that ambassadors monitor.

The maintainer reviews the filled template. The review is not an interrogation.
