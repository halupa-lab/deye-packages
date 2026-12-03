# Changelog

## v0.3.0

- Outage starting while the inverter data is unavailable (logger offline) is no longer missed: `towel_warmers_grid_lost`, `grid_notify_lost` and both "back" automations also react to `unavailable/unknown → off/on`. On 02.12 the outage began in a data gap: no push, and a towel warmer heated from the battery the whole outage.
- `grid_notify`: after a data gap the "lost" push says «Помічено о HH:MM (дані інвертора були недоступні з HH:MM)» and is not sent twice for one outage.
- `towel_warmers_grid_back` turns on both towel warmers after the grid is back for 3 min, whatever they were before (owner's decision for winter). «1st» turns itself off at each outage (its voltage relay cuts it, the ZBMINIR2 starts Off), so it was never restored. It now needs the main switch on. `input_text.towel_warmers_were_on` is only a "turned off by an outage" mark: after `unavailable → on` or an HA restart the warmers are turned on only if it is set, so a logger drop with the grid there does not turn on a warmer turned off on purpose.

## v0.2.0

- `towel_warmers.yaml`: the towel warmers (`switch.towel_warmer_1st`, `switch.towel_warmer_2nd`) turn off when the grid is gone for 30 s and the ones that were on turn on again 3 min after it returns, so they do not drain the home battery in a blackout. Main switch `input_boolean.towel_warmers_grid_enabled` (created off); push to the owner if a relay does not follow.

## v0.1.0

- `grid_notify.yaml`: push to every phone when the grid goes off and comes back (30 s debounce), with the time, outage duration and battery SOC; main switch `input_boolean.grid_notify_enabled`. Moved unchanged from the hand-made `/config/packages/grid_notify.yaml` tested live on 24.11.2026.
