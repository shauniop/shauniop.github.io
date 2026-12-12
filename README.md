# Shaun Sebi Kollannur — Portfolio Site

A static portfolio with an interactive desktop computer and filterable experience.

The content lives in `index.html`. Edit `style.css` for layout and `desktop.webp` for the hero artwork. Geist is bundled under the SIL Open Font License in `OFL.txt`.

## Deploy to GitHub Pages

```bash
# 1. Create the repo (username.github.io gives you the clean root URL)
cd site
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/shauniop/shauniop.github.io.git
git push -u origin main
```

Then: **repo → Settings → Pages → Source: `main` / root → Save.**

Live in ~60 seconds at `https://shauniop.github.io`.

> Using a project repo (e.g. `github.com/shauniop/portfolio`) instead? It works
> unchanged — the PDF link is relative — and lands at
> `https://shauniop.github.io/portfolio`.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly via `file://` also works; a server is only needed
so the PDF download behaves exactly as it will in production.

## Updating the résumé PDF

Recompile the LaTeX in the parent folder, then copy it in — the filename must
stay the same or the download button breaks:

```bash
cp ../ShaunResumeSep26.pdf Shaun_Kollannur_Resume.pdf
```
