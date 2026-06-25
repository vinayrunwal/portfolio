# Vinay Runwal — Portfolio

A single-page, static portfolio site (HTML/CSS/JS, with Three.js loaded
from CDN for the hero animation). No build step and no backend are
required to run this site — it is 100% static.

## Deploying to Vercel

### Option A — Vercel dashboard (no CLI)
1. Go to https://vercel.com/new
2. Import this folder as a new project (drag-and-drop, or connect a Git repo
   containing just these files).
3. Framework Preset: **Other** (Vercel will auto-detect a static site since
   there's no `package.json`/build step).
4. Click **Deploy**. That's it — no environment variables needed.

### Option B — Vercel CLI
```bash
npm i -g vercel
cd this-folder
vercel        # preview deploy
vercel --prod # production deploy
```

## Files
- `index.html` — the entire site (markup, styles, and script are all inline).
- `vercel.json` — static hosting config (clean URLs + basic security headers).

## Notes
- The contact form is currently front-end only: submitting it shows a success
  message but does not send anywhere. If you want real form submissions,
  the easiest options on Vercel are a hosted form service (e.g. Formspree)
  or a small Vercel Serverless Function — ask if you'd like this wired up.
- This package intentionally excludes the Express/MongoDB backend and Docker
  setup from the original project, since the live site never calls that API
  — it isn't needed for Vercel and would otherwise require a separate Node
  hosting target plus a MongoDB instance.
