# 📡 ESP32 Mini Firewall Gateway

[![Firmware](https://github.com/MarcoRodrigues00/ESP32-Mini-Firewall-Gateway/actions/workflows/firmware.yml/badge.svg)](https://github.com/MarcoRodrigues00/ESP32-Mini-Firewall-Gateway/actions/workflows/firmware.yml)

🇧🇷 [Versão em português](README.pt-BR.md)

A cyber-physical security monitor running on a **real ESP32**: the microcontroller brings up its own Wi-Fi access point, serves an embedded web dashboard and logs, in real time, HTTP floods, route scans, access to sensitive paths and power telemetry (INA219). All in C++ with FreeRTOS, no cloud and no CDN (Content Delivery Network).

Built for the Performance of Cyber-Physical Systems course at PUCPR. It is a **didactic lab system**: it detects and logs, but does not replace a professional firewall, IDS/IPS (Intrusion Detection / Prevention System) or router.

![Embedded dashboard event timeline](evidencias/25-logs-ui-premium.png)

## What this demonstrates

- **Detection logic on constrained hardware:** flood, scan and sensitive-path rules with bounded memory.
- **Secure embedded engineering:** no credentials in the repo, secrets never echoed back, HTML output escaped against XSS (Cross-Site Scripting).
- **Concurrency and performance:** FreeRTOS tasks pinned to cores, metric snapshots, measured heap, flash and timing.
- **Evidence discipline:** bench screenshots, API (Application Programming Interface) captures, an HTTP smoke test and a CI (Continuous Integration) firmware build.

## Features

- **Own access point** (`ESP32-Firewall-Lab`, `192.168.4.1`) in AP+STA (Access Point + Station) mode, with optional upstream Wi-Fi configured from the web, no reflash needed.
- **Didactic HTTP firewall/IDS:** more than 20 requests in 10 s raise a `SECURITY` flood event; 5 × 404 in 15 s flags a scan; hits on paths like `/admin`, `/wp-admin` and `/etc/passwd` become IDS events.
- **Traffic monitor** (`/traffic`): total requests, 404s, sensitive routes, last IP, short User-Agent and top routes.
- **Four event levels** (`INFO`, `WARN`, `ERROR`, `SECURITY`): 40-event ring buffer in RAM and selective persistence in LittleFS.
- **Power telemetry** with INA219 (voltage, current, power), read in the background; without the sensor the system keeps running and shows `n/d`.
- **Performance metrics:** uptime, free and minimum heap, flash, FreeRTOS tasks and execution time of the main functions.
- **JSON APIs** (`/api/status`, `/api/events`, `/api/traffic`, `/api/report`) and an embedded technical report at `/report`.

## Architecture

```mermaid
flowchart LR
    C["Client on the AP<br/>(browser or attacker)"] --> WS["WebServer.h<br/>port 80"]
    WS --> FW["Didactic firewall / IDS<br/>flood · scan · sensitive routes"]
    WS --> UI["Embedded HTML pages<br/>dashboard · logs · traffic · report"]
    WS --> API["JSON APIs"]
    FW --> RAM["Event buffer<br/>40 in RAM"]
    RAM --> LFS[("LittleFS<br/>/events.log")]
    RAM --> UI
    MET["taskMetrics<br/>(FreeRTOS)"] --> SNAP["Metrics snapshot"]
    INA["INA219 · I2C"] --> MET
    SNAP --> UI
    SNAP --> API
    GW["Gateway AP+STA"] --> UP["Upstream Wi-Fi<br/>(optional)"]
```

Three FreeRTOS tasks pinned to cores (`xTaskCreatePinnedToCore`): `taskWebServer` serves HTTP while `taskMetrics` and `taskHeartbeat` run on the other core. Requests read a metrics **snapshot**, and only the metrics task touches the I2C (Inter-Integrated Circuit) bus, so a page never waits on the sensor.

More detail (in Portuguese) in [docs/arquitetura-tecnica.md](docs/arquitetura-tecnica.md) and [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

## Engineering decisions

| Decision | Why |
|---|---|
| No `delay()` in the main flow; tasks use `vTaskDelay` | the web server keeps responding while metrics are collected |
| In-memory metrics snapshot | HTTP requests never touch I2C or contend for the sensor |
| Persist only `WARN`, `ERROR`, `SECURITY` and system events | avoids wearing out flash on every normal request |
| Rotate `/events.log` at 16 KB | predictable storage, no risk of filling LittleFS |
| AP password outside the code (`include/secrets.h`, git-ignored) | the firmware won't build without it, and no credential reaches the repo |
| Upstream passphrase never shown in HTML, API, logs or Serial | the UI only says whether one is saved |
| Escaped HTML output | routes and events come from the requester; unescaped, they become XSS on the dashboard |

Security controls, known risks and what would change in production: [docs/HARDENING.md](docs/HARDENING.md).

## Hardware

| Component | Role | Status |
|---|---|---|
| ESP32 DevKit (`esp32dev`) | microcontroller, Wi-Fi AP and web server | in use |
| INA219 (I2C: SDA `GPIO 21`, SCL `GPIO 22`) | voltage, current and power | in use |
| DHT22 and MQ-2 | temperature/humidity and gas | planned |
| 5 V relay and 5 V fan (never straight on a GPIO) | actuators | planned |
| Physical button with interrupt | toggle containment mode | planned |

Wiring and electrical notes: [docs/HARDWARE.md](docs/HARDWARE.md).

## Build and flash

Requires [PlatformIO](https://platformio.org/) and an ESP32 DevKit.

```bash
# 1. Set the lab AP password (the file stays out of git)
cp include/secrets_example.h include/secrets.h
#    edit include/secrets.h and change LAB_AP_PASSPHRASE (8 to 63 characters)

# 2. Build and flash
pio run
pio run -t upload

# 3. Watch the boot
pio device monitor -b 115200
```

Then join the `ESP32-Firewall-Lab` Wi-Fi and open `http://192.168.4.1/`. CI builds the firmware on every push and pull request. Operation and recovery runbook: [docs/RUNBOOK.md](docs/RUNBOOK.md).

## Routes

| Route | What it shows |
|---|---|
| `/` | dashboard with performance, firewall, clients, logs, configuration, about and changelog |
| `/logs` (or `/eventos`) | event timeline by severity |
| `/traffic` | HTTP traffic monitor |
| `/gateway` and `/wifi` | AP+STA state and upstream configuration |
| `/report` and `/evidencias` | technical report for presentations |
| `/demo` | guided walkthrough, with `/demo/flood`, `/demo/ids` and `/demo/scan` generating controlled events |
| `/api/status`, `/api/events`, `/api/events/persistent`, `/api/traffic`, `/api/report` | JSON data |

Full API reference with every field: [docs/api-reference.md](docs/api-reference.md).

## Tests and evidence

- **HTTP smoke test** against the real board, producing a Markdown report: `python3 tools/smoke_test_http.py --base-url http://192.168.4.1` ([docs/smoke-test.md](docs/smoke-test.md)).
- **Offline check** (build, registered routes, minimum docs) without joining the AP: `python3 tools/offline_project_check.py` ([docs/offline-check.md](docs/offline-check.md)).
- **Bench evidence** (screenshots, API responses and reports) in [`evidencias/`](evidencias/), with the walkthrough in [docs/evidencias.md](docs/evidencias.md).

## Limitations (on purpose, documented)

- Detects and logs; **does not block** traffic. The firewall only sees HTTP requests made to the dashboard.
- No HTTPS inspection or packet capture.
- `/wifi` and `/logs/clear-persistent` have no authentication: lab network only.
- The upstream passphrase is stored in `/wifi.json` on LittleFS, without flash encryption.
- Event time is relative to boot (no RTC or NTP).
- NAT (Network Address Translation) is experimental and depends on NAPT support in the installed core's lwIP. The ESP-IDF proof of concept lives in [`experiments/nat-router-poc`](experiments/nat-router-poc) and the `experiment/*` branches.
- Sensors beyond the INA219, actuators, hardware interrupt and power-saving mode are still planned ([docs/backlog-final.md](docs/backlog-final.md)).

## Layout

```
src/main.cpp           firmware (Wi-Fi, web server, firewall/IDS, events, metrics, tasks)
include/               secrets_example.h (AP credential template)
tools/                 HTTP smoke test, offline check and presentation generator
docs/                  architecture, API, hardening, runbook, tests, demo script
evidencias/            bench screenshots and reports
experiments/           ESP-IDF NAT proof of concept
```

---

Built by **Marco Rodrigues** · [github.com/MarcoRodrigues00](https://github.com/MarcoRodrigues00) · [MIT License](LICENSE)
