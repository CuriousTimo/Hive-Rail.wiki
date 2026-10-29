> **Status:** design draft. The LocoNet adapter connects a Hive-Rail node to LocoNet equipment and translates to and from [RocNet on the mesh](RocNet-on-the-Mesh). Protocol facts come from the Digitrax *LocoNet Personal Use Edition 1.0* (PE). The PE is licensed for personal use only, so it is not stored in this repository; this page only summarises what is needed for interoperability.
>
> **Implemented (2026-10-28):** the LocoNet codec (validation, stream decoding, decoded log lines), LocoNet over TCP on port 1234 with text (LbServer) and binary clients detected per client, power (GPON, GPOFF, IDLE) for the node's district, and the fast clock written to slot 123. Tested with Rocrail. Since 2026-10-28 the node is also the **slot master for its district on LocoNet over TCP**: it answers `LOCO_ADR`, `MOVE_SLOTS` and `RQ_SL_DATA` (including the fast clock slot) and decodes F0 to F12, so Rocrail's own LocoNet slot server must be off. Not yet: USB serial, working next to a LocoNet central (which stays slot master of its own LocoNet, below), switch and sensor translation.

**Contents**

1. [Role](#1-role)
2. [Translation to RocNet](#2-translation-to-rocnet)
3. [Power and short detection](#3-power-and-short-detection)
4. [Loco commands on a LocoNet central](#4-loco-commands-on-a-loconet-central)
5. [LocoNet message reference](#5-loconet-message-reference)
6. [Stage 2 test setup](#6-stage-2-test-setup)
7. [Open questions](#7-open-questions)

---

## 1. Role

```mermaid
flowchart LR
    subgraph cluster["Cluster with a LocoNet central"]
        DEV["Module LocoNet<br/>detectors, IntelliSwitch,<br/>throttles of the central"] --- IB["LocoNet central<br/>Intellibox, Digitrax, Z21"]
        IB ---|"LocoNet USB interface<br/>or LocoNet over TCP"| N["Hive-Rail node<br/>LocoNet adapter"]
    end
    N <-->|"RocNet frames"| MESH["Zenoh mesh"]
```

- The central stays the slot master of its own LocoNet, as today. The node is **one more LocoNet client**: it listens to everything and sends requests like any PC interface.
- Without FREDs on the mesh, the module LocoNet can stay connected to the central. The cabling rule for FREDs applies only when [FRED support](FRED-Throttles-and-the-Distributed-Master) is added.
- Transports: LocoNet USB interface (serial) and LocoNet over TCP in the LbServer text format (`SEND` / `RECEIVE` lines, port 1234 by default).

### Fast clock in slot 123, as recorded from Rocrail

Recorded on 2026-10-28 with Rocrail connected over LocoNet TCP, slot server on, clock at 1:1:

```text
BB 7B 00 3F                                   RQ_SL_DATA  slot 123
E7 0E 7B 01 7F 7F 5A 04 76 00 70 7F 70 3B     SL_RD_DATA  14:23 x1 (answered by Rocrail's slot server)
EF 0E 7B 01 7F 7F 5B 04 76 00 70 7F 70 32     WR_SL_DATA  14:24 x1, set by 7F 70 (Rocrail)
B4 6F 7F 5B                                   LONG_ACK    write accepted
```

| Byte | Field | Encoding |
| --- | --- | --- |
| 3 | `CLK_RATE` | 0 frozen, 1 real time, up to 127 |
| 4, 5 | `FRAC_MINS` | sub-minute counter; Rocrail always sends `7F 7F` |
| 6 | minutes | `(255 - (60 - m)) & 0x7F`, so 14:23 is `5A` (as JMRI) |
| 7 | `TRK` | bit 0 power on, bit 1 not idle, bit 2 LocoNet 1.1 |
| 8 | hours | `(256 - (24 - h)) & 0x7F`, so 14 is `76` |
| 9 | `DAYS` | day count |
| 10 | `CLK_CNTRL` | bit 6: valid clock data |
| 11, 12 | setter ID | `7F 7x` is reserved for PCs: Rocrail `7F 70`, JMRI `7F 71`, Hive-Rail `7F 7E` |

Rocrail reads slot 123 and writes the new time once per fast minute. Every slot-server answer and `LONG_ACK` arrives twice, because the interface echo reaches Rocrail's slot server as well; a reader treats identical repeats as one. JMRI's clock master writes slot 123 once per fast minute in the same way.

## 2. Translation to RocNet

| LocoNet | Direction | RocNet on the mesh |
| --- | --- | --- |
| `OPC_GPON` / `OPC_GPOFF` | both | Track power on / off for this node's district only; the result goes out as a status event on `rn/cs/node/{id}` |
| `OPC_IDLE` | LocoNet to node | Emergency stop for this node's district only |
| `OPC_IDLE` | mesh to LocoNet | Sent to local clients for a district stop and for the global emergency stop (halt on `rn/cs/all`) |
| `TRK` power bit, unrequested power off | LocoNet to mesh | Status event on `rn/cs/node/{id}`, `node/{id}/power = Short` |
| Slot 123 fast clock | mesh to LocoNet | `OPC_WR_SL_DATA` to slot 123 with setter ID `7F 7E`, on each fast minute and on every change of the `rn/ck` clock. Clock writes from LocoNet are ignored: Hive-Rail commands the clock |
| `OPC_LOCO_SPD`, `OPC_LOCO_DIRF`, `OPC_LOCO_SND` from the central's own throttles | LocoNet to mesh | Group 1 velocity / function on `rn/loco/{address}`, with the address from the central's slot |
| RocNet velocity / function for a loco in this district | mesh to LocoNet | Node acquires the address on the central (`OPC_LOCO_ADR`, null move) and writes speed and functions to that slot |
| `OPC_SW_REQ`, `OPC_SW_REP` | both | Group 1 switch on `rn/node/{id}/dev`, events for feedback |
| `OPC_INPUT_REP` | LocoNet to mesh | Group 8 sensor report on `rn/node/{id}/sr` |
| Slot 124 programming | — | Local only |

The central's slot numbers never leave the node.

## 3. Power and short detection

A short on a LocoNet central is detected when the central reports power off (`OPC_GPOFF`, or the power bit in the `TRK` byte of a slot read dropping) **without** a power-off request from the node or the mesh in the moment before. The node then reports `Short` for its district (see [RocNet on the Mesh §6](RocNet-on-the-Mesh#6-global-power-emergency-stop-and-short-circuits)). How the Intellibox Basic signals a short on LocoNet is checked in stage 2 (L-Q1).

## 4. Loco commands on a LocoNet central

When a loco enters this node's district, the node acquires its address on the central as a normal LocoNet client:

```mermaid
sequenceDiagram
    autonumber
    participant M as Mesh
    participant N as Node
    participant IB as Intellibox
    M->>N: rn/loco/1234 velocity 40
    N->>IB: OPC_LOCO_ADR 1234
    IB-->>N: SL_RD_DATA slot 17
    N->>IB: OPC_MOVE_SLOTS 17 17, null move
    N->>IB: OPC_LOCO_SPD slot 17, speed
    N->>M: rn/loco/1234/event velocity 40
    Note over N,IB: node resends speed about every 100 s<br/>so the central does not purge the slot
```

When the loco leaves the district, the node releases the slot with `OPC_SLOT_STAT1` set to COMMON (`B5 slot 03`). A COMMON slot is still refreshed, so a train straddling the district border keeps running.

The node takes the loco only on a connection whose slots belong to an external slot master (`--loconet-tcp-slots external`, the default). The register leads for a held loco: the slot master's answer to the null move (speed 0) does not overwrite it.

### 4.1 Tested with Rocrail's slot server

The test tool `--transfer-loco <address> --to <node> [--speed 0-126] [--lights]` puts a loco into a district, as a handoff will. Findings with Rocrail's slot server standing in for a central:

- **Rocrail answers a new `OPC_LOCO_ADR` with status IN_USE** (`0x30`), where the PE gives a free slot. The node therefore refuses a loco only when a throttle on the same connection already drives that slot; it follows the connection's slot traffic, so it knows those slots.
- **Rocrail drives only locos in its loco table.** For an address it does not know, it sends speed 0 to the slot about two seconds after the node took it, and the loco does not appear in Rocrail. With the loco in the table and assigned to the LocoNet interface, it runs at the speed the node set.

This is a limit of the bench setup, not of the design: in a district the node talks LocoNet to the central itself (Intellibox, Digitrax, Digikeijs, DCC-EX on the node board), and those let any address be called up, as their FREDs need. Rocrail is then a throttle or automation client next to them. To test transfers with Rocrail's slot server, put the locos in Rocrail's loco table first.

### 4.2 Loco addresses

DCC long addresses run to 10239; addresses above that are reserved. The LocoNet slot data holds 14 bits, so it is not the limit. Four-digit throttles, FREDs among them, and many centrals stop at 9999, so **1 to 9999** is the safe range for a FREMO meeting. Address 0 is the analogue loco and is not used.

## 5. LocoNet message reference

Summary of the PE message format, used by the `loconet` codec and to decode messages in the CLI log.

### 5.1 Framing

- The first byte is the **opcode** and is the only byte with bit 7 set.
- Bits 6 and 5 of the opcode give the length: `00` = 2 bytes, `01` = 4 bytes, `10` = 6 bytes, `11` = the next byte is the byte count.
- Bit 3 of the opcode set means a reply follows.
- The last byte is the **checksum**: the XOR of all bytes including the checksum is `0xFF`.
- `0x81` (busy) is a filler a master sends to hold the bus; receivers ignore it.

```mermaid
flowchart LR
    OPC["Opcode<br/>bit 7 = 1"] --> LEN{"bits 6 and 5"}
    LEN -->|00| L2["2 bytes"]
    LEN -->|01| L4["4 bytes"]
    LEN -->|10| L6["6 bytes"]
    LEN -->|11| LN["count byte follows"]
    L2 & L4 & L6 & LN --> CHK["XOR of all bytes = 0xFF"]
```

### 5.2 Opcodes

| Opcode | Name | Arguments | Reply | Hive-Rail handling |
| --- | --- | --- | --- | --- |
| `0x81` | BUSY | none | none | Ignored |
| `0x82` | GPOFF | none | none | Both ways: RocNet track power off. Unrequested from the central: short suspected |
| `0x83` | GPON | none | none | Both ways: RocNet track power on |
| `0x85` | IDLE | none | none | Both ways: RocNet halt |
| `0xA0` | LOCO_SPD | slot, speed | none | From the central's throttles: RocNet velocity. Sent by the node for locos in its district |
| `0xA1` | LOCO_DIRF | slot, direction and F0 to F4 | none | As `LOCO_SPD`: RocNet velocity direction and function F0 to F4 |
| `0xA2` | LOCO_SND | slot, F5 to F8 | none | As `LOCO_SPD`: RocNet function F5 to F8 |
| `0xB0` | SW_REQ | switch address, direction, on | `B4` only on failure | Both ways: RocNet group 1 switch |
| `0xB1` | SW_REP | turnout feedback | none | RocNet switch event |
| `0xB2` | INPUT_REP | sensor address, level | none | RocNet group 8 sensor report |
| `0xB4` | LONG_ACK | opcode answered, code | none | Read: result of the node's own requests |
| `0xB5` | SLOT_STAT1 | slot, status | none | Read: keeps the node's view of the central's slots |
| `0xB6` | CONSIST_FUNC | slot, functions | none | Not used in V1 |
| `0xB8` | UNLINK_SLOTS | two slots | `E7` | Not used in V1 |
| `0xB9` | LINK_SLOTS | two slots | `E7` | Not used in V1 |
| `0xBA` | MOVE_SLOTS | source, destination | `E7` or `B4` | Sent by the node: null move to take a slot it acquired |
| `0xBB` | RQ_SL_DATA | slot | `E7` | Sent by the node: read a slot, the clock (123) or track status |
| `0xBC` | SW_STATE | switch address | `B4` | Sent by the node to read a switch state |
| `0xBD` | SW_ACK | switch address, direction, on | `B4` | As `SW_REQ`, with acknowledge |
| `0xBF` | LOCO_ADR | address high, address low | `E7` or `B4` fail | Sent by the node to acquire a loco on its central |
| `0xE5` | PEER_XFER | source, destination, 8 data bytes | none | Local only, logged |
| `0xE7` | SL_RD_DATA | 10 slot bytes | none | Read: slot data from the central, including `TRK` power status and the clock |
| `0xED` | IMM_PACKET | raw DCC packet | `B4` | Local only |
| `0xEF` | WR_SL_DATA | 10 slot bytes | `B4` | Slot 123 clock from the mesh, slot 124 local programming |

### 5.3 Slot data

Slot read (`E7`) and slot write (`EF`) carry the same 10 data bytes:

| Byte | Content |
| --- | --- |
| 0 | Slot number |
| 1 | Status 1: consist bits 6 and 3, slot state bits 5 and 4, speed step mode bits 2 to 0 |
| 2 | Loco address, low 7 bits |
| 3 | Speed: 0 = stop, 1 = emergency stop, 2 to 127 = speed |
| 4 | DIRF: bit 5 = forward, bit 4 = F0, bits 3 to 0 = F4 to F1 |
| 5 | TRK: bit 0 = track power, bit 1 = not paused, bit 2 = LocoNet 1.1 master, bit 3 = programming track busy |
| 6 | Status 2 |
| 7 | Loco address, high 7 bits (0 = short address) |
| 8 | SND: F5 to F8 |
| 9, 10 | ID1, ID2: ID of the throttle or PC using the slot |

Long acknowledge fail codes the central may send: no free slot for `LOCO_ADR` (`B4 3F 00`), illegal move (`B4 3A 00`), switch request failed (`B4 30 00`).

### 5.4 CLI log format

Every LocoNet message in the CLI log shows the bus, the raw bytes and a decoded line:

```text
[ln  ] BF 00 0C 4C   LOCO_ADR   address 12
[ln  ] E7 0E 05 23 0C 00 20 07 00 00 00 00 00 ..   SL_RD_DATA slot 5 IDLE address 12 speed 0 fwd
[ln  ] BA 05 05 ..   MOVE_SLOTS null move slot 5 -> IN_USE
[ln  ] A0 05 28 ..   LOCO_SPD   slot 5 (address 12) speed 40 -> node-c
[ln  ] B2 21 50 ..   INPUT_REP  sensor 67 high
```


## 6. Stage 2 test setup

```mermaid
flowchart LR
    subgraph mac["MacBook"]
        HM["Hive-Rail node<br/>LocoNet adapter"]
        HM ---|"LocoNet USB interface"| IB["Intellibox Basic"]
        IB --- IS["IntelliSwitch"]
    end
    subgraph win["Windows PC"]
        HW["Hive-Rail node"] <-->|"RocNet UDP"| RR["Rocrail"]
    end
    HM <-->|"Zenoh mesh"| HW
```

- Power on/off from Rocrail switches the Intellibox's district only; the other node shows the change. The Intellibox's stop key stops its own district; the global emergency stop from any node stops it too.
- A short on the Intellibox shows as `SHORT` on both dashboards.
- Hive-Rail's fast clock appears on the Intellibox (if it keeps a LocoNet clock slot) and in Rocrail.
- IntelliSwitch points and outputs are controlled from Rocrail through the mesh.
- The Intellibox Basic holds 32 locos, enough for this setup.

## 7. Open questions

| # | Question | How it will be answered |
| --- | --- | --- |
| L-Q1 | How does the Intellibox Basic signal a short on LocoNet: `OPC_GPOFF`, the `TRK` byte, or something else? | Record in stage 2 |
| L-Q2 | Do real devices encode the fast clock minutes and hours exactly as the PE describes? | Partly answered: Rocrail and JMRI store minutes as `(255 - (60 - m)) & 0x7F` and hours as `(256 - (24 - h)) & 0x7F`, which is not what the PE text says. Check the Intellibox in stage 2 |
| L-Q3 | Functions above F8 are later LocoNet extensions not in the PE. Which does the Intellibox use? | Record in stage 2 |
| L-Q4 | Which LocoNet USB interface is used, and does it need a specific baud rate or flow control? | Stage 2 setup |
| L-Q5 | Can a Z21 in LocoNet slave mode still drive its own track? | Test with a real Z21 |
| L-Q6 | Do any clusters feed boosters over LocoNet RailSync? | Ask participants |
| L-Q7 | Does an Intellibox or Digitrax central answer a new `OPC_LOCO_ADR` with a free slot, as the PE says, and take a loco it has never seen with the right track format? | Test a transfer in stage 2 |
