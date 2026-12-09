IRONLOG v1.2.2 | BLACK & GOLD
Designed & Developed by A.A.K

UPDATE EXISTING GITHUB PAGES INSTALLATION (FREE)
1. Open your current IronLog on your iPhone. Finish or pause an active workout; export all data from Profile > Export all data (.json). Save the JSON in Files, NOT in GitHub. If a Home Screen installation and Safari have separate records, back up each copy separately.
2. Download and extract IronLog-v1.2.2-GitHub.zip in the iPhone Files app.
3. Open the existing repository https://github.com/kedrizzy/IronLog in Safari. Sign in. Select Code, Add file > Upload files. If necessary request the desktop website. Or open https://github.com/kedrizzy/IronLog/upload/main (assuming main is the deployed branch).
4. Upload all 11 extracted files directly into the repository root. Do not upload the ZIP or a containing folder. Existing files with the same names are replaced by the new versions. Commit changes to the branch currently used by GitHub Pages (normally main).
5. In the repository Actions tab, verify the Pages build/deployment succeeds. If Pages has not been configured, Settings > Pages > Deploy from a branch > main > / (root) > Save.
6. Open https://kedrizzy.github.io/IronLog/ online. Refresh, close and reopen the installed IronLog app while connected to the internet. Open Profile > About IronLog and verify Version 1.2.2. Do not remove the old Home Screen app or clear website data to force the update until your backups are safely exported. If the old version persists, try another online reload after the new service worker activates.
7. Check your training history, plans, custom exercises and measurements. The update uses the same local storage key and backup schema; staying on the same origin and installation is important. Restore the saved JSON only if your existing records are missing (import replaces all data after confirmation).

NEW INSTALLATION
Once Pages is live, open its URL in Safari, tap Share > Add to Home Screen > Open as Web App (if available) > Add. Initial online load is required for caching. No Apple developer membership or subscription required. Public GitHub hosts only app files, not your private records. Never commit your JSON backups.

NEW CONTROLS
Exercise library: 284 built-in exercises in 22 categories (117 new). Exercise lists, details and workouts no longer display exercise images or fetch external reference photographs. Open an exercise > Edit to change name, category, equipment, target repetitions, description or photo. Personal photos are retained and can be managed in the exercise editor; they are hidden from regular training views. Restore original exercise reverts a built-in exercise to its default. IDs are unchanged. Tracking type is protected once used in a log, plan or workout. Existing edits are saved locally and included in JSON backups.
Supersets: Add two or more exercises in a plan or active workout. Tap Link superset on an exercise, then choose another unlinked exercise. The partner is moved immediately after the first exercise; both display within a gold-bordered A/B group. Plan up/down moves the entire pair. Start a saved plan to carry its supersets into the active session. For each round, complete matching set numbers on A and B; the first completed set jumps to its partner, and the second starts rest. Go to partner also jumps manually. Unequal set counts are allowed; extra sets are treated as standalone. Unlink superset separates the pair without deleting any sets. Removing an exercise unlinks its partner. Saved logs retain pairs when both exercises have completed sets; Repeat workout restores pairs.
Workout: Pause workout / Resume workout stops or starts elapsed workout time, independent of rest countdown. Closing while paused keeps that state. Closing while running continues elapsed wall-clock time.
Weight: select KG/LB on each unchecked set; switching a draft unit converts the draft weight. Type the number printed on your machine. Completed sets are protected; uncheck to edit. Default unit for new sets is remembered per exercise. Global header unit remains the statistics/body-weight display preference. Previous backups contain normalized kg only, so original unit cannot be reconstructed; legacy completed sets show kg in the active workout and use selected display units in history. New set histories display original values.
Rest: select Rest timer at the top, or Rest settings on the exercise. Select a preset or enter minutes/seconds, then Apply time to save it as the selected exercise's preferred duration (or general default). Start, Pause, Resume, Skip, Reset. Adjust remaining time or +/-15s during countdown; manual remaining-time adjustment does not change exercise preference. Completed standalone sets automatically start the exercise preference. In a superset, the countdown starts only when both matching sets are checked; it uses the last completed exercise’s preference. Extra unpaired sets rest normally. Supported range is 0 to 10 minutes. Sound requires browser audio permission/user interaction; vibration and background alerts depend on iOS/browser support and are not guaranteed.
Search: fixed viewport-aware picker; result list scrolls separately. No autofocus on open. Actual iPhone keyboard verification is still required.

PACKAGE (11 files)
index.html, apple-touch-icon.png, favicon.png, icon-192.png, icon-512.png, logo.svg, manifest.webmanifest, sw.js, README.txt, CHANGELOG.md, TEST-REPORT.md

DATA SAFETY
Existing JSON backups (schema version 1) remain importable. New backups also use version 1 with optional fields. Old set weights cannot recover original entered units. Data remains local to browser/installed app storage. Browser/site data can be cleared by users or operating systems; regularly export backups. No cloud synchronization. Physical iOS and live GitHub deployment were not tested in this environment.

The old exercise-art.webp file can be deleted from GitHub if present. It is no longer used.
