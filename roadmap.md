# Roadmap

> Milestones from documentation to demo. Exit criteria are what "done" means for each one.

**Status:** M0 in review, M1 not started
**Last updated:** 2026-12-13

## 1. Milestone overview

| # | Milestone | Track | Status | Depends on |
|---|---|---|---|---|
| M0 | Documentation baseline | Docs | **In review** | - |
| M1 | Wokwi telemetry | Firmware | Not started | M0 |
| M2 | Wokwi alarm + actuation | Firmware | Not started | M1 |
| M3 | App connectivity + dashboard | App | Not started | M0 (can start in parallel with M1) |
| M4 | App control + notification | App | Not started | M3 |
| M5 | Hardening + demo | All | Not started | M2, M4 |
| M6 | Physical integration | Firmware | Not started | M5 (can run in parallel after M2) |

## 2. Milestone details

### M0 - Documentation baseline

**Goal:** one source of truth so firmware and app can be built independently.

**Deliverables:**
- `README.md`, `concept/overview.md`, `requirements/requirements.md`
- `api/README.md` (contract v1), `architecture/architecture.md`, `architecture/hardware.md`
- `testing.md`, `roadmap.md`, `open-questions.md`

**Exit criteria:** team reviewed the documents, contract v1 approved, open questions have an
owner and a recommendation.

### M1 - Wokwi telemetry

**Goal:** the simulation publishes real sensor data to HiveMQ.

**Tasks:**
1. Create the Wokwi project and place the parts from `hardware.md`.
2. Write `config.h` (pin map, WiFi, broker, topic root, `deviceId`).
3. Implement `sensors` (MQ2, flame mapping, DS18B20).
4. Implement `mqtt` connect + LWT + telemetry publish.
5. Add `libraries.txt` (`PubSubClient`, `ArduinoJson`, `OneWire`, `DallasTemperature`).

**Exit criteria:** TC-W-01 and TC-W-02 pass; `mosquitto_sub -t 'nathan/fire/#'` shows correct
telemetry.

### M2 - Wokwi alarm + actuation

**Goal:** alarm logic, buzzer, fan control and presence work end to end in the simulation.

**Tasks:**
1. Implement the alarm engine (thresholds, debounce, hysteresis, reasons).
2. Publish `event/alarm` on transitions.
3. Drive buzzer patterns and relay (auto fan on fire).
4. Subscribe `cmd/fan`, implement manual override, publish retained `state/fan`.
5. Implement reconnect.

**Exit criteria:** TC-W-03 to TC-W-16 pass.

### M3 - App connectivity + dashboard

**Goal:** the app shows live data from the broker.

**Tasks:**
1. Add dependencies (Paho, lifecycle-viewmodel, DataStore).
2. Implement `MqttManager` with reconnect and a `StateFlow` API.
3. Implement the foreground service and notification channel.
4. Implement the JSON codec and repository.
5. Build the dashboard (temperature, smoke, flame, alarm, fan, status).
6. Add settings (broker, port, deviceId, TLS).

**Exit criteria:** TC-A-01, TC-A-02, TC-A-06 pass; dashboard mirrors Wokwi.

### M4 - App control + notification

**Goal:** the app can act on the system, and alarms reach the user.

**Tasks:**
1. Fan switch publishes `cmd/fan` and reconciles with `state/fan`.
2. Notification on alarm transitions (deduped, high importance).
3. Notification tap opens the dashboard.
4. Handle device-offline state.

**Exit criteria:** TC-A-03, TC-A-04, TC-A-07, TC-A-09, TC-A-10 pass.

### M5 - Hardening + demo

**Goal:** a reliable, documented demo.

**Tasks:**
1. Run the full TC-E matrix.
2. Fix defects and update docs.
3. Write the demo script (normal → smoke → flame → fire → fan → offline).
4. Rehearse on the target phone and network.
5. Record a fallback video in case the public broker misbehaves.

**Exit criteria:** all TC-E scenarios pass; demo rehearsed.

### M6 - Physical integration

**Goal:** the same firmware runs on real hardware.

**Tasks:**
1. Wire the components per `hardware.md`.
2. Verify relay polarity and buzzer type.
3. Calibrate MQ2 and flame thresholds.
4. Run the E2E matrix on hardware.

**Exit criteria:** hardware bring-up checklist in `hardware.md` passes; thresholds documented.

## 3. Parallel tracks and team

The project can run M1/M2 (firmware) and M3/M4 (app) in parallel after M0.

Suggested split for the six-person team:

| Track | People | Main documents |
|---|---|---|
| Firmware / Wokwi | 2 | `hardware.md`, `api/README.md` |
| Android app | 2 | `api/README.md`, `architecture.md` |
| Documentation / QA | 1 | All docs, `testing.md` |
| Project coordination / UI | 1 | `roadmap.md`, `open-questions.md` |

Roles can rotate; the point is that every document has an owner.

## 4. Definition of done

A milestone is done only when:

- [ ] Its exit criteria pass.
- [ ] The affected documentation is updated.
- [ ] The MQTT contract is unchanged, or changed in the docs first.
- [ ] No open question blocks the next milestone.

## 5. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Public broker instability | Demo fails | Unique topics, reconnect logic, local fallback broker, recorded backup video. |
| Android kills the MQTT connection | Missed alarms | Foreground service, battery-optimization guidance. |
| Sensor thresholds unrealistic | False/missed alarms | Calibrate in Wokwi, then on hardware; all thresholds in `config.h`. |
| Firmware/app contract drift | Messages ignored | Contract-first rule; `v` field; codec tests. |
| Team availability | Milestones slip | Parallel tracks; small milestones with clear owners. |
| Wokwi substitutes mislead | Wrong expectations | `hardware.md` substitution matrix; recalibrate at M6. |

## 6. Change log

| Date | Change |
|---|---|
| 2026-12-13 | Roadmap created; M0 completed in documentation. |
