# For Angelique

A small, single-page editorial built for someone's 18th birthday — *eighteen, and onward.*

It's a static site: one HTML file, no build step, no framework. Open it, push it, host it. Motion is the whole point — a counting loader that reveals into the hero, an introduction where the photos live *inside* the sentences, a draggable 3D photo carousel, an encouragement note that lives on a rearrangeable "creative clutter" desk, and a handwritten note to close.

---

## Sections

| # | Section | What it does |
|---|---------|--------------|
| 00 | **Loader → Hero** | Her photo masks in from the bottom as the loader fills (gray and slightly small), then snaps to full colour and size while four more photos peek out into a fan. The photos float, parallax apart on scroll, and any one can be tapped to spin into focus. |
| 01 | **Introduction** | A word-by-word reveal with small framed photos and doodle icons set *inline within the text*. |
| 02 | **Gallery** | Seven white-framed photos on an infinite 3D ring — drag to spin, tap a photo to make it twirl. |
| 03 | **A little encouragement** | A rotating note of encouragement on a "creative clutter" desk; three buttons rearrange the desk (scatter / tidy / journal) with GSAP Flip. The note can be saved as a 1080×1080 keepsake image. |
| 04 | **A note from Kuya** | A handwritten message over a softly blurred portrait. |
| — | **Closing** | A last line and sign-off. |

---

## Tech

- **Vanilla** HTML / CSS / JS — no bundler, no framework.
- **[GSAP](https://gsap.com/)** with **ScrollTrigger**, **CustomEase**, and **Flip** (via cdnjs).
- **[Lenis](https://github.com/darkroomengineering/lenis)** for smooth scrolling.
- **[Three.js](https://threejs.org/)** for the ambient bokeh field.
- Fonts: Instrument Serif, Cormorant Garamond, Caveat, Work Sans (Google Fonts).

Everything degrades gracefully: if a CDN is blocked the loader still lifts, the carousel falls back to a plain swipeable row, and all copy stays visible. The keepsake image is drawn directly onto a `<canvas>` (no `html2canvas`), so the **Save** button works even when the file is opened straight from disk (`file://`).

---

## Motion system

All animation uses a fixed set of easing tokens — no `power`, `expo`, `back`, etc. anywhere.

```css
--ease-signature: cubic-bezier(0.22, 1, 0.36, 1); /* reveals, entrances */
--ease-smooth:    cubic-bezier(0.4, 0.0, 0.2, 1);  /* small UI moves */
--ease-none:      none;                             /* instant / scrubbed */
--ease-loop:      linear;                           /* infinite loops only */
```

In GSAP these are registered once via CustomEase and referenced by key. Animation is limited to `transform` and `opacity` where possible, and the whole thing respects `prefers-reduced-motion` (the loader is skipped, ambient motion stops, the carousel only moves on touch).

---

## Project structure

```
.
├── index.html              ← the site (rename for-angelique.html to this)
└── public/
    ├── angelique/          ← her photos
    │   ├── ANJ-1.avif
    │   ├── ANJ-2.avif
    │   ├── ANJ-3.avif
    │   ├── ANJ-COLLAGE-1.avif
    │   ├── ANJ-COLLAGE-2.avif
    │   ├── ANJ-COLLAGE-3.avif
    │   └── REACTION-TO-PICS.avif
    └── clutter/            ← the desk objects
        ├── music.avif
        ├── cd.avif
        ├── dialog.avif
        ├── folder.avif
        ├── macmini.avif
        ├── paper.avif
        ├── passport.avif
        ├── portrait.avif
        ├── appicon.avif
        ├── lighter.avif
        └── cursor.avif
```

Image paths in the HTML are relative (`public/angelique/...`), so they resolve the same whether you double-click the file locally or serve it from a host.

---

## Run locally

Double-click `index.html` — it runs as-is.

For the cleanest experience (no `file://` quirks), serve it instead:

```bash
# Python
python -m http.server 8000

# or Node
npx serve .
```

Then open `http://localhost:8000`.

---

## Deploy to Cloudflare Pages

1. Push this repo to GitHub.
2. In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git** and pick the repo.
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (the repo root)
4. Deploy. Cloudflare serves the static files directly; `index.html` and `public/` go up as-is.

> If your entry file isn't named `index.html`, rename it — Pages serves `index.html` as the root document.

---

## Credits

- "Creative Clutter" desk and the counter/reveal loader are adapted from **[Codegrid](https://www.youtube.com/@Codegrid)** tutorials. The original ES-module setup was rewired to the global GSAP build, and their easings were remapped to this project's motion tokens.
- GSAP, Lenis, Three.js, and Google Fonts as linked above.

Made with care. Happy 18th, Angelique.