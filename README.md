# ASF Corporal Test Prep — Jojo Tuition Center

Same offline-friendly system now used in the NTHP app: Firebase cloud sync +
offline cache, added on top of your existing 957-question bank (untouched).

## What changed
- Candidate accounts now sync live to the cloud (same Jojo Tuition Center
  Firebase project as NTHP, kept in its own "asf_candidates" collection, so
  the two apps' data never mixes).
- Owner Dashboard now shows candidates registered on ANY phone, not just the
  device it's opened on.
- Small sync badge bottom-left shows Online / Syncing / Offline status.
- Added `asf-sw.js` for offline/PWA caching (same approach as NTHP).
- Your 957 questions, theme, admin login and PDF/CSV export are unchanged.

## How to publish
Upload both `index.html` and `asf-sw.js` to the root of your ASF repo (same
folder). Both files must sit side by side — the app won't find the offline
cache file if it's in a subfolder.

Reminder: candidate passwords are hashed before they're sent to the cloud,
same as NTHP — the plaintext password only ever stays on the phone that
created it.
