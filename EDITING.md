# Editing this portfolio

The site uses only three code files:

- `index.html` — all visible text and sections
- `styles.css` — layout, spacing, colour, and typography
- `script.js` — section views, theme toggle, mobile menu, sliding navigation bar, fade-up, site notice, section diagrams, details dialog, skills expand-all, and copy email button

Local images are in `assets/`. The site deliberately has no résumé download, so do not add a résumé file: anything in the repository can be opened by its URL. Fonts load from Google Fonts through a link in the `<head>` of `index.html`.

## Which copy should you edit?

After publishing, use **one local Git repository as your working copy**:

1. Clone `ved-cmpt.github.io` to your computer.
2. Open that cloned folder in your code editor.
3. Make changes locally.
4. Preview `index.html`.
5. Commit and push.
6. GitHub Pages publishes the pushed version.

The GitHub repository is the saved history and deployment source. Your local cloned folder is where you normally work. Use GitHub's browser editor only for a tiny emergency text correction. Avoid editing both copies at the same time.

## Change existing information

Open `index.html` and search for the exact sentence or heading. Edit the text between the HTML tags and save.

```html
<h3>Old project title</h3>
```

becomes:

```html
<h3>New project title</h3>
```

## Add another experience

Find `<!-- EXPERIENCE -->`. Each position is a card that opens the same dialog as Projects. Copy one complete `<article class="bar-card job-card reveal"> ... </article>` block and paste it in the right group. In the card, fill in the role (`job-role`), dates (`job-dates`), employer (`job-org`), research area or project (`job-project`), a one-line summary, two short highlights with numbers in `<strong>`, and up to 4 tags. Keep the summary and each highlight to about 60 characters. Update the button's `aria-label` ("View details: [role], [project]"). Everything in `<div class="bar-detail">` shows in the dialog: a short overview, the role, place, and dates, 3 to 5 highlights, tool tags, and any extra details. Use the same dates in both places. Delete the `<span class="org-logo">` if the role is not at MacEwan. Give the card a new `data-diagram` name and add a matching entry to `DIAGRAMS` in `script.js`.

## Add another project

Find `<!-- PROJECTS`. Projects are slim bars grouped by category, and each category is a `<section class="bar-group">`. Copy one complete `<article class="bar-card reveal"> ... </article>` block, paste it in the right category, and replace the content. Then update the number in that category's `<p class="bar-count">`.

Keep the bar short: the name in the `<h4>`, a one-line pitch of about 55 characters, and up to 3 tech tags. The full pitch goes in `<p class="detail-pitch">` at the top of the details. Update the button's `aria-label` ("View details: [project]"). Add `<p class="award-badge">Award-winning</p>` after the `<h4>` only if it applies. Do not add dates to a project. Everything in `<div class="bar-detail">` shows in the dialog when the bar is clicked, with `<h5>` headings, and the dialog draws the diagram in the empty `diagram--modal` box. Give the bar a new `data-diagram` name and add a matching entry to `DIAGRAMS` in `script.js`.

If the project has a live demo and a public repository, copy the whole Offshoot bar instead. It has the two icon links in `bar-links`, and its details include the "Live demo ↗" and "GitHub ↗" buttons, a "Try the demo" box for public demo logins, screenshots, and a grouped tech stack. Put the screenshots in `assets/projects/<project>/` as WebP, at most about 1400 pixels wide, and give each one alt text and its `width` and `height`.

To add a category, copy a whole `bar-group` section, and give its `<h3>` a new `id` that matches the section's `aria-labelledby`.

## Add another organization

Find `<!-- ORGANIZATIONS -->`. Organizations uses slim bars. Copy one complete `<article class="bar-card reveal"> ... </article>` block and paste it in the right group. The `<h4>` is the organization, `bar-pitch` is the role, and `bar-dates` holds the dates. The details, `aria-label`, and diagram work the same way as for an experience.

## Add or move a skill

Find `<!-- SKILLS -->`. Each group is a `<details class="skill-group">`. Add a chip as an `<li>` inside its `<ul class="chips">`, and update the number in `<span class="skill-count">`. Add `open` to a group's `<details>` to make it start expanded (the first four do). The "Expand all" button works with any number of groups.

## Add a skill logo

Copy an `<img class="chip-icon" ...>` from another chip and change the logo in its address. Most logos come from Devicon, and Simple Icons has a few it lacks. Keep the version number in the address. If no official logo exists, leave the chip as plain text.

## Change the "site may be outdated" notice

