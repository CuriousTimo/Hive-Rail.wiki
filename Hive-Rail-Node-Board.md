> **Status:** concept (2026-10-29). Built so far: the DCC-EX driver in Hive-Rail ([DCC-EX Adapter](DCC-EX-Adapter)) and **firmware step 1**: stock DCC-EX 5.6.6 with the board definition and a Hive-Rail add-on started from `mySetup.h`, flashed and tested on an ESP32 (8). The 2021 "ESP32 LocoNet Command Station" board is the prototype.

**Contents**

1. [Goal](#1-goal)
2. [Features](#2-features)
3. [Board and Hive-Rail: who does what](#3-board-and-hive-rail-who-does-what)
4. [Links: DCC-EX and a LocoNet buffer](#4-links-dcc-ex-and-a-loconet-buffer)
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
            DCCEX["DCC-EX (stock)<br/>DCC generation"]
            LN["LocoNet buffer<br/>next to DCC-EX"]
            IO["Relays, sensor,<br/>buttons, LEDs, OLED"]
        end
        PI["Raspberry Pi or PC<br/>Hive-Rail"]
        board <-->|"DCC-EX: serial or TCP 2560<br/>LocoNet buffer: TCP 1234 or 2nd serial"| PI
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
| Node board | DCC-EX on the board | LocoNet buffer on the board (TCP or second serial port) |
| Arduino + LocoNet buffer | DCC-EX on an Arduino Mega with a motor shield, USB serial ([DCC-EX Adapter](DCC-EX-Adapter), works now) | LocoBuffer-style USB interface on the Pi or PC ([LocoNet Adapter](LocoNet-Adapter), roadmap 6.2) |
| LocoNet central | Intellibox, Digitrax and similar | The central's own LocoNet through a USB interface |

## 2. Features

| Feature | Notes |
| --- | --- |
| ESP32 running **DCC-EX** (EX-CommandStation) | Stock DCC-EX, unchanged |
| **LocoNet buffer** next to DCC-EX | An independent service in the same firmware image: LocoNet ↔ LbServer (TCP 1234) and optionally a second serial port (4) |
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

## 4. Links: DCC-EX and a LocoNet buffer

**Decision (2026-10-29): LocoNet is not ported into DCC-EX.** The ESP32 runs a **LocoNet buffer next to stock DCC-EX**: one firmware image, two independent services that do not know about each other.

| Link | DCC-EX | LocoNet buffer |
| --- | --- | --- |
| WiFi or Ethernet | TCP 2560 (`--dccex host:2560`, works now) | TCP 1234, LbServer (standard LocoNet over TCP) |
| USB | The board's USB serial port (works now) | A **second USB-serial chip** on another ESP32 UART, so the Pi sees two serial ports |

**Implemented (2026-10-29), not yet tested on a powered bus:** `myHiveRailLocoNet.cpp` runs the LocoNet buffer in its own ESP32 task: UART2 at 16 666 baud (RX IO16 not inverted, TX IO17 inverted for the 2N3904, both configurable), waiting for a quiet bus (carrier detect plus priority delay), comparing the echo byte by byte and sending a break on a collision, and an LbServer on TCP 1234 (`SEND` → `RECEIVE` echo to all clients and `SENT OK`, or `SENT ERROR no LocoNet power` / `bus busy`). The OLED shows `LN n` (clients) or `LN off` when the bus line stays low, which means no LocoNet power (the board's 12 V). On the Hive-Rail side, `--loconet-connect <board>[:1234]` is an LbServer client that reconnects by itself and drops the echo of its own messages; the bus's slots belong to the node by default (`--loconet-connect-slots node`), for FREDs.

- **The board is the LbServer server**, because it sits on the bus; Hive-Rail connects as a client (`--loconet-connect host:1234`, to build), as JMRI or Rocrail would. The reverse (board as a client of Hive-Rail's LbServer) would loop: Hive-Rail echoes each message to its sender, and a bus bridge would put it back on the bus.
- Hive-Rail treats the board's LocoNet like any other LocoNet bus: slot master, power, fast clock and translation to RocNet stay in Hive-Rail. The LbServer client shares its code with the LocoBuffer serial adapter (roadmap 6.2).
- **Fallback if only one serial link is available:** tunnel LocoNet through DCC-EX's command hook (`myFilter`) as `<U …>`/`<u …>` frames. Not planned unless the PCB ends up with one USB port and no network.

**FRED throttles:** the board's LocoNet is driven only by the buffer, so Hive-Rail is the only slot master on it. That removes the slot master conflict of the [FRED design](FRED-Throttles-and-the-Distributed-Master#14-the-node-board-solution-and-the-mesh-wide-slot-table), and a FRED keeps its slot when it is plugged in on another module.

## 5. Stop and go buttons

- **Stop (red, IO15):** district power off **directly on the board**, so it works even when Hive-Rail or the link is down.
- **Go (green, IO13):** district power on (MAIN only), also directly on the board.
- **Implemented (2026-10-29)** as an EX-RAIL script, `firmware/node-board/myAutomation.h`: `ONBUTTON(15) POWEROFF` and `ONBUTTON(13) POWERON`. Tested on the 2021 board on USB power: each press switches DCC-EX, the OLED follows, Hive-Rail shows the district as reported by DCC-EX and sends `OPC_GPON`/`OPC_GPOFF` to its LocoNet clients.
- DCC-EX broadcasts the power change; Hive-Rail follows power changes it did not request, reports them to every node and tells its LocoNet clients.
- **Long press on stop:** a global emergency stop. The board sends an event to Hive-Rail (for example a Hive-Rail-specific LocoNet message over the buffer link) and Hive-Rail turns it into the global stop (halt on `rn/cs/all`), because it must reach the other districts.

## 6. Status LEDs and link heartbeat

Proposal for three RGB LEDs:

| LED | Shows | Source |
| --- | --- | --- |
| 1 Power | green on, dark off, yellow emergency stop, red blinking short | Board (DCC-EX state) |
| 2 Hive-Rail link | green connected, red blinking link lost | Board: the status line from Hive-Rail (implemented) |
| 3 Layout | green all neighbours fine, yellow a neighbour stale or without power, red global stop | Hive-Rail, for example Hive-Rail-specific LocoNet messages over the buffer link |

**LED 1 is implemented (2026-10-29)** in `myHiveRail.cpp`, not yet seen lit: the WS2812s run on the board's +5 V rail, which needs the 12 V supply. Dim green = MAIN on, dim red = off, orange blinking = short (overload), at about 10 % brightness (`LEVEL 26` of 255). The add-on reads the MAIN tracks' power from DCC-EX's track manager every 50 ms and drives the LEDs on RMT channel 6 (DCC-EX uses channels 0 to 3). The firmware boots cleanly with it and DCC generation is unaffected.

**Link lost:** Hive-Rail sends a heartbeat over the link. If the board misses it for about 2 s, it puts the district in a safe state (emergency stop, value to be decided) and shows it on LED 2. LocoNet throttles on the module need Hive-Rail as slot master, so they stop working without the link anyway.

### OLED screen (implemented 2026-10-29)

The add-on drives the 128x64 OLED itself (DCC-EX's `OLED_DRIVER` is left out of `config.h`), so the whole screen shows the Hive-Rail layout:

```text
▓Hive-Rail        RN101 ★▓   title bar: module name (HIVE_RAIL_NAME), RocNet ID, ★ = allocator and clock master
 06:42            ON         large: fast clock, district power (ON / OFF / STOP / SHORT, SHORT blinks)
 fast x4        district
 ─────────────────────────
 Mesh 4 nodes     locos ok   or blinking LOCOS !! when the loco registers differ
 Loco 1234 ▶ 40        F0    last loco driven on this module (or locos and slots taken)
 IP 192.168.4.1
```

Before Hive-Rail connects (`Waiting for Hive-Rail`) and after the link is lost (blinking `HIVE-RAIL LINK LOST`), the bottom lines show the WiFi name and, every 3 s in turn, the password and the IP address: what is needed to connect.

How it works, without changing DCC-EX's files:

- **A HAL device** (`halSetup()`, DCC-EX's `myHal.cpp` hook) gets `_loop()` calls from DCC-EX's main loop. The screen, the status LEDs and the reads of DCC-EX's track state run there, in DCC-EX's own thread. The screen has a frame buffer; one changed 128-byte page is sent per call, about 3 ms at 400 kHz, so DCC-EX's loop is never held up long.
- **`myFilter()`** sees every command. It answers `<U 0>` with `<u 1>` (the add-on and its protocol), takes Hive-Rail's status line, and copies the fast clock from `<JC minutes rate>`.
- **Status line from Hive-Rail, once a second:** `<U 1 rocnet nodes locos slots flags address speed dirf>`. DCC-EX accepts at most 9 parameters, so `dirf` packs F0 to F4 (bits 0 to 4) and forward (bit 7); flags are allocator (1), loco register in sync (2), emergency stop (4), register compared (8). Hive-Rail only sends it after the board answered `<U 0>`; a stock DCC-EX answers `<X>` once and gets nothing more. **The status line is also the link heartbeat:** without it for 3 s the screen and LED 2 show the link as lost.
- Our own 5x7 font and SSD1306 driver; `HIVE_RAIL_OLED_SH1106` selects the 2-column offset of an SH1106 display.

**LED 2** shows the link: green while Hive-Rail is connected, red blinking when it is lost. LED 1 shows yellow for a district emergency stop, which only Hive-Rail knows.

## 7. District transfer relays and sensor

- The relays are DCC-EX outputs. A **latching relay pulse is timed on the board**, for example as an EX-RAIL sequence that Hive-Rail starts, never over the network.
- The entry sensor is a DCC-EX sensor; DCC-EX broadcasts `<Q id>`/`<q id>` on every change.
- The state machine stays in Hive-Rail ([Transition Zone Specification](Transition-Zone-Specification)).

## 8. Firmware

**Is EX-CommandStation the right base? (open, NB-Q8)**

| Option | Strength | Weakness |
| --- | --- | --- |
| A. DCC-EX + LocoNet buffer next to it | Works today, large community, mature DCC on the ESP32, little DCC code of our own, DCC-EX unchanged | Two services on one chip; text protocol not made as a machine interface (shorts only as diagnostics, no reply without tracks, no acknowledgements, `<c>` crash); its own WiThrottle controllers bypass Hive-Rail's one-controller rule and must be switched off; does not run the fast clock |
| B. positron96 LocoNetControlStation (MIT) | LocoNet-first, same LocoNet circuit, LocoNet over TCP built in | Its own slot server conflicts with Hive-Rail as slot master; small one-person project |
| C. Own firmware in Rust (esp-rs) | Exactly the board's needs and a proper protocol; reuses Hive-Rail's LocoNet and RocNet code; the road to the end-boss level | Most work: DCC timing, programming track, overload handling of our own |

**Current direction:** stock DCC-EX stays a supported command station in every case (decision R8). The board is prototyped as option A (stock DCC-EX with a LocoNet buffer next to it) on the 2021 board, behind its own adapter in Hive-Rail so the firmware can change later. Switch to option C if the prototype hits the limits above.

- **Stock DCC-EX plus independent extra code** in the same image: the LocoNet buffer (an existing ESP32 LocoNet library, for example positron96's MIT-licensed one, compatible with DCC-EX's GPLv3), its LbServer, buttons, LEDs and the heartbeat. It runs as its own ESP32 task; DCC-EX's code is not changed.
- **It is an add-on, not a port.** Full LocoNet support in DCC-EX (DCC-EX understanding slots, throttles and LocoNet sensors) is not needed, because Hive-Rail does that. The buffer only passes LocoNet between the bus and TCP or serial.
- **No DCC-EX files change.** DCC-EX includes the user file `mySetup.h` inside `setup()`, after WiFi and the DCC engine have started. One line there starts the add-on, which lives in its own file in the sketch folder:

```cpp
// mySetup.h
extern void hiveRailBoardBegin();
hiveRailBoardBegin();
```

  `HiveRailBoard.cpp` starts an ESP32 task with the LocoNet driver on UART2 (IO16/IO17; DCC-EX uses UART0 for USB), the LbServer on TCP 1234, and later the buttons, LEDs and heartbeat. On a DCC-EX update, `config.h`, `mySetup.h` and `HiveRailBoard.cpp` are copied over, as DCC-EX users already do with their configuration.
**Build and flash** (the add-on lives in the Hive-Rail repo under `firmware/node-board/`; DCC-EX is an unmodified checkout next to it):

```sh
git clone https://github.com/DCC-EX/CommandStation-EX.git ../CommandStation-EX
pip3 install --user platformio
firmware/node-board/build.sh                                    # build
firmware/node-board/build.sh --upload /dev/cu.usbserial-0001    # build and flash
```

**Step 1 result (2026-10-29), DCC-EX 5.6.6 on an ESP32 DevKit with OLED:** 15 % RAM, 69 % flash. DCC-EX reports `HIVERAIL_ESP32` with tracks `A MAIN` and `B PROG` ("No current or short detection", as intended), the add-on logs `Hive-Rail board add-on started` and blinks the DevKit LED (GPIO2) from its own task on core 0. With tracks defined, `<1>`/`<0>` now answer `<p1>`/`<p0>` and the OLED shows `PWR On`/`PWR Off`; Hive-Rail shows the district power as confirmed by DCC-EX.

- To check: a second TCP server next to DCC-EX's WiFi server, and LocoNet timing next to DCC generation (the add-on task can run on the other ESP32 core).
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
| NB-Q3 | Do the LocoNet buffer and its TCP server run reliably next to DCC-EX (CPU, timing, WiFi)? | Prototype on the 2021 board |
| NB-Q4 | Does DCC-EX support W5500 Ethernet on an ESP32, or does the Pi provide the network? | Check DCC-EX; Ethernet stays optional |
| NB-Q5 | Pi separate, or mounted on the same board (header for a Pi Zero 2 W)? | Decide when the PCB is designed |
| NB-Q6 | How is the module identity (name, district, RocNet ID) set without a laptop at a meeting? | Web page or OLED and buttons |
| NB-Q7 | Second USB-serial chip for LocoNet, or LocoNet over the network only? Heartbeat and LED message format | Decide with the PCB design |
| NB-Q8 | DCC-EX with an add-on, or own Rust firmware for the board? | Prototype with DCC-EX first, then decide (8) |
| NB-Q9 | Does a FRED on the board's LocoNet-T get slot replies fast enough through the buffer and the network? | Measure with a real FRED (README roadmap 8.5) |
