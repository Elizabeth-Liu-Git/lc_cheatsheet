# lc_cheatsheet

Static site. **No build step** — no npm, no bundler, no compile.
Edit `index.html` directly; the `DATA` array near the top of the `<script>` holds every table, and the `PROBLEMS` object holds the per-problem detail pages.

## Run locally
Double-click `index.html`.
(Offline caching won't engage on `file://` — that needs HTTPS. Deploy for the full behaviour.)

## Deploy to GitHub Pages
```bash
git init
git add .
git commit -m "init"
gh repo create lc_cheatsheet --public --source=. --push
```
Then **Settings → Pages → Source: Deploy from a branch → main / (root)**.
Live at `https://<username>.github.io/lc_cheatsheet/` in about a minute.

Without the `gh` CLI: create the repo on github.com, then
```bash
git remote add origin https://github.com/<username>/lc_cheatsheet.git
git branch -M main
git push -u origin main
```
Repo must be **public** — GitHub Pages needs that on a free account.

## Offline
After one online visit, `sw.js` caches everything and the site works with no network.
On mobile: open the URL → **Add to Home Screen**.
Expect one extra reload after deploying before the service worker takes over.

## Files
| file | what it is |
|---|---|
| `index.html` | the whole app — every table and problem detail page |
| `sw.js` | service worker, offline caching |
| `manifest.json` | makes it installable |
| `icon.svg` | home-screen icon |

## Your data
Stored in this browser's localStorage, per device — it does not sync.
Use **export** / **import** in the sidebar to move it.
(Data saved under the old Pattern Box name is migrated automatically on first load.)
