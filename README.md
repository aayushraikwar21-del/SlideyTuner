# SlideTune — deploying to Render

This is a static, single-page app (no build step, no server code), so it deploys
to Render as a **Static Site**.

## Option A — GitHub + Render dashboard (recommended, ~3 minutes)

1. Create a new GitHub repo and push these two files to it (`index.html` and
   `render.yaml`):
   ```bash
   cd trombone-tuner-site
   git init
   git add .
   git commit -m "Trombone tuner"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. Go to [dashboard.render.com](https://dashboard.render.com) → **New** →
   **Static Site**.
3. Connect your GitHub account if you haven't, then select the repo.
4. Render will detect `render.yaml` automatically and pre-fill:
   - **Build Command:** (empty)
   - **Publish Directory:** `.`
5. Click **Deploy Static Site**. It'll be live at
   `https://slidetune-trombone-tuner.onrender.com` (or similar) within a minute.

Every future `git push` to `main` auto-redeploys.

## Option B — No GitHub, drag-and-drop

Render's static sites require a Git repo (GitHub, GitLab, or Bitbucket) — there's
no plain file-upload option. If you don't want to use GitHub, the fastest
alternatives for a single HTML file like this are Netlify Drop or Cloudflare
Pages' direct-upload flow, both of which accept a dragged-in folder with no repo.
Let me know if you'd like that instead.

## Why the `microphone` permissions header

The tuner needs mic access to listen to your playing. The `render.yaml` sets a
`Permissions-Policy` header explicitly allowing `microphone=(self)` so the
browser doesn't block it once served over Render's HTTPS domain (mic access
requires a secure context, which Render provides by default).

## Files in this package
- `index.html` — the whole app (HTML/CSS/JS, no dependencies except Google Fonts
  loaded from CDN)
- `render.yaml` — Render Blueprint config so the dashboard auto-fills the static
  site settings
