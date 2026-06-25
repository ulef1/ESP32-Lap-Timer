# Build & Test

Work top to bottom. Each phase ends in a check you can verify before moving on.
Firmware is ESPHome throughout — flash once over USB, then iterate over WiFi (OTA).

Prerequisites: [ESPHome installed](https://esphome.io/guides/installing_esphome)
(`pip install esphome`), the [BOM](BOM.md) parts, and a breadboard.

---

## Phase 0 — Flash the brain

1. Connect the ESP32 to your computer over USB.
2. Create your WiFi secrets file:
   ```bash
   cp firmware/secrets.yaml.example firmware/secrets.yaml
   # edit firmware/secrets.yaml with your WiFi SSID + password
   ```
3. Flash:
   ```bash
   esphome run firmware/rc-laptimer.yaml
   ```
   First flash is over USB; pick the serial port when prompted. After it boots and
   joins WiFi, later flashes can go over the air (OTA).
4. **Confirm the buzzer is passive** (resistance check / coin-cell tap). If it's an
   *active* buzzer instead, see the buzzer comment in the firmware.

✅ **Check:** device shows online in ESPHome and logs stream.

---

## Phase 1 — IR gate

1. Wire the E18-D80NK per [PINOUT](PINOUT.md): brown→5 V, blue→GND, black→GPIO 27
   **with the 10 kΩ pull-up to 3.3 V**.
2. Watch the logs (`esphome logs firmware/rc-laptimer.yaml`) and wave a hand / the
   car body in front of the sensor — you should see one clean detection per pass,
   no phantom triggers at idle.
3. **Speed test (the real risk):** run the actual RC car through at full pace.
   Verify *every* pass registers and none are missed. Tune the sensor's trim screw
   for range, and if one fast pass ever double-counts, raise the `lap < 0.4`
   lockout in the firmware.

✅ **Check:** reliable one-event-per-lap at race speed.

---

## Phase 2 — Displays, buzzer, buttons, LED

1. Wire the **4× TM1637** per the pinout. Bring up **one display first** and confirm
   a number renders.
2. **Sunlight check** that one display outdoors at midday (`intensity: 5` was fine in
   the reference build at 3.3 V).
3. Wire the remaining three displays + buzzer (25) + arm (33) + reset (32) +
   status LED (26).
4. Run a race simulation by hand:
   - **Arm** → all screens zero, status LED slow-blinks.
   - First sensor trip = **start line**, the clock starts.
   - Each following trip: **beep**, screens update (this lap / fastest / count / total);
     a new fastest lap fires the **distinct tone**.
   - **Stop** (release/disarm) freezes the result.
   - **Reset** zeroes everything for the next driver.

✅ **Check:** all four metrics update correctly, lap vs. best-lap beeps differ,
reset works.

---

## Beyond this repo

- **Enclosure / box** and the **physical gate mount** — build to suit your course
  (out of scope here).
- **Optional:** publish session results to Home Assistant over WiFi (add a
  `sensor`/`text_sensor` to the firmware and an `api:` consumer).

## Tuning reference

| Knob (in firmware) | Effect |
|---|---|
| `lap < 0.4` | Minimum lap time; anti-double-count lockout. Raise/lower for your course. |
| `intensity` (per display) | Display brightness; raise for sunlight. |
| `update_interval: 100ms` | Live-tick rate on #1/#4. Drop the running lap to tenths if the hundredths digit blurs. |
| `rtttl.play` strings | The beep melodies — make lap vs. best clearly different. |
