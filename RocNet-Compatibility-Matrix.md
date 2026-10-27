# RocNet Compatibility Matrix

## Goal

RocNet is the first local railway protocol targeted for compatibility. Zenoh remains the inter-node mesh transport. A module-side adapter should carry RocNet messages to compatible peers through Zenoh and deliver messages from the mesh back to the intended local RocNet equipment.

```text
local RocNet equipment <-> RocNet adapter <-> Zenoh mesh <-> RocNet adapter <-> local RocNet equipment
```

This is a compatibility target, not an implemented feature. It does not imply OpenLCB/LCC compatibility; translation between RocNet and another railway protocol requires a separate, explicit mapping.

## Message Matrix

The group IDs and action names below come from the supplied RocNet protocol page and `rocnet-const.h` reference. This table describes intended routing, not a claim that every message has been validated or implemented.

| RocNet group | Examples in the reference | Local-to-mesh direction | Mesh-to-local direction | Initial compatibility plan |
| --- | --- | --- | --- | --- |
| `0` Host | ping, pong, shutdown | Node status and replies | Host requests to addressed RocNet nodes | Preserve request/reply and origin; define whether shutdown may cross a module boundary |
| `1` Command station | track power, halt, velocity, function, POM, switch, output | State, replies, and local command results | Commands addressed to the local command station | Preserve addresses and action data; keep local power/safety policy authoritative |
| `2` Mobile | setup, velocity, functions, query, RocMouse, acknowledgement | Throttle input, query responses, and acknowledgements | Remote throttle commands and queries | First-pass locomotive-control target; preserve loco address, speed, direction, functions, and response semantics |
| `3` Stationary | port, port-pair and multi-port actions; query, report, identify, error, acknowledgement | Occupancy/device reports, identity, errors, and acknowledgements | Turnout, signal, and stationary-device requests | First-pass accessory target; retain port identity and distinguish request, event, and reply |
| `4` PT mobile | Programming-track/mobile actions | Responses from the local programming path | Programming-track requests | Defer until exact group/action definitions and permissions are confirmed |
| `5` PT stationary | Programming-track/stationary actions | Responses from local stationary programming | Programming requests to local equipment | Defer; never relay programming writes by default |
| `6` GP data | General-purpose data | Preserve only when enabled for the peer | Deliver only when enabled for the local adapter | Opaque pass-through initially; do not assign undocumented semantics |
| `7` Clock | set, sync | Local clock reports if defined | Clock synchronization to local nodes | Optional; validate time source and authority before forwarding |
| `8` Sensor | report, sensor ID/RFID report, acknowledgement | Sensor occupancy, status, and identification reports | Acknowledgement or supported sensor configuration | First-pass feedback target; preserve sensor ID, state, port, and optional locomotive identifier |
| `9` Output | on, off; output type/value/address | Output state feedback only if defined | Accessory/output actions to a local node | First-pass accessory target; allowlist supported output types and addresses |
| `10` Input | Reference says the group is unused; use Sensor group | None until specified | None until specified | Do not invent messages; use group `8` sensor reports where applicable |
| `11` Sound | play, set path/player | Local playback status only if defined | Sound commands for local equipment | Optional peripheral traffic; defer |
| `12` Display | text | Display status only if defined | Text/display commands for local equipment | Optional peripheral traffic; defer |
| Unclear in group list | Programming action table includes read/write port configuration, macros, channels, options, and RocNet ID | Replies/events from configuration operations | Configuration and programming requests | Do not route until the group ID, addressing, authorization, and response behavior are verified |

## Direction semantics

- **Local to mesh:** a module adapter publishes a RocNet-originated message with the source node/interface and original RocNet addressing preserved.
- **Mesh to local:** the receiving adapter validates the destination, applies local policy, and delivers the message to the matching RocNet interface.
- **RocNet to RocNet:** preserve the RocNet message rather than translating it through an incomplete Hive-Rail semantic model.
- **Cross-protocol:** map only explicitly supported meanings. Mark mappings lossless, partial, or unsupported; never silently drop fields or reinterpret an unknown action.

## Envelope and Routing Requirements

The first implementation should carry the complete RocNet frame as an opaque payload, alongside mesh metadata:

| Mesh metadata | Purpose |
| --- | --- |
| Session | Prevent traffic from crossing between different layout sessions |
| Source node and local interface | Identify the ingress adapter and support loop prevention |
| Destination node/interface or broadcast scope | Route only to intended module equipment |
| RocNet frame | Preserve net ID, sender, recipient, group, action/type, length, and data |
| Message identity | Support duplicate detection and request/reply correlation where applicable |

Do not treat transport delivery as authorization to actuate equipment. Each node must enforce local policy, and programming/configuration writes should be denied unless explicitly enabled. Preserve request/reply relationships and order where the RocNet operation depends on them. Unknown messages must not be reinterpreted as known commands.

## Questions to Resolve Before Coding

1. What exact byte stream is sent on the local RocNet link: ASCII hex or decoded bytes? What framing delimiter, length rule, and checksum apply?
2. How are net ID, node IDs, source, destination, and broadcast address scoped across multiple RocNet networks? Must IDs be rewritten at a gateway?
3. The reference lists programming actions but does not make their group assignment clear in the group table. Confirm it from the authoritative protocol/source before routing them.
4. Which messages require acknowledgements, retries, ordering, or deduplication? Is a RocNet acknowledgement still valid across the Zenoh hop?
5. Can the RocNet protocol page and constants be implemented for interoperability without restrictions? The supplied header states "All rights reserved"; do not copy implementation code until the applicable terms are confirmed.
6. Which action groups are allowed across a module boundary by default? In particular, keep programming and shutdown operations opt-in.

## Suggested Stages

1. Verify framing, group/action assignments, address scope, and terms against authoritative RocNet documentation and implementation.
2. Add a simulator adapter that sends and receives opaque RocNet frames between two Zenoh nodes; test broadcast, unicast, replies, duplicates, and disconnects.
3. Add a local RocNet interface and verify the same frame paths with real RocNet equipment, without connecting it to track power.
4. Add selected cross-protocol mappings only after choosing the second target protocol and documenting lossless/partial behavior.

RocNet support, OpenLCB/LCC support, and Zenoh are separate layers: RocNet and LCC are railway protocol targets; Zenoh carries traffic between Hive-Rail nodes.