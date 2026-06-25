# ESP32 Lap Timer

A standalone **lap timer for RC cars** on a garden course. An ESP32 watches an IR
sensor at the start/finish line; when a car passes it times the lap, counts laps,
tracks the fastest lap of the session, and beeps — all shown live on a four-screen
LED dashboard. **No phone, no app, no WiFi required** to run a race. Simple enough
for a kid to operate.

Firmware is **[ESPHome](https://esphome.io/)** — no Arduino sketch, no custom code to compile.

> **Scope of this repo:** everything needed to build the *electronics + firmware* —
> parts list, wiring, pinout, and the complete ESPHome config. The **enclosure / box
> and the physical gate mount are intentionally out of scope** (build those to suit
> your own course).

## What it does

| Screen | Shows |
|---|---|
| #1 | **Current lap** — live ticking stopwatch (freezes on the last lap when stopped) |
| #2 | **Fastest lap** of the session |
| #3 | **Lap count** |
| #4 | **Session total** — live running clock |

- **Beep** on every lap, plus a **distinct tone** for a new fastest lap.
- **Arm / start** switch: first crossing after arming = the official start line.
- **Reset** switch: clear everything for the next driver.
- **Status LED**: solid = idle, slow blink = race running.

## Quick start

1. Gather the parts — see [`docs/BOM.md`](docs/BOM.md).
2. Wire it on a breadboard — see [`docs/PINOUT.md`](docs/PINOUT.md).
3. Flash the firmware — see [`docs/BUILD.md`](docs/BUILD.md):
   ```bash
   cp firmware/secrets.yaml.example firmware/secrets.yaml   # add your WiFi
   esphome run firmware/rc-laptimer.yaml
   ```
4. Mount the sensor at your start/finish line and race.

## Repo layout

```
firmware/
  rc-laptimer.yaml          # complete ESPHome config (the whole program)
  secrets.yaml.example      # WiFi template — copy to secrets.yaml (gitignored)
docs/
  BOM.md                    # bill of materials (electronics only)
  PINOUT.md                 # GPIO pinout, wiring, IR pull-up explainer
  BUILD.md                  # step-by-step build & test
```

## Status

Electronics + firmware are **validated on a breadboard**: board flashed and
OTA-reachable, IR gate detecting cleanly, full race logic verified over an
8-lap simulation (lap timing + best-lap detection + reset), and the 3.3 V
displays confirmed sunlight-readable. Remaining work (out of this repo): a
real-RC-car speed/double-count tuning pass, plus enclosure and gate mounting.

## License

MIT — see [`LICENSE`](LICENSE).
