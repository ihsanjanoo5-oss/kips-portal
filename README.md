# KIPS Digital System — Live Website (GitHub Pages)

This repository holds the **website shell** (home-screen app + icons) for the KIPS Digital System.
The real system (Code.gs, Index.html, Parent.html) runs on **Google Apps Script** and is NOT stored here.

| Address | What opens |
|---|---|
| `https://<username>.github.io/<repo>/` | Principal / Teachers portal (installable app) |
| `https://<username>.github.io/<repo>/parents/` | Parents portal (installable app) |

## Publish
1. Create a **public** repository (e.g. `kips-portal`) and upload everything in this folder (keep the folders `icons` and `parents`).
2. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
3. After a minute the site is live at the addresses above.

## Updating the system
Change `Code.gs / Index.html / Parent.html` in Apps Script, then **Deploy → Manage deployments → Edit → New version → Deploy**.
The website updates by itself. Nothing to change here.

## Only if the Apps Script link changes
Edit `config.js` and put the new `/exec` link. Nothing else.

## Security notes
* Never upload `Code.gs` to a public repo (it contains the default principal password).
* Change the principal password from the dashboard ("🔑 Principal Password") before launch.
