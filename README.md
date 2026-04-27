# NodeRED LOGO 8.4 — Modbus TCP Control & Sensor Dashboard

A Node-RED project running on a Raspberry Pi that communicates with a **Siemens LOGO! 8.4 PLC** and an **ESP32-S3 weather station** over Modbus TCP.

## Screenshot

![Node-RED editor showing the Modbus Blink flow](docs/node-red-editor.png)

---

## Architecture

```
                        ┌─────────────────────────────────┐
                        │        Raspberry Pi              │
                        │         10.42.0.1                │
                        │                                  │
                        │  ┌───────────────────────────┐   │
                        │  │  Docker (--network host)   │   │
                        │  │                           │   │
                        │  │  ┌─────────────────────┐  │   │
                        │  │  │  Node-RED  :1880     │  │   │
                        │  │  │  node-red-contrib-   │  │   │
                        │  │  │  modbus  v5.45.2     │  │   │
                        │  │  └─────────────────────┘  │   │
                        │  └───────────────────────────┘   │
                        └──────────┬──────────┬────────────┘
                                   │          │
               Modbus TCP :502      │          │  Modbus TCP :502
                    ┌──────────────┘          └──────────────┐
                    ▼                                         ▼
        ┌─────────────────────┐                 ┌─────────────────────┐
        │  Siemens LOGO! 8.4  │                 │   ESP32-S3          │
        │     10.42.0.10      │                 │   10.42.0.201       │
        │                     │                 │                     │
        │  Q1 (VX1.0 coil 8)  │                 │  XY-MD02 sensor     │
        │  Q2 (coil 8193)     │                 │  HR0: Temperature   │
        │  Q3 (coil 8194)     │                 │  HR1: Humidity      │
        │  HR801: VM write    │                 │  HR2: Status        │
        └─────────────────────┘                 │  HR3: Poll count    │
                                                └─────────────────────┘
```

---

## Prerequisites

- Raspberry Pi (tested on Pi with Debian/Raspberry Pi OS)
- Docker installed
- Siemens LOGO! 8.4 PLC on the same LAN (`10.42.0.10`)
- ESP32-S3 running Modbus TCP slave firmware (`10.42.0.201`)

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/patthananb/NodeRED_LOGO8.4.git
cd NodeRED_LOGO8.4
```

### 2. Start Node-RED with host networking

> **Important:** Node-RED must use `--network host` so it can reach devices on the `10.42.0.x` subnet via `eth0`. The default Docker bridge network has no route to that subnet.

```bash
docker run -d \
  --name nodered \
  --network host \
  --restart unless-stopped \
  -v node_red_data:/data \
  -e FLOWS=flows.json \
  nodered/node-red
```

### 3. Install the Modbus plugin

```bash
docker exec nodered npm install node-red-contrib-modbus --prefix /data
docker restart nodered
```

### 4. Deploy flows and settings

```bash
docker cp config/flows.json   nodered:/data/flows.json
docker cp config/settings.js  nodered:/data/settings.js
docker cp config/package.json nodered:/data/package.json
docker restart nodered
```

Access the editor at `http://<raspberry-pi-ip>:1880`

---

## Node-RED Flows

### Tab 1 — Modbus Blink

Alternates holding register 801 between `0` and `1` on the LOGO! PLC at `10.42.0.10:502`.

| Node | Type | Description |
|------|------|-------------|
| Start Blink | Inject | Sends `"start"` to the controller |
| Stop Blink | Inject | Sends `"stop"` to the controller |
| Blink Controller | Function | Opens one persistent TCP connection on Start, writes FC6 every 1000 ms, writes `0` and closes on Stop |

**Register:** HR801 (0-based address 800), FC6 — Write Single Register.

**Connection behaviour:** a single TCP connection is held open while blinking and closed immediately on Stop — no persistent connection is held at rest, so external tools like `mbpoll` can connect freely after Stop.

---

### Tab 2 — ESP32 Sensor (Modbus TCP)

Reads temperature, humidity, status, and poll count from the ESP32-S3 weather station at `10.42.0.201:502` every 5 seconds.

| Node | Type | Description |
|------|------|-------------|
| Poll every 5s | Inject | Fires on deploy, repeats every 5 s |
| FC03 Read HR0-HR3 | modbus-read | FC03, unit ID 1, start address 0, quantity 4 |
| Parse Sensor Data | Function | Converts raw register values to engineering units |
| Sensor Data | Debug | Displays parsed object in the sidebar |

**ESP32 Modbus Register Map (FC03, 0-based):**

| Register | Name | Conversion | Unit |
|----------|------|------------|------|
| HR0 | Temperature | value ÷ 10 (signed int16) | °C |
| HR1 | Humidity | value ÷ 10 | %RH |
| HR2 | Status | 0=OK, 1=timeout, 2=CRC err, 3=exception | — |
| HR3 | Poll count | rolls over at 65535 | — |

