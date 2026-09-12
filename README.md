# Shaun Sebi Kollannur — Portfolio Site

A single-page, dependency-free portfolio. Dark neon aesthetic, terminal hero,
scroll-driven career timeline, animated metrics, filterable skills, and a
working interactive shell.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire site — HTML, CSS and JS inlined. No build step. |
| `Shaun_Kollannur_Resume.pdf` | Served by the Download Résumé button (relative link). |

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

## Customising

Everything visual is a CSS variable at the top of `index.html`:

```css
--cy:#22d3ee;   /* cyan   — primary accent, stats, links */
--pu:#a855f7;   /* purple — section numbers, secondary glow */
--gr:#34d399;   /* green  — terminal prompt, "current role" pulse */
--am:#fbbf24;   /* amber  — dates */
```

- **Terminal commands** — the `CMDS` object near the bottom of the script.
- **Boot sequence** — the `BOOT` array.
- **Skill filters** — the `TAGS` object; each role's `data-tags` attribute
  controls which filters match it.

## Notes

- Respects `prefers-reduced-motion` — all animation is disabled for users who
  ask for it.
- Google Fonts (Space Grotesk, JetBrains Mono) load from CDN; everything else is
  self-contained.
- This site is the *expressive* version. The LaTeX PDF in the parent folder is
  the ATS-safe one — send that to job portals like Naukri.
