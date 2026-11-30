# GyroGhost Betaflight Presets

Beginner-friendly presets for Betaflight 2026.12. Click Apply once and your first quad is set up and safe to fly.

| Preset | For |
|---|---|
| **GyroGhost - Beginner Safe Start (5 inch)** | your first 5" freestyle quad |
| **GyroGhost - Beginner Safe Start (Whoop)** | 65mm / 75mm tiny whoops |

## What it sets up

Every part is a checkbox, so you can turn off anything you don't want.

- **Switches** (common RadioMaster layout):
  - CH5 / AUX1 (SA) = ARM
  - CH6 / AUX2 (SB, 3-pos) = ANGLE / HORIZON / ACRO
  - CH7 / AUX3 (SC) = BEEPER
  - CH8 / AUX4 (SD) = TURTLE (flip over after crash)
- **Simple OSD** for Analog or HD: link quality, flight mode, flight time, warnings, battery voltage (+ mAh on the 5")
- **Easy turtle**: smooth flip and auto re-arm, so you can fly away right after flipping (on by default for the Whoop)
- **Crash recovery**: OFF, ON (levels the quad after hitting something) or DISARM (motors stop on a hard crash). ON by default for the Whoop
- **Calm rates**, two levels: Calm and Normal
- **Throttle limit** at 80% or 70% (optional, for your first flights)
- **Gentle ANGLE mode**: max tilt 45° (optional)
- **Safe failsafe**: motors stop if the signal is lost (DROP)
- **ARM angle**: arm at any angle (180°), or only when level (25°)
- **Beeps** when the signal is lost or the battery is low, plus motor beeps (DShot beacon) for quads without a buzzer

It does **not** touch your tune, filters, motors or receiver.

> **Not on a RadioMaster?** Your switches might be on different channels. After applying, open the **Modes** tab, flip each switch and make sure the yellow marker moves into the range.
> **ELRS:** ARM has to stay on CH5 / AUX1.

## How to use it

1. In Betaflight Configurator, open the **Presets** tab and click **Preset Sources**.
2. Click **Add**, then paste:
   - URL: `https://github.com/GyroGhost/gyroghost-presets`
   - Branch: `main`
3. Make it active, then search for **GyroGhost**.
4. Take a backup first: run `dump all` in the CLI tab and save the output.
5. Pick a preset, check the options, then hit **Apply** and **Save**.
6. **Props off!** Test every switch before your first flight.

## For devs

```
npm run verify   # check presets
npm run index    # rebuild index.json + index_hash.txt (run this after every change)
```

The indexer comes from [betaflight/firmware-presets](https://github.com/betaflight/firmware-presets). GPL-3.0.
