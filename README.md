# zyntra-app-config

Public, non-secret settings that Zyntra apps read at launch so they can be tuned without an app update.

- `queens/ad-config.json`: Queens Puzzle ad numbers. `breakClicks` = completed taps on a game screen before an in-game ad break (clamped 10..500). `afterSolveGapSeconds` = the after-puzzle ad is skipped if another full-screen ad was shown within this many seconds (clamped 30..900). Changes reach players within minutes (cache) and are refreshed every 6 hours.
