# Tran B Team website

Static lab website for Thoa Tran, PhD (Indiana University School of Medicine), served by GitHub Pages from the repository root.

Live at https://thoatran-iu.github.io

There is no build step: every page is plain HTML that shares one stylesheet. Edit a file, commit, and push; GitHub Pages republishes within a minute or two.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Homepage: hero/intro, research themes, latest news, contact and location |
| `publications.html` | Publications grouped by year, with "Read paper", "Free full text" and PubMed links |
| `team.html` | Profile card for Thoa Tran, lab members by group, alumni, "Join us" |
| `news.html` | News feed, newest first |
| `assets/style.css` | All styling (colors, fonts, layout, dark mode) |
| `assets/favicon.svg` | Browser-tab icon |
| `.nojekyll` | Tells GitHub Pages to serve files as-is. Keep it. |

## Finding what to edit

- Look for `<!-- EDIT: ... -->` comments in the HTML. Each one sits just above a block you are likely to change.
- Text still to be replaced is marked `[Placeholder]` and wrapped in `class="ph"`, which shows it with a pale highlight and a dashed underline. When you replace the text, delete the `ph` class too.
- Links that still point to `#` are placeholders (mostly email addresses). Replace `href="#"` with the real target, for example `href="mailto:name@iu.edu"`.
- "Tran B Team" is a working name. To rename the lab, search all four HTML files for `Tran B Team` and replace it.

## Header and footer (all pages)

The header (logo + navigation) and footer are copied into each of the four HTML files. If you change one (for example, adding a nav link or an email address), make the same change in all four. The only difference between pages is which nav link has `aria-current="page"`, which highlights the current page.

## Page by page

**Homepage (`index.html`).** Edit the mission sentence under the "Tran B Team" heading, the three research-theme cards, and the contact block (email, ZIP, directions). The "Latest news" block is a copy of the three newest items from `news.html`; update it whenever you add news. The network illustration in the hero is decorative and can be swapped for a lab photo (see the comment above it).

**Publications (`publications.html`).** A comment above the list explains how to add a paper: copy one `<li class="pub">...</li>` block, paste it at the top of the right year (newest first), and edit it. Wrap lab members' names in `<strong>`. The optional tag line (Preprint, Review, Case report) can be deleted for ordinary articles. To add a PDF button, put the file in `assets/pdf/` and add `<a href="assets/pdf/file-name.pdf">PDF</a>` next to the other links. Label links "Read paper" (journal), "Read preprint" (preprint server), "Free full text" (PubMed Central) and "PubMed"; whenever a preprint is available online, always link to it. For a new year, copy a whole `<section class="pub-year">` block, change its `id`, and add the year to the "Jump to year" links at the top.

**Team (`team.html`).** Each person is one `<article class="card member">` block; copy it to add someone, delete it to remove someone. To use a real photo, add the image to `assets/img/` and replace the `<svg class="avatar" ...>` with `<img class="avatar" src="assets/img/name.jpg" alt="Photo of Name">` (square images work best). Move people who leave into the Alumni list. Edit openings in the "Join us" box at the bottom.

**News (`news.html`).** Copy one `<li class="news-item">...</li>` block and paste it at the top of the list. Update both the visible date and the `datetime="YYYY-MM-DD"` attribute. Tags are free text; `tag tag-paper` gives the accent style used for papers. When a new year starts, add a new `<h2 class="news-year">` heading and `<ol class="news-list">` above the old one.

## Colors and fonts

All colors are defined once at the top of `assets/style.css` (light mode) and again under `prefers-color-scheme: dark` (dark mode). The blue accent is `--accent: #1a4f8b`. Fonts (Inter and Source Serif 4) load from Google Fonts; if they fail to load, the site falls back to system fonts.

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```
