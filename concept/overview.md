# Concept Overview

## Background

Fire accidents in homes, dorms and campuses often start with smoke or heat that is noticed
too late. A small, cheap detector that reacts locally (buzzer) and remotely (phone
notification) can warn people earlier and reduce damage.

Fire Detector is a student IoT project that combines an ESP32-based sensor unit with an
Android app, connected through MQTT.

## Problem statement

- A fire can start while nobody is in the room.
- Basic smoke alarms only sound locally; nobody is notified when away.
- After an alarm, a user may want to act remotely, e.g. turn on a fan to clear smoke.

## Goals

1. Detect smoke, flame and high temperature with simple, affordable sensors.
2. Classify the situation into `normal`, `warning` and `fire` levels.
3. Warn people locally with a buzzer.
4. Publish live data over MQTT.
5. Notify the user on an Android phone.
6. Let the user turn the fan on or off from the app.
7. Automatically turn the fan on when fire is detected, while keeping manual control.
8. Develop and validate the firmware in Wokwi before touching real hardware.

## Non-goals

- Extinguishing a real fire (the fan only clears smoke; it is not a fire suppression system).
- Humidity measurement (DS18B20 measures temperature only; humidity is deferred).
- Multi-building or multi-device fleet management.
- Cloud backend, accounts or push notifications through FCM.
- Production-grade security.
- iOS app.

## Users

| User | Needs |
|---|---|
| Resident / student | Be warned early and see what is happening. |
| Resident away from the room | Get a notification and control the fan remotely. |
| Project team / demonstrator | Run the simulation and show the end-to-end flow. |

## Use cases

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-01 | Monitor room | User | Open the app and see temperature, smoke, flame, alarm level and device status. |
| UC-02 | Receive alarm | User | Get a notification when the alarm becomes `warning` or `fire`. |
| UC-03 | Silence / act | User | Check the dashboard and decide what to do. |
| UC-04 | Control fan manually | User | Toggle the fan switch; the device changes the relay. |
| UC-05 | Automatic fan | System | On `fire`, the device turns the fan on even without the app. |
| UC-06 | Offline awareness | User | See when the device is offline (Last Will). |
| UC-07 | Simulate hardware | Team | Drive sensors in Wokwi and watch the app react. |

## User stories

- As a resident, I want to see the current temperature, smoke and flame status so I know
  whether the alarm is real.
- As a resident away from the room, I want a phone notification when the alarm fires so I can
  react quickly.
- As a resident, I want to turn the fan on from my phone so smoke can be cleared without
  entering the room.
- As a demonstrator, I want the system to keep working after a network drop so the demo is
  reliable.
- As a developer, I want one documented MQTT contract so the firmware and the app never
  disagree about topics or payloads.

## Success criteria

The project is successful when the following demo scenario works end to end:

1. The Wokwi simulation publishes live telemetry.
2. The Android app shows temperature, smoke and flame values updating.
3. Raising smoke / light / temperature crosses the thresholds and the alarm becomes `fire`.
4. The buzzer sounds, the fan turns on automatically, and the phone shows a notification.
5. The user turns the fan off from the app and the relay in Wokwi follows.
6. Killing the simulation marks the device offline in the app.
7. Restarting the simulation restores status without restarting the app.

## High-level flow

```mermaid
sequenceDiagram
  participant Dev as ESP32 / Wokwi
  participant Broker as MQTT broker
  participant App as Android app
  Dev->>Broker: telemetry (every 5 s)
  Broker->>App: telemetry
  Dev->>Dev: classify alarm
  Dev->>Broker: event/alarm (fire)
  Broker->>App: event/alarm
  App->>App: local notification
  Dev->>Dev: fan ON (auto)
  Dev->>Broker: state/fan (retained)
  Broker->>App: state/fan
  App->>Broker: cmd/fan (off)
  Broker->>Dev: cmd/fan
  Dev->>Broker: state/fan (off, retained)
  Broker->>App: state/fan
```

## Related documents

- Requirements: `requirements/requirements.md`
- MQTT contract: `api/README.md`
- Architecture: `architecture/architecture.md`
- Hardware and simulation substitutes: `architecture/hardware.md`
