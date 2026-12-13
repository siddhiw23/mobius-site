# mobiusemfund.org

The public website of **The Mobius Emerging Markets Fund Foundation, Inc.**, a New York not-for-profit that teaches university students emerging-markets investing and gives them a real portfolio to manage.

- **Live site:** https://mobiusemfund.org
- **Hosting:** GitHub Pages, serving the `main` branch from the repo root
- **Tech:** plain HTML, CSS and a little vanilla JavaScript. There is no framework, no build step and no `npm install`: the files in this repo are exactly what the site serves.

> Taking over with Claude? Open this folder in Claude Code. It reads [`CLAUDE.md`](CLAUDE.md) automatically, which holds the project rules and known pitfalls.

---

## Contents

1. [Quick start](#quick-start)
2. [How the site is organized](#how-the-site-is-organized)
3. [Publishing changes](#publishing-changes)
4. [Common tasks](#common-tasks)
5. [Design system](#design-system)
6. [Content guidelines](#content-guidelines)
7. [Outside services and accounts](#outside-services-and-accounts)
8. [Handover checklist](#handover-checklist)

---

## Quick start

```bash
git clone https://github.com/siddhiw23/mobius-site.git
cd mobius-site
python3 -m http.server 8000
```

Open http://localhost:8000. Edit any file, save, and refresh the browser.

If a change doesn't show up, your browser is serving a cached copy. Do a hard refresh: **Cmd+Shift+R** on Mac, **Ctrl+Shift+R** on Windows.

---

## How the site is organized

```
.
├── index.html          Landing page (About)
├── leadership.html     Board of Directors and Fund Managers
├── donate.html         Donation page; buttons go to Zeffy
├── contact.html        Contact page; opens a prefilled email
├── portfolio.html      "Live Portfolio" placeholder (hidden from the menus, see below)
├── 404.html            "Page not found" page (GitHub Pages uses it automatically)
├── about.html          Redirect → index.html          (old URL, keep it)
├── board.html          Redirect → leadership.html     (old URL, keep it)
├── mark-mobius.html    Redirect → index.html#namesake (old URL, keep it)
├── CNAME               Custom domain for GitHub Pages: do not edit
├── .nojekyll           Tells GitHub Pages not to run Jekyll: do not delete
├── CLAUDE.md           Instructions for Claude Code (also useful for humans)
├── assets/
│   ├── css/style.css   All styles for every page
│   ├── js/main.js      Mobile menu toggle and footer year
│   └── img/
│       ├── logo/       Official logo files (SVG and PNG)
│       ├── people/     Headshots, one per person, named firstname-lastname.jpg
│       └── mark-mobius.jpg
└── email-assets/       Images used by the team's email signatures: do not move or rename
```

### Pages and what's on them

| Page | Sections |
| --- | --- |
| `index.html` | Hero and motto, "Now underway" status strip, mission and purposes, program timeline, how the Foundation is organized, Mark Mobius "Our namesake" section |
| `leadership.html` | Board of Directors cards, Fund Managers cards |
| `donate.html` | Hero with the Zeffy button, "Where your gift goes" cards, tax-deductible note with a second Zeffy button |
| `contact.html` | Topic picker, Gmail, Outlook and Mail app buttons that open a prefilled email, copy-email button |
| `portfolio.html` | "Coming Soon in Spring 2027" placeholder |

### The header and footer are copied into every page

There's no templating, so the top menu and footer are pasted into each HTML file. **When you change the menu or footer, change it in every page:**

`index.html`, `leadership.html`, `donate.html`, `contact.html`, `portfolio.html`, `404.html`

`404.html` uses links that start with `/` (for example `/assets/css/style.css`), because it can be shown at any URL. Keep that `/` when editing it.

The current menu is **About · Leadership · Donate · Contact**. The footer also carries the legal name, 501(c)(3) status and EIN, mailing address, a disclaimer that the Foundation isn't affiliated with Cornell, and a "not investment advice" note.

---

## Publishing changes

GitHub Pages republishes the site every time `main` changes, usually within 1–2 minutes.

**Small edits** (a typo, a new photo):

```bash
git add -A
git commit -m "Describe the change"
git push origin main
```

**Bigger changes** (a new page, a redesign): work on a branch and open a pull request so someone else can review before it goes live.

```bash
git switch -c my-change
# ...edit, check locally...
git add -A && git commit -m "Describe the change"
git push -u origin my-change
# then open a pull request on GitHub into main
```

**Rolling back:** the `old` branch holds the site as it was before the November 2026 redesign. Any earlier version is also recoverable with `git revert` or from GitHub's history.

**Pushing from a new computer:** GitHub needs a personal access token or the GitHub CLI. To use the CLI: `brew install gh`, then `gh auth login`.

---

## Common tasks

### Add, change or remove a person on the Leadership page

Each person is one `<article class="person">` block in `leadership.html`:

```html
<article class="person">
  <div class="photo"><span class="initials">JN</span><img src="assets/img/people/john-ninia.jpg" alt="John Ninia" onerror="this.remove()"></div>
  <span class="role-tag">Director</span>
  <h3>John Ninia</h3>
  <a class="linkedin" href="https://www.linkedin.com/in/john-ninia/" ...>…LinkedIn icon…</a>
  <p class="affil">Partner, Mobius Investments</p>
</article>
```

- **`role-tag`** is their role **at the Foundation**: `Director`, `Co-Founder & Director` (written `Co-Founder &amp; Director` in the HTML), or `Fund Manager`.
- **`affil`** is one line: a title and organization, or just the organization. See [Content guidelines](#content-guidelines).
- **`initials`** show if the photo is missing.
- To add someone, copy a whole block, then change the name, initials, photo path, LinkedIn URL, role and affiliation.

### Add or replace a headshot

1. Save the image as `assets/img/people/firstname-lastname.jpg`, lowercase with hyphens.
2. Use JPG, at most about 1000px on the longest side and under 300 KB. Square or portrait both work: the card crops to 4:5 and centers the image.
3. To convert a PNG or iPhone HEIC on a Mac:
   ```bash
   sips -s format jpeg -s formatOptions 85 -Z 1000 input.heic --out assets/img/people/firstname-lastname.jpg
   ```
   Don't commit HEIC files: browsers other than Safari can't show them.

### Change the donation link

Both Zeffy buttons are in `donate.html`; search for `zeffy.com`. Every other "Donate" link on the site points to `donate.html`, so that's the only file to change.

### Change the contact email

Search all files for `contact@mobiusemfund.org`. It appears in every footer, in `contact.html` (in the buttons **and** in the `TO` variable of the script at the bottom), and in the email signatures.

### Turn the Live Portfolio tab back on

Its links are commented out, not deleted. In each page listed under [the header and footer](#the-header-and-footer-are-copied-into-every-page), find:

```html
<!-- <a href="portfolio.html">Live Portfolio</a> -->
```

Remove the `<!--` and `-->` (once in the header, once in the footer; `portfolio.html` itself only needs the footer one), then update the content of `portfolio.html`.

### Update the program status

The "Now underway" strip and the timeline on `index.html` mention specific terms ("Fall 2026", "Spring 2027"). Update them each semester; search `index.html` for `Now underway` and `tl-item`.

### Add a new page

1. Copy the most similar existing page (`donate.html` is a good simple template).
2. Change `<title>`, `<meta name="description">`, and the content inside `<main>`.
3. Move `aria-current="page"` in the header menu to the new page's link.
4. Add the link to the header and footer **on every page**.
5. Reuse the existing classes in `style.css` before writing new ones.

---

## Design system

All styles are in `assets/css/style.css`. Colors and fonts are defined once at the top under `:root`.

| Token | Value | Use |
| --- | --- | --- |
| `--navy` | `#16233b` | Primary text, headings, dark sections, buttons |
| `--red` | `#b31b1b` | Accents: small labels, rules, hover states. Use sparingly. |
| `--paper` | `#f7f6f2` | Default page background |
| `--white` | `#ffffff` | Alternating sections, cards |
| `--muted` | `#5b6477` | Secondary text |
| `--rule` | `#d6d3c8` | Thin borders and dividers |

- **Type:** headings use **Source Serif 4** to match the logo; body text uses **Inter**. Both load from Google Fonts.
- **Look:** classic editorial, like an annual report. Off-white paper, serif headlines, thin rules, a small red "eyebrow" label above section titles, square corners (no rounded buttons).
- **Photos:** headshots are in color. The Mark Mobius portrait is deliberately black and white as a memorial touch.
- **Logos:** use files from `assets/img/logo/` only. `logo-horizontal.svg` goes on light backgrounds and `logo-horizontal-reverse.svg` on navy. Don't recolor or stretch them.
- **Layout helpers:** `.wrap` (centered page width), `.grid-2`, `.grid-3`, `.card`, `.btn`, `.btn-primary`, `.btn-light`, `.eyebrow`, `.lede`, `.muted`; sections alternate with `.bg-white` and `.bg-navy`.
- **Mobile:** the menu collapses below 760px wide. Check every change at phone width (about 375px) as well as desktop.

---

## Content guidelines

- **Cornell:** the Foundation works with people at Cornell but **is not affiliated with Cornell University**. Don't use Cornell logos or imply endorsement, and keep the disclaimer in every footer.
- **Not investment advice:** keep the footer disclaimer. When portfolio content goes live, label holdings and performance as educational.
- **Leadership cards:** keep them consistent. Each one is a Foundation role plus a single affiliation line, which is a title or an organization. **No majors, class years or degree lists.** This keeps students and senior professionals on equal footing.
- **Tone:** confident, plain and brief, and written for donors and partners. Avoid jargon and exclamation marks.
- **Facts about Dr. Mark Mobius** (born 1936, died April 15, 2026) were checked against Cornell's tribute and news obituaries. Recheck before adding new claims.

---

## Outside services and accounts

| Service | What it does | Where it's used |
| --- | --- | --- |
| **GitHub Pages** | Hosts the site from `main` | Repo **Settings → Pages** |
| **Domain `mobiusemfund.org`** | Points to GitHub Pages | `CNAME` file and the DNS settings at the domain registrar |
| **Zeffy** | Takes donations at no cost to the Foundation | `donate.html` |
| **Email `contact@mobiusemfund.org`** | Receives all contact messages | Footer, `contact.html`, email signatures |
| **Google Fonts** | Serves Source Serif 4 and Inter | `<head>` of every page |

The Contact page doesn't use a form service. Its buttons open a new message in the visitor's Gmail, Outlook or mail app, so messages arrive straight from the sender's own email.

---

## Handover checklist

When someone new takes over the site, make sure they have:

- [ ] **Write access** to this GitHub repo (repo **Settings → Collaborators**)
- [ ] **Access to the domain registrar** account for `mobiusemfund.org` (needed only to change DNS)
- [ ] **Access to the Zeffy account** (needed to change the donation form)
- [ ] **Access to the `contact@mobiusemfund.org` inbox**
- [ ] A local copy that runs: `python3 -m http.server 8000`
- [ ] Read this README and [`CLAUDE.md`](CLAUDE.md)
