# Changelog

## v0.2.0

- `towel_warmers.yaml`: the towel warmers (`switch.towel_warmer_1st`, `switch.towel_warmer_2nd`) turn off when the grid is gone for 30 s and the ones that were on turn on again 3 min after it returns, so they do not drain the home battery in a blackout. Main switch `input_boolean.towel_warmers_grid_enabled` (created off); push to the owner if a relay does not follow.

## v0.1.0

- `grid_notify.yaml`: push to every phone when the grid goes off and comes back (30 s debounce), with the time, outage duration and battery SOC; main switch `input_boolean.grid_notify_enabled`. Moved unchanged from the hand-made `/config/packages/grid_notify.yaml` tested live on 24.11.2026.
