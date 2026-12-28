# Changelog

## v0.7.0

- Towel warmers come back after an RCD trip. The trip cuts HA and the warmers together and the relays start Off, so on 27.12 and 28.12 they stayed off: the inverter still had the grid and no outage was recorded. New `towel_warmers_remember` keeps the warmers that should be on in the new helper `input_text.towel_warmers_wanted`; new `towel_warmers_restore` turns them on after an HA start and 3 min of grid. One turned off on purpose in HA stays off. The list is saved to disk at every change, because HA itself saves helpers only every 15 min and a power cut loses the rest.
- An outage that begins while HA is down (e.g. during a restart) now also turns the towel warmers off, 30 s after the start. Before, no trigger fired and warmers that were on heated from the battery until the grid returned.

## v0.6.0

- «🔌 Інвертор відключився від мережі» now shows the lowest voltage of each phase over the last 2 min next to the current ones. Before, it showed only the voltages 30–60 s after the trip, which were normal again (19.12 16:27: 219/217/223 V, cause not visible). New statistics sensors `sensor.grid_l1_voltage_min_2_min`, `_l2_`, `_l3_` (`value_min`, `max_age` 2 min); if one is unknown, the push uses the current voltage.

## v0.5.1

- `towel_warmers`: the «⚠️ Рушникосушки» warnings (a warmer did not turn off in an outage / did not turn on after it) are also created as HA notifications (`persistent_notification.create`) with a unique `notification_id` per event and the same text as the push. The push now has `continue_on_error`, so a failed push does not stop the HA notification.

## v0.5.0

- Grid pushes no longer replace each other: every event (lost, restored, inverter off, inverter on) gets its own push `tag` instead of the shared `grid_status`, so e.g. a night «🔌 Інвертор відключився від мережі» stays in the notification centre after «💡 Світло повернулося». The pushes share `group: grid_status` to stack together.
- Every grid push is also created as an HA notification (`persistent_notification.create`) with a unique `notification_id` per event and the same Ukrainian title and text. `script.grid_push` has a new `kind` field; no helper or id changes.

## v0.4.1

- Fix: after an HA restart during an outage, «💡 Світло повернулося» was pushed 1 min after the start although the grid was still off (11.12 10:55; the grid came back at 10:57). The check after the start-up delay sat inside `if/then`, where a failed condition stops only that block, not the automation. Same fix in the "lost" and «Інвертор знову на мережі» start-up paths.

## v0.4.0

- `grid_notify` tells a city-grid outage from the inverter disconnecting itself. «Світло зникло» / «Світло повернулося» now come from the phase voltages (all < 100 V / all > 150 V for 5 s), ~10 s after the change instead of ~1 min / ~2 min 15 s; "back" no longer waits for the inverter to reconnect. Same automation ids.
- New: «🔌 Інвертор відключився від мережі» when the inverter relay opens while the city grid is there (voltages, protection limit, alarm, SOC), once per episode, and «✅ Інвертор знову на мережі» with the count after 10 min on the grid (29.11: 36 pushes in ~4.5 h). New helpers `input_boolean.grid_inverter_off_active`, `input_datetime.grid_inverter_off_start`, `input_number.grid_inverter_off_count`.
- New template binary sensor «Світло в мережі» (unique_id `grid_city_power`) for the dashboard.
- The outage flag is kept also while pushes are off; an outage that began or ended while HA was down is pushed 1 min after the start. `towel_warmers.yaml` is unchanged (relay).

## v0.3.0

- Outage starting while the inverter data is unavailable (logger offline) is no longer missed: `towel_warmers_grid_lost`, `grid_notify_lost` and both "back" automations also react to `unavailable/unknown → off/on`. On 02.12 the outage began in a data gap: no push, and a towel warmer heated from the battery the whole outage.
- `grid_notify`: after a data gap the "lost" push says «Помічено о HH:MM (дані інвертора були недоступні з HH:MM)» and is not sent twice for one outage.
- `towel_warmers_grid_back` turns on both towel warmers after the grid is back for 3 min, whatever they were before (owner's decision for winter). «1st» turns itself off at each outage (its voltage relay cuts it, the ZBMINIR2 starts Off), so it was never restored. It now needs the main switch on. `input_text.towel_warmers_were_on` is only a "turned off by an outage" mark: after `unavailable → on` or an HA restart the warmers are turned on only if it is set, so a logger drop with the grid there does not turn on a warmer turned off on purpose.

## v0.2.0

- `towel_warmers.yaml`: the towel warmers (`switch.towel_warmer_1st`, `switch.towel_warmer_2nd`) turn off when the grid is gone for 30 s and the ones that were on turn on again 3 min after it returns, so they do not drain the home battery in a blackout. Main switch `input_boolean.towel_warmers_grid_enabled` (created off); push to the owner if a relay does not follow.

## v0.1.0

- `grid_notify.yaml`: push to every phone when the grid goes off and comes back (30 s debounce), with the time, outage duration and battery SOC; main switch `input_boolean.grid_notify_enabled`. Moved unchanged from the hand-made `/config/packages/grid_notify.yaml` tested live on 24.11.2026.
