# IronLog v1.3.1 test report

Passed in mobile-sized headless Chromium with simulated localStorage:
- JPEG file upload through the existing editor, for a custom exercise and an edited built-in exercise.
- Both uploaded photos displayed and decoded in active workout superset cards; no photo or placeholder for an unillustrated exercise.
- Tap to enlarge, close photo, restore active workout and saved photos after simulated reload.
- French and Dari photo labels and Dari RTL; external URL rejected; deleting personal photo removes thumbnail.
- Previous v1.3.0 browser regression suite rerun successfully (drop sets, mixed units, volume, refresh, saved workout-to-plan, superset timing, pause recovery, CSV/JSON, old backup, French/Dari).
- JavaScript syntax verified with Node.

Not tested: physical iOS/Android, live GitHub deployment, service worker caching end-to-end. No storage migration required.

## Previous release report

# IronLog v1.3.0 test report

Test environment: Chromium, 390 × 844 mobile viewport, touch emulation, with a simulated localStorage implementation. Browser navigation to local files and localhost was blocked by the environment; HTML was loaded directly and the saved storage was replayed on simulated refresh. No real device or live GitHub deployment was tested.

Passed: 284 exercise IDs retained; new workout creation; two drop segments in a single set; mixed kg/lb normalization; target and remaining reps; training volume; ordinary set count; active workout restoration; completed workout history; save as training plan; editable per-set targets; plan starts with prescribed reps; supersets preserved in plan; rest after both linked sets; pause restoration; CSV and JSON exports; validation of a previous JSON schema; French and Dari labels and RTL. JavaScript syntax and archive integrity checked. No live service worker/offline update or actual iPhone keyboard test. Existing functionality not exhaustively re-tested.
