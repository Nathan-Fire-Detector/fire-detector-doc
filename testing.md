# Testing

> How the Fire Detector project is verified: Wokwi scenarios, MQTT contract checks, app tests
> and the end-to-end matrix. Requirement IDs come from `requirements/requirements.md`.

**Status:** M0 baseline
**Last updated:** 2026-12-13

## 1. Strategy

| Level | What is tested | Where | Tool |
|---|---|---|---|
| L1 - Firmware logic | Sensor reads, alarm classification, debounce, fan logic | Wokwi | Serial monitor |
| L2 - MQTT contract | Topics, payloads, QoS, retain, LWT | Wokwi + broker | `mosquitto_sub`, MQTTX |
| L3 - App unit | JSON codec, notification dedupe, state mapping | Android | JUnit |
| L4 - App UI | Dashboard and settings states | Android | Compose UI tests |
| L5 - E2E | Wokwi ↔ broker ↔ app | All | Manual checklist |

The rule: **a requirement is not done until the test that covers it passes** (or a manual
scenario is recorded).

## 2. Environments and tools

- **Wokwi** project in `fire-detector-wokwi` (ESP32 DevKit v1).
- **MQTTX** or `mosquitto_sub`/`mosquitto_pub` for contract checks.
- **`jq`** for JSON validation.
- **Android Studio** emulator (API 34+) and at least one physical phone.
- **`adb logcat`** for app and service logs.
- Test `deviceId`: `esp32-01-a1b2` (use one per team; never share with another team).

## 3. Test data

- Topic root: `nathan/fire/esp32-01-a1b2`.
- Thresholds used in Wokwi: smoke 300/1000 ppm, temperature 45/55 °C, flame threshold
  midpoint (see `hardware.md`).
- Use MQTTX to publish commands and inspect retained messages.

## 4. Wokwi firmware scenarios

| ID | Requirement | Steps | Expected |
|---|---|---|---|
| TC-W-01 | FR-01, FR-02, FR-11 | Start the simulation. | Serial shows WiFi + MQTT connected; `status` retained `online:true`; telemetry every 5 s. |
| TC-W-02 | FR-01, FR-02 | Move each sensor control. | `temp_c`, `smoke_ppm`, `flame_raw` in telemetry follow the controls. |
| TC-W-03 | FR-03, FR-05 | Raise gas ppm above 300. | Alarm `warning`, `event/alarm` with reason `smoke`. |
| TC-W-04 | FR-03, FR-05 | Raise gas ppm above 1000. | Alarm `fire`, reason `smoke`. |
| TC-W-05 | FR-03, FR-05 | Increase the LDR light until flame crosses the threshold. | `flame:true`, alarm `fire`, reason `flame`. |
| TC-W-06 | FR-03, FR-05 | Set DS18B20 to 46 °C then 56 °C. | `warning` then `fire`, reason `temp`. |
| TC-W-07 | FR-04 | Cross a threshold for one reading, then return. | Alarm level does not change (debounce). |
| TC-W-08 | FR-04 | From `fire`, drop all values. | Level clears only after the 10 s hysteresis window. |
| TC-W-09 | FR-06 | Trigger `warning` and `fire`. | Buzzer short beeps vs urgent pattern. |
| TC-W-10 | FR-08 | Trigger `fire`. | Relay closes, fan ON, `state/fan` `source:auto`. |
| TC-W-11 | FR-07, FR-10 | Publish `cmd/fan on` then `off`. | Relay follows; retained `state/fan` with `source:app`. |
| TC-W-12 | FR-09 | Fire on → manually off → new fire transition. | Fan turns on again automatically. |
| TC-W-13 | FR-11 | Stop the simulation. | Broker publishes LWT `status {online:false}`. |
| TC-W-14 | FR-12 | Disconnect and reconnect WiFi/broker. | Device reconnects and republishes status; no reboot. |
| TC-W-15 | error handling | Publish invalid JSON and unknown action to `cmd/fan`. | Device logs and ignores; fan state unchanged. |
| TC-W-16 | FR-26 | Restart the device. | Retained `state/fan`/`status` are restored to subscribers. |

## 5. MQTT contract checks

