# Five Generations Family Tree Maker (PWA)

A self-contained, installable web app for building a five-generation
family tree — with photographs or names only — and exporting it as a
print-ready PDF. No backend, no build step, no dependencies to install.
Everything runs in the browser, and it works offline once installed.

## What's in this folder

```
index.html          the app itself
manifest.json        PWA metadata (name, icons, colors, display mode)
service-worker.js    caches the app so it works offline
icons/                app icons in every size iOS/Android/desktop expect
```

## Publish it on GitHub Pages

1. **Create a new repository** on GitHub (public or private both work;
   Pages on a private repo needs GitHub Pro/Team/Enterprise).
2. **Upload these files** to the repository, keeping the folder
   structure exactly as-is (the `icons/` folder must stay alongside
   `index.html`). Easiest way:
   - On the repo page, click **Add file → Upload files**, drag in
     everything from this folder (including the `icons` folder), and
     commit.
   - Or, from a terminal:
     ```
     git init
     git add .
     git commit -m "Family tree PWA"
     git branch -M main
     git remote add origin https://github.com/<your-username>/<repo-name>.git
     git push -u origin main
     ```
3. **Turn on Pages**: repo → **Settings → Pages** → under "Build and
   deployment", set **Source** to "Deploy from a branch", **Branch**
   to `main` and folder to `/ (root)` → **Save**.
4. GitHub gives you a URL a minute or two later, usually:
   `https://<your-username>.github.io/<repo-name>/`
   Open it — that's the live app.

## Installing it as an app

Once it's live on Pages (Pages is served over HTTPS, which installable
PWAs require):

- **Chrome/Edge (desktop)**: an install icon appears in the address
  bar, or use the **Install App** button that shows up in the app
  itself.
- **Android (Chrome)**: menu → "Add to Home screen" / "Install app".
- **iPhone/iPad (Safari)**: Share button → "Add to Home Screen"
  (Safari doesn't fire the install-button prompt the app shows, so
  this manual step is the one that works on iOS).

Installed, it opens in its own window/icon with no browser chrome, and
keeps working without a connection — the PDF export runs entirely
on-device too, so nothing about a family's names or photos is ever
sent anywhere.

## If you publish it at a sub-path

This project uses **relative paths everywhere** (`./manifest.json`,
`./service-worker.js`, relative icon paths), specifically so it works
correctly at a GitHub *project* Pages URL like
`https://username.github.io/repo-name/` — no edits needed. If you ever
move it to a custom domain or a different path, you still don't need
to change anything, since nothing is hardcoded to a specific host.

## Updating the app later

Browsers cache service workers aggressively. If you edit `index.html`
and push changes, bump the version string at the top of
`service-worker.js` (`family-tree-v1` → `family-tree-v2`) so returning
visitors actually get the update instead of a stale cached copy.

## Notes

- Google Fonts and the two small PDF-export libraries (html2canvas,
  jsPDF) load from public CDNs on first visit, then get cached by the
  service worker for offline use afterward. The very first load
  needs an internet connection; every load after that doesn't.
- There's no server and no database — all tree data lives in the
  browser tab's memory while you're editing, so keep the tab open
  until you've exported your PDF (or add browser bookmarking of the
  page as a reminder to finish in one sitting — there's no
  auto-save).
