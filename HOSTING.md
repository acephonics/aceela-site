# aceela.com: where it lives and how to edit it

**Live site:** https://aceela.com (www.aceela.com goes to the same page)

## Where it is hosted
- **Hosting:** GitHub Pages, free, on the GitHub account `acephonics`.
  - Repository: https://github.com/acephonics/aceela-site (public)
  - Settings: repository → Settings → Pages (custom domain `aceela.com`, Enforce HTTPS on)
- **Domain:** registered at Squarespace (renews Dec 2, 2027). In Squarespace → Domains → aceela.com → DNS → Custom records:
  - A `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - CNAME `www` → acephonics.github.io
  - The "Squarespace Domain Connect" and "Email Security" presets were left as they were.
- **HTTPS:** on (free GitHub certificate, renewed automatically; Enforce HTTPS is on). If it ever shows "not secure" after a DNS change, remove and re-add the custom domain in Settings → Pages.

## How to edit
The website is the folder `D:\Ace English\website\`:
- `index.html` holds all the text, layout and styles (a single page)
- `assets/` holds the pictures (small WebP copies made by `make_assets.py` from the project art)
- `CNAME` must stay, and must contain `aceela.com`

**Easiest:** ask Claude to "change X on the aceela.com homepage". It edits `index.html` and publishes the change.

**By yourself:**
1. Change a word directly on GitHub: open the repository → `index.html` → pencil icon → edit → "Commit changes". The site updates in about 1 minute.
2. Upload a changed file: repository → "Add file" → "Upload files".
3. From this computer, in PowerShell:

```powershell
cd "D:\Ace English\website"; git add -A; git commit -m "Update homepage"; git push
```

After new art is approved, run `python make_assets.py` to refresh the pictures, then push.

## Notes
- The contact button emails info@acephonics.com. To change the address, search `index.html` for `acephonics.com` (it appears in two places).
- No prices are shown. Add them later when pricing is decided.
- Never put private files in this folder: everything in it is public on GitHub.
