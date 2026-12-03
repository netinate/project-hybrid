# HYBRID — training companion

1. Unzip the downloaded package. Create a new public repository on GitHub (e.g. hybrid-training). Upload the **contents** of this folder to the repository root, not the folder itself. Commit the files.
2. Repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. Open the published URL shown in Pages after deployment succeeds.
3. iPhone: open the URL in Safari → Share → Add to Home Screen → enable Open as Web App if offered → Add. Launch once online. Offline availability depends on the browser cache; tutorials require internet.
4. In Settings, keep recovery mode enabled until your feet have healed. Set the optional Week 1 date and whether you own the reflex bar.
5. Export a backup periodically. Local progress is not synced between devices and may be lost when website data is cleared. The app does not send logs anywhere. Do not upload backups to the public repository.

The app is plain HTML/CSS/JS with no build step or dependencies. index.html contains the program data, UI and logging logic; manifest.webmanifest and sw.js enable home-screen and offline use. When updating offline files, increment the CACHE version in sw.js. Timer runs in-page; iOS may suspend it in the background. No medical clearance is implied by the recovery checkbox.
