# Pinout & Wiring

Target board: **ESP32 DevKit V1** (classic ESP32-WROOM, 38-pin). The assignment
avoids the strapping pins (0, 2, 5, 12, 15) and the flash pins (6–11). 13 GPIOs are
used; the rest are free.

- **Logic level is 3.3 V.** Every signal pin and every module's logic runs at 3.3 V.
- **5 V** is only used to *power* the ESP32 (`VIN`) and the IR sensor (`VCC`).
- All grounds are **common** — tie every `GND` together.

---

## 1. ESP32 pin map (quick reference)

| GPIO | Direction | Connected to | Pull | Notes |
|------|-----------|--------------|------|-------|
| 22 | out | TM1637 #1 **CLK** | — | current-lap display |
| 21 | out | TM1637 #1 **DIO** | — | current-lap display |
| 19 | out | TM1637 #2 **CLK** | — | fastest-lap display |
| 18 | out | TM1637 #2 **DIO** | — | fastest-lap display |
| 17 | out | TM1637 #3 **CLK** | — | lap-count display |
| 16 | out | TM1637 #3 **DIO** | — | lap-count display |
| 4  | out | TM1637 #4 **CLK** | — | session-total display |
| 23 | out | TM1637 #4 **DIO** | — | session-total display |
| 27 | in  | IR sensor signal (black) | **ext. 10 kΩ → 3.3 V** | open-collector; `inverted: true` |
| 25 | out | Buzzer signal (+) | — | `ledc` PWM → `rtttl` |
| 33 | in  | Arm/start switch | internal pull-up | active-low |
| 32 | in  | Reset switch | internal pull-up | active-low |
| 26 | out | Status LED (via 330 Ω) | — | solid = idle, blink = armed |

Power/ground pins used: **`VIN`** (5 V in), **`3V3`** (3.3 V out to logic), **`GND`** (≥2, all common).

---

## 2. Wiring, component by component

### 2.1 — TM1637 displays (×4)

Each module has **4 pins: `CLK`, `DIO`, `VCC`, `GND`**. All four share the same
power; only CLK/DIO differ per display.

| Module | CLK → ESP32 | DIO → ESP32 | VCC → | GND → |
|--------|-------------|-------------|-------|-------|
| #1 current lap | GPIO **22** | GPIO **21** | 3.3 V | GND |
| #2 fastest lap | GPIO **19** | GPIO **18** | 3.3 V | GND |
| #3 lap count | GPIO **17** | GPIO **16** | 3.3 V | GND |
| #4 session total | GPIO **4** | GPIO **23** | 3.3 V | GND |

> Powered from **3.3 V** (not 5 V): keeps CLK/DIO logic clean and was sunlight-readable
> at `intensity: 5`. These 14 mm modules have **per-digit decimal points and no central
> colon**, so time is shown as `MM.SS` / `SS.tt` — a `:` renders as garbage segments.

### 2.2 — E18-D80NK IR sensor

Three flying leads. The **10 kΩ pull-up is mandatory** (open-collector output).

| Sensor wire | Connect to |
|-------------|------------|
| **Brown** (VCC) | **5 V** |
| **Blue** (GND) | GND |
| **Black** (signal) | GPIO **27** *and* one end of a **10 kΩ resistor** |
| *(10 kΩ other end)* | **3.3 V** |

```
        3.3V
         │
       [10 kΩ]      ← pull-up resistor
         │
GPIO 27 ─┴───── black (sensor signal)
         (brown → 5V, blue → GND)
```

- **No object** → output open → resistor pulls GPIO 27 to **3.3 V = HIGH**.
- **Object detected** → sensor pulls the line to **0 V = LOW** ← the event (firmware uses `inverted: true`).
- Pull up to **3.3 V, not 5 V** — ESP32 GPIOs are 3.3 V-only; 5 V can damage the pin. The internal ~45 kΩ pull-up is too weak here, so use the physical 10 kΩ.
- The E18-D80NK is a **diffuse reflective** sensor (detects an object in front of the lens, not a TX/RX beam break). Aim it across the lane; the rear indicator LED lights on detection — useful for aiming. Range via the trim screw.

### 2.3 — Passive buzzer

A passive piezo / KY-006-style module driven by PWM (`ledc`).

| Buzzer pin | Connect to |
|------------|------------|
| **S** / **+** (signal) | GPIO **25** |
| **−** (GND) | GND |
| *(middle pin, if present)* | leave unconnected |

> Must be a **passive** buzzer (no internal oscillator) so `rtttl` can play melodies.
> An *active* buzzer plays one fixed tone — if that's all you have, see the buzzer
> comment in [`../firmware/rc-laptimer.yaml`](../firmware/rc-laptimer.yaml).

### 2.4 — Status LED

| LED leg | Connect to |
|---------|------------|
| **Anode** (long leg) | GPIO **26** through a **~330 Ω** resistor |
| **Cathode** (short leg, flat side) | GND |

Firmware drives GPIO 26 HIGH to light it. Solid = idle, slow blink = race armed.

### 2.5 — Switches (arm/start + reset)

Each is a simple **2-terminal** connection — no resistor needed (the ESP32's internal
pull-up is enabled, so the pin idles HIGH and reads LOW when closed).

| Switch | Terminal A → ESP32 | Terminal B → |
|--------|--------------------|--------------|
| **Arm / start** | GPIO **33** | GND |
| **Reset** | GPIO **32** | GND |

> The reference build used **latching (maintained)** switches, so the firmware tracks
> switch *position* (arm engaged = armed + zero; released = stop + freeze; reset on
> both edges). For **momentary** push buttons, see the switch comments in the firmware.

---

## 3. Power

```
                    ┌──────────────── 5V rail ───────────────┐
18650 ─> 4-in-1   5V│                                         │
LiPo     charge/  ──┤──> ESP32  VIN                           │
cell     boost      │      │                                  │
         board    GND│     │ (onboard 3.3V regulator)         │
         ──────────┬─┘     ▼                                  └──> E18-D80NK  brown (VCC)
                   │     3.3V rail ──> TM1637 ×4 VCC
                   │                  10 kΩ IR pull-up (top)
                   │
                  GND rail ──> every module GND, both switch B-terminals,
                               LED cathode, buzzer −, sensor blue
```

- **Common ground** is essential — the 4-in-1 board GND, ESP32 GND, and every module GND all tie together on the breadboard's ground rail.
- **5 V rail:** boost-board 5 V → ESP32 `VIN` + sensor brown wire.
- **3.3 V rail:** ESP32 `3V3` pin → the four TM1637 `VCC` pins + the top of the 10 kΩ IR pull-up. (Do **not** feed 3.3 V into `VIN`.)
- **Optional power switch:** a panel-mount SPST on the 5 V rail (between boost output and `VIN`) cuts the load while the LiPo still charges over USB.
- **Simplest power:** skip the battery board entirely and power the ESP32 from its **USB port** (powerbank or charger). The onboard regulator still provides 3.3 V; the IR sensor's 5 V then comes from the ESP32's `5V`/`VIN` pin (USB 5 V passes through).

---

## 4. Breadboard tips

- Run **two rails**: one 3.3 V, one GND, both fed from the ESP32. Keep 5 V as a short
  local run (only `VIN` and the sensor need it) to avoid accidentally feeding 5 V into
  a 3.3 V pin.
- Seat the IR sensor's signal wire and the 10 kΩ pull-up carefully — a mis-seated
  signal wire or wrong-value resistor is the most common bring-up bug.
- Bring the displays up **one at a time** when first wiring, to confirm each CLK/DIO
  pair before adding the next.
