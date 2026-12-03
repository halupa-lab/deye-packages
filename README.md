# deye-packages

Home Assistant YAML packages around a Deye hybrid inverter (SUN-15K-SG05LP3-EU-SM2) integrated locally with [Solarman](https://github.com/davidrapan/ha-solarman).

> These packages are written for one house: entity IDs of the inverter and the phones are in the YAML. Use them as an example, or change the IDs to yours.

## Files

| File | What it does |
|---|---|
| `grid_notify.yaml` | Push to every phone when the grid goes off and when it comes back, with the time, outage duration and battery SOC |
| `towel_warmers.yaml` | Turns the electric towel warmers off in a blackout (saves the home battery) and both back on 3 min after the grid returns |

## Requirements

- Home Assistant with packages enabled in `configuration.yaml`:

  ```yaml
  homeassistant:
    packages: !include_dir_named packages
  ```

  `!include_dir_named` also reads sub-folders, so this repository can live in `/config/packages/deye/`. It skips files and folders whose names start with a dot (`.github`, `.yamllint`).
- Solarman integration with `binary_sensor.deye_inverter_grid` (`on` = the house is fed from the grid, it follows the inverter grid relay) and `sensor.deye_inverter_battery` (SOC, %).
- The Home Assistant app on the phones; their `notify.mobile_app_*` actions are listed in `script.grid_push`.

## Install

```bash
cd /config/packages
git clone https://github.com/halupa-lab/deye-packages.git deye
cd deye && git checkout v0.3.0
```

Then Settings → System → Check configuration, and restart Home Assistant (new `input_*` helpers need a restart).

## grid_notify.yaml

- **Grid lost:** `binary_sensor.deye_inverter_grid` goes `on → off` (or `unavailable → off`, when the logger was offline as the outage began) and stays off for 30 s (debounce). The automation stores the moment in `input_datetime.grid_outage_start`, turns on `input_boolean.grid_outage_active` and pushes «⚡ Світло зникло» with the time and battery SOC.
- **Grid back:** the sensor goes `off → on` (or `unavailable → on`) and stays on for 30 s. Pushes «💡 Світло повернулося» with the outage duration and battery SOC, only if `grid_outage_active` is on (so only after a "lost" push). The duration runs from `grid_outage_start` to the moment the sensor turned on, without the 30 s debounce.
- Lost connection to the logger (`unavailable`) alone starts nothing. When the data comes back as `off`, the "lost" push says «Помічено о HH:MM (дані інвертора були недоступні з HH:MM)»; it is not sent again if this outage was already notified (`grid_outage_active` on). `on → unavailable → on` sends nothing, as the "back" push needs `grid_outage_active`.
- `script.grid_push` holds the phone list in one place. Each phone runs with `continue_on_error`, so one failure does not block the others. `tag: grid_status` makes a new push replace the old one; `interruption-level: time-sensitive` lets it through iOS Focus modes.

### Entities it creates

| Entity | Purpose |
|---|---|
| `input_boolean.grid_notify_enabled` | Main switch («Сповіщення про світло: увімкнено») |
| `input_boolean.grid_outage_active` | On after a "lost" push; the "back" push fires only while it is on |
| `input_datetime.grid_outage_start` | Moment the grid went off |
| `script.grid_push` | Sends one push to every phone in its list |
| `automation.*` with ids `grid_notify_lost`, `grid_notify_restored` | The two pushes |

### Turning it off

Turn off `input_boolean.grid_notify_enabled` («Сповіщення про світло: увімкнено»). A new `input_boolean` is created **off**, so after the first install turn it on by hand.

### Known limits

- Pushes go through the Home Assistant push relay and Apple Push (cloud). If the internet goes down together with the grid, the "lost" push does not arrive; the "back" push arrives when the internet is back.
- Delays measured: "lost" arrives about 1 min after the grid goes (~30 s until HA sees the change + 30 s debounce); "back" arrives about 2 min 15 s after the grid returns (the inverter waits its `Reconnection Time`, ~1.5 min, before closing the relay, + 30 s debounce).
- The duration follows the inverter relay, so it is a bit longer than the real outage. This is deliberate.
- If `sensor.deye_inverter_battery` is unavailable, the text shows «unavailable %».

## towel_warmers.yaml

- **Grid lost:** `binary_sensor.deye_inverter_grid` goes `on → off` (or `unavailable/unknown → off`: an outage can begin while the logger is offline) and stays off for 30 s. The automation turns all towel warmers off, marks it in `input_text.towel_warmers_were_on` and writes a logbook entry. 15 s later, if one is still on, a push to the owner's phone.
- **Grid back:** the sensor goes `off → on` (or `unavailable/unknown → on`) and stays on for 3 min (the car charge also starts when the grid returns). Both towel warmers are turned on, whatever their state before the outage (winter), and the mark is cleared. 15 s later, if one did not turn on, a push. After `unavailable → on` (the logger drops out often while the grid is there) or an HA restart it turns them on only if the mark is set, i.e. grid_lost really turned them off; otherwise a warmer turned off on purpose would come on again after every logger drop.
- The towel warmer list is in both automations (`variables: warmers`). The relays (SONOFF ZBMINIR2, ZHA) must have "Power-on behavior" set to Off, so they do not turn on by themselves when power comes back.

### Entities it creates

| Entity | Purpose |
|---|---|
| `input_boolean.towel_warmers_grid_enabled` | Main switch («Рушникосушки: вимикати без світла») |
| `input_text.towel_warmers_were_on` | Mark: towel warmers turned off by an outage and not turned on yet (comma-separated entity IDs; the name is from v0.2.0) |
| `automation.*` with ids `towel_warmers_grid_lost`, `towel_warmers_grid_back` | Off in a blackout, on after it |

### Turning it off

Turn off `input_boolean.towel_warmers_grid_enabled`: then neither automation runs. It is created **off**, so after the first install turn it on by hand.

### Known limits

- After every outage both towel warmers are turned on, also one that was off on purpose. Fine in winter; in summer turn the main switch off.
- «1st» is fed through a voltage protection relay that cuts it when the house goes to the battery; the ZBMINIR2 then restarts Off. That is why only "turn both on" works for it.
- If the relay is unreachable (Zigbee), the command fails; the push says which one.

## License

MIT
