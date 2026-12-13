# Hardware and Simulation Substitutes

> Physical build, Wokwi simulation, pin map, power, and every place where the simulation is
> **not** the same as the real hardware. Read section 7 before trusting a simulation result.

**Status:** M0 baseline, refined at M6
**Last updated:** 2026-12-13

## 1. Purpose

The project is developed in Wokwi first and moved to real hardware later. This document:

1. Lists the real components and their Wokwi equivalents.
2. Defines the pin map used by both targets.
3. Explains how each substitute behaves differently.
4. Gives the calibration procedure for the flame sensor, the weakest substitute.

## 2. Bill of materials

### Real hardware

| # | Component | Role | Notes |
|---|---|---|---|
| 1 | ESP32 DevKit (38-pin or 30-pin) | Main controller | 3.3 V logic, WiFi. |
| 2 | MQ2 smoke/gas sensor module | Smoke detection | Analog `AOUT` + digital `DOUT`, 5 V, heater. |
| 3 | KY-026 flame sensor module | Flame detection | IR photodiode + comparator, `A0` analog + `D0` digital. |
| 4 | DS18B20 temperature probe | Temperature | 1-Wire, 3.3 V, needs a 4.7 kΩ pull-up. |
| 5 | Buzzer | Local alarm | Active or passive (see 7.4). |
| 6 | Relay module | Switches the fan | 5 V coil, optocoupler recommended. |
| 7 | Fan | Smoke clearing | Low-voltage DC fan preferred for the demo. |
| 8 | Power supply | Powers everything | 5 V, at least 1 A, 2 A recommended. |

### Wokwi equivalents

| Real component | Wokwi part | Available? |
|---|---|---|
| ESP32 DevKit | `board-esp32-devkit-c-v4` | Yes |
| MQ2 | `wokwi-gas-sensor` (MQ2 module) | Yes |
| KY-026 | `wokwi-photoresistor-sensor` (LDR) | Substitute only |
| DS18B20 | `wokwi-ds18b20` | Yes |
| Buzzer | `wokwi-buzzer` | Yes |
| Relay module | `wokwi-relay-module` | Yes |
| Fan | LED through the relay | Substitute only |
| Power supply | Simulated board power | Substitute only |

There is **no flame sensor and no fan** in Wokwi. The photoresistor and the LED are the
documented stand-ins.

## 3. Pin map

Used by both `#ifdef WOKWI` and the real build unless noted.

| Function | ESP32 pin | Direction | Notes |
|---|---|---|---|
| MQ2 analog `AOUT` | GPIO34 | Input | ADC1 channel 6. Input-only pin. |
| MQ2 digital `DOUT` | GPIO35 | Input | Optional; not used by the v1 logic. |
| Flame analog `AO` | GPIO32 | Input | ADC1 channel 4. Photoresistor in Wokwi, KY-026 `A0` on hardware. |
| DS18B20 `DQ` | GPIO4 | I/O | 4.7 kΩ pull-up to 3.3 V. |
| Buzzer `+` | GPIO25 | Output | Passive buzzer uses LEDC; active buzzer is on/off. |
| Relay `IN` | GPIO26 | Output | Polarity configured with `RELAY_ACTIVE_LOW`. |
| Relay `VCC` / `GND` | 5 V / GND | Power | Common ground with the ESP32. |
| LED (fan stand-in) | Relay `COM`/`NO` | - | 5 V → 220 Ω → LED → GND. |

Why these pins:

- GPIO32-39 are **ADC1**, which keeps working while WiFi is on. ADC2 pins conflict with WiFi.
- GPIO34/35 are input-only, which is fine for sensors.
- GPIO25/26 are output-capable and not strapping pins.

## 4. Wiring

### 4.1 Wokwi diagram (target layout)

```
ESP32 DevKit v1
  5V   ── MQ2 VCC, Relay VCC
  3V3  ── LDR VCC, DS18B20 VCC, 4.7k pull-up
  GND  ── common ground (MQ2, LDR, DS18B20, buzzer, relay, LED)

  GPIO34 ← MQ2 AOUT
  GPIO35 ← MQ2 DOUT        (optional)
  GPIO32 ← LDR AO
  GPIO4  ↔ DS18B20 DQ + 4.7k pull-up to 3V3
  GPIO25 → Buzzer +
  GPIO26 → Relay IN

  Relay COM ── 5V
  Relay NO  ── 220Ω ── LED anode
  LED cathode ── GND
```

