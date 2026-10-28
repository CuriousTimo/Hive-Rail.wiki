Welcome to the Hive-Rail wiki!

Hive-Rail lets FREMO participants run their module clusters as independent power districts, each with its own command station and a small Hive-Rail node, and makes them work together as one layout with no central server. Operators keep using their LocoNet throttles: a FRED or Fredi plugged into any module drives its loco wherever it is.

```mermaid
flowchart LR
    subgraph A["Cluster A"]
        FA["FREDs, detectors"] --- NA["Hive-Rail node"] --- CA["DCC-EX"]
    end
    subgraph B["Cluster B"]
        FB["FREDs, detectors"] --- NB["Hive-Rail node"] --- CB["DCC-EX or<br/>LocoNet central"]
    end
    subgraph C["Cluster C"]
        FC["FREDs, detectors"] --- NC["Hive-Rail node"] --- CC["DCC-EX"]
    end
    NA <-->|"Zenoh mesh"| NB <-->|"Zenoh mesh"| NC
```

## Design documents

- [Architecture and Design Specification](Hive%E2%80%90Rail:-Architecture-and-Design-Specification): goals, safety rules, heartbeats, handoff, actors, roadmap
- [LocoNet and the Distributed Master](LocoNet-and-the-Distributed-Master): the primary use case. Throttle bus, distributed slot master, routing, global power and shorts, fast clock, LocoNet message reference, test setups
- [Transition Zone Specification](Transition-Zone-Specification): catch-and-takeover between clusters with a dual-coil latching relay
- [RocNet Compatibility Matrix](RocNet-Compatibility-Matrix)

## Current focus

1. Global power on/off and short-circuit reporting across all nodes
2. Fast clock shared by the mesh and shown on every node
3. A clear CLI view with decoded LocoNet messages

First test setup: Hive-Rail on a MacBook and a Windows PC, with Rocrail on the Windows PC connected over LocoNet over TCP. Next: a LocoNet USB interface with an Intellibox Basic and IntelliSwitch.
