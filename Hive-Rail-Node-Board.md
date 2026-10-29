> **Status:** concept (2026-10-29). Nothing on this page is built yet except the DCC-EX driver it relies on ([DCC-EX Adapter](DCC-EX-Adapter)). The 2021 "ESP32 LocoNet Command Station" board is the prototype.

**Contents**

1. [Goal](#1-goal)
2. [Features](#2-features)
3. [Board and Hive-Rail: who does what](#3-board-and-hive-rail-who-does-what)
4. [Link and LocoNet tunnel](#4-link-and-loconet-tunnel)
5. [Stop and go buttons](#5-stop-and-go-buttons)
6. [Status LEDs and link heartbeat](#6-status-leds-and-link-heartbeat)
7. [District transfer relays and sensor](#7-district-transfer-relays-and-sensor)
8. [Firmware](#8-firmware)
9. [Prototype: the 2021 board](#9-prototype-the-2021-board)
10. [Existing projects](#10-existing-projects)
11. [Open questions](#11-open-questions)

---

## 1. Goal

A **relatively cheap, all-in-one board for a FREMO module or cluster**, easy to install: one ESP32 board that is the district's command station and its LocoNet hardware interface. Hive-Rail itself always runs on a **Raspberry Pi or a PC** next to it (or later on a Pi mounted on the same board) and talks to the board over serial, WiFi or Ethernet.

```mermaid
flowchart LR
    subgraph module["FREMO module / cluster"]
        subgraph board["Hive-Rail node board (ESP32)"]
            DCCEX["DCC-EX<br/>DCC generation"]
            LN["LocoNet driver"]
            IO["Relays, sensor,<br/>buttons, LEDs, OLED"]
        end
        PI["Raspberry Pi or PC<br/>Hive-Rail"]
        board <-->|"serial, WiFi or Ethernet<br/>DCC-EX commands + LocoNet tunnel"| PI
        LNB["LocoNet-B<br/>boosters (RailSync DCC)"] --- board
        LNT["LocoNet-T<br/>throttles, module devices"] --- board
    end
    PI <-->|"RocNet over Zenoh"| MESH["Other districts"]
    RR["Rocrail"] <-->|"LocoNet TCP or RocNet"| PI
```

**End-boss level (long term, not a requirement):** all of Hive-Rail on the ESP32 itself, with zenoh-pico for the mesh. It may not fit next to DCC generation and LocoNet; keep it in mind, but do not design for it now.

**Supported setups.** Inside Hive-Rail every setup is a **command station adapter** plus a **LocoNet bus adapter**; the node board only delivers both over one link. The other setups stay supported:

| Setup | Command station | Module LocoNet |
| --- | --- | --- |
| Node board | DCC-EX on the board | LocoNet tunnel over the same link |
| Arduino + LocoNet buffer | DCC-EX on an Arduino Mega with a motor shield, USB serial ([DCC-EX Adapter](DCC-EX-Adapter), works now) | LocoBuffer-style USB interface on the Pi or PC ([LocoNet Adapter](LocoNet-Adapter), roadmap 6.2) |
| LocoNet central | Intellibox, Digitrax and similar | The central's own LocoNet through a USB interface |

## 2. Features

| Feature | Notes |
| --- | --- |
| ESP32 running **DCC-EX** (EX-CommandStation) | Stock DCC-EX plus Hive-Rail add-on files (8) |
| **DCC generation** by DCC-EX | Main output to LocoNet-B RailSync for boosters (through a MIC4426 on the prototype), optional programming track |
| **LocoNet-B and LocoNet-T** ports | B: RailSync carries DCC for the boosters. T: 12 V for throttles and devices |
| **OLED** | DCC-EX's own display: version, power, fast clock |
| **District transfer relays and sensor** | For the [Transition Zone](Transition-Zone-Specification) |
| **Stop and go buttons** | Work without Hive-Rail (5) |
| **Status LEDs** | Power, link, layout (6) |
| Link to Hive-Rail over **serial, WiFi or optional Ethernet** | DCC-EX handles the transports |

## 3. Board and Hive-Rail: who does what

**Rule:** the board does everything **timing-critical**, Hive-Rail makes the **decisions**.

| Board (ESP32, DCC-EX) | Hive-Rail (Pi or PC) |
| --- | --- |
| DCC signal generation | District power policy, global emergency stop, short reporting on the mesh |
| LocoNet bit timing and collision handling | LocoNet slot master, routing, translation to RocNet |
| Relay pulse timing, sensor debounce | Transition zone state machine and handoff |
| Stop and go buttons, LEDs, OLED | Fast clock master (the board displays it and writes LocoNet slot 123) |
| Link transports | Mesh, dashboard, Rocrail |

## 4. Link and LocoNet tunnel

One link carries both protocols, so serial, WiFi and Ethernet all work the same way:

- **DCC-EX native commands**, as in the [DCC-EX Adapter](DCC-EX-Adapter): `<1>`, `<0>`, `<!>`, `<JC>`, `<p1>`, overload diagnostics, sensors `<Q>`/`<q>`, outputs.
- **LocoNet tunnelled as DCC-EX-style frames**, through DCC-EX's official command hook (`myFilter`, `DCCEXParser::setFilter`). Proposal, letters still to be fixed (`U` and `u` are unused in DCC-EX 5.6):

| Direction | Frame | Meaning |
| --- | --- | --- |
| Hive-Rail to board | `<U 83 7C>` | Send this LocoNet message on the module LocoNet |
| Board to Hive-Rail | `<u 83 7C>` | This LocoNet message was received (including the echo of our own) |
| Hive-Rail to board | `<U HB>` (example) | Link heartbeat (6) |

On the Hive-Rail side, the DCC-EX driver passes `<u …>` frames to the existing LocoNet code (slot master, power, fast clock), so the module LocoNet behaves like one more LocoNet client next to Rocrail over TCP.

## 5. Stop and go buttons

- **Stop:** district power off (or emergency stop, to be decided) **directly on the board**, so it works even when Hive-Rail or the link is down.
- **Go:** district power on, also directly on the board.
- DCC-EX broadcasts `<p0>`/`<p1>`; Hive-Rail already follows power changes it did not request and reports them to every node.
- **Long press on stop:** a global emergency stop. The board sends an event over the link and Hive-Rail turns it into the global stop (halt on `rn/cs/all`), because it must reach the other districts.

## 6. Status LEDs and link heartbeat

Proposal for three RGB LEDs:

| LED | Shows | Source |
| --- | --- | --- |
| 1 Power | green on, dark off, yellow emergency stop, red blinking short | Board (DCC-EX state) |
| 2 Hive-Rail link | green connected, red blinking link lost | Board: heartbeat from Hive-Rail |
| 3 Layout | green all neighbours fine, yellow a neighbour stale or without power, red global stop | Hive-Rail, through the link |

**Link lost:** Hive-Rail sends a heartbeat over the link. If the board misses it for about 2 s, it puts the district in a safe state (emergency stop, value to be decided) and shows it on LED 2. LocoNet throttles on the module need Hive-Rail as slot master, so they stop working without the link anyway.

## 7. District transfer relays and sensor

- The relays are DCC-EX outputs. A **latching relay pulse is timed on the board**, for example as an EX-RAIL sequence that Hive-Rail starts, never over the network.
- The entry sensor is a DCC-EX sensor; DCC-EX broadcasts `<Q id>`/`<q id>` on every change.
- The state machine stays in Hive-Rail ([Transition Zone Specification](Transition-Zone-Specification)).

## 8. Firmware

**Is EX-CommandStation the right base? (open, NB-Q8)**

| Option | Strength | Weakness |
| --- | --- | --- |
| A. DCC-EX + Hive-Rail add-on | Works today, large community, mature DCC on the ESP32, little DCC code of our own | No LocoNet; add-on or fork maintenance; text protocol not made as a machine interface (shorts only as diagnostics, no reply without tracks, no acknowledgements, `<c>` crash); its own WiThrottle controllers bypass Hive-Rail's one-controller rule and must be switched off; does not run the fast clock |
| B. positron96 LocoNetControlStation (MIT) | LocoNet-first, same LocoNet circuit, LocoNet over TCP built in | Its own slot server conflicts with Hive-Rail as slot master; small one-person project |
| C. Own firmware in Rust (esp-rs) | Exactly the board's needs and a proper protocol; reuses Hive-Rail's LocoNet and RocNet code; the road to the end-boss level | Most work: DCC timing, programming track, overload handling of our own |

**Current direction:** stock DCC-EX stays a supported command station in every case (decision R8). The board is prototyped as option A on the 2021 board, behind its own adapter in Hive-Rail so the firmware can change later. Switch to option C if the prototype hits the limits above.

- **Stock DCC-EX plus Hive-Rail add-on files**: a LocoNet driver for the ESP32 UART (an existing library, for example positron96's MIT-licensed one, compatible with DCC-EX's GPLv3), the `myFilter` hook for the tunnel, buttons, LEDs and the heartbeat.
- DCC-EX has no general "call my code every loop" hook for add-ons. Either LocoNet runs in its own ESP32 task with a queue, or a one-line patch adds a loop call. To be settled with a prototype.
- **Board definition** in DCC-EX's `config.h`, for the prototype:

```cpp
// A = MAIN: DCC to LocoNet-B RailSync via MIC4426, no current sense (boosters measure)
// B = PROG: L6202, second input through a 74HC04, no usable sense
#define HIVE_RAIL_TEST_BOARD F("HIVERAIL_ESP32"), \
  new MotorDriver(32, 25, UNUSED_PIN, UNUSED_PIN, UNUSED_PIN, 1.0, 5000, UNUSED_PIN), \
  new MotorDriver(33, 26, UNUSED_PIN, UNUSED_PIN, UNUSED_PIN, 1.0, 250, UNUSED_PIN)
#define MOTOR_SHIELD_TYPE HIVE_RAIL_TEST_BOARD
```

A negative enable pin (`-32`) makes the enable active-low; which polarity switches the RailSync DCC off on `<0>` is tested on the board.

## 9. Prototype: the 2021 board

"ESP32 LocoNet Command Station" (Eagle 9.6.2, January 2021): ESP32 DevKit V1, LocoNet-T and LocoNet-B sockets, LM393 LocoNet receiver, MIC4426 RailSync driver, L6202 programming track, W5500 Ethernet, OLED, three WS2812 LEDs, red and green buttons. CAN is on the board but not needed.

| Function | GPIO |
| --- | --- |
| LocoNet RX / TX | IO16 / IO17 |
| DCC main signal / enable (MIC4426) | IO25 / IO32 |
| Programming track signal / enable / sense (L6202) | IO26 / IO33 / IO39 |
| OLED SDA / SCL | IO21 / IO22 |
| W5500 MOSI / MISO / SCK / CS / reset | IO23 / IO19 / IO18 / IO5 / IO34 |
| Red / green button | IO15 / IO13 |
| WS2812 LEDs | IO4 |

IO34 and IO35 are input-only on the ESP32, so the W5500 reset on IO34 cannot be driven by firmware.

## 10. Existing projects

| Project | Relation |
| --- | --- |
| [IoTT RedHat++ shield and IoTT Stick](https://github.com/mesheets/IoTTStick) | Adds LocoNet to a DCC-EX Arduino with a second ESP32 (the IoTT Stick) |
| [positron96/LocoNetControlStation](https://github.com/positron96/LocoNetControlStation) (MIT) | ESP32 LocoNet command station with its own DCC (DCC++ lineage) and the same LocoNet circuit on GPIO16/17. Source of a LocoNet library |
| DCC-EX itself | No LocoNet support |

## 11. Open questions

| # | Question | How it will be answered |
| --- | --- | --- |
| NB-Q1 | Is the stop button power off or emergency stop? | Decide with FREMO operators |
| NB-Q2 | What does the board do when the link is lost: emergency stop, power off, or keep running? | Decide; start with emergency stop |
| NB-Q3 | LocoNet in its own ESP32 task, or a one-line DCC-EX loop hook? | Prototype on the 2021 board |
| NB-Q4 | Does DCC-EX support W5500 Ethernet on an ESP32, or does the Pi provide the network? | Check DCC-EX; Ethernet stays optional |
| NB-Q5 | Pi separate, or mounted on the same board (header for a Pi Zero 2 W)? | Decide when the PCB is designed |
| NB-Q6 | How is the module identity (name, district, RocNet ID) set without a laptop at a meeting? | Web page or OLED and buttons |
| NB-Q7 | Tunnel letters and heartbeat format | Fix when the Hive-Rail side is built |
| NB-Q8 | DCC-EX with an add-on, or own Rust firmware for the board? | Prototype with DCC-EX first, then decide (8) |
