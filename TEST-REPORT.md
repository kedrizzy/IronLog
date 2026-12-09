# IronLog v1.2.0 — Test report

Environment: headless Chromium via Playwright, mobile-sized 390×844 and 360×800 viewports. Browser navigation to local files/localhost was blocked by environment policy; the HTML was loaded in a test document, with simulated localStorage and inline art for visual checks. No physical device or real service-worker network/cache test performed.

## Passed
- JavaScript syntax; catalog count 284; each built-in exercise assigned a valid art tile.
- Compared all 167 old exercise IDs, names and tracking types against the original v1.1.0 application.
- Seeded previous-version log, custom exercise, body measurement, favorite, preferences and plan retained; old and new backup structures accepted by validator.
- Edited a built-in exercise via its actual form, retained ID, restored default; blocked tracking-type changes for an already used exercise.
- Created plan with three exercises via picker; linked nonadjacent items, moved group together, saved plan, viewed pair and started workout.
- Linked and unlinked exercises in active workout; deleting partner removes orphan pairing.
- First paired set does not start rest; second starts rest; extra unmatched set starts rest.
- Paired set completion, save log and repeat workout retain pairing where both exercises were recorded.
- Mixed-unit entry: 120 lb normalized to 54.43 kg; paused workout and pair restored from simulated storage snapshot.
- French and Dari switch, RTL, 360 px LTR/RTL document widths; new exercise-name translations present.
- No JavaScript page errors in the test runs.

## Limitations
Actual import file-picker workflow, real-device iOS/Android keyboard, audio/vibration, service-worker caching, live GitHub Pages deployment and all prior-version features end-to-end were not retested. French/Dari translations were not native-speaker reviewed. Illustrations are generated shared movement-family artwork, not individualized technique instructions.
