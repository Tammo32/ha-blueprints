# Home Assistant blueprints

Automation blueprints taken from a working Home Assistant setup and generalised for anyone to use. Click a blueprint's **Import** button to add it to your Home Assistant. Otherwise go to Settings → Automations & scenes → Blueprints → **Import blueprint** and paste the file's GitHub link.

| Blueprint | What it does |
|---|---|
| [Charging device – thermal & battery safety](#charging-device-safety-suite) | Warm / cutoff / critical temperature tiers and a stuck-low-battery check for a phone or tablet charging on a smart plug |
| [Charging device – blind-charge cutoff](#charging-device-safety-suite) | Stops the charger when HA can no longer see the device |
| [Charging device – stale-sensor watchdog](#charging-device-safety-suite) | Powers up a device that has gone flat and can't report |
| [Charging device – plug safety watch](#charging-device-safety-suite) | Alerts you when the smart plug is unreachable or ignored a safety cut |
| [Battery charger auto-off](#battery-charger-auto-off) | Turns a charger's smart plug off once charging has finished, with a runtime cap |
| [Dry box – desiccant needs regenerating](#dry-box--desiccant-needs-regenerating) | Tells you when a dry box's desiccant is saturated, without alerting every time you open the lid |
| [Dry box – lid left open](#dry-box--lid-left-open) | Tells you within hours when a box was left unsealed |
| [Battery device gone quiet](#battery-device-gone-quiet) | Spots a doorbell or sensor that has silently gone flat |
| [Offline watchdog for labelled entities](#offline-watchdog-for-labelled-entities) | One alert when anything with your chosen label goes offline |
| [Backup size & health alert](#backup-size--health-alert) | Warns when automatic backups stop or suddenly balloon |
| [Air conditioner dry mode auto-off](#air-conditioner-dry-mode-auto-off) | Stops dry mode at a target humidity, a minimum temperature or a time limit |
| [Air conditioner day mode](#air-conditioner-day-mode) | Works an air conditioner harder or gentler through a warm day, by room temperature and forecast |
| [Air conditioner night mode](#air-conditioner-night-mode) | Cools the bedroom, eases off, then switches off once it's cool, planning for the day ahead |
| [TV phantom cast catcher](#tv-phantom-cast-catcher) | Closes apps that start playing on a Google TV while it's asleep |

Every blueprint takes **notification actions** as an input, so alerts go wherever you like (a phone notify service, Telegram, a TTS speaker and so on). Each one makes ready-made `alert_title` / `alert_message` variables available to those actions.

---

## Charging device safety suite

For wall-panel tablets, kiosk tablets and spare phones that live on a smart plug, with an automation that switches the plug on and off to keep the battery between, say, 45% and 80%.

That charge-limit automation (your own, or a "toggle switch by battery level" style blueprint) has one blind spot: **it only works while the device is reporting.** If the app freezes, Wi-Fi drops or Android kills the Companion app partway through a charge, the "reached 80%" moment never arrives and the charger stays on, possibly for hours. And a device that runs completely flat can't report at all, so the "below 45%" moment never arrives either. The first three blueprints cover those gaps, plus the temperature side. The fourth watches the smart plug they all depend on.

| | Import |
|---|---|
| **Thermal & battery safety**: warm alert; cutoff with lockout at high temperature or when stuck near 0% while plugged in; critical alert for possible thermal runaway | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_thermal_safety.yaml) |
| **Blind-charge cutoff**: heartbeat-based charge budget, hard cap, plus optional frozen-app restart, thermal-blind cut and quiet stall cut | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_blind_charge_cutoff.yaml) |
| **Stale-sensor watchdog**: turns the charger on for a device that's gone silent at a low level | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_stale_sensor_watchdog.yaml) |
| **Plug safety watch** (optional): alerts when the plug is unreachable while on, didn't switch off after a safety cut, or never came back after a Home Assistant restart | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcharging_device_plug_safety_watch.yaml) |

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
3. Create one automation from each blueprint, using the same charger switch and the same two helpers. The plug safety watch is optional but recommended, because the others can't do anything if the plug is offline.
4. **Measure a normal charge** and tune the blind-charge budget: watch one cycle and work out minutes ÷ % gained. Set **Minutes per %** a little *faster* than that, so a blind cut lands at or below your ceiling. Set the hard cap well above the longest normal cycle.
5. Add the helper conditions to your charge-limit automation.

### Design notes

- **Heartbeat uses `last_reported`, not "last changed".** A charge that has stalled at 72% (screen on, draining as fast as it charges) isn't a dead device. Checking when sensors last *reported* tells the two apart. Give it several sensors, because the Companion app skips sending values that haven't changed.
- **The budget is shorter near the ceiling.** The budget is `(ceiling − last level) × minutes per %`. The 20-minute minimum only applies below 20%, so a device going silent at 74% gets cut at about 80%, not 90%+.
- **Flat devices still get time to boot.** Below 20% the minimum budget is 20 minutes, so the watchdog and cutoff can't deadlock by repeatedly cutting power from a device that needs a few minutes on the charger before it can report.
- **The hard cap ignores every sensor.** It's the last line of defence.
- **Every cut uses `continue_on_error`.** A smart plug that's briefly unreachable doesn't stop the latch or the alerts from happening.
- **Every cut is retried until the plug reports off.** Some plugs occasionally ignore a single off command. Each cut sends it up to 5 times, 10 s apart, and the blind-charge cutoff sends it again every minute while the lockout is on, or while the latch is on and the plug has stayed on since the cut. The latch only clears once the plug is off, or was switched on again by hand after the cut.
- **The plug safety watch only alerts.** It never switches the plug. If your plug has its own on-device auto-off timer, turn that on too, because it still works when Home Assistant can't reach the plug.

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

## Dry box – lid left open

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fdry_box_lid_left_open.yaml)

The fast companion to the desiccant check, which could take days to notice an unsealed box. A normal opening spikes and recovers within an hour or so, so a box that's still above 30% RH after 2 hours probably has its lid or seal open. Point this one at the live humidity sensor, not the 72-hour minimum helper.

---

## Battery device gone quiet

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fdevice_gone_quiet.yaml)

For battery devices that only report now and then, such as video doorbells and contact sensors. When the battery dies they often just go silent, leaving a healthy-looking battery level on screen. You get one alert when nothing has arrived for the set time, and another when the device comes back.

**Setup:** for each device, create a **Date and/or time** helper (with both date and time) and a **Toggle** helper. Look at the sensor's history for its longest normal gap, and set the time to roughly double that.

---

## Offline watchdog for labelled entities

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Flabelled_sensors_watchdog.yaml)

Create a label such as "Critical sensors" and put it on the entities you can't afford to lose. You get one alert when any of them has been unavailable for 30 minutes, and no repeats until the list changes. To watch something new, just label it.

**Setup:** create a **Text** helper with a maximum length of **255**, to remember what has already been reported.

---

## Backup size & health alert

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fbackup_health_alert.yaml)

Silent while automatic backups are healthy. Alerts when the last successful one is too old, or when a backup is suddenly much bigger than the one before, which often means the recorder database has ballooned. Needs Home Assistant 2026.11 or later for the backup size sensor.

---

## Air conditioner dry mode auto-off

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fac_dry_mode_auto_off.yaml)

Turns the air conditioner off once the room reaches your target humidity, gets too cool, or the maximum run time is up. It only acts while the unit is in dry mode. If the room is already below your limits when dry mode starts, the maximum run time is what stops it.

---

## Air conditioner day mode

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fac_day_mode.yaml)

Turn a toggle on and it looks after the air conditioner until evening. Every 15 minutes it picks one of four levels (light, steady, strong or flat out) from the room temperature, today's forecast and the temperature outside. On very hot days it goes flat out from the morning, because a house is easier to hold cool than to bring back down. If anyone changes the air conditioner by hand, day mode ends and leaves it to them.

Optional extras: gentler on milder days while chosen people are home, light when nobody is home, and a spare solar sensor, which steps it up early on hot days and keeps it off high fan on milder days without enough sun.

**Setup:** create a **Toggle** helper to switch it on and off, and a **Text** helper to hold the level. Check that the fan modes under **Levels** are spelt the way your air conditioner lists them. The defaults are for °C, so change the temperatures if you use °F.

---

## Air conditioner night mode

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fac_night_mode.yaml)

Goes by the bedroom's temperature, not the room the unit is in. It cools, eases off as the bedroom nears your target, then switches off once the bedroom and outside are both cool. Before a hot day it holds the target all night and starts cooling early in the morning. Before a cooler day the target rises a little towards morning, and once the unit is off it stays off. If a cool change has already come through (20°C or less outside by default), it switches off straight away.

**Setup:** create a **Toggle** helper to switch it on and off, and a **Text** helper to hold the stage. Turn the toggle on before bed with the air conditioner set to cool. It turns itself off in the morning. If you use day mode as well, give each its own helpers and set day mode to end before night mode starts.

---

## TV phantom cast catcher

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTammo32%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftv_phantom_cast_catcher.yaml)

For a Google TV or Chromecast that starts playing by itself while the TV is asleep. It waits 30 seconds in case a real cast is waking the TV, then pauses, closes the app, checks that worked and tells you what was playing.

You need the **Google Cast** media player, plus an entity that's off while the TV is asleep, such as the remote from the **Android TV Remote** integration.

---

## About

Built with AI assistance from [Claude](https://claude.ai) (Anthropic). Issues and suggestions are welcome.

## License

[MIT](LICENSE) © Tammo32