### 4.2 Real hardware notes

- **Common ground is mandatory** between the ESP32, sensors, relay and power supply.
- MQ2 and the relay module need **5 V**; the ESP32 and DS18B20 use **3.3 V**.
- The KY-026 `A0` output can reach 5 V when powered from 5 V. The ESP32 ADC accepts at most
  ~3.3 V: power the module from 3.3 V, or use a voltage divider on `A0`.
- The DS18B20 needs the 4.7 kΩ pull-up on `DQ`.
- Relay boards with an optocoupler may have a separate `JD-VCC`; follow the board's
  documentation.
- Keep the MQ2 away from the fan airflow, or the smoke reading will drop as soon as the fan
  runs. Document the placement in the demo.

## 5. Power

| Load | Typical | Notes |
|---|---|---|
| ESP32 | 80-240 mA | WiFi peaks around 240 mA. |
| MQ2 | ~150 mA | Heater; warm-up current. |
| Relay coil | ~70 mA | Per energized relay. |
| DS18B20 | ~1.5 mA | |
| LDR module | ~1-5 mA | |
| Buzzer | ~30 mA | |
| **Total** | **~350-500 mA** at 5 V | Before the fan. |

Use a **5 V / 2 A** supply. The fan (if powered from the same rail) must be included in the
budget or powered separately. Do not power the fan from the ESP32's 3.3 V regulator.

## 6. Simulation limits at a glance

| Real component | Wokwi substitute | Equivalent? | What cannot be validated in simulation |
|---|---|---|---|
| ESP32 | ESP32 DevKit v1 | Mostly | Radio range, power stability, brownouts. |
| MQ2 | MQ2 gas sensor | Interface yes | Warm-up, heater, real ppm curve, humidity cross-sensitivity. |
| KY-026 | Photoresistor | **No** | IR spectral response, real flame distance, sunlight interference. |
| DS18B20 | DS18B20 | Yes | Probe waterproofing, cable length. |
| Buzzer | Buzzer | Mostly | Loudness, active vs passive behavior. |
| Relay | Relay module | Interface yes | Coil polarity, contact wear, mains safety. |
| Fan | LED | **No** | Airflow, current, inertia, effect on smoke sensor. |
| Power | Simulated | **No** | Voltage sag, current limits, heating. |
| WiFi | Wokwi virtual network | **No** | Packet loss, latency, signal strength. |

## 7. Substitution details

### 7.1 MQ2 smoke sensor

**Real:** an SnO₂ semiconductor heater. Its resistance depends on gas concentration and on
temperature/humidity. It needs a burn-in (24-48 h) and a warm-up (20-30 s minimum, ideally
minutes) before readings are stable. The module outputs an analog voltage (`AOUT`) and a
comparator digital signal (`DOUT`) whose threshold is set with the on-board potentiometer.
Converting the analog value to ppm needs an `R0` calibration in clean air and a curve fit.

**Wokwi:** `wokwi-gas-sensor` exposes the same `VCC`, `GND`, `DOUT` and `AOUT` pins. The gas
concentration is set in the simulator (attribute `ppm`, default 400) and the digital
threshold with the `threshold` attribute (default 4.4 V). There is **no warm-up** and the
response is ideal.

**Differences that matter:**

- Real readings drift with temperature and humidity; the simulator does not.
- The real `DOUT` threshold must be adjusted with a screwdriver; the simulator uses an
  attribute.
- `smoke_ppm` in telemetry is an estimate in both cases; `smoke_raw` is kept for calibration.

**Mitigation:** thresholds live in `config.h`; the alarm engine uses `smoke_raw`/ppm through
one function so the calibration can change without touching the logic.

### 7.2 KY-026 flame sensor → photoresistor

This is the most important substitute in the project.

**Real KY-026:**

- An IR photodiode (sensitive to flame infrared, roughly 760-1100 nm) plus an LM393
  comparator.
- Outputs `A0` (analog, IR intensity) and `D0` (digital, comparator threshold).
- A small potentiometer sets the `D0` threshold.
- Detects a flame at short range, and is also affected by sunlight and other IR sources.

**Wokwi photoresistor:**

