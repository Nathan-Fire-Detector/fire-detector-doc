# Architecture

> How Fire Detector is structured, how data flows between the ESP32, the MQTT broker and the
> Android app, and why the main design decisions were made.

**Status:** M0 baseline
**Last updated:** 2026-12-13

## 1. Architectural goals

1. **One contract, two implementers.** Firmware and app are developed independently against
   `api/README.md`.
2. **Decide at the edge.** Alarm classification happens on the device, so it still works when
   the app is closed or the network is slow.
3. **State survives reconnects.** Retained MQTT messages restore fan state and device status.
4. **Simulate first.** The Wokwi project runs the same logic as the real ESP32, with a
   configurable pin map and simulation-only sensor adapters.
5. **Simple enough for a student team.** No backend, no database, no auth in v1.

## 2. System context

```mermaid
flowchart TB
  User([User]) --> App[Android app]
  App <-->|MQTT over TCP| Broker[(HiveMQ public broker)]
  Device[ESP32 device + sensors] <-->|MQTT over WiFi| Broker
  Device --> Buzzer[Buzzer]
  Device --> Relay[Relay -> Fan]
  App --> Notif[Local notification]
```

| Actor / system | Responsibility |
|---|---|
| User | Watches the dashboard, reacts to alarms, controls the fan. |
| Android app | UI, MQTT client, notifications, settings. |
| MQTT broker | Routes messages, stores retained state, publishes Last Will. |
| ESP32 device | Reads sensors, classifies alarm, drives buzzer/relay, publishes and subscribes. |

## 3. Containers and components

### 3.1 Device (ESP32 firmware, Wokwi first)

```mermaid
flowchart LR
  subgraph FW[Firmware]
    C[config.h<br/>pins, thresholds, broker]
    S[sensors<br/>MQ2, flame, DS18B20]
    E[alarm engine<br/>debounce + hysteresis]
    M[mqtt<br/>connect, publish, subscribe]
    A[actuators<br/>buzzer, relay]
  end
  S --> E
  E --> A
  E --> M
  M --> A
  C -.-> S
  C -.-> E
  C -.-> M
```

| Component | Responsibility |
|---|---|
| `config.h` | WiFi, broker, topic root, pin map (`#ifdef WOKWI`), thresholds, timing. |
| `sensors` | Read raw values, normalize them, expose `SensorSnapshot`. |
| `alarm` | Apply debounce/hysteresis, classify `normal/warning/fire`, produce reasons. |
| `mqtt` | Connect with LWT, publish telemetry/events/state, handle `cmd/fan`, reconnect. |
| `actuators` | Drive buzzer patterns and the relay, with fan state and source. |

Alarm state machine:

```mermaid
stateDiagram-v2
  [*] --> normal
  normal --> warning: warning condition (debounced)
  warning --> normal: 10 s below thresholds
  warning --> fire: fire condition (debounced)
  fire --> warning: fire cleared, warning remains
  fire --> normal: 10 s below thresholds
  normal --> fire: fire condition (debounced)
```

### 3.2 Mobile app (Android)

```mermaid
flowchart TB
  subgraph App[Android app]
    UI[Dashboard + Settings<br/>Compose]
    VM[ViewModels<br/>StateFlow]
    Repo[FireRepository]
    Mqtt[MqttManager<br/>Eclipse Paho]
    Svc[Foreground service]
    Notif[Notification helper]
    DS[DataStore<br/>broker, deviceId]
  end
  UI --> VM
  VM --> Repo
  Repo --> Mqtt
  Mqtt <-->|MQTT| Broker[(Broker)]
  Svc --> Mqtt
  Repo --> Notif
  DS --> Mqtt
```

| Component | Responsibility |
|---|---|
| `ui/dashboard` | Alarm banner, temperature, smoke, flame, fan switch, status, last update. |
| `ui/settings` | Broker host/port, deviceId, TLS toggle, persisted in DataStore. |
| `domain/model` | `Telemetry`, `AlarmEvent`, `FanState`, `DeviceStatus`, `ConnectionState`. |
| `data/mqtt` | Paho client wrapper, topic definitions, JSON codec, reconnect logic. |
| `data/repository` | Merges MQTT flows into UI state, deduplicates alarm notifications. |
| `service` | Foreground service that keeps the connection alive with a notification. |
| `notification` | High-importance alarm channel and PendingIntent to the dashboard. |

## 4. Key flows

### 4.1 Telemetry

```mermaid
sequenceDiagram
  participant Dev as ESP32
  participant Br as Broker
  participant App as App
  loop every 5 s
    Dev->>Br: telemetry (QoS 0)
    Br->>App: telemetry
    App->>App: decode -> StateFlow -> UI
  end
```

### 4.2 Alarm and notification

