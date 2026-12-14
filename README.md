# Home Assistant blueprints

Automation blueprints taken from a working Home Assistant setup and generalised for anyone to use. Click a blueprint's **Import** button to add it to your Home Assistant. Otherwise go to Settings → Automations & scenes → Blueprints → **Import blueprint** and paste the file's GitHub link.

| Blueprint | What it does |
|---|---|
| [Charging device – thermal & battery safety](#charging-device-safety-suite) | Warm / cutoff / critical temperature tiers and a stuck-low-battery check for a phone or tablet charging on a smart plug |
| [Charging device – blind-charge cutoff](#charging-device-safety-suite) | Stops the charger when HA can no longer see the device |
| [Charging device – stale-sensor watchdog](#charging-device-safety-suite) | Powers up a device that has gone flat and can't report |
| [Battery charger auto-off](#battery-charger-auto-off) | Turns a charger's smart plug off once charging has finished, with a runtime cap |
| [Dry box – desiccant needs regenerating](#dry-box--desiccant-needs-regenerating) | Tells you when a dry box's desiccant is saturated, without alerting every time you open the lid |

Every blueprint takes **notification actions** as an input, so alerts go wherever you like (a phone notify service, Telegram, a TTS speaker and so on). Each one makes ready-made `alert_title` / `alert_message` variables available to those actions.

---

## Charging device safety suite

For wall-panel tablets, kiosk tablets and spare phones that live on a smart plug, with an automation that switches the plug on and off to keep the battery between, say, 45% and 80%.

That charge-limit automation (your own, or a "toggle switch by battery level" style blueprint) has one blind spot: **it only works while the device is reporting.** If the app freezes, Wi-Fi drops or Android kills the Companion app partway through a charge, the "reached 80%" moment never arrives and the charger stays on, possibly for hours. And a device that runs completely flat can't report at all, so the "below 45%" moment never arrives either. These three blueprints cover those gaps, plus the temperature side.

| | Import |
|---|---|
| **Thermal & battery safety**: warm alert; cutoff with lockout at high temperature or when stuck near 0% while plugged in; critical alert for possible thermal runaway | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_thermal_safety.yaml) |
| **Blind-charge cutoff**: heartbeat-based charge budget, hard cap, plus optional frozen-app restart, thermal-blind cut and quiet stall cut | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_blind_charge_cutoff.yaml) |
| **Stale-sensor watchdog**: turns the charger on for a device that's gone silent at a low level | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_stale_sensor_watchdog.yaml) |

### How the pieces fit together

```
                   charge-limit automation (yours)
                   on at 45% ─ off at 80%
                   ⚠ must refuse to turn ON while either helper is on
                              │
     ┌────────────────────────┼──────────────────────────┐
thermal & battery safety   blind-charge cutoff      stale-sensor watchdog
too hot / stuck at 0%      no reports while         silent AND low AND
→ cut + LOCKOUT            charging → cut + LATCH   charger off a while → ON
(you clear it after        (clears itself on the    (never while LOCKOUT
 inspecting)                next report)             or LATCH is on)
```

**Two helpers per device.** Create these as toggle helpers (Settings → Devices & services → Helpers → Toggle):

- **Emergency lockout:** switched on by a real safety fault (overheating, a dead cell). Only *you* switch it off, after physically checking the device. While it's on, nothing should power the charger.
- **Blind-charge latch:** switched on whenever the blind-charge cutoff deliberately cuts power to a device HA can't see. It stops the watchdog from turning the charger straight back on (otherwise the two would cycle 40 minutes on, 30 off, indefinitely). It clears itself on the next report.

**Make your charge-limit automation respect both.** Add a condition so it never turns the charger **on** while either helper is on. Turning it off should always be allowed.

### Setup checklist

1. Create the two toggle helpers for the device.
2. Make sure you have a battery level and a battery temperature sensor for the device (Companion app, Fully Kiosk or similar). Turn off Android battery optimisation for the Companion app, or it'll be killed in the background and go silent.
3. Create one automation from each of the three blueprints, using the same charger switch and the same two helpers.
4. **Measure a normal charge** and tune the blind-charge budget: watch one cycle and work out minutes ÷ % gained. Set **Minutes per %** a little *faster* than that, so a blind cut lands at or below your ceiling. Set the hard cap well above the longest normal cycle.
5. Add the helper conditions to your charge-limit automation.

### Design notes

- **Heartbeat uses `last_reported`, not "last changed".** A charge that has stalled at 72% (screen on, draining as fast as it charges) isn't a dead device. Checking when sensors last *reported* tells the two apart. Give it several sensors, because the Companion app skips sending values that haven't changed.
- **The budget is shorter near the ceiling.** The budget is `(ceiling − last level) × minutes per %`. The 20-minute minimum only applies below 20%, so a device going silent at 74% gets cut at about 80%, not 90%+.
- **Flat devices still get time to boot.** Below 20% the minimum budget is 20 minutes, so the watchdog and cutoff can't deadlock by repeatedly cutting power from a device that needs a few minutes on the charger before it can report.
- **The hard cap ignores every sensor.** It's the last line of defence.
- **Every cut uses `continue_on_error`.** A smart plug that's briefly unreachable doesn't stop the latch or the alerts from happening.
- **Every cut is retried until the plug reports off.** Some plugs occasionally ignore a single off command. Each cut sends it up to 5 times, 10 s apart, and the blind-charge cutoff sends it again every minute while the lockout is on, or while the latch is on and the plug has stayed on since the cut. The latch only clears once the plug is off, or was switched on again by hand after the cut.

> ⚠️ These blueprints reduce risk. They aren't a safety certification. Lithium batteries that are swollen, damaged or kept permanently on charge can fail. Keep always-on devices on a non-flammable surface, check them now and then, and never rely on software alone.

---

## Battery charger auto-off

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharger_auto_off.yaml)

For a power-tool, e-bike or other battery charger on an energy-monitoring smart plug. When power stays below the idle threshold for N minutes, charging has finished and the plug turns off. There's also a hard runtime cap in case the charger never drops below the threshold.

**Choosing the threshold:** charge a flat pack once and watch the plug's power graph. Most chargers taper to a floor (e.g. ~11 W) and then fall off a cliff to a small idle draw (e.g. ~1 W). Put the threshold in the gap between the two (5 W in that example).

If your plug has its own on-device auto-off (e.g. Tapo's "Charge Guard"), keep it, and set this blueprint's idle time *longer* than the plug's. This blueprint then only acts as a backup when the plug's own feature fails.

---

## Dry box – desiccant needs regenerating

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fdry_box_desiccant_check.yaml)

For filament dry boxes (or any sealed box with silica gel and a humidity sensor). Humidity spikes whenever you open the lid, so alerting on humidity alone gets noisy. This blueprint watches the box's **humidity floor**, the lowest reading over the last ~72 hours. If even that minimum is above your threshold, the box isn't drying out between openings any more, and the desiccant needs regenerating. Once the floor drops back down after you swap the desiccant, it re-arms by itself.

**Setup:** create a **Statistics** helper on the box's humidity sensor with characteristic **Minimum** and a max age of **72 hours**, then pick that helper in the blueprint. A 24-hour window can be fooled by a day of frequent openings.

---

## About

Built with AI assistance from [Claude](https://claude.ai) (Anthropic). Issues and suggestions are welcome.

## License

[MIT](LICENSE) © Tammo32
