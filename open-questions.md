# Open Questions

> Decisions that are not settled yet, plus the decisions already closed. Every open question
> should have a recommendation and an owner so it does not block a milestone.

**Status:** M0 baseline
**Last updated:** 2026-12-13

## 1. How to use this file

- **Open** questions are reviewed at the start of each milestone.
- A **closed** question moves to the decision log in section 3 with a date.
- The IDs (`OQ-xx`, `D-xx`) are referenced from other documents.

## 2. Open questions

| ID | Question | Context | Recommendation | Owner | Status |
|---|---|---|---|---|---|
| OQ-01 | Exact alarm thresholds? | Smoke 300/1000 ppm, temp 45/55 °C and flame midpoint are placeholders. | Keep placeholders for M1; calibrate in Wokwi, recalibrate on hardware (M6). | Firmware | Open |
| OQ-02 | Auto fan OFF after a cooldown? | v1 turns the fan on automatically but never off. | Keep manual OFF in v1; revisit after the demo. | Firmware/App | Open |
| OQ-03 | TLS (8883/8884) for the final demo? | Plain 1883 works in Wokwi; TLS needs certificates on the ESP32. | Stay on 1883 for the course demo; document TLS as future work. | Firmware/App | Open |
| OQ-04 | Which `deviceId` suffix? | Needed to avoid collisions on the public broker. | Choose one short suffix per team, e.g. `esp32-01-a1b2`, and use it everywhere. | Team | Open |
| OQ-05 | App UI language? | Documentation is English; the team is Indonesian. | English UI strings in v1; add Indonesian later if required by the course. | App | Open |
| OQ-06 | Fan type for the demo? | Mains fans are dangerous; the relay must match. | Low-voltage DC fan (5 V/12 V) for the demo, or supervised mains wiring. | Hardware | Open |
| OQ-07 | Real relay polarity? | Boards can be active-low or active-high. | Verify at M6; set `RELAY_ACTIVE_LOW` accordingly. | Firmware | Open |
| OQ-08 | Buzzer type? | Active buzzers beep on power; passive need a tone. | Check the physical part; set `BUZZER_ACTIVE`. | Firmware | Open |
| OQ-09 | Wokwi project ownership and link? | The team needs a shared project. | One shared Wokwi project; put the link in `fire-detector-wokwi/README.md`. | Team | Open |
| OQ-10 | Multi-device support in the app? | v1 connects to one device. | Out of scope; design the settings so it can be extended later. | App | Open |

## 3. Decision log (closed)

| ID | Decision | Date | Rationale | Where documented |
|---|---|---|---|---|
| D-01 | DS18B20 only; humidity removed from v1 | 2026-12-13 | DS18B20 measures temperature only; team chose to drop humidity | Requirements, API, Hardware |
| D-02 | Flame simulated with a photoresistor | 2026-12-13 | Wokwi has no KY-026; the LDR provides an analog signal | Hardware, Requirements |
| D-03 | Fan auto ON on fire + manual override | 2026-12-13 | Safety default while keeping user control | API, Architecture |
| D-04 | Eclipse Paho as the Android MQTT client | 2026-12-13 | Simple and well documented for Kotlin/Android | Architecture |
| D-05 | Public HiveMQ broker | 2026-12-13 | Free, no setup, matches the course needs | API |
| D-06 | Local notifications via a foreground service | 2026-12-13 | No backend/FCM in the project | Architecture, Requirements |
| D-07 | Contract-first documentation | 2026-12-13 | Prevents firmware/app drift | README, Architecture |
| D-08 | Alarm classification on the device | 2026-12-13 | Works without the app; low latency | Architecture |
| D-09 | No backend server | 2026-12-13 | The broker is the only shared infrastructure | Architecture |

## 4. Deferred ideas

Not in v1; keep for a future version:

- Humidity via a DHT22 (would be a `v2` telemetry field).
- Auto fan OFF after a configurable cooldown.
- Sensor history chart in the app.
- Multiple devices / rooms in one app.
- Push notifications through FCM with a backend.
- TLS with proper certificates.
- Local Mosquitto broker as a fallback for demos.
- Data logging (SD card or database).
