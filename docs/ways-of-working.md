# Ways of working

Draft for discussion with Teppo. Not final. An agent and a human should be able to follow the same page. Nothing here is decided until that discussion says so.

Vibe coding and copilot-style contribution make it very easy to build something and ship it. On the server core, that arrives as a pull request, and the volume itself is the problem: a flood of low-effort PRs reaches the maintainers, aligned or not. Alignment helps, and the strategic goals make in-direction and out-of-direction work easier to triage. On the plugin side there is no pull request. A plugin lives in its own repository. The same speed makes a new plugin easier than a contribution to an existing one, and the result is plugin sprawl. A person who is not a developer then has to choose among them. Steer that work toward reviewing and improving an existing plugin, so the set stays smaller, working, and maintained.

Start from what the human wants, and why, and guide the work from there. If a change conflicts with the existing data model or reference model, say so before doing the work. When the change is pushed, the submission includes why it is needed, which strategic goals it helps, and how far it stays inside scope. Help write those answers so they are there when it lands. Maintainers then have the information, spend less time asking in comments, and can see which work helps the strategic goals and which does not.

Each section says what it is for, then the practice.

## A normal change

Start from what the human wants, and why. Guide the developer from there. If the change conflicts with the existing data model or reference model, say so before doing the work. That direction conversation is the deviation process at the end of this page.

On the server core, clone the repo, make the change, and open a pull request. The answers are part of the pull request when it is pushed. Help write them. The body uses [the pull request template](../.github/pull_request_template.md). It asks:

- Why this change is needed.
- What it is solving.
- How far this stays inside the current scope, and whether it conflicts with the existing data model or reference model.
- Which strategic goals it helps.

On a plugin, there is no pull request into the core. The plugin lives in its own repository. The same answers are part of the change when it is pushed. If an existing plugin already covers the job, review and improve that one.

## Capturing scope

It is important to create clarity around scope, to avoid overlap and gaps.

The statement lands in the README. That is where it is written, not the point of the practice. It applies to a plugin and to a core subsystem. Each one states what it does and what it does not do.

For a plugin, the common miss is plugin sprawl. It is easy to create another plugin that does the same job, in all kinds of ways. A person who is not a developer then has to choose among them. Look at the plugins already in that space. Review and improve one of them. A new plugin, in its own repository, needs a reason.

## Scope ownership

Scope needs ownership. Whenever you go over the boundary of that scope, you need to align with the person who is responsible for that scope. The map says what each part of Signal K is for, and who heads it, so a new piece of work can be checked against that part instead of against whoever happens to reply. A plugin does not need a separate appointment: the person who created it, and who owns the GitHub repo, is the owner. Core subsystems are named because they are not one person's repo. GitHub should follow the same map, or the written owners and the reviewers drift apart.

Record who heads each part of Signal K.

- The plugin creator, the GitHub owner, is the de facto owner of that plugin.
- Teppo heads the slim core: capture and present only.
- Kees owns NMEA 2000 and CANboat.
- Name an owner for each other subsystem.
- Align the GitHub configuration (CODEOWNERS and related settings) with that map.

## Doc map

Each system has a scope: what it covers, and what it does not cover. Without that, one place gets used for work that belongs in another. A chat or a working copy is easy to mistake for the decision.

Where each kind of writing lives, and what it does not cover.

- This repo covers the source of truth. It does not cover the live conversation or the working draft.
- GitHub covers RFCs, pull requests, and decisions. It does not cover conversation, and it does not replace this repo as the source of truth.
- Discord covers conversation only. It does not cover the source of truth, RFCs, or decisions.
- The Google Doc covers a working copy, round-tripped into markdown in this repo. It does not cover the source of truth.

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
- Whether it helps the strategy or deviates from it.

Discord is only the asynchronous ping to that issue.

The maintainer reviews the filled template. The review is not an interrogation.
