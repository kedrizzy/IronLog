# IronLog v1.2.2 — Regression tests

Passed in headless Chromium, mobile viewports (360 and 390 px), simulated localStorage:
- All 284 exercise IDs, names and tracking types unchanged from v1.2.1.
- No exercise images in lists, details or active workouts; no external reference fetches.
- Existing personal photos preserved and still manageable in editor.
- Previous data/JSON compatibility, old workout records, preferences, plans, custom exercises, measurements and favorites.
- Built-in editing, tracking-type protection and restore original.
- Superset links, paired rest timing, unequal set counts, saved paired logs, repeat workout.
- Pause workout, French/Dari exercise translations and RTL layout.
- JavaScript syntax checks for application and service worker.

No physical iPhone/Android, live Pages deployment or service-worker cache activation test performed. Changes are limited to image display/reference code, documentation and version/cache update.
