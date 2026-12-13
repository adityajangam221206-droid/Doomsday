# AI Practical Hub — Offline-ready PWA

A static dark-themed website with 16 AI practical experiments and copy buttons for each section and the complete experiment.

## Offline use
1. Deploy this folder to an HTTPS host such as Vercel.
2. Open the deployed website once while connected to the internet.
3. Wait a few seconds for the service worker to cache the app files.
4. On supported browsers, use **Install app** / **Add to Home Screen** if desired.
5. Turn off Wi-Fi/mobile data and reopen the app. The cached experiments should remain available.

The first visit requires internet. After the app has been cached, the main website and experiment data work offline. Copying may depend on browser permissions and may behave differently in standalone/offline mode.

## Update an existing GitHub/Vercel deployment
Replace the existing repository files with all files in this folder, including the new `manifest.webmanifest`, `service-worker.js`, and `icon.svg`. Commit the changes. Vercel should automatically deploy the update.

## Local use
You can still open `index.html` directly to read the experiments offline. Service-worker installation requires HTTPS or localhost, so installable offline caching is enabled on the deployed site.

## Vercel
Framework preset: Other. Build command: empty. Output directory: `.`.
No backend, database, or environment variables are required.

Note: experiment B6 is a simplified Blocks World teaching example. Confirm its expected state representation and action sequence with your instructor before relying on it for assessment.
