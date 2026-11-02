> **Status:** design draft. Every timing value in this document is a starting value to be measured, not a promise. The design must be proven in simulation and on a bench setup before it is used on a layout. It is not production ready.
>
> **Related pages:** the mesh protocol, routing, district power, short reporting and the fast clock are specified in [RocNet on the Mesh](RocNet-on-the-Mesh). DCC-EX is driven as described in [DCC-EX Adapter](DCC-EX-Adapter). LocoNet equipment connects through the [LocoNet Adapter](LocoNet-Adapter). FRED/Fredi support is deferred: [FRED Throttles and the Distributed Master](FRED-Throttles-and-the-Distributed-Master). The boundary handoff is specified in the [Transition Zone Specification](Transition-Zone-Specification). Where they differ from this page, those pages are newer.

**Contents**

1. [Goals, scope and non-goals](#1-goals-scope-and-non-goals)
2. [System architecture and protocol choice](#2-system-architecture-and-protocol-choice)
3. [Data formats: profile and bindings](#3-data-formats-profile-and-bindings)
4. [Liveliness, heartbeat and fail-safe timing](#4-liveliness-heartbeat-and-fail-safe-timing)
5. [Booster boundary and handoff protocol](#5-booster-boundary-and-handoff-protocol)
6. [Loco presence, command flow and lease](#6-loco-presence-command-flow-and-lease)
7. [Command station driver, DCC-EX and actors](#7-command-station-driver-dcc-ex-and-actors)
8. [QoS, storage, security and observability](#8-qos-storage-security-and-observability)
9. [Testing, exit criteria, roadmap and open questions](#9-testing-exit-criteria-roadmap-and-open-questions)
10. [Distributed train tracking](#10-distributed-train-tracking)

---

## 1. Goals, scope and non-goals

Hive-Rail lets every FREMO participant run their own module cluster as an independent node, with no central server, and lets those nodes cooperate on safety and on handing trains from one power district to the next.

At its core it is **distributed train tracking that keeps working until the last mesh node dies** (chapter 10): every node follows the trains of its own district, and every node knows where all trains are.

### 1.1 What the system does

- Each node serves one power district (command station + booster) and its own sensors and turnouts.
- Nodes discover each other over Zenoh and announce which ports connect to which neighbours.
- When a neighbour fails or a short circuit occurs, adjacent nodes set their boundary signals to Stop.
- Each node follows the trains in its district block by block, also trains driven by hand without a route, and the whole layout's train picture is replicated on every node (chapter 10).
- A locomotive moves from one district to the next through a transition zone, taking its identity along (chapter 5 and the [Transition Zone Specification](Transition-Zone-Specification)).
- Nodes speak RocNet over Zenoh ([RocNet on the Mesh](RocNet-on-the-Mesh)). DCC-EX, LocoNet centrals and Rocrail connect through edge adapters.
- Each district switches its own power, and a short or power-off in one district never takes the rest of the layout down. Every district's power and short circuits are reported to all nodes, and the whole mesh shares one fast clock.
- Later: LocoNet throttles (FRED/Fredi) plugged into any module drive their loco wherever it is ([FRED Throttles and the Distributed Master](FRED-Throttles-and-the-Distributed-Master), deferred).

### 1.2 Design rules

1. **The network is never the primary protection.** Every booster protects itself locally. The network only warns the neighbours.
2. **Stop is the default.** A boundary signal shows proceed only while fresh, positive information says it is safe. Missing information means Stop, so there is no race between detecting a failure and reacting to it.
3. **Two boosters never drive the same rail at the same time** (see 5.1).
4. **Every number for time or latency is a starting value** that is measured, not guaranteed.
5. **Everything has one owner.** A loco has one district owner, a seam has one arbiter, a lease has one holder.
6. **Knowledge outlives nodes.** Every node holds a copy of the whole train picture, but only the owner changes an item, and the owner of a train is the node whose hardware it stands on (10.4).

### 1.3 Non-goals for V1

- **LCC/OpenLCB compatibility.** Zenoh is the only protocol. An LCC bridge is a later extension. Node IDs keep the LCC 6-byte format so that a bridge stays possible.
- **Windows 7.** Rust no longer supports it officially. Laptops run as observer or simulator on Windows 10+ or Linux. Nodes with hardware run Linux (Orange Pi).
- **Full PKI, OLED menus, ESP32 displays and timetables.** These come after the core has been proven.

### 1.4 Changes compared to V0.1

- Vector clocks and generation numbers are gone. A binding is active only when both sides report it (chapter 3).
- Dual-drive is gone. Two boosters never power the same rail (chapter 5).
- Fail-safe is now "Stop by default" instead of "react within 40 ms after detection" (chapter 4).
- The DCC-EX driver detects short circuits through unexpected power loss, so the spec no longer depends on one unconfirmed token (chapter 7).
- The loco driver trait now carries direction and per-loco emergency stop.
- All open questions are collected in one list (9.5).

---

## 2. System architecture and protocol choice

Each node is one Rust binary with four actors around a Zenoh connection. The safety path has its own channel to the hardware and is never delayed by other traffic.

```mermaid
flowchart TB
    Z["Zenoh mesh<br/>peer-to-peer, liveliness, QoS classes"]
    T["TopologyActor<br/>petgraph + liveliness<br/>bindings confirmed by both sides"]
    H["HandoffActor<br/>FSM per seam<br/>seam-master arbiter"]
    L["LeaseActor<br/>district ownership, leases<br/>loco routing"]
    S["SafetyActor<br/>district power, shorts, heartbeats<br/>default = Stop"]
    LN["AdapterActor<br/>RocNet UDP, LocoNet<br/>decoded CLI log"]
    HW["HardwareActor<br/>only writer to the command station<br/>emergency channel has priority"]
    CS["Command station + booster<br/>DCC-EX first, LocoNet centrals supported"]
    TBUS["Local equipment<br/>Rocrail, RocNet hardware,<br/>module LocoNet devices"]
    Z --- T & H & L & S
    TBUS <--> LN
    LN <--> L
    LN --> S
    T --> HW
    H --> HW
    L --> HW
    S ==>|"emergency channel"| HW
    HW --> CS
```

### 2.1 Roles

| Role | Runs on | May do |
| --- | --- | --- |
| Cluster node | Orange Pi (Linux), or laptop with a command station | Everything in its own district: topology, safety, handoff, lease |
| Edge adapter | Same binary | Translate DCC-EX, LocoNet and local RocNet traffic to and from RocNet on the mesh. FRED/Fredi throttle bus master later |
| Interactive box | ESP32 | Only accessory and animation events in allowed namespaces |
| Observer | Laptop or tablet | Read only |

### 2.2 Protocol choice

Zenoh is the only transport between nodes in V1, and **RocNet is the message format on it** for everything RocNet defines: power, halt, locos, clock, sensors, outputs ([RocNet on the Mesh](RocNet-on-the-Mesh)). Hive-Rail's own coordination (the keys below) uses its own namespace.

**The rule (agreed 2026-10-31):** whatever a RocNet tool such as Rocrail should understand goes as RocNet, used as RocNet itself uses it: a node reports its own sensors, with itself as the sender, in the frame layout Rocrail's RocNet node sends. Hive-Rail's own state goes as JSON on its own keys: heartbeats, the loco register, events, layout packages. So does the simulated hardware of tests and the layout simulator (`hive/{session}/sim/...`): it stands in for wires to a node (a detector, a button), not for messages between nodes, so it never pretends to be a node on RocNet. Running Zenoh and LCC side by side means duplicate discovery and duplicate event models. Safety-critical neighbour links should run over Ethernet. Wi-Fi is meant for Priority 2 and 3 traffic and for ESP32 nodes. Whether an ESP32 speaks Zenoh directly (zenoh-pico) or goes through a gateway on the Pi still has to be validated (open question O6).

### 2.3 Key expressions

The session is part of the key expression itself, so traffic from another meet never reaches a node. This replaces discarding messages with a wrong `session_id`.

| Key expression | Published by | Content | Priority |
| --- | --- | --- | --- |
| `hive/{session}/node/{id}/alive` | Every node | Liveliness token | 0 |
| `hive/{session}/node/{id}/hb` | Every node, every 250 ms | Heartbeat with safety status | 0 |
| `hive/{session}/node/{id}/ports` | Every node | Declared ports and reported bindings | 1 |
| `hive/{session}/seam/{seam}/...` | Arbiter and participants | Handoff messages | 1 |
| `hive/{session}/loco/{address}/lease` | Lease holder | Claim and renewal | 1 |
| `hive/{session}/loco/{address}/cmd` | Lease holder | Speed, direction, functions | 2 |
| `hive/{session}/loco/{address}/district` | District owner | Which node currently holds the loco | 1 |
| `hive/{session}/node/{id}/health` | Every node | CPU, temperature, memory | 3 |

RocNet keys (`hive/{session}/rn/...`) for power, locos, clock, sensors and devices, and `hive/{session}/node/{id}/power` for short reporting, are listed in [RocNet on the Mesh §5](RocNet-on-the-Mesh#5-zenoh-keys-and-routing).

---

## 3. Data formats: profile and bindings

The profile only describes what a node is itself. A connection between two nodes exists only when both sides report it. This removes the need for generation numbers and vector clocks.

### 3.1 Static profile (`module_profile.json`)

The profile contains no session and no neighbours. A port with a `boundary` is a booster boundary and describes the hardware on the node's own side: the edge sensor before the seam, the signal address and, on exactly one side of the seam, the transfer block with its sensor and relay (see 5.1).

```json
{
  "schema_version": 1,
  "cluster_id": "02.01.0d.00.00.42",
  "friendly_name": "Bob Y-Branch Station",
  "hardware_setup": {
    "command_station_type": "DCC_EX_Serial",
    "connection_type": "Serial",
    "connection_address": "/dev/ttyUSB0"
  },
  "declared_ports": [
    {
      "port_id": "A",
      "label": "West Main",
      "boundary": {
        "sync": "independent",
        "transfer_block": true,
        "edge_sensor": 104,
        "seam_sensor": 105,
        "seam_relay": 41,
        "signal": 21
      }
    },
    { "port_id": "B", "label": "East Siding" }
  ],
  "modules": [
    {
      "module_id": "bob_mod_04",
      "friendly_name": "Bob Windmill Line",
      "length_mm": 1200,
      "devices": [
        { "type": "relay", "local_address": 40, "purpose": "windmill_motor" },
        { "type": "turnout", "local_address": 12, "purpose": "main_entry_switch" }
      ]
    }
  ]
}
```

`sync` is `independent` (two separate boosters, the default) or `shared_dcc` (both boosters receive the same DCC signal, see 5.1).

### 3.2 Defensive parser

The parser reports line and column for syntax errors and validates the content, so that a typo at a meet does not become a silent misconfiguration. Note that JSON has no comments and no trailing commas; the error message must say so when it hits one.

```rust
use serde::{Deserialize, Serialize};
use std::{collections::HashSet, fs, path::Path};

#[derive(Serialize, Deserialize, Debug, Clone, PartialEq)]
#[serde(rename_all = "snake_case")]
pub enum BoosterSync { Independent, SharedDcc }

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct Boundary {
    pub sync: BoosterSync,
    #[serde(default)]
    pub transfer_block: bool,
    pub edge_sensor: u16,
    pub seam_sensor: Option<u16>,
    pub seam_relay: Option<u16>,
    pub signal: u16,
}

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct DeclaredPort {
    pub port_id: String,
    pub label: String,
    pub boundary: Option<Boundary>,
}

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct DeviceConfig { pub r#type: String, pub local_address: u16, pub purpose: String }

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct ModuleConfig {
    pub module_id: String,
    pub friendly_name: String,
    pub length_mm: u32,
    pub devices: Vec<DeviceConfig>,
}

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct HardwareSetup {
    pub command_station_type: String,
    pub connection_type: String,
    pub connection_address: String,
}

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct ClusterConfig {
    pub schema_version: u32,
    pub cluster_id: String,
    pub friendly_name: String,
    pub hardware_setup: HardwareSetup,
    pub declared_ports: Vec<DeclaredPort>,
    pub modules: Vec<ModuleConfig>,
}

#[derive(Debug)]
pub enum ConfigError { Io(std::io::Error), Parse(serde_json::Error), Invalid(String) }

pub fn load_cluster_config(path: &Path) -> Result<ClusterConfig, ConfigError> {
    let text = fs::read_to_string(path).map_err(ConfigError::Io)?;
    // serde_json errors carry line and column
    let cfg: ClusterConfig = serde_json::from_str(&text).map_err(ConfigError::Parse)?;
    cfg.validate()?;
    Ok(cfg)
}

impl ClusterConfig {
    pub fn validate(&self) -> Result<(), ConfigError> {
        let mut seen = HashSet::new();
        for p in &self.declared_ports {
            if !seen.insert(&p.port_id) {
                return Err(ConfigError::Invalid(format!("duplicate port_id {}", p.port_id)));
            }
            if let Some(b) = &p.boundary {
                let incomplete = b.seam_sensor.is_none() || b.seam_relay.is_none();
                if b.sync == BoosterSync::Independent && b.transfer_block && incomplete {
                    return Err(ConfigError::Invalid(format!(
                        "port {}: transfer_block requires seam_sensor and seam_relay", p.port_id)));
                }
            }
        }
        Ok(())
    }
}
```

### 3.3 Bindings: confirmed by both sides

Each node publishes only its own side of a connection on `hive/{session}/node/{id}/ports`. A node is the only authority over its own side, so no conflict resolution is needed.

```json
{
  "node_id": "02.01.0d.00.00.42",
  "bindings": [
    { "local_port": "A", "remote_node": "02.01.0d.00.00.11", "remote_port": "B" }
  ]
}
```

Every node computes the status of every link from the messages of both sides:

| Status | Condition | Behaviour |
| --- | --- | --- |
| Active | Both sides report the same link | Handoff and interlocking allowed |
| Unconfirmed | Only one side reports the link | Boundary signal stays Stop; UI shows "waiting for confirmation" |
| Conflict | A port appears in two different links, or the two sides contradict each other | Boundary signal stays Stop; warning on both UIs |
| Dangling | The neighbour is no longer live (liveliness lost) | Boundary signal stays Stop; binding is kept until the operator removes it or the node returns |

**Operator flow.** On the local UI the operator picks: own port, then a neighbour from the list of live nodes, then a free port on that neighbour. Free-text node IDs do not exist. A conflict is shown as a warning and needs a human decision; the system never picks a winner.

**Persistence.** A node's own bindings are stored with the atomic write from 8.2 and restored on restart. The node republishes them immediately after start, and then every 2 s so that late joiners see them too.

---

## 4. Liveliness, heartbeat and fail-safe timing

### 4.1 Two mechanisms

- **Liveliness token** (Zenoh): membership and discovery. Detection of an ungraceful loss depends on the Zenoh lease and is expected to take roughly one to two seconds. A graceful shutdown announces itself immediately.
- **Application heartbeat**: every 250 ms on Priority 0, carrying the node's safety status. A neighbour is declared lost after 3 missed heartbeats (about 750 ms, starting value). The heartbeat is the safety signal; liveliness is the backup and the membership source.

```json
{
  "node": "02.01.0d.00.00.42",
  "seq": 18231,
  "power": "Normal",
  "boundary_signals": { "A": "stop" },
  "seam_state": { "A": "Idle" }
}
```

**As implemented (2026-10-31)** the heartbeat is JSON with `node`, `seq`, `power` (`ON`, `OFF`, `STOP`, `SHORT`, `UNKNOWN`), `rocnet_id`, `locos`, `register` (checksum of the node's loco register) and `zid` (the node's Zenoh ID). A **lite node** (a microcontroller, see [Hive-Rail Node Board](Hive-Rail-Node-Board) and [Node-Lite on the M5StickC](Node-Lite-M5StickC)) adds `"lite": true` and `via`: the full node it reaches the mesh through, found by matching that node's `zid`. A full node that serves lite nodes (`--lite-server`, Zenoh in router mode, found by the lite nodes' scouting) adds `"lite_server": true`. Lite nodes run their districts but never take a shared role (throttle allocator, fast clock master); the dispatcher shows them as `199 → 101` (the RocNet address of the node that carries them).

### 4.2 The default-Stop rule

A boundary signal may show proceed only while **all** of these hold. If any one is false, it shows Stop.

1. The link is Active (3.3).
2. The neighbour's heartbeat is fresh (younger than 3 × 250 ms).
3. The neighbour reports its power as Normal.
4. The own district power is Normal.
5. The seam state allows the movement (5.2).

The conditions are re-evaluated on every heartbeat and on every event. Because Stop is the default, a failing neighbour does not need to be detected and then acted on in a separate step: the proceed permission simply expires.

### 4.3 What the signal cannot do

A signal does not stop a train that is already past it. Two things cover that gap:

- **Signal spacing.** The distance between the boundary signal and the seam must cover the reaction time and the braking distance:

```text
d_min = v_max × (t_detect + t_react) + d_brake
```

  *Illustration only:* at 100 km/h in H0 (1:87) the scale speed is about 0.32 m/s of real speed. With t_detect + t_react of 0.8 s this is about 0.26 m before braking distance is added. The values must be set per module and per scale by the FREMO participants.

- **Per-loco stop.** When a neighbour is lost while a loco is in a seam or approaching it, the node stops that loco in its own district (7.1: `emergency_stop_loco`).

### 4.4 Measurement

The worst-case detection time on Ethernet and on Wi-Fi is measured in phase 0 (9.4) and recorded in this document. Until then, 4.1 values are targets.

---

## 5. Booster boundary and handoff protocol

### 5.1 Physical principle

Two independent boosters are not phase-locked. A locomotive that bridges a gap between two independently powered rails can short or glitch them. Therefore **two boosters never power the same rail, including a rail bridged by a loco.** V1 supports two profiles, chosen per boundary through `sync` in the profile:

| Profile | `sync` | Seam construction | Handoff means |
| --- | --- | --- | --- |
| **I: independent boosters** (default) | `independent` | Insulated gaps around a **transfer block** T, powered through a changeover relay | Moving T's power from source to destination while the loco is fully inside T |
| **S: shared DCC signal** | `shared_dcc` | A plain insulated gap; both boosters receive the same DCC signal | Bookkeeping only (ownership of the loco) |

**Profile I construction**

- T is a short block between district A and district B, with its own occupancy sensor.
- T is the first module of the **receiving** cluster, used as a switched buffer block ([Transition Zone Specification](Transition-Zone-Specification)).
- A **dual-coil latching relay** feeds T from A (RESET) or B (SET). It holds its last position mechanically, so a node crash does not change the feed.
- The receiving node owns the relay and the entry sensor, and is the **arbiter** for that seam, so no distributed consensus is needed.
- T is longer than the longest train. Reversing inside T is a fault (F5).

**Principle for every crossing:** T is powered by the *source* district while the loco enters, switched to the *destination* district while the loco is fully inside T, and the loco leaves into the destination district. At no moment does the loco bridge two different boosters.

> This construction must be validated on a bench with real decoders (open question O1). In particular the brief power interruption during the changeover, and decoder behaviour with and without keep-alive capacitors, are not yet known.

### 5.2 Handoff state machine (per seam)

The same machine handles both directions. A reversal is not a special case; it is a new handoff.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Proposed: source edge sensor + propose
    Proposed --> Granted: arbiter grants (destination ready, T powered by source)
    Proposed --> Idle: timeout or denied, signal stays Stop
    Granted --> InSeam: T's entrance beam broken then restored,<br/>source edge clear
    Granted --> Idle: no entry into T in time, abort
    InSeam --> Switched: relay moved to destination
    Switched --> Committed: destination entry occupied and T clear
    Committed --> Idle: source drops the loco address
    Granted --> Fault: unexpected occupancy
    InSeam --> Fault: reversal, lost neighbour or timeout
    Switched --> Fault: reversal, lost neighbour or timeout
    Fault --> Idle: operator clears at the seam master
```

| State | Meaning | Signals | Exit on |
| --- | --- | --- | --- |
| Idle | Seam free | Both boundary signals Stop unless a grant exists | Source edge sensor occupied, loco declared |
| Proposed | Source has sent `propose` (loco, speed, direction, functions) | Source signal Stop | Arbiter grants or denies; timeout |
| Granted | Destination has loaded the loco; T is powered by the source | Source signal proceed | Loco occupies T and the source edge is clear |
| InSeam | Train fully inside T: the IR beam at T's entrance was broken and is restored (debounced), and the source edge block is clear | Both Stop | Relay moves to the destination |
| Switched | T is powered by the destination | Source Stop, destination proceed | Destination entry occupied and T clear |
| Committed | Destination is the district owner | n/a | Source drops the loco address, back to Idle |
| Fault | See 5.3 | Both Stop, T neutral where the table says so | Operator clears at the seam master |

**Message flow** (source S, destination D, arbiter M = the seam master, which is S or D):

1. S: edge sensor occupied by a declared loco → `seam/{id}/propose` with loco, speed, direction and functions.
2. D pre-loads its driver with the same speed, direction and functions and replies `ready` if its entry block is clear and its booster is Normal. Pre-loading is harmless: D's booster does not feed the rail where the loco is.
3. M checks that the seam is Idle. If it is, M makes sure T is powered by S (switching only while T is empty) and sends `granted`. If another proposal is already active, M sends `denied`.
4. S shows proceed. The loco enters T.
5. When the IR beam at T's entrance has been broken and is restored again (the last car has passed it, debounced) and S's edge block is clear, M moves the relay to D. The beam sees the whole train, so cars without resistor wheelsets are covered; the edge block alone would only see the loco and lit cars.
6. The loco leaves T into D. D's entry sensor goes occupied and T goes clear: D confirms `committed`, becomes the district owner (chapter 6), and S releases the address.

### 5.3 Fault table

Each row says which district does what, and how to recover. "Manual" means an operator clears the fault at the seam master after checking that the seam is physically clear.

| # | Fault | Detected by | Source district | Destination district | Transfer block | Recovery |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | Destination does not answer `propose` in time | Arbiter timeout | Signal stays Stop; if the loco is already past it, per-loco stop | Nothing | Unchanged | Automatic: when the destination returns, a new proposal is allowed |
| F2 | Arbiter does not answer | Source timeout | Same as F1 | Nothing | Relay de-energised (neutral) if the arbiter is dead | Automatic after the arbiter returns |
| F3 | Neighbour lost during InSeam or Switched | Heartbeat | Signals Stop, per-loco stop | Signals Stop, per-loco stop | Neutral (off) | Manual |
| F4 | Two proposals at once (opposite directions) | Arbiter | The first accepted proposal continues; the other receives `denied` and its signal stays Stop | Same | Powered by the winner's source | Automatic. If the loser's loco physically entered anyway, see F6 |
| F5 | Reversal or stop inside T (source edge occupied again) | Sensor sequence | Per-loco stop | Per-loco stop | Neutral (off) | Manual |
| F6 | Occupancy without a grant (any seam sensor) | Arbiter | Signals Stop, alarm | Signals Stop, alarm | Neutral (off) | Manual |
| F7 | Loco stays in T longer than the seam timeout | Timer | Signals Stop | Signals Stop | Left as is, alarm | Manual |
| F8 | Short circuit in either district | Booster and SafetyActor | District off by the booster; boundary Stop | Boundary Stop | Neutral (off) if adjacent to the tripped district | Automatic after the short is cleared and the seam is Idle; otherwise manual |

Sensor flicker is not a fault. A software debounce filters changes shorter than the debounce time; changes beyond it are real transitions and may trigger F5 or F6.

### 5.4 Timers (starting values)

| Timer | Start value | Purpose |
| --- | --- | --- |
| `t_propose` | 200 ms | Time for `ready` and `granted` |
| `t_debounce` | 50 to 80 ms | Boundary sensor filter |
| `t_neutral` | to be measured | Dwell time in neutral during changeover |
| `t_enter` | 10 s | From `granted` to occupying T |
| `t_seam` | 20 s | Maximum time inside T |

### 5.5 Loco identity at the seam

Block sensors do not know which loco triggered them. The source names the loco: first from its train tracking (10.2), then from the lease holder and the loco register (chapter 6), which confirm which train is running toward the seam. When more than one candidate is in the approach block, the system holds the signal at Stop and asks the operator. Automatic identification (RailCom, RFID) is an open question (O4). The order is given in 10.3.

---

## 6. Loco presence, command flow and lease

### 6.1 Three separate roles

| Role | Question it answers | Held by |
| --- | --- | --- |
| Lease holder | Which controller may drive this loco? | One controller proxy |
| District owner | Which booster currently powers this loco? | One cluster node |
| Seam arbiter | May this crossing happen now? | The seam master of that seam |

### 6.2 District ownership

When an operator puts a loco on the layout, the node that serves that track registers it with the operator action "place loco here" and publishes `hive/{session}/loco/{address}/district`. Ownership only changes through a committed handoff (5.2) or an operator "remove loco" action. The place is a block of the district (10.2), so tracking starts from it. If two nodes claim the same loco, that is a duplicate-presence fault: both nodes hold the loco at speed 0 and raise an alarm.

### 6.3 Command flow and dead-man timeout

The lease holder publishes speed, direction and functions on `loco/{address}/cmd` at least twice per second (latest-value, Priority 2). The district owner applies them to its driver. The decoder state is never read back, so the mesh messages are the single source of truth.

If the district owner receives no refresh for 2 s (starting value), it brings that loco to a controlled stop. This covers a dropped Wi-Fi throttle.

**LocoNet throttles are exempt.** An unplugged FRED is normal walk-around operation, so a loco driven by a LocoNet throttle keeps running until an explicit command, an emergency stop or a fault. Its lease is the throttle slot of the distributed master ([FRED Throttles §7](FRED-Throttles-and-the-Distributed-Master#7-throttle-slot-allocation-without-a-central-server), deferred).

### 6.4 Lease rules

1. A lease has a TTL of 3 s and is renewed every 1 s (starting values).
2. A controller that wants a loco publishes a claim on `loco/{address}/lease` and waits for a settle window of 300 ms. It may only drive after the window ends without a competing claim.
3. **Claims inside the same settle window:** the claim from the lowest node ID wins. The loser's controller shows "in use".
4. **An established lease wins over a later request,** whatever the node IDs are, until it expires or is released.
5. **After a network partition heals** and two active holders are seen, the lower node ID keeps the lease and the other controller shows "lease lost". While the conflict lasts, the district owner ignores commands from both and holds the loco at a safe stop.
6. The lease is a coordination mechanism, not an authentication mechanism. A cryptographic signature on it adds nothing; access control is handled by Zenoh (8.3).

---

## 7. Command station driver, DCC-EX and actors

### 7.1 Driver trait

The driver pushes events to the node; the safety path never polls. Compared with V0.1 the trait adds loco direction, per-loco emergency stop, loco release, a proper error type and an `Unknown` power state.

```rust
use async_trait::async_trait;
use tokio::sync::mpsc;

#[derive(Debug, Clone, PartialEq)]
pub enum PowerState { Normal, ShortCircuit, ThermalThrottling, PowerOff, Unknown }

#[derive(Debug, Clone)]
pub enum DriverEvent {
    PowerChanged { state: PowerState, commanded: bool },
    UnexpectedPowerLoss,
    CurrentSample { milliamps: u32 },
    Disconnected,
}

#[derive(Debug)]
pub enum DriverError { NotConnected, Timeout, Protocol(String), Io(String) }

#[async_trait]
pub trait CommandStationDriver: Send + Sync {
    // Control plane
    async fn set_power(&self, enabled: bool) -> Result<(), DriverError>;
    async fn emergency_stop_all(&self) -> Result<(), DriverError>;
    async fn emergency_stop_loco(&self, address: u16) -> Result<(), DriverError>;
    async fn clear_short_circuit(&self) -> Result<(), DriverError>;

    // Traction
    async fn set_loco_speed(&self, address: u16, speed: u8, forward: bool, max_steps: u16)
        -> Result<(), DriverError>;
    async fn set_loco_function(&self, address: u16, function: u8, on: bool)
        -> Result<(), DriverError>;
    async fn release_loco(&self, address: u16) -> Result<(), DriverError>;

    // Accessories
    async fn set_turnout(&self, address: u16, straight: bool) -> Result<(), DriverError>;

    // Events pushed by the driver
    fn subscribe(&self) -> mpsc::Receiver<DriverEvent>;
}
```

### 7.2 DCC-EX short-circuit detection

> **Update (2026-10-29):** for DCC-EX 5.6 the overload token is known from the source: `<* TRACK A POWER OVERLOAD … *>`, followed by automatic retries, and **no** `<p0>`. Layer 3 alone would miss it. The implemented driver is described in [DCC-EX Adapter §4](DCC-EX-Adapter#4-short-circuits); a real trip is still to be recorded.

The spec does not hard-code one token for "overcurrent", because the exact output depends on the DCC-EX version and shield, and has not been recorded yet (open question O2). The driver detects a short circuit in layers:

1. **Power acknowledgements.** The driver parses the power on and power off frames (`<p0 ...>` / `<p1 ...>` style; the exact format must be checked against the DCC-EX version in use).
2. **Commanded state.** The driver keeps track of the power state it commanded itself.
3. **Unexpected power loss.** A power-off report that the driver did not command raises `DriverEvent::UnexpectedPowerLoss`. The SafetyActor treats it as a short-circuit suspect and takes the safety path (7.3). This works whichever token the firmware uses.
4. **Current samples (optional).** Periodic current readings add context to logs and the health topic.
5. **Golden transcripts.** The real serial output of a real trip is recorded per firmware version in `tests/fixtures/dccex/<version>/` and replayed in the parser tests. No parser change is accepted without a replay test.

### 7.3 Actors and the emergency path

The HardwareActor is the only writer to the command station. It has two inputs: a small dedicated emergency channel and a bounded normal channel. The emergency channel is always served first.

```rust
use std::sync::Arc;
use tokio::sync::mpsc;

pub enum EmergencyCmd { StopAll, StopLoco(u16), PowerOff }

pub struct HardwareActor {
    emergency_rx: mpsc::Receiver<EmergencyCmd>, // tiny, dedicated, never shared
    normal_rx: mpsc::Receiver<HwCommand>,       // bounded
    driver: Arc<dyn CommandStationDriver>,
}

impl HardwareActor {
    pub async fn run(mut self) {
        loop {
            tokio::select! {
                biased; // emergency first, always
                Some(cmd) = self.emergency_rx.recv() => self.handle_emergency(cmd).await,
                Some(cmd) = self.normal_rx.recv() => self.handle_normal(cmd).await,
                else => break,
            }
        }
    }
    // handle_emergency and handle_normal call the driver; omitted here
}
```

The SafetyActor sends with `try_send`. Emergency commands are idempotent, so a full emergency channel means a stop is already pending and a failed `try_send` is only logged. The booster's own hardware protection acts regardless of any software in this chapter.

| Actor | Responsibility |
| --- | --- |
| `HardwareActor` | Exclusive, non-blocking write pipeline to the command station |
| `SafetyActor` | Driver events, heartbeats, boundary signals, emergency commands |
| `HandoffActor` | The seam FSM from chapter 5 and the arbiter role |
| `LeaseActor` | Lease rules, dead-man timeout and district ownership (chapter 6) |
| `TopologyActor` | Bindings, liveliness, link status and the `petgraph` model |

### 7.4 Topology graph

The graph is keyed by node ID. An announcement updates the node; a liveliness loss marks the node as dangling rather than leaving stale data. Nodes are never added twice after a restart.

```rust
use petgraph::stable_graph::{NodeIndex, StableGraph};
use std::collections::HashMap;

pub struct Topology {
    graph: StableGraph<NodeInfo, LinkInfo>,
    index: HashMap<String, NodeIndex>, // node_id -> index
}

impl Topology {
    pub fn upsert_node(&mut self, info: NodeInfo) -> NodeIndex {
        match self.index.get(&info.node_id) {
            Some(&i) => { self.graph[i] = info; i }
            None => {
                let id = info.node_id.clone();
                let i = self.graph.add_node(info);
                self.index.insert(id, i);
                i
            }
        }
    }

    pub fn mark_lost(&mut self, node_id: &str) {
        if let Some(&i) = self.index.get(node_id) { self.graph[i].live = false; }
    }
    // Edges exist only for links with status Active (3.3); they are rebuilt on every announcement.
}
```

---

## 8. QoS, storage, security and observability

### 8.1 Quality of service

| Priority | Content | Delivery | Latency |
| --- | --- | --- | --- |
| 0 | Emergency stop, short circuit, heartbeat, interlocking | Reliable, high-priority, express | Target, measured. Not a guarantee, and especially not on Wi-Fi |
| 1 | Turnouts, signals, handoff messages, lease claims, bindings | Reliable | Target, measured |
| 2 | Loco speed, direction, functions | Latest value, old values dropped | Latest available |
| 3 | Health, logs, thermal data | Best effort, background | None |

Short-circuit messages must be reliable, so Priority 0 is reliable; its latency is a measured target rather than a requirement.

### 8.2 Storage and power-fail safety

- The root filesystem is mounted read-only with an `overlayfs` in RAM, so sudden power cuts do not corrupt it.
- Configuration lives on a small separate writable ext4 partition. The Orange Pi has no EEPROM.
- Writes are atomic: write to a temporary file in the same directory, `fsync` the file, rename it over the live file, then `fsync` the directory. Keep the previous version as `.bak`.
- On load, the file is validated (3.2). If validation fails, the node falls back to `.bak` and raises a warning.
- The train picture (10.4) is saved the same way, so the first node to start after all were off reads the last picture back; the operator confirms it (10.5).

### 8.3 Security

Transport security and access control are delegated to Zenoh: TLS, authentication and access control lists. The exact configuration is worked out in phase 3 against the Zenoh version in use.

- **One credential per role,** not one key for everything. Cluster nodes, interactive boxes and observers each get their own.
- **ACLs:** interactive boxes may only publish to accessory and animation namespaces. Observers may not publish at all.
- **Distribution:** credentials are handed out at setup by QR code or USB stick.
- **Limitation:** any device that holds the cluster credential can do everything. The ACLs only protect against the weaker roles, such as a cheap ESP32 box.

### 8.4 Observability

All logs are structured JSON.

```json
{
  "timestamp": "2026-10-26T21:29:42.123Z",
  "severity": "ERROR",
  "event_type": "BOOSTER_OVERCURRENT",
  "cluster_id": "02.01.0d.00.00.42",
  "payload": {
    "measured_current_ma": 5120,
    "trip_threshold_ma": 5000,
    "booster_channel": "MAIN_TRACK"
  }
}
```

The health topic `hive/{session}/node/{id}/health` is published every 2000 ms in normal operation, and every 250 ms during a short circuit or when the core temperature exceeds 75 °C.

---

## 9. Testing, exit criteria, roadmap and open questions

### 9.1 Simulator

The simulator runs the real node code against virtual hardware (`--mode=simulation`). It must be able to:

- simulate virtual sensors and virtual turnouts with a configurable delay (for example 2 s for slow-motion motors);
- model the power of every rail segment, including T, so it can flag **two powered sources on one rail** as an invariant violation;
- inject overcurrent faults;
- inject network faults: drop, delay, duplicate and reorder messages, node crash and restart, partition and heal;
- inject sensor flicker;
- run from a seed, so that every failing run can be replayed exactly.

### 9.2 Invariants

These are checked after every simulated event, not only at the end of a run.

| # | Invariant |
| --- | --- |
| I1 | No rail segment, including T, is ever powered by two boosters at the same time |
| I2 | At most one effective lease holder per loco at any applied command |
| I3 | A boundary signal shows proceed only when all conditions in 4.2 hold |
| I4 | A loco is in exactly one district, or inside a seam that is in a handoff |
| I5 | The emergency path is served within its measured budget whatever the other load is |

```rust
#[tokio::test]
async fn handoff_survives_random_faults() {
    for seed in 0..10_000u64 {
        let mut sim = Simulation::new(seed).await;
        sim.schedule_handoff("loco_218", "node_a", "node_b");
        sim.inject_random_faults(); // drops, delays, duplicates, crashes, sensor flicker
        sim.run_until_quiescent().await; // invariants I1 to I5 are checked on every event
    }
}
```

### 9.3 Exit criteria for moving to hardware

All of the following must pass in simulation:

1. 10,000 seeded random runs with zero invariant violations.
2. A targeted test for each fault F1 to F8, with the outcome from the table in 5.3.
3. A normal handoff in both directions, and a reversal handled as a new handoff.
4. A topology and lease partition-and-merge scenario, with the outcomes from 3.3 and 6.4.
5. A short-circuit cascade: neighbouring boundary signals go to Stop, with the measured time recorded.
6. The DCC-EX parser passes the golden transcripts recorded from real hardware.

The measured detection and latency numbers for Ethernet and Wi-Fi are recorded in this document (4.4). They are reported, not tested against numbers that were chosen in advance.

### 9.4 Roadmap

| Phase | Content | Gate to the next phase |
| --- | --- | --- |
| 0. Bench spike | Record real DCC-EX trip output. Bench-test the transition zone with real decoders. Measure Zenoh liveliness and heartbeat timing on Ethernet and Wi-Fi | O1, O2 and O3 answered and written into this document |
| 1. Core data | Profile parser with blocks and sensors, bindings and link status, `petgraph` topology | Unit tests pass; atomic config storage works |
| T. Train tracking | Following trains per district, ghosts, placing, the replicated train picture with block positions, saved to disk (chapter 10) | A train is followed through a simulated district and across a simulated border; the picture survives a node restart |
| 2. Simulator | Virtual hardware, power model, fault injection, invariants | Invariants run on every event |
| 3. Mesh and safety | Zenoh integration, heartbeat, default-Stop signals, SafetyActor and HardwareActor | Short-circuit cascade test passes |
| 4. RocNet mesh | In this order: district power and short reporting; fast clock; clear CLI view with decoded RocNet log; RocNet UDP adapter for Rocrail; loco commands routed to the district owner | Stage 1 software test with Rocrail passes ([RocNet on the Mesh §12](RocNet-on-the-Mesh#12-test-setups)) |
| 5. Handoff and lease | Transition zone FSM, arbiter, latching relay driver, lease rules | Exit criteria in 9.3 pass |
| 6. Hardware drivers | DCC-EX driver, LocoNet adapter (Intellibox I first) | Stage 2 hardware test, then a real layout section |
| 7. Peripherals | OLED and rotary encoder UI, ESP32 button boxes, timetable displays | Not safety critical |
| 8. FRED throttles (deferred) | Throttle bus master, throttle slots, dispatch, reconnecting FREDs | Walk-around test with real FREDs and Fredis |

### 9.5 Open questions

| # | Question | How it will be answered |
| --- | --- | --- |
| O1 | Does the transfer block with a changeover relay work with real decoders, with and without keep-alive capacitors? What neutral dwell time is needed? | Bench test in phase 0 |
| O2 | What exactly does the DCC-EX firmware in use print when the booster trips? | Record a real trip, store as a golden transcript |
| O3 | What are the real liveliness and heartbeat detection times on Ethernet and on Wi-Fi? | Measurement in phase 0 |
| O4 | How is the loco identified at a seam: operator-declared, RailCom or RFID? | Train tracking (chapter 10) names it where it can, the operator where it cannot; automatic identification decided after the first layout tests (TT4) |
| O5 | Does the boundary design comply with the electrical conventions of FREMO for module transitions? | Ask the FREMO technical contacts |
| O6 | Can an ESP32 speak Zenoh directly (zenoh-pico), or does it need a gateway? | **Answered (2026-10-31): yes.** zenoh-pico 1.10.1 on an M5StickC joins as a lite node through a lite server (a full node in Zenoh router mode), about 177 KB heap free ([Node-Lite on the M5StickC](Node-Lite-M5StickC)) |
| O7 | Is an LCC bridge needed for existing LCC hardware? | Decide after the core has been proven |

RocNet questions are listed in [RocNet on the Mesh §14](RocNet-on-the-Mesh#14-open-questions), LocoNet adapter questions in [LocoNet Adapter §7](LocoNet-Adapter#7-open-questions), FRED questions in [FRED Throttles §13](FRED-Throttles-and-the-Distributed-Master#13-open-questions). Transition zone questions (T1 to T4) are listed in the [Transition Zone Specification §10](Transition-Zone-Specification#11-open-questions), train tracking questions (TT1 to TT4) in 10.7.


---

## 10. Distributed train tracking

> **Hive-Rail: distributed train tracking that keeps working until the last mesh node dies.**

This chapter is the core idea that the other chapters serve. A layout control program such as Rocrail, iTrain or TrainController tracks trains on one computer that knows the whole track plan. Hive-Rail does the same without that computer: every node tracks the trains of its own district, the mesh shares what they know, and a train carries its identity across a district border. That is why Hive-Rail needs the module profiles (chapter 3): without the track plan of the modules put together in each district, there is nothing to track on.

Status: **design.** The loco register (which loco, which district, speed, direction, functions) is shared across the mesh today; block positions, following and the rest of this chapter are to be built after phase 1 (9.4).

### 10.1 Levels

| Level | Who | Knows |
| --- | --- | --- |
| Module | Its module file ([Module and Layout Files](Module-and-Layout-Files)) | Its blocks, occupancy sensors, turnouts, signals, and its ports to the neighbouring modules |
| District | The district's node | The block graph of its own modules; follows its own trains block by block (10.2) |
| Layout | The mesh | Which district borders which (bindings, 3.3, and the topology graph, 7.4); the train picture of the whole layout, replicated on every node (10.4) |
| Border | The receiving node, as seam arbiter | The handoff (chapter 5): the train's identity, speed, direction and functions go along, and the train continues in the neighbour's block graph |

### 10.2 Following a train within a district

The node follows each train in its district the way layout control programs do (often called train tracking or block following):

1. **Placing.** A train is put on the layout once: an operator places it in a block ("place loco here", 6.2), or a reader identifies it (RailCom, RFID, 10.3). After a restart the saved picture places it again (10.5).
2. **Following.** When a block becomes occupied next to a block holding a train, the train moves into it if the new block is in the train's direction of travel, reachable over the current turnout positions, and not expected by another train. The old block is freed when its sensor clears. Speed and direction come from the loco register; they confirm that a move into the next block makes sense.
3. **Ghosts.** Occupancy where no train can have come from is a ghost: the node holds the affected boundary signals at Stop and asks the operator.
4. **Gaps.** Not every FREMO module has occupancy detection everywhere; only the edge blocks and the transition zone are required (chapter 5). Between two detected blocks a train is "between X and Y" until the next sensor reports it.
5. **Never guess.** Two trains that could both be the one, trains that split or couple, or a sensor that contradicts the picture: the node does not choose, it asks the operator. A wrong guess must never power a transition block.

A train driven by hand, without a route, is followed the same way. Where a route is set, it only makes the next block known in advance.

### 10.3 Identity at the border

A block sensor does not know which train triggered it (5.5). When the edge block in front of a seam is occupied, the source node names the train, in this order:

1. **The district's tracking** (10.2): the train it followed into the edge block.
2. **The loco register:** if exactly one loco in the district can be there, it is that one.
3. **The operator:** with more than one candidate, the boundary signal stays at Stop and the station operator chooses, as a FREMO station reports a train to the next one before it may leave.
4. **Automatic identification** at the edge block, RailCom or RFID (O4), once available.

A train that enters a seam without a granted handoff is fault F6 (5.3): signals at Stop, alarm, the loco stopped, the transition block unpowered. A manually driven train can therefore never slide onto the neighbour's power unannounced.

Where Rocrail runs and tracks its trains anyway, it may report which loco is in which block over RocNet; the node then uses that as a candidate in step 1 and still checks at the border.

### 10.4 Ownership and replication

1. **Every node holds the whole train picture,** not only its own district's: for each train its loco, district, block (or "between X and Y"), speed, direction and functions, with a version, as the loco register does today with its versions and checksum.
2. **Only the owner changes a train.** The owner is the node of the district the train physically stands in (6.2): only that node can drive it and only its sensors can move it. Every other copy is read-only. Because the owner is tied to hardware, a network split cannot produce two owners of one train.
3. **Merging.** When nodes meet again after a split or a restart, the owner's version of a train wins. A node that returns asks the mesh for its district's trains before it reports anything about them.
4. **Shared roles** that are not tied to hardware, such as the throttle number allocator and the clock master, fail over to another node (lowest online node), and are made safe during a split with blocks per node ([FRED Throttles §7](FRED-Throttles-and-the-Distributed-Master#7-throttle-slot-allocation-without-a-central-server)).

### 10.5 When nodes fail

| Event | What keeps working | What stops, safely |
| --- | --- | --- |
| One node dies | Every other node keeps the whole picture, including the dead district's trains at their last known blocks. The other districts track on | The dead district's live tracking. Its neighbours set their boundary signals to Stop and stop locos near the border (F3). DCC-EX on a node board keeps refreshing the district's locos, so trains inside it keep running at their speed |
| The node comes back | It takes its district's trains from the mesh and continues where it stopped; nobody places them again | Handoffs at its borders until it reports healthy |
| Network split | Each half tracks its own districts | Seams across the split (signals at Stop); throttle numbers only from each node's own block |
| All nodes but one die | The last node still holds the whole layout's train picture | Everything that needs another district |
| All nodes off (end of the day) | With the picture saved on disk (8.2), the first node to start reads it back; the operator confirms | — |

The rule behind the table: **the knowledge survives as long as one node does; live tracking runs wherever a district's node runs; everything that cannot be known fails to Stop.**

### 10.6 What exists, and what is needed

| Part | Status |
| --- | --- |
| Loco register: loco, district, speed, direction, functions, replicated with versions and a checksum | Done (FRED design, phase 8.1) |
| Handoff carrying loco, speed, direction and functions | Designed (chapter 5); `--transfer-loco` tests the register side |
| Turnout positions | Learned from every LocoNet (`OPC_SW_REQ`, `OPC_SW_ACK`, `OPC_SW_REP`) |
| Occupancy reports | LocoNet `OPC_INPUT_REP` (or the layout simulator's) reported on the mesh as RocNet sensor reports (group 8); not yet assigned to blocks |
| Module profiles with blocks and sensors, the district graph, the topology between districts | Module and layout files with blocks, sensors and districts load and are checked (`--check-layout`, schema version 3); bindings and the live topology are phase 1 |
| Following, ghosts, placing, the train picture with block positions | In the layout simulator only (`src/layout_sim.rs`); on the nodes after phase 1 |
| Saving the picture to disk | New: small, can come early |

### 10.7 Open questions

| # | Question | Notes |
| --- | --- | --- |
| TT1 | How much occupancy detection do FREMO modules have, and which kinds (current sensing, contacts, IR)? | Ask module owners; decides how often a train is "between X and Y" |
| TT2 | How are cars without resistor wheelsets, splitting and coupling handled? | The IR beam at the transition zone sees the whole train (5.2); inside a district, the operator confirms |
| TT3 | Should Rocrail's block reports be used as a tracking source where Rocrail runs? | Only as a candidate; the border check stays |
| TT4 | Which automatic identification is practical at an edge block: RailCom (DCC-EX, LocoNet RailCom detectors) or RFID? | See O4 |
