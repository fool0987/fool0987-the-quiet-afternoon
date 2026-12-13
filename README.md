# The Quiet Afternoon

A small, browser-based WebGL experience served as a static site.

## Run locally

Open `index.html` in a modern browser, or serve the repository root with any
static HTTP server.

## Deploy to Vercel

1. Import this repository in Vercel and select the `docs/vercel-deployment`
   branch (or `main` after merging this guide).
2. Set the **Framework Preset** to **Other**.
3. Use the repository root (`.`) as the **Root Directory**.
4. Leave **Build Command** and **Install Command** empty. Set **Output
   Directory** to `.` so Vercel serves the root `index.html`.
5. Deploy. No environment variables are required.

This is a static site; it does not need a serverless function or a `vercel.json`
file. Three.js and the web fonts are loaded from external CDNs, so visitors need
an internet connection for those resources.
