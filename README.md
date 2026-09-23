# Mobius Emerging Markets Fund Foundation website

A static site (plain HTML/CSS/JS, no build step) ready for GitHub Pages.

```
index.html        Home / landing page
about.html        Mission, program, and tribute to Dr. Mark Mobius
board.html        Board of directors and advisors (placeholders)
404.html          Not-found page
assets/styles.css All styling (colors and fonts are at the top)
assets/main.js    Mobile menu + footer year
assets/favicon.svg
.nojekyll         Tells GitHub Pages to serve files as-is
```

## Before you publish

1. Replace `hello@example.org` in `index.html` (two places) with your real email.
2. Fill in the board in `board.html` (instructions are in a comment at the top of that section).
   For photos, create `assets/people/`, add square JPGs, and swap the initials for an `<img>`.
3. Search for `TODO` in the HTML files for the remaining spots to fill in.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (for example `mobius-foundation`). Make it public.
2. Upload everything in this folder to the repository root, either by dragging the files into
   "Add file > Upload files" on GitHub, or from a terminal:

   ```bash
   cd mobius-site
   git init
   git add .
   git commit -m "Launch site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/mobius-foundation.git
   git push -u origin main
   ```
3. In the repository, go to **Settings > Pages**. Under "Build and deployment", choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at
   `https://YOUR-USERNAME.github.io/mobius-foundation/`.

## Custom domain (optional)

Buy a domain, then in **Settings > Pages > Custom domain** enter it (e.g. `mobiusemfoundation.org`).
GitHub will show the DNS records to add at your registrar. Tick **Enforce HTTPS** once it's available.

## Preview locally

```bash
cd mobius-site
python3 -m http.server 8000
# open http://localhost:8000
```
