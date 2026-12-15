# Open Signal K RFCs

Purpose: index of Signal K RFCs that are not decided yet.

**In scope:** One entry per open RFC with enough summary that an agent can tell whether the change touches that contract. How to search for them. Where to file one (repo that owns the contract).

The GitHub issue is the full text. When an RFC is accepted or rejected, write the outcome in [Decisions](./decisions.md), add the [rule](./rules.md), and delete the entry here. A contract other plugins will share is an RFC, even when the issue is filed on a plugin repo. Open RFCs are not rules — see [Authority](./authority.md).

## How to find them

RFCs are not all in `SignalK/specification`. File one in the repo that owns the contract: the specification for the data model, `signalk-server` for a server API, a plugin repo when that plugin is where the shared contract starts.

Search before proposing or implementing a shared contract:

```
gh search issues --owner SignalK "RFC in:title" --state open
```

Older specification RFCs also carry the `RFC` label. A title that only cites some other standard (for example “RFC 6901”) is not a Signal K RFC. Skip it.

This list lags unless someone updates it. If the search hits an issue that is not listed here and is not already in [Decisions](./decisions.md), add an entry with a useful summary in the same change. Do that before writing code against it.

## Already decided, issue still open

Do not add these back. GitHub still shows them open. The ADR is in [Decisions](./decisions.md).

