# Pinout & Wiring

Target board: **ESP32 DevKit V1** (classic ESP32-WROOM). The assignment avoids the
strapping pins (0, 2, 5, 12, 15) and flash pins (6–11). 13 GPIOs used; plenty spare.

## GPIO assignment

| Function | GPIO | Notes |
|---|---|---|
| TM1637 #1 — current lap | CLK **22** / DIO **21** | |
| TM1637 #2 — fastest lap | CLK **19** / DIO **18** | |
| TM1637 #3 — lap count | CLK **17** / DIO **16** | |
| TM1637 #4 — session total | CLK **4** / DIO **23** | |
| IR sensor E18-D80NK (signal) | **27** | Open-collector NPN → **external 10 kΩ pull-up to 3.3 V**; `inverted: true` in firmware (object present = HIGH, detected = LOW). |
| Buzzer (passive) | **25** | `ledc` + `rtttl`. |
| Arm / start switch | **33** | Internal pull-up, active-low. |
| Reset switch | **32** | Internal pull-up, active-low. |
| Status LED (+ ~330 Ω) | **26** | Solid = idle, slow blink = race running. |

## Power

```
LiPo 3.7 V ──> 4-in-1 charge/boost board ──> regulated 5 V rail ──┬──> ESP32 VIN
                                                                  └──> E18-D80NK VCC
ESP32 onboard regulator: 5 V ──> 3.3 V ──> 4× TM1637, buzzer, IR pull-up, status LED
```

- Common **GND** across everything.
- Optional **panel-mount SPST switch** on the 5 V rail (between boost output and ESP32 `VIN`) cuts the load while the LiPo can still charge over USB.
- Simplest alternative: just power the ESP32 from its **USB port** (powerbank or charger) and skip the battery board.
- The TM1637s run at **3.3 V** — keeps CLK/DIO logic levels clean and is sunlight-readable at `intensity: 5`.

## IR sensor wiring & the 10 kΩ pull-up

The E18-D80NK has three wires:

| Wire | Connect to |
|---|---|
| Brown | 5 V |
| Blue | GND |
| Black (signal) | GPIO 27 **+ 10 kΩ pull-up to 3.3 V** |

**Why the pull-up?** The black wire is an **NPN open-collector** output: it actively
pulls the line **LOW (0 V)** when an object is detected, but goes "open" (floating,
undefined) otherwise. The 10 kΩ resistor between the signal line and **3.3 V** gives a
defined HIGH when the sensor is open, so the ESP32 reads a clean HIGH/LOW.

```
        3.3V
         │
       [10 kΩ]      ← pull-up resistor
         │
GPIO 27 ─┴───── black (sensor signal)
```

- **No object** → output open → resistor pulls GPIO 27 to **3.3 V = HIGH**
- **Object detected** → sensor pulls line to **0 V = LOW**  ← the event (hence `inverted: true`)

> Pull up to **3.3 V, not 5 V** — ESP32 GPIOs are 3.3 V-only and 5 V can damage the
> pin. (The sensor is 5 V-*powered*, but its pulled-up output sits at whatever the
> resistor ties to.) The ESP32's internal pull-up (~45 kΩ) is too weak here — use the
> physical 10 kΩ.

> **The E18-D80NK is a diffuse reflective sensor** — it detects an object in front of
> the lens, not a TX/RX beam break across the track. Aim it across the lane so a
> passing car reflects into it. Its rear indicator LED lights on detection — handy
> for aiming.

## Switch note (momentary vs. latching)

The reference build used **latching (maintained)** switches, so the firmware tracks
switch *position*: arm engaged = armed + counters zeroed, released = stop + freeze;
reset fires on both edges. If you use **momentary** push buttons instead, change the
arm button to a toggle on `on_press` and the reset to a single `on_press` — see the
comments in [`firmware/rc-laptimer.yaml`](../firmware/rc-laptimer.yaml).
