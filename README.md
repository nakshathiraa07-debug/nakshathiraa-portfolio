# Nakshathiraa A — Portfolio

A static site: no build step, no dependencies to install.

## Run locally

From this folder, run either:

    python3 -m http.server 8000      # then open http://localhost:8000
    npx serve .                      # alternative, needs Node.js

(Opening index.html by double-click also works, but a local server is closer to production.)

## Host

Upload the whole folder (index.html, styles.css + assets/) to any static host:
Netlify (drag and drop), Vercel, GitHub Pages, Cloudflare Pages.

## Notes

- Animations use GSAP, loaded from cdnjs, and fonts load from Google Fonts, so the page needs internet access.
- Images in assets/ are generated stand-ins; replace hero.webp (2048x1152), hall.webp, aerial.webp and chip.webp with your own. The glowing seam is aligned to the hero image through the IMG constants near the top of the script in index.html.