| ID | Check | Command / method | Expected |
|---|---|---|---|
| TC-M-01 | Unique namespace | `mosquitto_sub -t 'nathan/fire/#' -v` | Only the team's messages appear. |
| TC-M-02 | Valid JSON | `mosquitto_sub ... \| jq .` | Every payload parses and has `v:1`. |
| TC-M-03 | QoS and retain flags | MQTTX message details | Matches the table in `api/README.md`. |
| TC-M-04 | `cmd/fan` not retained | Subscribe after publishing a command | No stale command is delivered. |
| TC-M-05 | Idempotent commands | Publish `on` twice | Fan stays on. |
| TC-M-06 | Unique client IDs | Connect app + device + MQTTX | No client is kicked. |
| TC-M-07 | Last Will | Kill the device | `status {online:false}` arrives. |

## 6. App tests

### 6.1 Unit (JUnit)

| ID | Requirement | Test |
|---|---|---|
| TC-A-01 | FR-24 | Decode valid telemetry/alarm/fan/status payloads. |
| TC-A-02 | FR-24 | Invalid JSON returns an error and does not crash. |
| TC-A-03 | FR-16 | Notification fired once per alarm transition, not per message. |
| TC-A-04 | FR-18 | Optimistic fan state is corrected by `state/fan`. |
| TC-A-05 | FR-21 | Backoff sequence is 1, 2, 4, 8, 16, 30, 30 s. |

### 6.2 UI (Compose)

| ID | Requirement | Test |
|---|---|---|
| TC-A-06 | FR-15 | Dashboard renders connected, warning, fire and device-offline states. |
| TC-A-07 | FR-17 | Fan switch emits a command with the requested action. |
| TC-A-08 | FR-19 | Settings persist after process restart (DataStore). |

### 6.3 Manual (device/emulator)

| ID | Requirement | Steps | Expected |
|---|---|---|---|
| TC-A-09 | FR-16, FR-23 | Trigger `fire` in Wokwi with the app in background. | Notification appears; tapping opens the dashboard. |
| TC-A-10 | FR-20 | Turn the screen off for 5 minutes. | Connection stays alive; telemetry still updates. |
| TC-A-11 | FR-14, FR-22 | Kill Wokwi. | Dashboard shows device offline. |
| TC-A-12 | NFR-04 | Run on minSdk 24 device/emulator. | App works without crashes. |

## 7. End-to-end matrix

Run before M5 is declared done.

| ID | Scenario | Steps | Expected |
|---|---|---|---|
| TC-E-01 | Happy path | Start Wokwi + app. | Live telemetry on the dashboard. |
| TC-E-02 | Alarm notification | Trigger `fire`. | Buzzer, auto fan, phone notification. |
| TC-E-03 | Manual fan | Tap fan off in the app. | Relay/LED turns off; switch reflects state. |
| TC-E-04 | Auto fan | Turn fan off, trigger a new fire. | Fan turns on automatically. |
| TC-E-05 | Device offline | Stop Wokwi. | App shows offline. |
| TC-E-06 | App restart | Close and reopen the app. | Retained fan state and status restored. |
| TC-E-07 | Broker hiccup | Toggle airplane mode on the phone. | App reconnects and resubscribes. |
| TC-E-08 | Bad command | Publish malformed JSON. | No crash on either side. |

## 8. Milestone gates

| Milestone | Gate |
|---|---|
| M0 | Documentation reviewed; contract v1 approved. |
| M1 | TC-W-01, TC-W-02 pass; telemetry visible via `mosquitto_sub`. |
| M2 | TC-W-03..TC-W-16 pass. |
| M3 | TC-A-01, TC-A-02, TC-A-06 pass; app shows live data. |
| M4 | TC-A-03, TC-A-04, TC-A-07, TC-A-09, TC-A-10 pass. |
| M5 | Full TC-E matrix passes; demo script rehearsed. |
| M6 | Hardware checklist in `hardware.md` passes; thresholds recalibrated. |

## 9. Defect reporting

When a test fails, record:

```
ID:        BUG-xx
Test:      TC-W-xx / TC-A-xx / TC-E-xx
Expected:  ...
Actual:    ...
Environment: Wokwi / emulator / phone model / broker
Logs:      serial output or adb logcat snippet
```

Open defects live in `open-questions.md` or the team issue tracker.

## 10. Out of scope for v1

- Load/stress testing of the public broker.
- Security testing (the broker is public and unauthenticated by design in v1).
- Long-duration soak tests.
- Real fire tests.
