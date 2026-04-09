# iPhone Video to GIF

This directory is ready to deploy as a static Vercel project and can be installed on iPhone as a home-screen web app.

## Files

- `index.html`: iPhone-friendly video-to-GIF tool
- `manifest.webmanifest`: PWA manifest
- `sw.js`: offline cache for the app shell
- `icon.svg`: app icon
- `icon-maskable.svg`: maskable app icon
- `vercel.json`: static deployment settings

## Vercel Click-By-Click

1. Open Vercel and click `Add New...` -> `Project`.
2. Import your Git repository, or upload this folder if you are using manual upload.
3. When Vercel asks for the root directory, choose `iphone-gif-vercel`.
4. Framework Preset: leave it as `Other`.
5. Build Command: leave empty.
6. Output Directory: leave empty.
7. Click `Deploy`.

## Add To iPhone Home Screen

1. Open the deployed URL in Safari on your iPhone.
2. Tap the Share button.
3. Tap `Add to Home Screen`.
4. Tap `Add`.

## Notes

- The app runs fully in the browser.
- Videos are processed locally and are not uploaded to a server.
- On iPhone Safari, the export flow prefers the native share sheet for saving GIFs.
- The app shell can open from the home screen and keep basic files cached for repeat visits.
