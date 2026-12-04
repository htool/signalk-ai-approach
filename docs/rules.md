# Rules

What the server core and a plugin write, and what they leave alone. Each rule states what was decided, what to do, and what not to do. The heading links to the ADR in [Decisions](./decisions.md).

Read this before writing a path, a delta, or a PUT. An open row in [RFCs](./rfcs.md) is not a rule.

When you add a section to [Decisions](./decisions.md), add the rule here in the same edit.

## [Keys use units according to the SI](./decisions.md#keys-use-units-according-to-the-si)

**Decided.** A key has one unit, the same for every producer, and that unit is SI. The value is sent without a unit name. Latitude and longitude are the recorded exception: `deg` on the shared position value.

**Do.** Write `speedOverGround` in metres per second. Write an angle whose schema unit is `rad` in radians. Write latitude and longitude in degrees. Look up the key when it is not one of those.

**Don't.** Knots, km/h, or a heading in degrees on a key whose unit is `rad`. A unit string beside the value. A second copy of the same reading converted for one display.

## [Changes are deltas](./decisions.md#changes-are-deltas)

**Decided.** The full model is a snapshot. A change is a delta: `context`, `updates`, path, and value.

**Do.** Publish a delta when a value changes. Use the full model when a client needs the current tree.

**Don't.** Sending the whole tree because one value changed.

## [`self` is this vessel](./decisions.md#self-is-this-vessel)

**Decided.** The full model has a `self` key. Its value is the id of this vessel inside `vessels`.

**Do.** Paths and delta contexts for this boat use `vessels.self`.

**Don't.** Making a client walk a list of vessels to find its own boat. Using a boat name or MMSI as the only way to address this vessel.

## [Every source is kept](./decisions.md#every-source-is-kept)

**Decided.** The first source for a path is the default `value`. Another source for the same path is stored under `values`, keyed by source.

**Do.** Publish this producer’s value with `$source`.

**Don't.** Averaging two sensors into one number. Dropping a source because another one already wrote the path. Overwriting another producer’s value.

## [Subscription paths may use `*`](./decisions.md#subscription-paths-may-use-)

**Decided.** A subscription can use an exact path. It can also use `*`. The wildcard is allowed, not required. It may sit in the middle (`propulsion/*/oilTemperature`) or at the end (`propulsion/port/*`).

**Do.** Subscribe with an exact path when that is enough. Use `*` when you need a wildcard match.

**Don't.** Treat `*` as mandatory. JsonPath, or a server that must implement JsonPath before simple subscriptions work.

## [Source metadata is grouped by transport](./decisions.md#source-metadata-is-grouped-by-transport)

**Decided.** NMEA 2000 fields sit under `n2k`. `productID` is a number. `n2k.src` stays a string. The shape is [`sources.json`](https://github.com/SignalK/specification/blob/master/schemas/groups/sources.json).

**Do.** Put transport-specific source fields in that transport’s object. Follow the schema on `master` when it and an old RFC disagree.

**Don't.** A second copy of the same NMEA 2000 fields at the top of the source object. Sending `n2k.src` as a number because an early RFC suggested it.

## [Electrical device types stay separate](./decisions.md#electrical-device-types-stay-separate)

**Decided.** One `charger` object plus a `chargerType` enum was rejected. Batteries, inverters, chargers, alternators, solar, and AC are sibling groups under `electrical`. Shared charging fields live on `chargerQualities`.

**Do.** Write an alternator under `electrical.alternators` and a solar charger under `electrical.solar`.

**Don't.** Collapsing those devices into one charger with a type field. Copying the alternator onto `propulsion` to link it to an engine. That link is still [specification#331](https://github.com/SignalK/specification/issues/331) in [RFCs](./rfcs.md).

## [A change request is a PUT](./decisions.md#a-change-request-is-a-put)

**Decided.** PUT asks the server to take an action. A delta reports the current value. They are different messages. On the wire, `put` is an object. The array form is deprecated. `source` is optional, and omitting it when the path has more than one source is HTTP 400.

**Do.** PUT to change an anchor light, an autopilot heading, or a stereo input. Send the object form. Include `source` when more than one source exists. Report the new state afterwards with a delta.

**Don't.** A delta whose meaning is “please change this”. An array of puts in one delta.

## [Signed athwartships quantities are positive to starboard](./decisions.md#signed-athwartships-quantities-are-positive-to-starboard)

**Decided.** A signed athwartships quantity is positive to starboard and negative to port. That includes `sensors.*.fromCenter`, `steering.autopilot.target.windAngleApparent`, `windAngleTrue`, rudder angle, roll, yaw, and rate of turn.

**Do.** Write those keys starboard-positive.

**Don't.** A port-positive `fromCenter`. That reading was a schema bug, fixed on `master`.
