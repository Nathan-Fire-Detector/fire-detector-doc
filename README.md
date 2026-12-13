# Fire Detector Documentation

> Source of truth for the Fire Detector IoT project: requirements, architecture, MQTT
> contract, hardware, testing and roadmap.

**Project:** Fire Detector (IoT)
**Team:** NATHAN
**Status:** M3 done - M4 next (app control + notification)
**Last updated:** 2026-12-13

## What is Fire Detector?

Fire Detector watches for smoke, flame and high temperature using an ESP32, publishes the
data over MQTT, sounds a local buzzer, and lets a user monitor the situation and control a
fan from an Android app.

| Part | Folder | Stack |
|---|---|---|
| Firmware (simulated first) | `fire-detector-wokwi` | ESP32, Arduino C++ |
| Mobile app | `fire-detector-app` | Kotlin, Jetpack Compose |
| Documentation | `fire-detector-doc` | Markdown, Mermaid |

## System at a glance

```mermaid
flowchart LR
  subgraph Device[ESP32 device]
    S[Sensors: MQ2, flame, DS18B20] --> F[Firmware]
    F --> B[Buzzer]
    F --> R[Relay -> Fan]
  end
  F <-->|MQTT topics| MQ[(HiveMQ public broker)]
  M <-->|MQTT topics| A[Android app]
  A --> N[Local notifications]
```

## Documentation map

| Document | What it covers |
|---|---|
| [concept/overview.md](concept/overview.md) | Problem, goals, users, use cases |
| [requirements/requirements.md](requirements/requirements.md) | Functional and non-functional requirements with IDs and acceptance criteria |
| [api/README.md](api/README.md) | MQTT topics, payloads, QoS, alarm and fan semantics |
| [architecture/architecture.md](architecture/architecture.md) | Components, data flows, decisions, failure modes |
| [architecture/hardware.md](architecture/hardware.md) | BOM, pin map, wiring, power and Wokwi substitutes |
| [testing.md](testing.md) | Test strategy, Wokwi scenarios, app tests, E2E matrix |
| [roadmap.md](roadmap.md) | Milestones M0-M6 and exit criteria |
| [open-questions.md](open-questions.md) | Open decisions and the decision log |

## Documentation site

This folder is also a [Docsify](https://docsify.js.org) site (Mermaid diagrams included).

```bash
nvm use          # reads .nvmrc (Node 22)
npm install
npm run docs:serve   # serves at http://localhost:3000
```

Open `http://localhost:3000` to browse the documentation with a sidebar and search.

## Glossary

| Term | Meaning |
|---|---|
| Device | The ESP32 unit with sensors, buzzer and relay. |
| App | The native Android application. |
| Broker | The MQTT server that routes messages (`broker.hivemq.com`). |
| Telemetry | Periodic sensor snapshot published by the device. |
| Alarm level | `normal`, `warning` or `fire`, computed on the device. |
| Fan state | The actual relay state reported by the device, with its source. |
| Retained message | A message the broker stores and delivers to new subscribers. |
| Last Will (LWT) | A message the broker publishes when the device disconnects unexpectedly. |
| QoS | MQTT delivery guarantee: 0 = at most once, 1 = at least once. |
| `deviceId` | Unique device name used in the topic root, e.g. `esp32-01-a1b2`. |
| Wokwi | Browser-based electronics simulator used before real hardware. |
| Paho | Eclipse Paho MQTT client library used by the Android app. |

## Conventions

- **Contract first.** The MQTT contract in `api/README.md` is the interface between firmware
  and app. It is changed in the documentation before it is changed in code.
- **ID everything.** Requirements (`FR-xx`, `NFR-xx`), tests (`TC-xx`), milestones (`Mx`) and
  decisions (`D-xx`) have stable IDs so they can be referenced from other documents.
- **Diagrams** use Mermaid so they render on GitHub and in most IDEs.
- **Language.** Documentation is written in English; the app UI can be localized later
  (see `open-questions.md`).

## Related repositories

This documentation lives next to the two implementation folders in the same project:

```
PROJECT-NATHAN-IOT/
  fire-detector-app/     Android app
  fire-detector-doc/     This documentation
  fire-detector-wokwi/   Wokwi simulation and firmware
```
