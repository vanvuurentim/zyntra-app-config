# zyntra-app-config

Public, non-secret settings that Zyntra apps read at launch so they can be tuned without an app update.

- `queens/ad-config.json`: Queens Puzzle ad timings in seconds. `gapSeconds` = minimum time between full-screen ads, `breakSeconds` = active play before an in-game break. The app clamps values to 60..900 seconds. Changes reach players within minutes (cache) and are refreshed every 6 hours.
