# mein-deutsch-tutor-site
Mein Deutsch Tutor (A1–A2) by MiRo Digital Tools is a beginner-friendly German learning companion for A1–A2 learners.
Developer: MiRo Digital Tools
Redesign date: 2026-05-31

ABOUT
-----
Polished, app-style static website for Mein Deutsch Tutor (A1-A2). Mobile-first,
dark/neon/glass theme matching the app icon (neon magenta -> cyan accent on deep
navy), with subtle German black/red/gold touches. System fonts only - NO Google
Fonts, NO CDNs, NO external libraries, NO tracking, minimal/no JavaScript. All
paths are relative, so it works as-is on GitHub Pages. Play Store-safe wording.

FILE LIST
---------
index.html ............... Landing page (hero, trust badges, features, screenshot gallery)
privacy.html ............. Privacy Policy, local Device ID, GDPR, children's privacy, future Pro/RevenueCat notes
userguide.html ........... User Guide (with screenshots beside each section)
support.html ............. Support / troubleshooting (use as app support URL)
delete-data.html ......... Local data deletion + future RevenueCat entitlement deletion request instructions
README_GitHubPages.txt ... This file
assets/
  styles.css ............. Shared stylesheet for all pages
  app-icon.png ........... App icon (256x256)
  apple-touch-icon.png ... iOS icon (180x180)
  favicon.png ............ Browser tab icon (48x48)
  screenshots/ ........... 8 app screenshots used across the site

UPLOAD INSTRUCTIONS (GitHub Pages)
----------------------------------
1. Create a PUBLIC GitHub repository named: mein-deutsch-tutor-site
2. Upload ALL files AND the assets/ folder (keep the folder structure intact)
   to the repository root.
3. GitHub -> Settings -> Pages.
4. Source: "Deploy from a branch".
5. Branch: main, Folder: / (root). Save.
6. Wait 1-3 minutes for it to publish.

PUBLIC URLS AFTER PUBLISHING
----------------------------
https://markeumir.github.io/mein-deutsch-tutor-site/index.html
https://markeumir.github.io/mein-deutsch-tutor-site/privacy.html
https://markeumir.github.io/mein-deutsch-tutor-site/userguide.html
https://markeumir.github.io/mein-deutsch-tutor-site/support.html
https://markeumir.github.io/mein-deutsch-tutor-site/delete-data.html

GOOGLE PLAY USAGE
-----------------
- Privacy Policy URL  -> privacy.html
- App support URL     -> support.html (or userguide.html)
- Add a Play Store link to index.html only after the app is live on Google Play.

PLACEHOLDERS TO UPDATE BEFORE/ AFTER PUBLISHING
-----------------------------------------------
- markeumir in the URLs above (your notes only).
- Support email: currently set to mygmail@markeumir.xyz (change if needed in
  privacy.html and support.html).
- App icon / screenshots: already included; replace the files in assets/ to update.
- Future Play Store link: add to index.html once the app is live.

CONTENT SAFETY
--------------
- Main public pages are Play Store-safe and separate from any external-support-only material.
- The site does not claim active accounts, cloud sync, paid upgrades, billing, or store availability.
- Privacy and delete-data pages now include conservative future Pro / Google Play Billing / RevenueCat entitlement wording.
- External-support local Device ID wording is included for future/manual Pro activation support.
- App is described as in testing / preparing for release. Review privacy.html if
  paid, account, or cloud features ship later.


v6 update:
- Updated userguide.html screenshot previews so guide images stay as small in-row thumbnails.
- Added click/tap-to-enlarge screenshot viewer with no external libraries.



v7 update:
- Added `privacy-playstore.html` as the recommended Google Play Store privacy policy page.
- Use this URL for Google Play privacy policy:
  `https://markeumir.github.io/mein-deutsch-tutor-site/privacy-playstore.html`
- Keep `privacy.html` for broader public website/external-version reference only if needed.
- `privacy-playstore.html` intentionally avoids external-support/manual unlock/local Device ID wording.


v8 update:
- Rebuilt `privacy-playstore.html` using the same layout/formatting style as the existing site pages.
- Removed the standalone mismatched layout from v7.
- Kept the Play Store-safe scope for the dedicated Google Play privacy page.
