# The Success Path Attendance System

Static GitHub Pages package for the attendance app. No build step is required; upload the files from this folder directly to the root of a repository.

## Files To Keep In The Repo Root

- `index.html`
- `Attendance_System.html`
- `manifest.webmanifest`
- `sw.js`
- `icon.svg`
- `logo.png`
- `.nojekyll`
- `.gitignore`
- `README.md`
- `Code.gs` and `GOOGLE_BACKEND_SETUP.md` if you want the Apps Script backend source and setup notes in the same repo

## Before You Upload

Review the configuration block near the top of [`Attendance_System.html`](./Attendance_System.html):

- `LIBRARY_API_URL`
- `LIBRARY_API_KEY`
- `ATTENDANCE_API_URL`
- `SELFIE_FOLDER_ID`
- `LIBRARY_GEOFENCE`

If you are creating a copy for another branch, update those values before publishing.

## Public Repo Warning

This is a static frontend app, so anything inside `Attendance_System.html` is visible in browser source after deployment. Apps Script URLs, folder IDs, and geofence coordinates are not private here. Keep server-side validation enabled and never place real secrets in this repo.

## GitHub Pages Setup

1. Create a GitHub repository.
2. Upload the files from this folder to the repository root.
3. Push to the `main` branch.
4. Open repository `Settings` > `Pages`.
5. Set `Source` to `Deploy from a branch`.
6. Select branch `main` and folder `/ (root)`.
7. Save and wait for the Pages URL to be generated.

Your site will open at:

- `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

## What Was Prepared

- `index.html` redirects straight to `Attendance_System.html`
- `Attendance_System.html` includes manifest metadata and service worker registration
- `sw.js` caches the basic app shell for repeat visits
- Google Drive image links are normalized for topbar, motivation, and question images
- `.gitignore` already ignores local clutter and the duplicate `logo.png.png` file

## Clean Package Tip

For GitHub Pages, upload only the files listed above. Do not upload `.codex-*`, `.vscode`, browser profile folders, screenshots, or `logo.png.png`; they are local check artifacts and are ignored by `.gitignore`.

## Quick Check After Upload

- Open the hosted `https://` URL, not `file://`
- Confirm the root URL loads the attendance page
- Confirm query params still work after redirect
- Test attendance submission once on mobile with location and camera permission
