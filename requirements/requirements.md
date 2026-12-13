# Requirements

> Source of truth for the Fire Detector project. Every requirement has an ID so it can be
> referenced from the architecture, the MQTT contract, tests and the roadmap.

## 1. Purpose

Fire Detector is an IoT system that detects smoke, flame and high temperature with an ESP32,
publishes the sensor data over MQTT, and lets a user monitor the condition and control a fan
from an Android app.

The system is developed and demonstrated in three parts:

1. **Firmware** — ESP32 sketch, first simulated in Wokwi, later run on real hardware.
2. **Messaging** — MQTT topics and JSON payloads on a public broker (HiveMQ).
3. **Mobile app** — native Android (Kotlin + Jetpack Compose).

## 2. Scope

### In scope

- Reading smoke, flame and temperature from the sensors.
- Classifying an alarm level (`normal`, `warning`, `fire`) and sounding a buzzer.
- Controlling a fan through a relay, automatically on fire and manually from the app.
- Publishing telemetry and events over MQTT; receiving fan commands.
- Android app: live dashboard, alarm notifications, fan control, connection settings.
- Wokwi simulation of the hardware during development.
- Documentation as the source of truth for all of the above.

### Out of scope (v1)

- **Humidity measurement.** Decision: DS18B20 only (temperature). DS18B20 has no humidity
  sensor. If a DHT22 is added later, it becomes a v2 telemetry field.
- Cloud backend, user accounts or push notifications via FCM.
- Multi-device management (v1 connects to one `deviceId`).
- Production-grade security (authentication, per-user topics, certificates).
- iOS app.
- Physical hardware bring-up (tracked as milestone M6).

## 3. Actors and systems

| Actor / system | Description |
|---|---|
| User | Person using the Android app to monitor and control the fan. |
| Device | ESP32 with MQ2, flame sensor, DS18B20, buzzer and relay. |
| Simulator | Wokwi project used as a stand-in for the device during development. |
| MQTT broker | Public HiveMQ broker (`broker.hivemq.com`) used for messaging. |
| Mobile app | Android app built with Kotlin and Jetpack Compose. |

## 4. Definitions

| Term | Meaning |
|---|---|
| Telemetry | Periodic sensor snapshot published by the device. |
| Alarm level | `normal`, `warning` or `fire`, computed by the firmware. |
| Fan state | Actual relay state reported by the device, with source `auto` or `app`. |
| Retained message | MQTT message stored by the broker and delivered to new subscribers. |
| LWT | MQTT Last Will and Testament; marks the device offline if it disconnects unexpectedly. |
| `deviceId` | Unique device identifier used in the topic root, e.g. `esp32-01`. |

## 5. Functional requirements

Priorities: **Must** = required for the demo, **Should** = expected if time allows,
**Could** = nice to have.

### 5.1 Device (ESP32 firmware / Wokwi simulation)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-01 | Read smoke, flame and temperature sensors at least once per second. | Must | Serial log shows all three values updating every second. |
| FR-02 | Publish telemetry to `<root>/telemetry` every 5 seconds. | Must | Subscriber receives JSON with `temp_c`, `smoke_ppm`, `smoke_raw`, `flame`, `flame_raw`, `alarm`, `fan`, `rssi`, `ts`, `v`. |
| FR-03 | Classify the alarm as `normal`, `warning` or `fire` using thresholds from configuration. | Must | Changing slider/knob values in Wokwi crosses the documented thresholds and the level changes accordingly. |
| FR-04 | Debounce alarm changes (consecutive readings) and apply hysteresis when clearing. | Must | A single noisy reading does not change the alarm level. |
| FR-05 | Publish `<root>/event/alarm` on every alarm-level transition. | Must | Message contains `level`, `reasons` and `ts`; no duplicate events for the same level. |
| FR-06 | Drive the buzzer: short beeps on `warning`, urgent pattern on `fire`. | Must | Buzzer part in Wokwi visibly/audibly follows the pattern. |
| FR-07 | Control the relay/fan from `<root>/cmd/fan` messages. | Must | Publishing `{"action":"on"}` closes the relay (LED on). |
| FR-08 | Turn the fan ON automatically when the alarm becomes `fire`. | Must | On fire transition the relay closes without an app command. |
| FR-09 | Allow manual fan commands to override the automatic behavior. | Must | App can turn the fan off while no fire is active; a new fire transition re-asserts auto ON. |
| FR-10 | Publish retained `<root>/state/fan` after every change, including `source` (`auto` or `app`). | Must | A new subscriber immediately receives the current fan state. |
| FR-11 | Publish retained `<root>/status` online and register a Last Will for offline. | Must | Killing the simulation makes the broker publish `{"online":false}`. |
| FR-12 | Reconnect to WiFi and MQTT automatically after connection loss. | Must | Restarting the broker connection recovers without rebooting the ESP32. |
| FR-13 | Build the same sketch for Wokwi and real hardware via configuration. | Should | `config.h` selects pin map and simulation constants with `#ifdef WOKWI`. |

