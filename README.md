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
cd deye && git checkout v0.4.0
```

Then Settings → System → Check configuration, and restart Home Assistant (new `input_*` helpers need a restart).

## grid_notify.yaml

The inverter measures the phase voltages L1/L2/L3 (polled ~5 s) also while its grid relay is open: a real outage reads 0/0/0 V, a self-disconnect (voltage protection, alarm) still reads ~200 V. So the city grid is judged by the voltages, the inverter by its relay `binary_sensor.deye_inverter_grid` (polled 30 s).

- **Grid lost:** all three phases < 100 V for 5 s. Stores the moment in `input_datetime.grid_outage_start`, turns on `input_boolean.grid_outage_active`, pushes «⚡ Світло зникло» with the time and battery SOC. After a logger gap (voltages were unavailable) the text is «Помічено о HH:MM (дані інвертора були недоступні з HH:MM)»; an outage that began while HA was down is pushed 1 min after the start.
- **Grid back:** all three phases > 150 V for 5 s while `grid_outage_active` is on. Pushes «💡 Світло повернулося» with the outage duration and SOC. It comes before the inverter reconnects (it waits its `Reconnection Time`, ~1.5 min).
- **Inverter disconnected itself:** the relay is off for 30 s while at least one phase is ≥ 100 V. Pushes «🔌 Інвертор відключився від мережі» with the lowest voltage of each phase over the last 2 min (the trip is 30–60 s before the push, when the voltages are often normal again) and the current ones, the protection low limit (`number.deye_inverter_grid_voltage_protection_low`), the alarm (`sensor.deye_inverter_device_alarm`) and SOC. Further disconnects of the same episode are only counted. When the relay has been on for 10 min, one «✅ Інвертор знову на мережі» with the count.
- `script.grid_push` holds the phone list in one place. Each phone runs with `continue_on_error`, so one failure does not block the others. Every event gets its own `tag` (`grid_<kind>_<time>`), so a later push never replaces an earlier one; all grid pushes share `group: grid_status`, so they stack together in the notification centre. `interruption-level: time-sensitive` lets them through iOS Focus modes. The same title and text also go to an HA notification (`persistent_notification.create`, the bell in the sidebar) with the same unique id, so they stay until dismissed and do not overwrite each other.
- `towel_warmers.yaml` (and the EV packages) stay on the relay: what drains the battery is the house running from it, not the city grid.

### Entities it creates

| Entity | Purpose |
|---|---|
| `input_boolean.grid_notify_enabled` | Main switch for all pushes («Сповіщення про світло: увімкнено») |
| `input_boolean.grid_outage_active` | On during a city outage: one "lost" and one "back" push per outage |
| `input_datetime.grid_outage_start` | Moment the city grid went |
| `input_boolean.grid_inverter_off_active` | On during a self-disconnect episode |
| `input_datetime.grid_inverter_off_start` | Start of the episode |
| `input_number.grid_inverter_off_count` | Disconnects in the episode |
| Template binary sensor «Світло в мережі» (unique_id `grid_city_power`) | Is there grid in the city, for the dashboard (keeps its state between 100 and 150 V) |
| `sensor.grid_l1_voltage_min_2_min`, `_l2_`, `_l3_` (statistics, `value_min`, 2 min) | Lowest phase voltage over the last 2 min, for the self-disconnect push. A dip shorter than the ~5 s poll is not seen |
| `script.grid_push` | Sends one push to every phone in its list and the same text as an HA notification |
| `automation.*` with ids `grid_notify_lost`, `grid_notify_restored`, `grid_notify_inverter_off`, `grid_notify_inverter_on` | The pushes |

### Turning it off

Turn off `input_boolean.grid_notify_enabled` («Сповіщення про світло: увімкнено»). The outage and episode flags are still kept, so nothing is skipped or doubled when it is turned on again. A new `input_boolean` is created **off**, so after the first install turn it on by hand.

### Known limits

- Pushes go through the Home Assistant push relay and Apple Push (cloud). If the internet goes down together with the grid, the "lost" push does not arrive; the "back" push arrives when the internet is back.
- The voltages come from the same logger as the relay: while it is offline HA sees nothing. An outage that begins and ends inside such a gap is not seen at all.
- The 5 s debounce may give false alarms on deep dips; then raise it to 10 s.
- If a sensor is unavailable, the text shows «unavailable».

## towel_warmers.yaml

- **Grid lost:** `binary_sensor.deye_inverter_grid` goes `on → off` (or `unavailable/unknown → off`: an outage can begin while the logger is offline) and stays off for 30 s; or it is already off when HA starts (the outage began while HA was down). The automation turns all towel warmers off, marks it in `input_text.towel_warmers_were_on` and writes a logbook entry. 15 s later, if one is still on, a push to the owner's phone and the same text as an HA notification (bell, unique id per event).
- **Grid back:** the sensor goes `off → on` (or `unavailable/unknown → on`) and stays on for 3 min (the car charge also starts when the grid returns). Both towel warmers are turned on, whatever their state before the outage (winter), and the mark is cleared. 15 s later, if one did not turn on, a push and an HA notification. After `unavailable → on` (the logger drops out often while the grid is there) or an HA restart it turns them on only if the mark is set, i.e. grid_lost really turned them off; otherwise a warmer turned off on purpose would come on again after every logger drop.
- **Power cut without a grid outage** (an RCD trip cuts HA and the warmers together; the relays come back Off): `towel_warmers_remember` keeps the warmers that should be on in `input_text.towel_warmers_wanted`. After an HA start, once the grid has been there for 3 min, `towel_warmers_restore` turns on the ones from that list (also one shown as on, that can be the state from before the power cut); if one does not turn on, a push and an HA notification. A warmer turned off by a person in HA is forgotten at once. Any other "off" (a lost supply, the blackout automation) keeps it in the list: the relays are inside the wall sockets, so nobody uses their button. Every change of the list is written to disk at once (`homeassistant.save_persistent_states`): by itself HA saves helper states only every 15 min and at a clean stop, so a power cut would bring back an old list.
- The towel warmer list is in all four automations (`variables: warmers`, and the triggers of `towel_warmers_remember`). The relays (SONOFF ZBMINIR2, ZHA) must have "Power-on behavior" set to Off, so they do not turn on by themselves when power comes back.

### Entities it creates

| Entity | Purpose |
|---|---|
| `input_boolean.towel_warmers_grid_enabled` | Main switch («Рушникосушки: вимикати без світла») |
| `input_text.towel_warmers_were_on` | Mark: towel warmers turned off by an outage and not turned on yet (comma-separated entity IDs; the name is from v0.2.0) |
| `input_text.towel_warmers_wanted` | Towel warmers that should be on (comma-separated entity IDs), for the restore after a power cut |
| `automation.*` with ids `towel_warmers_grid_lost`, `towel_warmers_grid_back` | Off in a blackout, on after it |
| `automation.*` with ids `towel_warmers_remember`, `towel_warmers_restore` | Remember which are on; turn them on again after a power cut that also cut HA |

### Turning it off

Turn off `input_boolean.towel_warmers_grid_enabled`: then no automation switches the warmers (`towel_warmers_remember` only keeps its list up to date). It is created **off**, so after the first install turn it on by hand.

### Known limits

- After every outage both towel warmers are turned on, also one that was off on purpose. Fine in winter; in summer turn the main switch off.
- «1st» is fed through a voltage protection relay that cuts it when the house goes to the battery; the ZBMINIR2 then restarts Off. That is why only "turn both on" works for it.
- If the relay is unreachable (Zigbee), the command fails; the push says which one.
- The restore runs only after an HA start. If the warmers lose power while HA keeps running, they stay off.
- A warmer turned off with the button on its relay is turned on again at the next HA restart. Turn it off in HA instead.

## License

MIT
