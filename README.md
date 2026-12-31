# BMSIT CP — Official Public Releases

Official signed Android APK downloads and OTA metadata for **BMSIT CP** (latest: **`v1.2.57`**).

- **Latest Download (`BMSIT-CP-v1.2.57.apk`):** https://github.com/adityasing9/BMSIT-CP-Releases/releases/download/latest/BMSIT-CP-v1.2.57.apk
- **Releases Page:** https://github.com/adityasing9/BMSIT-CP-Releases/releases/latest
- **Browser Extension (Chromium MV3):** https://github.com/adityasing9/CP-Ext-Releases/releases/latest
- **Website & Interactive Preview:** https://bmsit-cp-web.vercel.app
- **Feedback & Bug Reports:** https://bmsit-cp-web.vercel.app/feedback

## Highlights in `v1.2.57`
- **Auto-Sync CIE & Exam History CGPA:** Syncs Final CIE (`/50`) from the Home CIE chart & Subject CIE pages into **SEE Predictor & CGPA**, IA1–IA3 into **IA Marks Converter**, and Cumulative CGPA & Earned Credits when you tap **Exam History** once in Login.
- **SEE Predictor & Credit-Weighted CGPA (`v1.2.56`):** Exact minimum `SEE (/100)` marks needed per grade (`O`–`P`, `35/100` pass floor), what-if SEE input, credits per subject, Import from IA, and cumulative CGPA calculation.
- **Auto Random Theme (`v1.2.55`):** Smooth non-repeating random accent switching (`10s`–`30m`) while the app is open, pausing automatically in the background.
- **Core Suite:** 1-tap Contineo 2-step login, cookie-preserved PDF downloads, 3×2 mini-donuts, 4×2 / 1×1 Live `%` / Schedule widgets, on-device student photo ring in unlocked notifications (`VISIBILITY_PRIVATE` on lock screen), multi-account profiles, and 60–144 Hz refresh rate switcher.

> Source code is kept private to protect release signing and portal integration, and is available on request for institutional IT/faculty review. This repository hosts **only** compiled signed release APKs and `version.json`.

> **Disclaimer:** BMSIT CP is an independent student utility that stores credentials exclusively on-device using Android Keystore (`AES-256-GCM` `EncryptedSharedPreferences`). No backend server stores student credentials or personal data.