### 5.2 Mobile app

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-14 | Connect to the broker and subscribe to telemetry, alarm events, fan state and status for the configured `deviceId`. | Must | App receives messages shown in the dashboard. |
| FR-15 | Show temperature, smoke, flame, alarm level, fan state, device status and connection status. | Must | Dashboard updates within 2 seconds of a Wokwi change. |
| FR-16 | Show a local notification on alarm transitions to `warning` or `fire`. | Must | One notification per transition; no duplicates while the level stays the same. |
| FR-17 | Publish `<root>/cmd/fan` when the user toggles the fan switch. | Must | Relay in Wokwi changes state after tapping the switch. |
| FR-18 | Display the fan state from `state/fan` as the authoritative value. | Must | UI corrects itself if the device rejects or changes the requested state. |
| FR-19 | Provide settings for broker host, port, `deviceId` and TLS toggle. | Should | Settings persist across app restarts. |
| FR-20 | Keep the MQTT connection alive in a foreground service. | Must | Connection survives screen-off during the demo. |
| FR-21 | Reconnect with backoff and resubscribe after connection loss. | Must | App recovers after broker disconnect without restart. |
| FR-22 | Show the device as offline when the Last Will is received. | Should | Dashboard shows offline within seconds of killing Wokwi. |
| FR-23 | Open the dashboard when the notification is tapped. | Should | Tapping the alarm notification launches the app. |

### 5.3 Cross-system

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-24 | All MQTT payloads follow the documented contract, including the `v` schema version. | Must | Firmware and app parse the same examples from `api/README.md`. |
| FR-25 | All topics live under a unique root namespace. | Must | Root `nathan/fire/{deviceId}`; no collision with other teams on the public broker. |
| FR-26 | Retained state is restored after a reconnect of either side. | Must | Restarting the app shows the last fan state and device status without new publishes. |

## 6. Non-functional requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-01 | End-to-end latency from sensor change to app display ≤ 2 s under normal network conditions. | Must |
| NFR-02 | Neither firmware nor app crashes when the broker or network is unavailable. | Must |
| NFR-03 | Reconnect backoff is capped (max 30 s) and resets after a successful connection. | Must |
| NFR-04 | App supports Android 24 (minSdk) and targets API 37. | Must |
| NFR-05 | Public broker usage is safe: unique topics, no personal data, TLS supported for the final demo. | Must |
| NFR-06 | Thresholds, pins, broker host/port and `deviceId` are configurable, not hardcoded in logic. | Must |
| NFR-07 | Any contract change is documented before code changes. | Must |
| NFR-08 | Payload codec and alarm classification have automated tests where practical (app unit tests, firmware manual scenarios). | Should |
| NFR-09 | The foreground service can be stopped by the user and does not run forever unused. | Should |
| NFR-10 | Dashboard is readable on a phone screen with one hand. | Should |

## 7. Simulation constraints (Wokwi substitutes)

The simulation is a development aid, **not** an equivalent of the real hardware. Every
substitute is listed below; details are expanded in `architecture/hardware.md`.

| Real component | Wokwi substitute | Equivalent? | Differences to keep in mind |
|---|---|---|---|
| ESP32 DevKit | ESP32 DevKit v1 | Mostly | WiFi runs on Wokwi's virtual network; no radio noise, no real power limits. |
| MQ2 smoke sensor | `wokwi-gas-sensor` (MQ2 module) | Interface yes | Same `AOUT`/`DOUT` pins, but ppm is set by the simulator, there is no heater warm-up and the response curve is ideal. |
| KY-026 flame sensor | Photoresistor (LDR) on ADC | **No** | Real KY-026 uses an IR photodiode plus comparator and outputs analog `A0` and digital `D0`; an LDR responds to visible light only, has no flame-specific spectral response and (depending on the Wokwi part) may expose only an analog output. The firmware threshold and mapping must compensate; see the note below. |
| DS18B20 | `wokwi-ds18b20` | Yes | Temperature is controlled by a slider; the real probe is waterproof. No humidity in either case. |
| Buzzer | `wokwi-buzzer` | Mostly | Wokwi's buzzer may not produce real sound; active vs passive buzzer drive differs on hardware. |
| Relay module | `wokwi-relay-module` | Interface yes | Polarity varies: the Wokwi module's default `npn` configuration connects COM to NO when IN is LOW (active-low), and real relay boards can be active-low or active-high. Configure `RELAY_ACTIVE_LOW` and verify. No mains hazard is simulated. |
| Fan | LED connected through the relay | **No** | No motor, airflow, inertia or current draw; only on/off is visualized. |
| Power supply | USB power from the simulated board | **No** | No current limits or voltage sag; the real build needs a 5 V supply sized for MQ2 + relay. |
| WiFi | Wokwi virtual WiFi (`Wokwi-GUEST`) | **No** | Connectivity goes through the Wokwi gateway; no packet loss or real signal strength. |

### KY-026 → photoresistor mapping

Because the flame sensor is the least equivalent substitute, it must be documented and
isolated in firmware:

- The real KY-026 detects infrared light from a flame; the LDR detects visible light.
- In simulation, the LDR's light control is used as a **flame intensity knob**. The mapping
  (including inversion, if the simulator value decreases with light) lives in one function in
  `config.h` / `sensors.h`, never scattered through the logic.
- The firmware exposes both `flame` (thresholded boolean) and `flame_raw` (ADC value) in
  telemetry, so the app and documentation can show what the threshold is doing.
- The threshold used for the LDR is **simulation-only** and must be recalibrated for the real
  KY-026 on hardware.

## 8. Constraints and assumptions

- MQTT broker for development: `broker.hivemq.com`, TCP 1883 (TLS 8883 later).
- One device per app instance in v1.
- No broker authentication (public broker); topics must not contain personal information.
- Device timestamps come from NTP; if time is unavailable the device may send uptime.
- The app uses Eclipse Paho as the MQTT client.
- The deviceId is unique per team, e.g. `esp32-01-a1b2` (short random suffix to avoid
  collisions on the public broker).
- Alarm thresholds are placeholders until calibrated: smoke warning/fire, temperature
  warning/fire and flame intensity are all constants in configuration.

## 9. Verification

Each requirement is verified by at least one of: a Wokwi manual scenario, an app unit test,
an app UI test, or an end-to-end check. The test matrix lives in `testing.md`.
