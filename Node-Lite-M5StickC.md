> **Status:** working test device (2026-10-31). Firmware: [`firmware/node-lite`](https://github.com/CuriousTimo/Hive-Rail/tree/main/firmware/node-lite) in the repository.

The **M5StickC** is our **Node-Lite test device**: a Hive-Rail lite node on a small ESP32 with a screen and two buttons. It joins the mesh as a district (`M5StickC`, RocNet 199), with fake hardware instead of a real track: its buttons switch the district's power, fake a short circuit and send the global emergency stop. It is the test bed for the lite node of the [Hive-Rail board](Hive-Rail-Node-Board) (phase B0).

## Buttons and lights

![M5StickC as Node-Lite: buttons and lights](images/m5stickc-node-lite-buttons.svg)

Held with the screen facing you and the USB-C port at the bottom:

| Control | Single press | Double press | Triple press |
| --- | --- | --- |
| **A: front button (M5)** | Next screen page | **GLOBAL STOP**: every district that is ON goes to emergency stop, as the board's long press on stop | **GLOBAL GO**: ends the global stop; every district in emergency stop goes back on |
| **B: side button, right, at the screen** | District power **on / off** (the board's go and stop) | **Fake a short circuit** in this district | – |
| **Power button, left** | Hold 2 s: switch on; hold 6 s: switch off | – | – |

| Light | Meaning |
| --- | --- |
| **Red LED** (top) | On: district power ON. Blinking: STOP or SHORT. Off: power OFF |

- **After a global stop:** a triple press on **A** (or `G` on the dispatcher or a node's screen) is the **global go**: every district in emergency stop goes back on. Districts that are OFF stay OFF, a district with a SHORT stays in SHORT.
- **One district on again:** press **B** (the board's go). That also clears a SHORT.
- **Why not a double press to end it:** a stop gesture must always stop. If a district were still stopped from an earlier stop, a toggle would resume instead.
- **The district starts OFF** after a restart, as a real district does.
- A single press acts a fraction of a second after the press: the M5StickC first waits to see whether a second press follows.

## Screen

The front button switches between the pages.

**Page 1, status:**

| Line | Shows |
| --- | --- |
| Title | `Node-Lite M5StickC 199` |
| Wi-Fi | Signal strength (dBm) and IP address |
| Zenoh | `open` (green) or `CLOSED` (red), and **via**: the full node it reaches the mesh through |
| Mesh | Nodes online, and this district's power: ON (green), OFF (grey), STOP or SHORT (red) |
| hb | Heartbeats sent (tx) and received (rx) |
| heap, cpu | Free memory now and its lowest point; CPU load per core (estimate) |
| up | Time since start |
| Last line (cyan) | The last event, for example `district power ON (button)` |

**Page 2, nodes:** every node seen on the mesh with its RocNet address and district power. Green: online. Red: stale, with the seconds since its last heartbeat. `via` marks the node that carries the M5StickC.

## On the dispatcher and the other nodes

- The dispatcher's districts table shows `M5StickC` with **`199 → 101`** (its RocNet address, and the address of the node that carries it) and the register as `lite: none`.
- Its district power is in its heartbeat and in a RocNet status event on `hive/<session>/rn/cs/node/M5StickC`, so every node and the dispatcher see ON, OFF, STOP and SHORT.
- Every power change appears in the dispatcher's event list, for example `district power STOP (GLOBAL STOP from Windows)`.
- A lite node never becomes the throttle allocator or the fast clock master.

## Setting it up

1. In `firmware/node-lite`, copy `include/secrets.example.h` to `include/secrets.h` and fill in the Wi-Fi network, the address of the computer with the full node, and an OTA password. `secrets.h` is never committed.
2. Start a full node on that computer that listens for the M5StickC:
   `hive-rail --mode node --session bench --id MacBook --rocnet-address 101 --listen tcp/0.0.0.0:7447`
3. **First flash, over USB:** `pio run -e m5stick-c -t upload`. zenoh-pico's build needs CMake next to PlatformIO (`pip install cmake`).
4. **Every update after that, over Wi-Fi:**
   `PLATFORMIO_UPLOAD_FLAGS="--auth=<HIVE_OTA_PASS>" pio run -e m5stick-c-ota -t upload`
   The screen shows the progress; the M5StickC restarts with the new firmware.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Flashing over USB: `No serial data received` | The M5StickC may have switched itself off: hold the power button 2 s. If it still fails, flash at 115 200 baud with esptool |
| The Mac sees no `/dev/cu.usbserial-…` | A charge-only cable, or macOS blocking the accessory: use a data cable; check *System Settings → Privacy & Security → Allow accessories to connect* |
| Zenoh `CLOSED`, or the node never sees it | The full node must run with `--listen tcp/0.0.0.0:7447`, and the address in `secrets.h` must be that computer's; allow incoming connections for `hive-rail` in macOS |
| It flips between online and stale | Heartbeats must come every 250 ms; the nodes call a peer stale after 750 ms |

## Tests it has passed

| Date | Test | Result |
| --- | --- | --- |
| 2026-10-31 | zenoh-pico 1.10.1 on the ESP32 against the Rust nodes (Zenoh 1.10.1) | Joins as a district; other peers see it through the node that carries it, both ways |
| 2026-10-31 | Resources | About 177 KB free heap, CPU 6 % and 15 % per core with Wi-Fi, Zenoh and the screen |
| 2026-10-31 | Global stop from the mesh | A stop sent by another node puts the M5StickC into STOP within the same second |
| 2026-10-31 | Firmware update over Wi-Fi | Works (ArduinoOTA, two app slots) |

## Next

1. Global stop sent from the M5StickC (front button, double press) reaching every node.
2. **Failover:** when the node that carries it stops, the M5StickC moves to another full node by itself.
3. **Layout over the mesh:** it asks the full nodes for its district's part of the layout (track, blocks, sensors, borders).
4. **Fake track from the simulator:** the layout simulator drives the sensors of the M5StickC's district.