- An LDR in series with a 10 kΩ resistor, plus a comparator for `DO`.
- `AO` voltage **decreases as light increases** (per Wokwi docs: ~4.96 V at full moon,
  ~0.04 V in direct sunlight when powered at 5 V).
- `DO` is **high in the dark and low in light**.
- The sensitivity is controlled by the `lux`, `threshold`, `rl10` and `gamma` attributes.

**Why they are not equivalent:**

| Property | KY-026 (real) | Photoresistor (Wokwi) |
|---|---|---|
| Sensing element | IR photodiode | LDR (visible light) |
| Spectrum | Near IR | Visible |
| Flame specificity | Some (IR) | None |
| Analog output | `A0` increases with IR | `AO` decreases with light |
| Digital output | `D0` comparator | `DO` comparator (dark-high) |
| Threshold control | Potentiometer | Attribute |
| Sunlight interference | Yes | Yes (as light) |

**Mapping used by the firmware:**

Because the LDR voltage falls as light rises, the raw ADC value must be **inverted and
calibrated**. The firmware does this in exactly one function, `readFlame()`:

```cpp
// Conceptual mapping; constants live in config.h
// adc is 12-bit (0..4095)
// FLAME_ADC_DARK  ~ value in a dark room (high)
// FLAME_ADC_LIGHT ~ value under strong light (low)
int adc = analogRead(PIN_FLAME);
int flame_raw = map(adc, FLAME_ADC_DARK, FLAME_ADC_LIGHT, 0, 4095);
flame_raw = constrain(flame_raw, 0, 4095);
bool flame = flame_raw >= FLAME_THRESHOLD;
```

- `flame_raw` is a normalized **flame intensity**: 0 = dark, 4095 = very bright.
- In the simulator, moving the light control **up** increases `flame_raw`.
- If the direction is wrong in practice, only `FLAME_ADC_DARK`/`FLAME_ADC_LIGHT` need to be
  swapped.
- On real hardware the KY-026 `A0` may increase with flame instead: `readFlame()` is the
  only place that knows, so the real mapping can be swapped without touching the alarm
  engine.

**Calibration procedure (simulation first, then hardware):**

1. Simulation: note the ADC value in a dark scene and under full light; set
   `FLAME_ADC_DARK`/`FLAME_ADC_LIGHT` from those readings.
2. Simulation: set `FLAME_THRESHOLD` around the midpoint and verify that increasing the
   light crosses `warning`/`fire` as expected.
3. Hardware: record `flame_raw` in normal room light (baseline).
4. Hardware: carefully bring a lighter (no flame near anything flammable, under supervision)
   about 10-15 cm from the KY-026 and record the value.
5. Set `FLAME_THRESHOLD` around 60% of the distance between baseline and detected value.
6. Re-check in sunlight and at night: if ambient light causes false alarms, raise the
   threshold or add a baseline offset.

**What the simulation cannot validate:** flame detection distance, IR sensitivity, sunlight
immunity, and the real `D0` behavior. These must be tested on hardware (M6).

### 7.3 DS18B20

**Real:** a 1-Wire digital temperature probe (waterproof variants exist). One sensor per data
pin (or many, addressed by ROM ID) with a 4.7 kΩ pull-up.

**Wokwi:** same part, same pins (`VCC`, `DQ`, `GND`); the temperature is a slider from
-55 °C to 125 °C, and multiple sensors can share the bus with unique `deviceID`s.

**Differences:** none in the protocol; the simulator ignores cable length and noise. The
DallasTemperature library cannot read exactly -55 °C (library limitation), which only matters
for extreme tests.

**Humidity:** DS18B20 measures temperature only. Humidity was removed from v1 scope.

### 7.4 Buzzer

**Real:** an **active** buzzer beeps when powered; a **passive** buzzer needs a square-wave
frequency (LEDC/PWM). Check which type the team has.

**Wokwi:** `wokwi-buzzer` is a piezo buzzer driven by a frequency, so the firmware uses
`tone()`-style output.

**Mitigation:** `BUZZER_ACTIVE` in `config.h`; for an active buzzer just drive the pin high,
for a passive one use `ledcWriteTone()`.

### 7.5 Relay module

**Real:** coil + contacts. Many boards are **active-low** (`IN` low = relay energized) and
some are active-high. Optocoupler boards may separate `VCC`/`JD-VCC`.

