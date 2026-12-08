# IronLog v1.1.0 — 2026-12-08

Incremental update of the supplied IronLog v3 Black & Gold source. The release label is v1.1.0 as requested; it is not a downgrade of the existing data format.

## Added
- Designed & Developed by A.A.K in the Today footer, Settings and About.
- Persisted workout pause/resume; paused milliseconds are excluded from new workout durations. Active sessions open automatically on reload.
- Per-set KG/LB selectors, exact entered numeric value and original unit, normalized kg for calculations, remembered exercise defaults. Completed sets must be unchecked to edit. Existing records retain their normalized weight; older backups did not store the original entered unit, which cannot be recovered.
- CSV adds Original weight, Original unit, and Normalized kg columns.
- Per-exercise rest duration preference, six presets, manual minutes/seconds (0–10 minutes), start/pause/resume/skip/reset, adjustment while running, sound/vibration where supported. Workout and rest timers are independent. Apply time updates the preference; Adjust remaining time changes only the current countdown. Timer state is persisted in active workouts.
- Exercise picker uses VisualViewport sizing and an independently scrolling fixed-height results area. Search remains at the top when results narrow.

## Retained
Black/gold logo, light and dark themes, all built-in exercises, custom photos, logs, training plans, preferences, measurement records, local storage key `ironlog-v1`, backup format version 1, EN/FR/Afghan Dari and RTL layout.

## Changed
Service-worker cache `ironlog-app-v1.1.0-gold`; new navigations prefer fresh HTML, with cached offline fallback. App requests service-worker update on online load.

## Release verification
See TEST-REPORT.md for tested workflows and outstanding device checks.
