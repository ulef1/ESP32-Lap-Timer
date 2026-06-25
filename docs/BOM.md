# Bill of Materials

Electronics only — the enclosure/box and gate mount are out of scope. Prices are
rough mid-2026 EUR estimates; verify at checkout. Most parts come from a single
[Berrybase](https://www.berrybase.at/) order; the IR sensor is from AliExpress/Amazon.

## Required

| # | Part | Qty | ~Price | Notes |
|---|------|-----|--------|-------|
| 1 | **ESP32 DevKit V1** (ESP32-WROOM, classic ESP32-D0WD) | 1 | ~€6 | Main controller. **Not** an ESP32-S3 — different pin map. `board: esp32dev`. |
| 2 | **E18-D80NK** IR sensor | 1 | ~€3–7 | Diffuse reflective, adjustable 3–80 cm, weatherproof. 5 V, NPN open-collector (needs the 10 kΩ pull-up below). Range via trim screw. [AliExpress](https://www.aliexpress.com/w/wholesale-E18-D80NK.html) · [Amazon.de](https://www.amazon.de/s?k=E18-D80NK) |
| 3 | **TM1637 4-digit 7-seg display, 14 mm red** | 4 | ~€12 (4×€3) | The dashboard. Drive via ESPHome `tm1637` (2 GPIOs each). Per-digit decimal points, **no central colon**. [Berrybase](https://www.berrybase.at/7-segment-led-display-modul-i2c-schnittstelle-tm1637-14mm-rot) |
| 4 | **Passive buzzer** (KY-006 module or equivalent) | 1 | ~€2 | Must be **passive** for `rtttl` melodies. [Berrybase KY-006](https://www.berrybase.de/en/ky-006-passive-buzzer-module) |
| 5 | **Push button / switch** | 2 | ~€1 | Arm/start + reset. Latching (maintained) or momentary both work — see PINOUT note. |
| 6 | **5 mm LED + ~330 Ω resistor** | 1 | ~€0.20 | Status indicator. |
| 7 | **10 kΩ resistor** | 1 | ~€0.05 | Pull-up for the IR sensor signal line (see PINOUT). |
| 8 | **Breadboard + F-F jumper wires** | 1 set | ~€5 | 400-point board is plenty for prototyping. |

## Power (pick one)

| Option | Parts | ~Price | Notes |
|---|---|---|---|
| **USB** (simplest) | USB cable + powerbank/charger | — | Power the ESP32 over its USB port. Fine for testing and casual use. |
| **Integrated battery** | 4-in-1 charge/boost/protect board + 18650 holder (JST-PH) + protected 18650 cell (e.g. Sony VTC6) + capped toggle switch | ~€17 | LiPo → regulated 5 V rail. Toggle on the 5 V rail = zero drain off; charges via USB while off. See PINOUT power section. |

Berrybase links for the battery option: [4-in-1 board](https://www.berrybase.de/en/4in1-charging-discharging-protective-circuit-and-voltage-converter-module-for-3.7v-lithium-batteries-5v-2a) · [18650 holder](https://www.berrybase.de/en/battery-holder-for-1x-18650-with-connection-cable-and-jst-ph-2.0-connector) · [capped toggle switch](https://www.berrybase.at/kippschalter-mit-schutzkappe-und-led-12v-20a/farbe-rot).

## A note on the prototyping kit

A 200-piece prototyping kit (e.g. Elecrow) conveniently bundles the LED, resistors
(incl. the 330 Ω and 10 kΩ), jumper wires, and a passive buzzer — covering items
4, 6, 7, and 8 in one go.

**Grand total:** ~€25 (USB power) to ~€40 (integrated battery).
