# mobiusemfund.org

Website for The Mobius Emerging Markets Fund Foundation. It is plain HTML and CSS with no build step, served by GitHub Pages.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Landing page: mission, program timeline, structure, contact |
| `mark-mobius.html` | Remembrance of Dr. Mark Mobius |
| `leadership.html` | Board of Directors and Fund Managers |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Add a headshot

Save the photo in `assets/img/people/` with the matching filename:

- `john-ninia.jpg`
- `lourdes-casanova.jpg`
- `dimitrios-nerantzinis.jpg`
- `alexander-chan.jpg`
- `siddhi-wakdikar.jpg`
- `josh-feinberg.jpg`
- `mohammed-almunifi.jpg`

Portrait 4:5, at least 800×1000px. Photos show in black and white and turn to color on hover. Until a file exists, the card shows initials.

## Deploy (GitHub Pages)

1. Commit everything in this folder to the repo root and push to `main`.
2. In the repo, open **Settings → Pages**. Set **Source** to *Deploy from a branch*, then pick `main` and `/ (root)`.
3. `CNAME` already contains `mobiusemfund.org`. Under **Custom domain**, confirm it and tick **Enforce HTTPS**.

`email-assets/` is used by the email signatures, so keep it at that path.

## Brand

- Navy `#16233b`, red `#b31b1b`, paper `#f7f6f2`
- Headings: Source Serif 4. Body: Inter (both from Google Fonts).
- Logo files are in `assets/img/logo/`. `logo-horizontal-reverse.svg` is the white version for dark backgrounds.