**Wokwi:** `wokwi-relay-module` with `VCC`, `GND`, `IN`, `NC`, `COM`, `NO`. Per the Wokwi
docs, with the default `npn` transistor the relay connects `COM` to `NO` when `IN` is
**low** (active-low), and `pnp` inverts it.

**Mitigation:** `RELAY_ACTIVE_LOW` in `config.h`, and a first test that toggles the relay and
watches the LED before connecting anything else.

### 7.6 Fan → LED

**Real:** a motor with inertia, current draw and real airflow.

**Wokwi:** an LED through the relay contacts shows only on/off.

**Differences:** the simulation cannot show that the fan lowers the smoke reading, drains
the supply, or takes time to spin down. On hardware, keep the MQ2 away from the fan or accept
that the fan clears the smoke it is measuring.

### 7.7 Power supply

**Real:** a 5 V supply with current limits, voltage sag when the relay and MQ2 heater switch,
and heat.

**Wokwi:** the board is powered ideally; nothing browns out.

**Mitigation:** 5 V / 2 A supply, common ground, and a capacitor across the relay coil
terminals if the ESP32 resets when the relay switches.

### 7.8 WiFi

**Real:** radio range, retries, packet loss.

**Wokwi:** virtual WiFi (`Wokwi-GUEST`) through the Wokwi gateway.

**Mitigation:** firmware must reconnect (FR-12) and the app must show the connection state.

## 8. Simulation-only constants (`config.h`)

| Constant | Purpose | Simulation value | Hardware value |
|---|---|---|---|
| `FLAME_ADC_DARK` | ADC reading in darkness | measured in Wokwi | measured on KY-026 |
| `FLAME_ADC_LIGHT` | ADC reading in bright light | measured in Wokwi | measured with flame |
| `FLAME_THRESHOLD` | Flame boolean threshold | midpoint | recalibrated |
| `SMOKE_WARN_PPM` / `SMOKE_FIRE_PPM` | Smoke thresholds | 300 / 1000 | recalibrated |
| `TEMP_WARN_C` / `TEMP_FIRE_C` | Temperature thresholds | 45 / 55 | same or tuned |
| `RELAY_ACTIVE_LOW` | Relay polarity | `true` (Wokwi default) | verify board |
| `BUZZER_ACTIVE` | Buzzer type | `false` (piezo) | verify part |
| `WOKWI` | Selects pin map/adapters | defined | undefined |

## 9. Safety

- **Mains voltage is dangerous.** Do not switch a mains fan on a breadboard. Use a
  low-voltage DC fan for the demo, or have a lecturer supervise the mains wiring.
- The MQ2 heater gets hot; do not touch it and keep it away from flammable material.
- Never expose the sensors to a real fire without a fire extinguisher and supervision.
- Check the relay board's voltage before connecting the fan.
- Keep 5 V and 3.3 V separated correctly; a 5 V signal into the ESP32 ADC can damage it.

## 10. Hardware bring-up checklist (M6)

- [ ] Measure the 5 V and 3.3 V rails before connecting anything.
- [ ] Test DS18B20 alone (serial monitor shows a plausible temperature).
- [ ] Warm up the MQ2 for at least 20-30 s and record the clean-air raw value.
- [ ] Record the LDR/KY-026 raw values indoors, in sunlight and near a lighter.
- [ ] Test the relay with the LED and confirm `RELAY_ACTIVE_LOW`.
- [ ] Test the buzzer type and pattern.
- [ ] Connect WiFi and MQTT with the same `deviceId` as the app.
- [ ] Run the full E2E scenario from `testing.md`.
- [ ] Calibrate thresholds and update this document.

## 11. References

- Wokwi supported hardware: <https://docs.wokwi.com/getting-started/supported-hardware>
- Wokwi MQ2: <https://docs.wokwi.com/parts/wokwi-gas-sensor>
- Wokwi photoresistor: <https://docs.wokwi.com/parts/wokwi-photoresistor-sensor>
- Wokwi DS18B20: <https://docs.wokwi.com/parts/wokwi-ds18b20>
- Wokwi relay module: <https://docs.wokwi.com/parts/wokwi-relay-module>
- Wokwi ESP32 WiFi: <https://docs.wokwi.com/guides/esp32-wifi>