**Parse function logic:**
```javascript
var r = msg.payload;
var tempRaw = r[0] > 32767 ? r[0] - 65536 : r[0]; // handle signed int16
msg.payload = {
    temperature: tempRaw / 10.0,
    humidity:    r[1] / 10.0,
    status:      r[2],
    poll_count:  r[3]
};
```

---

### Tab 3 — LED Sequence

Turns Q1 → Q2 → Q3 on in sequence (one at a time), cycling every 500 ms. All outputs are turned off on Stop.

| Node | Type | Description |
|------|------|-------------|
| Start | Inject | Sends `"start"` |
| Stop | Inject | Sends `"stop"` — writes all coils OFF then closes connection |
| Sequence Controller | Function | Persistent TCP connection, 3× FC5 writes per step |
| Sequence Status | Debug | Shows currently active output name |

**Coil addresses (0-based, FC5 — Write Single Coil):**

| Output | Coil address (0-based) | LOGO! VM notation |
|--------|------------------------|-------------------|
| Q1 | 8 | VX1.0 |
| Q2 | 8193 | — |
| Q3 | 8194 | — |

**Connection behaviour:** one persistent TCP connection for the entire session. On Stop, all three coils are written to `0x0000` (OFF) before the connection is closed.

---

## LOGO! 8.4 Modbus Notes

### Single-client TCP server

The LOGO! 8.4 Modbus TCP server accepts **only one client at a time**. If Node-RED holds a connection, `mbpoll` or any other external tool will receive `ECONNREFUSED`.

Always Stop the relevant flow before using external tools, then wait ~1 second for the connection to close:

```bash
# Write Q1, Q2, Q3 all ON (0-based addressing with -0 flag)
mbpoll -m tcp -a 1 -t 0 -0 -r 8192 10.42.0.10 1 1 1

# Write all OFF
mbpoll -m tcp -a 1 -t 0 -0 -r 8192 10.42.0.10 0 0 0

# Read holding register 801
mbpoll -m tcp -a 1 -t 4 -r 801 -c 1 10.42.0.10
```

### Direct Q output writes

The LOGO! 8.4 does **not** support writing Q outputs directly via high-address coils (e.g., 8192+). Q outputs must be controlled via **VM (Variable Memory) bits** mapped to **Network Inputs (NI)** in the LOGO! program.

In this project Q1 is mapped to VX1.0 (coil 8, 0-based). To find the correct VM addresses for other outputs, open **LOGO! Soft Comfort → Tools → Ethernet Connections** and inspect the NI/VM mapping.

### Polling rate warning

Do **not** open and close TCP connections faster than once every ~500 ms. Connecting at 100 ms intervals (10 connects/sec) will crash the LOGO!'s Modbus TCP server, requiring a PLC power cycle or program restart to recover.

---

## Docker Volume Files

The following files from the `node_red_data` Docker volume are tracked in this repository:

| File | Description |
|------|-------------|
| `config/flows.json` | All Node-RED flows (3 tabs) |
| `config/settings.js` | Node-RED runtime configuration |
| `config/package.json` | npm dependencies (`node-red-contrib-modbus`) |
| `config/flows_cred.json` | Encrypted node credentials (system-generated key) |

To re-apply after a fresh container:

```bash
docker cp config/flows.json    nodered:/data/flows.json
docker cp config/settings.js   nodered:/data/settings.js
docker cp config/package.json  nodered:/data/package.json
docker restart nodered
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `ECONNREFUSED` on LOGO! port 502 | Node-RED flow holds the connection | Stop the blink/sequence flow, wait 1 s, retry |
| `ECONNREFUSED` after rapid polling | LOGO! TCP stack crashed from too many connect/disconnect cycles | Power cycle the LOGO! or stop/start its program via LOGO! Soft Comfort |
| Node-RED can't reach `10.42.0.x` | Docker bridge network has no route to that subnet | Recreate container with `--network host` (see Installation step 2) |
| `require is not defined` in function node | Built-in Node.js module not declared in `libs` | Add `{"var": "net", "module": "net"}` to the function node's **libs** array in the node editor |
| ESP32 `ECONNREFUSED` | ESP32 Modbus server is also single-client | Check for another connected client; ESP32 also only allows one TCP connection at a time |
| LOGO! port 502 closed after power cycle | Modbus server not yet started | Wait ~10 s after power-on for the LOGO! program to start |

---

## Project Structure

```
NodeRED_LOGO8.4/
├── config/
│   ├── flows.json          # Node-RED flows (3 tabs)
│   ├── settings.js         # Node-RED runtime settings
│   ├── package.json        # npm dependencies
│   └── flows_cred.json     # Encrypted node credentials
├── .gitignore
└── README.md
```

---

## Links

- [Node-RED Documentation](https://nodered.org/docs/)
- [node-red-contrib-modbus](https://github.com/biancoroyal/node-red-contrib-modbus)
- [Siemens LOGO! 8 Modbus Manual](https://support.industry.siemens.com/cs/document/109741041)
