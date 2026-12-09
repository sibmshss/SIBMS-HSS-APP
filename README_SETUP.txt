SIBMS HSS - FREE ANDROID + IPHONE INSTALLABLE WEB APP

WHAT THIS PACKAGE DOES
- Adds the chosen 100 YEARS / 1915-2015 SIBMS HSS emblem as the app icon.
- Sets the installed app name to SIBMS HSS.
- Creates an installable PWA shell for Android and iPhone.
- Opens the existing Google Apps Script system inside the app shell.
- Does NOT replace or edit the existing Google Sheets database, Code.gs, or Index.html.

IMPORTANT
The original Apps Script doGet() already uses XFrameOptionsMode.ALLOWALL, which allows the app to be displayed inside this shell. Keep the Apps Script deployment URL unchanged. Staff leave data remains in the existing Google Sheets / Apps Script system. Internet is required to use the management system.

FREE HOSTING USING GITHUB PAGES
1. On a computer, sign in to GitHub or create a free account at https://github.com/ .
2. Create a NEW PUBLIC repository named exactly: sibms-hss-app
3. Extract this ZIP file.
4. Upload ALL files and folders inside the SIBMS_HSS_PWA folder to the repository root. The root must contain index.html, manifest.webmanifest, sw.js, and the icons folder.
5. In the repository, open Settings -> Pages.
6. Under Build and deployment, choose Deploy from a branch.
7. Select branch main and folder /(root), then Save.
8. Wait for GitHub Pages to publish. The app address will be:
   https://YOUR-GITHUB-USERNAME.github.io/sibms-hss-app/
   Replace YOUR-GITHUB-USERNAME with the GitHub username. Do not share the placeholder URL.
9. Open the published HTTPS address on a phone and confirm the SIBMS HSS screen loads and login works.

ANDROID INSTALL
1. Open the published GitHub Pages address in Chrome.
2. Tap the three-dot menu.
3. Choose Install app (or Add to Home screen if Install app is not offered).
4. Confirm the name SIBMS HSS and the anniversary emblem, then install/add.

IPHONE INSTALL
1. Open the published HTTPS address in Safari (not an in-app browser).
2. Tap Share -> Add to Home Screen.
3. Keep the name SIBMS HSS.
4. Check the icon preview, then tap Add.

TEST BEFORE SHARING WITH ALL STAFF
- Test on one Android and one iPhone first.
- Sign in using a test staff account.
- Check dashboard, leave application, approval, calendar, circulars, and logout.
- Then share the published GitHub Pages URL with the 40+ staff.

NOTES / LIMITATIONS
- This is an installable web app (PWA), not a Play Store APK or Apple App Store IPA.
- GitHub Pages hosting is free for a public repository. The wrapper source and public icon files are visible, so do not place passwords, staff records, spreadsheet IDs, or secret tokens in this repository.
- The Google Apps Script system still needs internet and its own Google account quotas/permissions.
- If the app page is blank inside the frame, do not change database settings. Send a screenshot; the iframe/embed behavior will need troubleshooting.
- Updating the Apps Script app later: keep its deployment URL the same when possible. Updating the PWA shell only requires uploading changed files to GitHub.
