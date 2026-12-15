# Signal K: From Developer Toolkit to Every Boater's Data Platform

Purpose: strategic direction for the people who build Signal K.

**In scope:** Mission and story; what we stand for; how we decide; the five strategic goals; choices we favour; contribution questions; the road ahead; how this narrative is maintained. Written for humans. Practice for core and plugin work is in [ways of working](./ways-of-working.md).

Status: Draft v0.2 · November 2026. Builds on: Signal K — Mission, Vision & Strategy (draft, METS 2026 follow-up). Companion: Signal K for boaters.

Working copy: [Google Doc](https://docs.google.com/document/d/1WAfQwcqM_rFgg0rZVYggE5QSKCWpRXgHA63kWelCy-g/edit). This page is the repo copy. Once landed, this markdown is the source of truth; the Google Doc is the working copy for edits, round-tripped back here.

## How to read this

This is the story of where Signal K is going and why. It is written for everyone who builds Signal K: server, specification and API developers, plugin and webapp authors, and the AI assistants that increasingly write code alongside them.

It answers four questions:

1. Where we came from?
2. What is changing around us?
3. Where are we going, and why does it matter?
4. How will we get there, and what does that mean for your next contribution?

If you only read one section, read [What this means for your next contribution](#what-this-means-for-your-next-contribution).

### Five goals at a glance

| Goal | One line | Label |
|---|---|---|
| 1. Stable core, thriving edge | Focused core; capability lives in plugins | `goal:stable-core` |
| 2. Earn trust | Security, reliability, visible plugin quality | `goal:trust` |
| 3. Every kind of boater | Useful from the first hour, without a terminal | `goal:every-boater` |
| 4. Developer community | Same direction for people and AI assistants | `goal:developer-community` |
| 5. Boater community | Peers help peers; setups feed the roadmap | `goal:boater-community` |

Full write-up: [How we'll get there](#how-well-get-there-five-strategic-goals).

## Where we came from

Signal K exists to unlock all the data there is on a modern boat and what is needed to operate one.

Every boat is a small floating network. Depth, wind, position, batteries, tanks, engines, autopilot, AIS, cameras, bilge pumps: the data is all there. For most of boating history it has been locked inside closed protocols, proprietary displays and brand ecosystems that decide what you may see, where you may see it and what you may build with it.

We began in 2014, when a handful of developers working on separate projects realised they were all solving the same problem. Instead of each coming up with private formats and architectures to solve the same problem, they agreed on a shared, open one, and named it after the signal flag K: I wish to communicate with you. We never set out to fully replace NMEA. NMEA remains the language of the instrument bus; Signal K is the language of software, networks and the internet that brings all the data together and can host its application.

Twelve years later, the foundations still hold:

- One shared vocabulary. Well-known paths, SI units, every value carrying its source and timestamp with associated metadata.
- Open web technology. JSON, HTTP and WebSockets, so any browser, phone or program can use the data.
- Modest hardware. It runs on a Raspberry Pi, a Victron GX device, a NAS or a laptop as well as in the cloud.
- A focused core and an open ecosystem. A server and APIs at the centre, with hundreds of plugins and webapps around it, available to every installation.

Signal K is open and independent. It is not controlled by any manufacturer or business, and we intend to keep it that way. It has no single owner; it is built by boaters and developers all over the world, for boaters. Manufacturers are welcome with open arms, as contributors, integrators and sponsors, on the same open terms as everyone else.

**Our mission:** Signal K exists so that boaters and developers can freely use and share all the relevant marine data. It integrates data from any source into one free, open standard and provides the ecosystem to put that data to work.

## The world we're in: what has changed

Signal K succeeded on its own terms. It became the open data hub of choice for technically minded sailors and powerboaters and a platform with a lively plugin ecosystem. That success, and the arrival of AI, have changed the game.

### AI makes code cheap, and makes direction precious

AI-assisted coding has lowered the barrier to writing a plugin or a server change to almost zero. That is wonderful: more people can scratch their own itch. But the bottleneck has moved. Writing code is cheap; review, maintenance, coherence and trust are not. Core maintainers spend more time redirecting well-meant contributions that solve the right problem in the wrong place. The plugin App Store fills with plugins that overlap, compete or quietly stop being maintained.

### AI-built solutions need a shared language

More and more marine software will be written by, or with, AI, and more of it will reason about the boat: assistants that answer "can we make the harbour before dark on this battery?", agents that watch for anomalies, tools that turn a vague wish into a working dashboard. All of them need the same thing: a shared, open data model, open protocols and rich metadata that say what a value means, what unit it is in, where it came from and when it is stale. That is exactly what Signal K has been building. Without a common foundation, every AI-produced solution invents its own private mapping, and we are back to 2014.

### Closed protocols are losing their grip

AI-powered reverse engineering is rapidly lowering the cost of integrating with closed products and protocols. A proprietary battery monitor, a fridge controller or a manufacturer-specific NMEA 2000 message that once took a dedicated hacker months to decode can now be understood in minutes or hours. The question is no longer whether a device can be integrated, but where the integration should land. When it lands in Signal K, mapped to well-known paths, that device instantly works with every Signal K app, dashboard, alarm and logger. Every integration makes the whole ecosystem more valuable, and every device becomes more valuable for being part of it. This is also the Signal K upside to manufacturers: open interfaces and integrations make their products fit the whole, with correct and documented features.

### Boaters are not developers, and Signal K still assumes they are

For most boaters, getting started means a Linux install, Node.js versions, a configuration screen full of unfamiliar terms and an App Store with hundreds of options and no clear starting point. Signal K is powerful once you've climbed the learning curve, but out of the box it does not deliver its full potential. The boaters who would benefit most are often the least able to get there.

### Trust is now the price of admission

Signal K increasingly sits next to things that matter: navigation, autopilots, alarms and bilge pumps. More and more, it is also reachable from outside the boat. That raises the stakes on three fronts: security, reliability and the boater's control over their data. Security reports against the server, the plugins and the libraries they depend on are growing. Plugins run with broad access and often perform critical functions, yet the core has little say over their quality. A boater has no easy way to tell a well-maintained plugin from an abandoned experiment. If Signal K is going to be trusted with more of the boat, it must earn that trust deliberately, in the core and in the ecosystem around it.

### The data model alone is not the whole contract

We learned this with API v1. A shared tree of paths is a great vocabulary for instrument data, but it cannot describe operations. When several plugins write the same related paths, the result is inconsistent data, and for navigation inconsistent data is dangerous. The v2 APIs (Course, Resources, Autopilot, Weather, History, Radar, Notifications) answer this with clear, operation-based contracts and provider plugins. The direction is right; the job is to finish it and make it the obvious path for everyone.

## Where we're going

Signal K is the go-to open platform for a boat's data, trusted by every kind of boater, from simple monitoring to navigation, automation and beyond. It is the shared language that boats, apps and AI use to understand each other. Because every boat and every boater is different, it works with any brand, and boaters are free to choose and combine the equipment and apps that suit them best.

Picture it in five years:

- A cruising couple installs Signal K, answers three questions about their boat, and has a working dashboard, anchor alarm and battery monitor in the first hour, without any manual configuration.
- A racing navigator builds a performance stack from well-defined APIs, knowing that every plugin computing course data agrees on what great circle and rhumb line mean.
- A tinkerer points an AI assistant at an undocumented device, decodes its protocol over a weekend and publishes a plugin that maps it to well-known paths. By Monday, every Signal K dashboard, logger and alarm can use it.
- A plugin author, helped by an AI assistant that has read our guidance, finds the existing plugin that almost does what they need, improves it instead of forking it, and knows how it is being used.
- An onboard AI assistant answers a skipper's question correctly, either from the data it reads, where units, sources, timestamps and staleness are all explicit, or by putting the installed plugins to work, each of which describes what it can do.
- A newcomer asks a question on the forum and gets an answer from another boater, not from the handful of people who maintain the core.

Behind all of them sits the same quiet infrastructure: a stable core that does few things very well, and a healthy ecosystem that does everything else.

### Why it matters

Because the boat is yours, and so is its data. Open data means you are not forced to replace a working chartplotter to get a new feature, not locked out of your own engine hours, and not dependent on a single vendor's roadmap or business model. It means a boat can be maintained, understood and improved by the people who sail it. And in an age of AI, it means the intelligence built on top of boat data is built on an open foundation that the community owns, not on a proprietary one that someone else controls.

Signal K should set the standard: the default answer to "how do I get my boat's data into software?"

## What we stand for

These principles don't change when the roadmap does. Every strategic goal and every contribution must respect them.

- **Open and community-owned.** The specification and the software are free and open source, mostly under Apache 2.0. Ownership lies with the community; anyone can propose improvements.
- **Independent.** Signal K is not controlled by any manufacturer, business or institution, and is not tied to specific hardware. Manufacturers are welcome to take part, on open terms.
- **Universal.** One data model represents boat data from any source, so any plugin, app, device or AI can use it without knowing where it came from.
- **Built on modern technologies.** We use common, internet-friendly technology. If a web developer can't pick it up, we've made it too hard.
- **Meaning travels with the data.** Units, sources, timestamps and metadata are part of the value, not an afterthought. That is what makes data trustworthy to people and machines alike.
- **The boater's data, the boater's choice.** Data stays on the boat unless the boater decides otherwise. Anything that leaves the boat is visible and opt-in.
- **Shared input before invention.** Shared meaning is our most valuable asset. We discuss before we build, and we prefer extending what exists over creating a parallel version.
- **Backwards compatible.** Existing boats and apps keep working. The default is add; we don't break, unless necessary to make progress or fix previous mistakes, and even then take effort to ease the upgrade paths.
- **Volunteer-led, sustainably.** Maintainer time is the scarcest resource we have. We design processes, tooling and code to respect it.

## How we decide

### The data model

Additions to the data model must fit what is already there and should not be shaped only by the immediate use case. A good addition generalises: it considers other boats, other devices and future needs, so the path still makes sense in five years.

Day-to-day changes follow the normal open-source flow: issue, pull request, review, merge and publish. Bigger changes and additions are proposed as an RFC issue or a pull request, which is how we gather input from the community before deciding. In practice, one or two maintainers make the final call.

### Ambassadors

Maintainer time is limited, so we share the load. Ambassadors are experienced community members who help others find their way: they answer questions, point developers to existing work and the right place for a change, and help keep contributions in line with this strategy. An ambassador can also take the lead on one part of the roadmap.

How to reach them without using personal names is in [Where to raise a question](./ways-of-working.md#where-to-raise-a-question).

### The core and the plugins

The server's core responsibilities are:

- Connection management: getting data in and out over the supported protocols and transports.
- Data model management: the shared state, sources and priorities, metadata and staleness.
- APIs: the contracts that apps and plugins build on.
- Plugin and Web application management: App store, installing and uninstalling, configuration management.
- Authentication, authorisation and access management.

There is no simple checklist for what else belongs in the core, and the default answer is: not the core. New functionality starts life in a plugin. If it proves itself and makes sense as shared infrastructure, it, or parts of it such as new resource types, can be brought into the server later. Things earn their way into the core by use; they are not designed into it up front.

### v1 and v2

API v1 stays for backwards compatibility; there are no plans to deprecate it. Plain v1 deltas remain the way to carry instrument data for the foreseeable future. v2 is about APIs: operation-based contracts with clear path ownership for things like course, resources and autopilot. If your plugin performs an operation that a v2 API covers, use the API instead of writing its paths directly.

## How we'll get there: five strategic goals

### Goal 1 — A stable core, a thriving edge

Keep the core (data model, server, APIs) a focused, stable, trustworthy infrastructure. Let functionality live in plugins.

The core is a contract, not a feature list. It defines the shared vocabulary, the APIs and their semantics, security and access control, and the plumbing every installation needs. Functionality such as calculations, integrations, alarms, logging, cloud links and user interfaces belongs in plugins and webapps. Provider plugins sit in between: the core defines the contract, plugins implement it for specific hardware or storage.

This keeps the core reviewable by a small group of maintainers while the ecosystem grows without limit. It also makes Signal K the natural landing place for every new integration, whether hand-written or AI-assisted: map the device to well-known paths and it joins the whole ecosystem at once.

Rich, accurate metadata (units, descriptions, zones, update contracts, timeouts) is part of the core contract. It is what makes Signal K data usable by people, apps and AI without guesswork.

**Success looks like:** fewer, more deliberate core changes; stable API contracts across releases; new capability arriving as plugins against existing APIs; well-known paths that cover what boaters actually have on board.

**GitHub label:** `goal:stable-core`

### Goal 2 — Earn trust

Make Signal K, core and plugins alike, secure and reliable, so boaters can trust it with their data and their systems.

Trust is built on several layers:

- A hardened core: secure defaults, a disciplined dependency policy and fast handling of reported vulnerabilities.
- Isolation where it helps: containerised installs and isolated plugin runtimes such as WebAssembly, with declared capabilities so a plugin only gets what it asks for.
- Visible quality signals: boaters should be able to see whether a plugin is maintained, widely used and compatible with their server version.
- A path for abandoned plugins: a way for the community to adopt, fix or retire plugins whose authors have moved on.

We need to be honest about responsibility. The core team cannot guarantee every plugin. What we can do is make the safe path the easy path and make risk visible.

**Success looks like:** security issues resolved quickly and transparently; boaters able to judge a plugin before installing it; a broken plugin that cannot take the whole system down.

**GitHub label:** `goal:trust`

### Goal 3 — Signal K for every kind of boater

Offer Signal K in forms that fit different kinds of boaters and use cases, useful from the first hour.

The step change is from a toolkit you assemble to a solution you choose:

- A universal installer that sets up Signal K safely, in a container, on common platforms.
- Plugin packs that bundle tested combinations of plugins and webapps for a persona or use case, such as liveaboard cruiser, day sailor, racer, powerboat, or monitoring an unattended boat.
- Self-configuring plugins that detect the data and plugins already present and configure themselves sensibly.
- Better discovery: clear plugin documentation, categories and quality signals, so finding the right plugin is easy.

**Success looks like:** a non-developer reaches something useful without a terminal; the most common use cases are covered by a pack; the App Store helps people choose rather than overwhelming them.

**GitHub label:** `goal:every-boater`

### Goal 4 — A developer community that builds in the same direction

Guide developers, and their AI assistants, through the whole life of a plugin: designing it, writing it, publishing it, maintaining it and learning how it is used.

In a world where code is cheap, guidance is leverage. Every hour spent making the right path obvious saves many hours of review and redirection later.

- Examples and templates: working plugins and empty starters that show the right way to use the APIs.
- AI skills and contributor guidance: machine-readable guidance that helps AI assistants use the core correctly, and carries the soft skills too: search for existing work, discuss before forking, follow the core-versus-plugin split, generalise data model proposals.
- Integration guidance: how to bring a newly decoded device or protocol into Signal K the right way, mapped to well-known paths with proper metadata.
- Feedback loops: opt-in, privacy-respecting telemetry so developers and maintainers know which platforms, versions and plugins are actually in use.
- Ambassadors: experienced community members who guide developers and help them find the right place for their contribution.

**Success looks like:** fewer duplicate plugins; contributions that need less course correction; plugin authors who know how their work is used.

**GitHub label:** `goal:developer-community`

This approach repository is Goal 4 work: clear instructions so people and AI agents build in the same direction.

### Goal 5 — A boater community that helps itself

Build a thriving community where boaters connect, share and help each other.

Signal K cannot offer commercial-style support, and it shouldn't try. What it can do is foster a community where boaters find inspiration, share their setups, answer each other's questions and tell developers what they actually need. That community is also the best source of insight into which packs to build and which problems matter most.

**Success looks like:** questions answered by peers; shared real-world setups people can copy; boaters' needs feeding directly into the roadmap.

**GitHub label:** `goal:boater-community`

## Choices we make

Strategy is as much about what we say no to. When in doubt, we favour:

| We favour… | …over |
|---|---|
| A focused, stable core | Building each and every feature into the server |
| Starting in a plugin and graduating when proven | Speculative design hardcoded into the core |
| Cooperating and improving an existing plugin | Publishing a confusing near-duplicate |
| Discussing a change before building it | Opening a large surprise PR |
| Generalised well-known paths that fit the existing model | Paths shaped around one particular device or use case |
| SI units and explicit metadata | Random units with no human documentation |
| v2 APIs with clear ownership for operations | Several plugins with similar but different operations |
| Integrating closed devices into the open model | Device-specific silos |
| Curated packs and good defaults | Endless choice with no guidance |
| Safe by default, opt-in for exposure | Convenience that silently opens the boat |
| Data on the boat, shared by the boater's choice | Data collection by default |
| Backwards compatibility for existing users | Breaking changes for elegance |
| Breaking changes when needed | Absolutely no changes to maintain backwards compatibility |

## What this means for your next contribution

Before you or your AI assistant write code, ask:

1. **Does this already exist?** Search the documentation, App Store, GitHub and the forums; consult an AI (Signal K is pretty well known to them). If something does most of what you need, improve it.
2. **Where does it belong?** If the answer is not obvious from the docs, follow [Where to raise a question](./ways-of-working.md#where-to-raise-a-question). Start with a plugin when in doubt. Use existing services and patterns.
3. **Does it use the shared vocabulary?** Use well-known paths and SI units, with proper metadata. Use v2 APIs for operations like course, resources and autopilot rather than outputting their paths directly.
4. **Does a new path generalise?** If you need a path that doesn't exist, propose one that fits the existing model and would also serve the next boat and the next device. For larger additions, open an RFC issue or PR.
5. **Is it safe?** Request only the access you need, handle missing and stale data (null means missing), and never expose the boat to the network without the boater's explicit choice.
6. **Will a boater understand it?** Write a README that says what it does, who it is for and how to configure it. Use pictures and graphs to illustrate what it does.
7. **Will it be maintained?** If you can't commit to that, say so, and make it easy for someone else to take over. Publishing one-off solutions that you never deprecate become noise that accumulates.

The [ways of working](./ways-of-working.md) turn these questions into the practice for a normal change and a pull request.

## The road ahead

The roadmap turns the five goals into concrete work. It will change as we learn; the goals above should not change often. Track that work as evergreen parent issues and ranked subgoals — see [Goal tracking](./goal-tracking.md) (including [Setup](./goal-tracking.md#setup)).

| Strategic goal | Next steps |
|---|---|
| Stable core, thriving edge | Complete the v2 API set (Notifications and beyond); improve metadata coverage; plan the move of default functionality into plugin packs; complete switch to server repository as the source of truth for specification, well-known paths and API, including publishing the documentation in a single place |
| Earn trust | Security and dependency policy; plugin quality and maintenance signals; adoption or retirement path for abandoned plugins; isolated plugin runtimes |
| Every kind of boater | Universal container-based installer; persona and use-case plugin packs; self-configuring plugins; improved App Store discovery |
| Developer community | Examples and templates; AI skills and contributor guidance; device integration guide; README standards; opt-in telemetry for server and plugins in use |
| Boater community | Shared setups and inspiration; peer support; telemetry-informed packs |

## Maintaining this strategy

Refresh this narrative twice a year. Keep that cadence adjustable. Round-trip edits from the Google Doc working copy into this page; do not leave the working copy as a second source of truth.

Signal K: I wish to communicate with you.