| Issue | ADR |
|---|---|
| [specification#442](https://github.com/SignalK/specification/issues/442) | A change request is a PUT |
| [specification#685](https://github.com/SignalK/specification/issues/685) | Signed athwartships quantities are positive to starboard |

## Specification

### [specification#264](https://github.com/SignalK/specification/issues/264) — RFC 0001: equipment associations (since 2016-09)

Proposes a way to declare associations between equipment that the tree hierarchy cannot express (many-to-many and cross-domain links). Motivation includes engines and alternators, pumps that are both tank and electrical loads, hydraulics, plumbing, and hybrid propulsion. Relevant if the work needs to relate two Signal K paths or devices that are not parent/child in the schema.

### [specification#293](https://github.com/SignalK/specification/issues/293) — RFC 0004: entertainment (draft, since 2016-11)

Would add an `entertainment` group under a vessel for audio/video streams and control, shaped around Fusion and stock NMEA 2000 entertainment PGNs. There is still no `entertainment` group in the schema. [#296](https://github.com/SignalK/specification/pull/296) closed unmerged. Relevant for media/source plugins or path inventing under entertainment.

### [specification#294](https://github.com/SignalK/specification/issues/294) — RFC 0005: streaming over a range of transports (draft, since 2016-11)

Draft on carrying Signal K deltas, notifications and actions consistently over transports beyond the usual WebSocket path (for example MQTT where subscription filtering matters), preferring open standards. Relevant if the work invents a new wire transport or assumes one transport is enough for devices through browsers.

### [specification#297](https://github.com/SignalK/specification/issues/297) — RFC 0006: device data model (since 2016-11)

Federated meta-model so a device can describe the data and commands it offers without a central registry of every device type, aiming at config-light integration. Relevant for device discovery, self-describing sensors, or a private device schema that other apps would need to learn.

### [specification#305](https://github.com/SignalK/specification/issues/305) — RFC 0007: no-server Signal K (experimental, since 2016-12)

Experimental look at a Signal K subset brokered by off-the-shelf cloud/MQTT/WS/REST software instead of the usual server. Explicitly not for inclusion as-is. Relevant only if the design assumes Signal K without `signalk-server`.

### [specification#331](https://github.com/SignalK/specification/issues/331) — RFC 0008: alternator placement (since 2017-02)

Alternators started under propulsion (NMEA PGN 127489), but boats have multiple alternators, non-propulsion drivers, and richer fields (current, field, temperature, faults). `electrical.alternators` is already decided ([Decisions](./decisions.md)); how an alternator links to `propulsion` is not. Relevant for electrical/charging paths or engine–alternator relationships.

### [specification#441](https://github.com/SignalK/specification/issues/441) — RFC 0009: digital switching (since 2018-02)

Schema for digital switching (on/off and dimmers), e.g. EmpirBus-style NMEA 2000 controls, under paths like `electrical.controls.<id>` with state, brightness, type, and device addressing. Relevant for switchbank, lighting, or load-control plugins inventing control paths.

### [specification#452](https://github.com/SignalK/specification/issues/452) — RFC 0011: target values (since 2018-03)

How and where “target” values should live in the schema (autopilot heading, tank levels, zone temperature, etc.) so PUT/actions stay consistent. Notes that existing targets already disagree in shape. Relevant when adding a setpoint/target path or mirroring autopilot/rudder/charger target patterns.

### [specification#673](https://github.com/SignalK/specification/issues/673) — RFC: DSC notification paths (since 2026-02)

Unified notification paths under maritime safety categories (`distress`, `urgency`, `safety`) for DSC, AIS safety messages, and similar alerts, instead of flat top-level notification names. Ties into older DSC/MOB/notification-key issues. Relevant for VHF/DSC, MOB, or any plugin writing safety notifications.

### [specification#688](https://github.com/SignalK/specification/issues/688) — RFC: depth transducer offsets (since 2026-10)

One sign convention for `transducerToKeel` / `surfaceToTransducer` (non-negative distances; converters handle signed NMEA), depth transducers as `sensors.<id>` with position including `fromWaterline`, and optional server-derived `belowSurface` / `belowKeel` under `<$source>.derived`. No new depth path names. Relevant for depth converters, multi-transducer boats, or anything assuming a sign for keel offset.

### [specification#694](https://github.com/SignalK/specification/issues/694) — RFC: a `location` property for notifications (since 2026-10)

Optional human-readable `location` on a Notification value (e.g. “ER Port”, “Galley”) beside `message`, matching NMEA alert location text. `n2k-signalk` already emits it; the schema does not, so clients ignore it. Relevant for notification producers/consumers or alert UIs that need place vs condition separated.

## Server

### [signalk-server#2407](https://github.com/SignalK/signalk-server/issues/2407) — RFC: Signal K Database API (since 2026-03)

Shared, server-managed relational Database API so plugins stop shipping their own native DB binaries (SQLite default, replaceable providers). Aimed at structured persistence (not History/time-series). Relevant if a plugin needs SQL-ish storage or currently bundles `better-sqlite3` / similar.

### [signalk-server#2417](https://github.com/SignalK/signalk-server/issues/2417) — RFC: naming for provider and API interfaces (since 2026-03)

Consistent naming for provider vs API interfaces across domains (Weather-style clarity; History called out as inconsistent), with a migration path as typed plugin APIs land. Relevant when registering or consuming a provider/API on the server, or copying History naming into a new domain.

### [signalk-server#2508](https://github.com/SignalK/signalk-server/issues/2508) — RFC: Device Manager (since 2026-03)

First-class device identity and management beyond clientId/JWT/permissions: names, connection tracking, admin UI as a real device manager; type-specific features (e.g. ESP32 firmware) in plugins. Relevant for bridges, displays, or anything that today only shows up as an opaque security client.

### [signalk-server#3037](https://github.com/SignalK/signalk-server/issues/3037) — RFC: writing tracks through the Track API (since 2026-09)

Write half of the Track API (import, fetch, delete): imported GPX/AIS/etc. stay tracks, not routes, until someone authors a route from them. Read API can ship without this. Relevant for track import, voyage logging UIs, or putting passages into `resources/routes` by mistake.

### [signalk-server#3048](https://github.com/SignalK/signalk-server/issues/3048) — RFC: LogEntries resource (since 2026-09)

Shared LogEntries resource for structured logbook-style entries other plugins can read/write, instead of each logbook plugin owning a private store. Relevant for logbook, passage reports, or crew notes that should interoperate.

### [signalk-server#3077](https://github.com/SignalK/signalk-server/issues/3077) — RFC: structured waypoints (since 2026-09)

Richer waypoint structure than a bare position (properties needed for plotter-grade waypoints and Course/route use). Relevant when creating/editing waypoints or assuming only lat/lon is enough for shared resources.

### [signalk-server#3127](https://github.com/SignalK/signalk-server/issues/3127) — RFC: radar and camera targets linked to AIS vessels (since 2026-10)

How radar/camera targets relate to AIS vessel identities so apps can correlate contacts instead of three disconnected lists. Relevant for radar, camera, AIS fusion, or collision/alerting that merges sensors.

### [signalk-server#3168](https://github.com/SignalK/signalk-server/issues/3168) — RFC: Trips resource (since 2026-10)

Shared Trips resource for voyage/trip records (start/end, linked tracks or log entries) usable by multiple plugins. Relevant for trip timers, voyage history, or private “trip” schemas that other apps would need.

## Plugins and converters

### [n2k-signalk#312](https://github.com/SignalK/n2k-signalk/issues/312) — RFC: map PGN 129285 route data to Course API paths (since 2026-03)

Maps NMEA 2000 route/waypoint list PGN 129285 into Course API–aligned paths (with 129284 navigation math). Waypoint list length varies by manufacturer; semantics for origin/destination (and optional lookahead) are spelled out. Relevant for N2K route following, autopilot/Course providers, or custom 129285 mapping.

### [sailsconfiguration#13](https://github.com/SignalK/sailsconfiguration/issues/13) — RFC: sail limits, polars per sail plan and sea state (since 2026-10)

Optional shared additions: per-sail (and reef) limits beyond min/max wind; polars tied to a sail plan; sea-state dimension (wave factors). Pieces today live in disconnected plugins; old `performance.polars` is unused. Relevant for sails inventory, polar/performance, or routing that needs sail-plan and sea-state aware data.

Do not implement an entry as if it were the spec. A local workaround stays in the plugin’s known-gaps until the issue is decided ([Server vs plugin](./server-boundary.md)).
