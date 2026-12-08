# IronLog v1.1.0 verification

## Passed
- Node JavaScript syntax checks for embedded app and service worker.
- Chromium mobile-size DOM test (390 × 844), actual app HTML loaded in-memory with simulated localStorage because browser policy blocked navigation to file/localhost/test URLs.
- Home footer and Settings/About credit; French settings translation; Dari RTL.
- Create workout, search for exercise, add exercise, log 120 lb × 8 and 60 kg × 8, normalized weight validation, finish and view original-unit history, delete saved workout.
- Pause elapsed timer, confirm no advancement, reinitialize app with saved storage, confirm paused status and elapsed time, resume advancement.
- Rest preset, per-exercise preference, pause, reinitialize with stored state, resume, +15 seconds, skip, reset, manual two-second timer expiration.
- Old schema-v1 backup validation and actual JSON file import; new backup validation; export JSON file.
- Create custom exercise with compressed embedded photo, create custom plan and add exercise, save body measurement, export and verify these records are present.
- Search results list retains same height after filtering, search and result list visible after viewport resized to 390 × 400.
- No uncaught JavaScript errors during these two browser test scenarios.

## Outstanding / not verified
- Actual iOS Safari software keyboard, standalone Home Screen app, true browser localStorage persistence across physical restarts, and actual audio/vibration behavior.
- Live GitHub Pages deploy and service worker installation/offline caching (navigation blocked by test browser policy). Cache logic checked for syntax and paths, not end-to-end.
- Native-speaker review of newly written Afghan Dari translations, all possible exercise/plan flows and edge cases, background timer notification delivery, accessibility audit.

These are targeted regression tests, not exhaustive device certification. Export a backup before updating.