Find `<aside class="site-notice"` near the top of `index.html` and edit the text in `<p class="notice-text">`. To remove the notice, delete the whole `<aside>` and the notice block in `script.js` (it starts with the comment about "This site may be outdated"). Once a visitor closes it, it stays closed for that browser tab (sessionStorage key `site-notice-closed`).

## Change the status line

Find `<p class="home-status">` near the top of the Home section and edit the text.

## Change a proof point

Find `<ul class="proof"`. Each item has a figure in `<strong>` and a short label. The numbers must match the Projects and Experience sections, so update them (and the intro) when a project goes live or a research role starts or ends. `data-branch` is `software` or `research` and decides which side of the route map lights up.

## Change "Start with these"

Find `<ul class="start-list">`. Each row has a project name and one sentence. The button's `data-project` is the project's `data-diagram` name, and it decides which dialog opens. Update its `aria-label` too.

## Change the MacEwan logo

The files are `assets/macewan-mark.svg` (light mode) and `assets/macewan-mark-white.png` (dark mode), both unmodified downloads from macewan.ca. `--org-logo` at the top of `styles.css` chooses which one shows. Replace a file with a newer official one, and do not edit the artwork.

## Add a completely new section

Each section is its own view, so a new one takes five steps.

1. Copy this before the Contact section. Set the "Previous" link to the section before it, and the "Next" link to Contact.

```html
<section class="section" id="certifications" aria-labelledby="certifications-title">
  <div class="column">
    <header class="section-head reveal">
      <h2 id="certifications-title">Certifications</h2>
    </header>
    <p class="lead reveal">Add your certification information here.</p>
    <nav class="view-pager" aria-label="Previous and next section">
      <a class="pager-link pager-prev" href="#education" aria-label="Previous: Education">← Previous</a>
      <a class="pager-link pager-next" href="#contact">Next: Contact →</a>
    </nav>
  </div>
</section>
```

2. Update the pagers on its neighbours: the "Next" link in Education and the "Previous" link in Contact.

3. Add its link inside `<nav class="site-nav">`:

```html
<a href="#certifications">certifications</a>
```

4. In `styles.css`, find the list of `html[data-view]` rules and add a line:

```css
html[data-view]:not([data-view="certifications"]) #certifications,
```

5. In `script.js`, add an entry for it to `DIAGRAMS`, or the page will show an error when that section opens.

## Animations

Add the `reveal` class to any element that should fade up when its view opens or as it scrolls into view. All animations turn off automatically for visitors who ask for reduced motion. The cursor is a static image set by `--cursor-default` and `--cursor-link` in `styles.css`.

## Change the link preview

The title and description shown on LinkedIn are the `og:` tags in the `<head>` of `index.html`. The preview image is `og-image.png` (1200 by 630 pixels). LinkedIn caches previews, so after changing them use its Post Inspector to refresh.

## Change the colours

The colours are variables at the top of `styles.css`. There are three blocks: the light theme, then two identical dark blocks (one follows the system setting, one follows the toggle). When you change a dark colour, change it in both dark blocks. Check any new colour in both themes. Text links use `--link` and `--link-hover`. The sidebar uses `--sidebar-bg`, `--sidebar-line`, and `--nav-active`. If you change the main colour, also update `THEME_COLORS` in `script.js`, the `theme-color` tags in `index.html`, `favicon.svg`, the favicon PNGs, and `og-image.png`.

## Change the fonts

Update the Google Fonts link in the `<head>` of `index.html`, then edit `--sans` and `--mono` in `styles.css`.

## Change a diagram

Find `DIAGRAMS` in `script.js`. Sections are listed by their `id`, and cards by their `data-diagram` name. Most diagrams are a simple list of `steps`, each `[label, note]`. Use `|` in a note for a second line. Those always get a travelling amber dot. A custom diagram lists `nodes` (`[x, y, type, label, note]`) and `edges` (`[from, to]`) instead, in a 240 by 440 box. Add a number of seconds to an edge, such as `[0, 2, 7]`, to send a data dot along it, and `"warm"` after the seconds to make that dot amber. Add `"loop"` as the fifth value to curve an edge back to an earlier step, and give those nodes an x of at least 50 so the curve stays in the box. Labels must fit inside the box. `chain` is the short version shown on narrow screens. Bars do not need one. Use only facts from your résumé and your own project notes.

## Preview and publish

Preview by opening `index.html`, by running `python -m http.server 8000` in this folder and opening `http://localhost:8000`, or with a live preview extension in your code editor.

Publish from a terminal:

```bash
git add .
git commit -m "Update portfolio"
git push
```
