# IronLog v1.3.1 — Personal workout photos

- Display locally uploaded personal exercise photos beside exercise names during active workouts, including supersets. Tap to enlarge.
- Supports custom exercises and edited built-in exercises; existing saved photos work automatically. No default images or external image requests.
- No changes to workout logic, storage schema, branding or previous features. Cache version updated.

# IronLog v1.3.0 — Workout-to-plan and drop sets

- Save a completed workout as an editable plan immediately after Finish or from workout history. Preserve order, set counts, rep targets and intact superset pairs; historical weights and drop segments are not copied into the plan.
- Optional per-set rep targets in the plan editor; starting a plan honors its rep targets rather than overriding them with prior performance.
- Log multiple lighter drop segments within the same set, with independent kg/lb units, actual reps, target and remaining reps.
- Rest starts after completing the parent set (or both superset partners). Volume, estimated strength, history, CSV and JSON account for segments without increasing ordinary set count.
- Preserve legacy exercise IDs, localStorage key, JSON version, black/gold design, language support and image-free training views. Bump service worker cache to v1.3.0.

## v1.2.3
- Force fresh app-shell downloads and remove old IronLog caches; block obsolete artwork requests. No workout data changes.

# IronLog v1.2.2 — Image-free exercise views

- Removed exercise thumbnails, reference photos, demonstration-search placeholders and external image requests from exercise lists, details, partner picker and workouts.
- Existing personal exercise photos are retained in saved data and may still be managed in the exercise editor; they are hidden from normal training views.
- App branding, icons, muscle-category diagrams, exercise library, workout features and storage format unchanged.
- Bumped service worker cache version and removed old reference cache on activation.

# IronLog v1.2.1 — Exercise reference correction

- Removed 16 reused anime illustrations and category-based image assignment.
- Added source photography from Free Exercise DB (https://github.com/yuhonas/free-exercise-db), matched by exact normalized exercise name or explicit equivalent-name alias only.
- Shows two available source positions in details and one thumbnail in lists. No fuzzy match or generic movement image.
- Where no matching photo is available, shows a clearly labeled placeholder and exercise-specific web search in details.
- Keeps personal exercise photos. Edited equipment/category disables automatic source photos. Air Bike ambiguity excluded.
- Source photos need internet on first view. Service worker attempts to cache fetched references for later offline use; cache availability varies.
- No changes to exercise IDs, localStorage schema, logging, supersets, plans or user backup format.
- Updated service worker version to 1.2.1.

## Previous release
# IronLog v1.2.0 — Black & Gold

- Expanded built-in catalog from 167 to 284 exercises, with French and Afghan Dari names for 117 additions. Original exercise IDs, names and tracking types retained.
- Added 16 generated anime-inspired movement-family illustrations, bundled in a single local WebP atlas. Artwork is shared across similar exercises, not an exact form demonstration for each movement. Personal photos override artwork.
- Built-in exercise editing and restoration: custom overrides retain stable IDs and are exported with backups. Prevent tracking-type changes for exercises already used in plans or logs or active workouts.
- Superset linking in plans and active sessions: choose any other unlinked exercise, group as A/B, move pair together in plans, unlink without deleting records, auto-unlink when removed.
- Paired-set completion: progress by matching set number, jump to partner, rest only after both paired sets; extra unpaired sets rest normally. The last completed exercise provides the rest preference. Pairs survive refresh, saved workouts and repeat.
- New UI strings localized for French and Dari; right-to-left preserved. Toasts no longer intercept taps.
- Same localStorage key (`ironlog-v1`) and backup schema version 1 with optional fields. Service worker cache bumped to v1.2.0 and includes the art atlas. Existing logo, branding and developer credit retained.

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
