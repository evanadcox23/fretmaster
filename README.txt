FRETMASTER 2.0 — Guitar Learning Lab
====================================

QUICK START (Windows / Mac)
1. Extract the ZIP file into a folder you will keep.
2. Double-click index.html to open it in Chrome or Edge. No code, terminal,
   Python, account, or internet is needed for the local version.
3. Open Learn for the course or Start practice for an adaptive session.
   New installs begin with guided natural-note training. Use the gear button
   within each practice to adjust its own settings.
4. Use Settings > Export backup regularly. Local-file storage behavior varies
   by browser; keep the file in the same location and use the same browser.

PUBLISH FREE AS AN INSTALLABLE PWA
1. Create/sign into a free GitHub account at https://github.com/.
2. Create a new public repository named fretmaster. Do not add a paid service.
3. In the repository, choose Add file > Upload files (or uploading an existing
   file for an empty repository). Upload the extracted files individually at
   the repository root: index.html, manifest.webmanifest, sw.js,
   icon-192.png, icon-512.png and icon-maskable.png. Do not upload the ZIP itself.
4. Commit the files to the main branch. Go to repository Settings > Pages.
5. Select Deploy from a branch, main, / (root), and Save. Once deployment
   completes, open the Pages URL shown on that screen. It will usually look
   like https://YOUR-USERNAME.github.io/fretmaster/.
6. Open the deployed URL in Safari on your iPhone. In the Share menu, choose
   Add to Home Screen; enable Open as Web App if Safari offers it, then Add.
   Menu labels can vary by iOS version. On desktop Chrome/Edge, use the browser
   install option if it is offered.
7. Open it online at least once before using it offline. Verify it by turning
   on airplane mode and reopening the installed app. The included service
   worker is designed to cache the app; offline behavior needs a real-device
   check after publishing.

HOW IT WORKS
- Standard tuning E A D G B E (high e at top), frets 1–24 (open strings are reference only).
- Adaptive practice blends locating notes and identifying highlighted notes.
- Each string/fret and recall direction has its own skill score and review date.
  Correct faster answers improve mastery more and schedule longer intervals;
  mistakes lower mastery and make the location due again. A weighted random
  scheduler favors weak, unseen, slow, and overdue skills. The two recall
  directions share priority information, but each must be demonstrated.
- Theory modes adapt separately; scale and interval questions also favor weaker
  fretboard regions. They do not count as direct proof of note recall mastery.
- Scale training selects all tones within a bounded region. Chord construction
  selects the distinct pitch classes. Interval training uses actual ascending
  pitch distances from a marked root. Ear training provides reference C.
- Speed challenge is 60 seconds. Guided progression unlocks broader scopes as
  both recall directions improve. The mastery dashboard is an estimate, not
  a validated psychometric or clinical assessment.
- Audio is synthesized, not recorded guitar samples.

PRIVACY / BACKUP
No account or paid APIs. The static app itself makes no analytics requests.
Progress uses browser localStorage; the most recent 10,000 attempts are kept,
with cumulative skill scores retained. Progress does not automatically sync
between devices or between a local file and a published URL. Export a JSON
backup in Settings and restore it on the other device. GitHub Pages public
repositories contain app source code, not your browser's practice history.
Clearing browser data may remove progress. Use backups.

TESTING STATUS
All nine practice flows, correct/incorrect scoring, 150 fretboard positions,
unambiguous octave ranges, faster vs slower recall weighting, simulated
storage/backup round trips, reference views and mobile-sized touch interaction
were checked in an automated Chromium test. No uncaught script errors observed.
The test environment blocked local navigation, so native browser persistence,
service worker installation/offline operation and physical iPhone behavior
remain to be verified on a deployed URL. This is a first release, not a claim
of production certification.

VERSION 2 UPDATE
- Before replacing V1, export a backup from Settings in the old file.
- Open V2 and restore that backup from Settings. New files may have different
  browser storage. V1 backup data is accepted; open-string progress is kept
  in the backup but excluded from active practice.
- Learn offers 37 lessons, practice tutorials, per-mode settings, and an
  accuracy heatmap with separate dark-green mastery status.
- Theory advancement is recommended, not forced. Lesson practice updates
  the relevant mode’s saved scope.
- The speed record remains comparable only for 60-second find-note drills.
