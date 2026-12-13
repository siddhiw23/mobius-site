# CLAUDE.md

Guidance for Claude Code (and anyone else) working on **mobiusemfund.org**, the website of The Mobius Emerging Markets Fund Foundation, Inc. [`README.md`](README.md) has the full reference: page list, common tasks, design tokens and services. This file covers the rules and the pitfalls.

## What this project is

- A static site: plain HTML, one CSS file and one small JS file. **No build step, framework or package manager.** Don't add one (no React, Tailwind, npm, bundlers or static-site generators) unless the maintainer asks for it explicitly.
- GitHub Pages serves the `main` branch from the repo root at `mobiusemfund.org`. A push to `main` goes live within about 2 minutes, so treat it as a production deploy.
- The people maintaining it are students, often not developers. Keep changes simple enough to edit by hand.

## Running and checking changes

```bash
python3 -m http.server 8000   # from the repo root, then open http://localhost:8000
```

- After any visual change, check it in a browser at **desktop width and phone width (~375px)**. The menu collapses below 760px.
- Browsers cache `style.css` hard. If a change seems missing, reload without the cache (Cmd+Shift+R) before assuming the code is wrong.
- There are no tests. For link changes, `grep` every HTML file to confirm nothing still points to an old target.

## Rules that are easy to break

1. **The header and footer are duplicated in every page.** Any change to the menu or footer must be made in all of `index.html`, `leadership.html`, `donate.html`, `contact.html`, `portfolio.html` and `404.html`. Check with `grep -n "<nav" *.html`.
2. **`404.html` uses root-absolute paths** (`/assets/...`, `/donate.html`) because GitHub Pages shows it at any URL. Every other page uses relative paths (`assets/...`, `donate.html`). Don't mix them up.
3. **Set `aria-current="page"` on the current page's menu link only**, and only on that page.
4. **Live Portfolio is hidden, not deleted.** Its links are commented out as `<!-- <a href="portfolio.html">Live Portfolio</a> -->` in each header and footer. Leave them commented out unless asked to bring the tab back. (On `portfolio.html` itself, the header link stays active because it marks the current page; only its footer link is commented out.)
5. **Keep these files and folders as they are:**
   - `CNAME`: the custom domain
   - `.nojekyll`: stops GitHub Pages from running Jekyll
   - `email-assets/`: email signatures load images from this exact path
   - the redirect pages `about.html`, `board.html` and `mark-mobius.html`, which keep old links working
6. **Contact uses no form service, on purpose.** `contact.html` builds Gmail, Outlook and `mailto:` links with a prefilled subject in a small inline script. The address lives in both the HTML and that script's `TO` variable. FormSubmit was tried and dropped because it was slow and its mail landed in spam, so don't add a form backend without asking.
7. **Every "Donate" link points to `donate.html`.** Only `donate.html` links to Zeffy, so the donation URL changes in that one file.

## Content rules

- **Not affiliated with Cornell University.** Several people involved are at Cornell, but don't imply affiliation or endorsement, don't use Cornell logos, and keep the footer disclaimer.
- **Keep the "not investment advice" disclaimer.** Label any future portfolio or performance content as educational.
- **Keep the legal details in the footer exactly as written:** legal name, 501(c)(3), EIN 42-4774734, address. Don't change them without being told.
- **Leadership cards follow one format:** a red `role-tag` (Foundation role: `Director`, `Co-Founder &amp; Director` or `Fund Manager`), then the name, then one `affil` line (a title or organization). **Never add majors, class years or degree lists**; the maintainers removed them on purpose so students and senior professionals read as equals.
- **Headshots:** `assets/img/people/firstname-lastname.jpg`, JPG, ≤1000px, in color. Convert PNG or HEIC with `sips -s format jpeg -s formatOptions 85 -Z 1000 <in> --out <out>`. Never commit HEIC.
- **The Mark Mobius portrait stays black and white** as a memorial treatment. Facts about him were checked against sources (born 1936, died April 15, 2026); don't add new biographical claims without a source.
- **Writing style:** plain, confident and short, aimed at donors and partners. No exclamation marks, no hype.

## Design

- Use the tokens in `:root` at the top of `assets/css/style.css`: `--navy #16233b`, `--red #b31b1b`, `--paper #f7f6f2`, plus `--muted` and `--rule`. Don't hard-code new colors.
- The fonts are Source Serif 4 for headings and Inter for body text, both from Google Fonts. The look is editorial: square corners, thin rules, and a small red `.eyebrow` label above section headings.
- Reuse the existing classes (`.wrap`, `.grid-2`, `.grid-3`, `.card`, `.btn`, `.btn-primary`, `.btn-light`, `.bg-white`, `.bg-navy`, `.lede`, `.muted`) before writing new CSS. Put new CSS in a commented block at the end of `style.css`.
- Only use the logo files in `assets/img/logo/`: `logo-horizontal.svg` on light backgrounds, `logo-horizontal-reverse.svg` on navy.

## Git workflow

- Commit or push only when the maintainer asks. Small fixes can go straight to `main`; for bigger changes, use a branch and a pull request.
- The `old` branch holds the pre-redesign site as a fallback. Don't delete it.
- Don't commit `.DS_Store` files (they're in `.gitignore`).
- Pushing needs the maintainer's GitHub login (a token or `gh auth login`). If a push fails on authentication, give them the command to run; don't try to work around it.

## Open items (update as they change)

- `portfolio.html` is a placeholder until investing starts in **Spring 2027**.
- The "Now underway" strip and the timeline on `index.html` name specific semesters. Update them each term.
- The contact inbox is `contact@mobiusemfund.org`.