```mermaid
sequenceDiagram
  participant Dev as ESP32
  participant Br as Broker
  participant App as App
  Dev->>Dev: reading above fire threshold x3
  Dev->>Dev: state -> fire, buzzer, fan ON (auto)
  Dev->>Br: event/alarm (QoS 1)
  Dev->>Br: state/fan (retained)
  Br->>App: event/alarm
  Br->>App: state/fan
  App->>App: level changed? -> notification
```

The app notifies only on **level transitions** (`normal -> warning`, `warning -> fire`,
etc.), never on every telemetry message.

### 4.3 Manual fan control

```mermaid
sequenceDiagram
  participant U as User
  participant App as App
  participant Br as Broker
  participant Dev as ESP32
  U->>App: toggle fan
  App->>Br: cmd/fan {action:on} (QoS 1)
  Br->>Dev: cmd/fan
  Dev->>Dev: relay ON, source=app
  Dev->>Br: state/fan {fan:true, source:app} (retained)
  Br->>App: state/fan
  App->>U: switch reflects actual state
```

The switch is optimistic while waiting, but `state/fan` is authoritative.

### 4.4 Reconnect and retained state

```mermaid
sequenceDiagram
  participant App as App
  participant Br as Broker
  participant Dev as ESP32
  Dev--xBr: connection lost
  Br-->>App: LWT status {online:false}
  Note over App: shows "device offline"
  Dev->>Br: reconnect + status {online:true}
  Dev->>Br: state/fan (retained)
  Br-->>App: status + state/fan
  Note over App: UI restored without user action
```

## 5. Data ownership

| Data | Owner | Stored where |
|---|---|---|
| Alarm classification | Device | In memory; last level in telemetry |
| Fan state | Device | Retained `state/fan` on the broker |
| Device presence | Device + broker LWT | Retained `status` |
| Sensor history | Nobody (v1) | Not stored; only live values |
| App settings | App | Android DataStore |
| Notification history | Android | System notification tray |

## 6. Deployment view

| Environment | Device | Broker | App |
|---|---|---|---|
| Development | Wokwi simulation | `broker.hivemq.com:1883` | Android emulator or phone |
| Demo | Wokwi or real ESP32 | Same public broker | Phone |
| Hardware (M6) | Real ESP32 + sensors | Same | Same |

There is no backend server: the broker is the only shared infrastructure.

## 7. Security and privacy

- The public broker has **no authentication or authorization**. Topics are guessable, so
  treat all data as public.
- Do not publish names, addresses, coordinates or credentials.
- Use a unique `deviceId` suffix to reduce interference.
- TLS (8883/8884) is planned for the final demo; the ESP32 will need the root CA and the app
  an SSL socket factory.
- The fan relay is a physical actuator: a malicious publisher could toggle it on the public
  broker. This risk is accepted for the course demo and documented in `open-questions.md`.

## 8. Reliability and failure modes

| Failure | Impact | Mitigation |
|---|---|---|
| Broker unreachable | No remote data | Device keeps sensing + buzzer; app shows disconnected and retries. |
| WiFi lost | No MQTT | Firmware reconnects; alarm logic keeps running locally. |
| App killed | No notifications | Foreground service keeps the MQTT connection. |
| Phone offline | Missed events | Retained `state/fan` and `status` restore on reconnect; events are not retained. |
| Duplicate QoS 1 delivery | Fan toggles twice | Commands are idempotent (`on`/`off`, not `toggle`). |
| Wrong deviceId | No messages | Settings screen + retained status make the mistake visible. |
| Public topic collision | Strangers see data | Unique namespace and deviceId suffix. |
| Wokwi sensor behaves differently | False confidence | Substitutions documented in `hardware.md`; recalibrate on hardware. |

## 9. Decision log

| ID | Decision | Rationale | Status |
|---|---|---|---|
| D-01 | DS18B20 only; no humidity in v1 | DS18B20 has no humidity sensor; team chose to drop humidity | Closed |
| D-02 | Flame simulated with a photoresistor | Wokwi has no KY-026; LDR provides an analog signal | Closed |
| D-03 | Fan auto ON on fire + manual override | Safety default while keeping user control | Closed |
| D-04 | Eclipse Paho for the Android MQTT client | Simple and well documented for Kotlin/Android | Closed |
| D-05 | Public HiveMQ broker | Free, no setup, matches course requirements | Closed |
| D-06 | Local notifications via foreground service | No backend/FCM available | Closed |
| D-07 | Contract-first documentation | Prevents firmware/app drift | Closed |
| D-08 | Alarm decided on the device | Works without the app; low latency | Closed |

Open decisions are tracked in `open-questions.md`.

## 10. Related documents

- Concept: `concept/overview.md`
- Requirements: `requirements/requirements.md`
- MQTT contract: `api/README.md`
- Hardware and simulation substitutes: `architecture/hardware.md`
- Testing: `testing.md`
- Roadmap: `roadmap.md`
