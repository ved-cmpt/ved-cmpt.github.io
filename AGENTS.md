# Portfolio project instructions

This is the owner's job-application portfolio. On the website itself, always use the owner's full name exactly as it appears in the `<h1>` of `index.html`.

## Product goal
A personal website, not a marketing site. Spacious and calm, never congested. A recruiter should understand each role and project in seconds. The site does not offer a résumé download: recruiters use the résumé the owner submitted with each application. What matters most is biggest. Prefer evidence, projects, and measurable outcomes over decoration. The site is ready to publish, so never leave placeholder or filler text in it, including terminal-style labels such as `$ whoami` or `//` prefixes.

## Layout
- Desktop: a simple sticky left sidebar beside one main content column, with the theme toggle fixed in the top-right corner.
- Sidebar, top to bottom: name, the tagline "AI & Software Developer", plain text nav with a sliding highlight bar, then the email and links at the bottom, semibold at about .9rem so they are easy to see. No avatar and no icons. It is 240px wide with its own background (`--sidebar-bg`): a light blue tint in light mode and a slightly different navy in dark mode.
- There is no footer and no copyright line.
- Sidebar links are the email, LinkedIn, and GitHub. Do not add a résumé link, button, or file anywhere on the site.
- Mobile (860px and below): the sidebar becomes a sticky top bar with the name, tagline, theme toggle, and Menu button. No horizontal page scrolling at any width.
- Each section starts with a short accent bar and an `h2`. Do not use section numbers anywhere (no `01`, `02`).
- The site icon is the code mark: cream `<` `>`, blue `/`, near-black background (`favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`). When an icon file changes, raise the `?v=` number on the three icon links in `<head>` so browsers drop the old one.
- Keep the spacing generous: comfortable line height, wide margins, and clear breathing room in cards. Do not tighten it to fit more in.

## Views
- Each section is its own view, and only one shows at a time. Order: Home, About, Experience, Projects, Skills, Organizations, Education, Contact.
- The URL hash selects the view, so links, reloads, and the browser's back and forward buttons must keep working. An unknown hash falls back to Home.
- `data-view` on `<html>` is set in `<head>` before the first paint and updated by `script.js`. CSS hides every other section. Without JavaScript nothing is hidden and the page scrolls as one document.
- Every view ends with a `.view-pager`: "← Previous" and "Next: [section] →". Home has only Next, and Contact has only Previous.
- A new section needs: a line in the view rules in `styles.css`, a sidebar nav link, a pager, updated pagers on its neighbours, and an entry in `DIAGRAMS`.
- A view opens at the top of the page. No scroll snapping. The only scripted scrolling is resetting to the top on a view change and the back-to-top button.
- The sliding nav bar must always match the current view.

## How each section presents information
- Home: hero and stats only. The name is the largest text on the page, directly under three separate status pills ("Open to internships", "Open to co-ops", "Open to new grad roles"), then the positioning "AI & Software Development", intro, actions, and a compact stats strip (not large metric cards). The actions are "Explore my work" (primary, to Experience) and "Get in touch" (to Contact). In the stats, 7,700+ is raw World Bank records turned into 5,350 validated observations, and 161 is labelled "economies covered".
- About: one large statement and a short paragraph, from the owner's current profile text.
- Experience, Projects, and Organizations share one component: a list of bars (`.bar-list`, `.bar-group`, `.bar-card`, `.bar-row`) that open one shared `<dialog>`. Experience and Organizations use the slimmer version (`.bar-list--compact`, `.bar-row--role`).
- Experience: a natural 1 to 2-line overview under the heading, then compact bars in groups with a small `h3`, in this order: Current research (newest start date first, then OaSIS, whose start date is unspecified and shows as "Current"), Teaching and tutoring, Independent studies, Completed research. Each appointment appears once: Decision Sciences covers teaching and research, and Organizational Purpose covers two phases. The bar's name (`h4`) is the research or work topic, because the role title repeats. The role goes on the line below (`.bar-pitch`), the dates sit on the right (`.bar-dates`), and the MacEwan logo tile is on the left. Bars are about 60 to 68px tall on desktop when nothing wraps, and the whole list takes no more than about two screens at 1536 by 730. On phones the order is name and chevron, role, dates. In each dialog: a short overview (`.detail-pitch`), role, place, and dates (`.detail-meta`), 3 to 5 highlights with key numbers in `<strong>` beside the diagram, tool tags (`.tags`), then anything else worth keeping under "More details".
- Projects: full-width bars grouped under category headings, in this order: Software Engineering (Offshoot, IknowServiceAI, ClaimWillow, Duck Duck Defer, Movie Rental Database Management System), Health, Safety & Environment (HSE) (SafeSite, SafetyPulse), Construction (SiteRoof, DocRoof), Game Development (GHOAT, Tower of Finance). Never show an empty category. Each category has a small `h3` with its project count in muted text beside it: keep the count correct. Project names are `h4`, and headings inside the details are `h5`.
- Each project bar is about 84px tall on desktop, with 16px between bars: the name with a short one-line pitch under it (muted). The full pitch is the `.detail-pitch` line at the top of the details. Then up to 3 tech tags, icon links (`.bar-link`, each with an `aria-label`) to the live demo and GitHub when the project has them, then a chevron. The tag, link, and chevron columns have fixed widths, so they line up from bar to bar. The award badge sits beside the name. At 860px and below, the name, icon links, and chevron are on the first line, with the pitch below.
- No pitch or role line is ever cut off at any width. Narrower lists show 2 tags, then none, and only then does the text wrap to a second line. If a pitch or tag gets longer, check the container query widths in `styles.css`.
- The whole bar opens the dialog through one real `<button class="bar-open">` stretched over the row and labelled "View details: [project]". The icon links sit above it. Never nest interactive elements. Everything else goes in the bar's `.bar-detail`, which `script.js` copies into the shared `<dialog>`. Hover and the active state use the accent border and soft shadow only. Below the bars, a simple "Visit my GitHub ↗" link.
- Projects show no dates at all: no month, year, or date range in a bar or its dialog. Versions stay (for example v1.1.0 or SQL Server 2022). Dates belong only in Experience, Organizations, and Education.
- Deployed projects (Offshoot, IknowServiceAI, ClaimWillow, SafeSite, SafetyPulse, SiteRoof, DocRoof) show in the dialog, in this order: role and status (`.detail-meta`); "Live demo ↗" and "GitHub ↗" buttons (`.detail-actions`) and text links to the release, evaluation, or demo video (`.detail-links`); a "Try the demo" box (`.demo-box`) with the public demo logins and password, a note that all data is synthetic and that the first load on free hosting can take up to about a minute, and, for Offshoot and IknowServiceAI, that the public demo runs mock AI; then problem, key features, results, 2–3 screenshots (`.detail-shots`), the architecture flow with its diagram, testing and quality, and the grouped tech stack (`.tech-groups`). SafeSite, SafetyPulse, SiteRoof, and DocRoof need no logins: their box says that no sign-up is needed, each visitor gets a private workspace with fictional data, and the first load can take about a minute. Their text is shorter than Offshoot's: 4 to 6 features and 3 to 5 results. GHOAT is a game: its icon link and button say "Play in browser", a "Play it" box replaces the demo box (browser link, Windows download, main controls), "What I built" replaces the results, and "Design and systems" replaces testing, with no test counts. Tower of Finance is a completed capstone: it shows role, status, problem, features, learning topics, gameplay loop, the player evaluation with its limits, the coursework paper title, and tech. The older projects (Duck Duck Defer, Movie Rental) keep role, problem, features, flow, testing, my contributions, and full tech list.
- Skills: chips in 18 groups, each a native `<details class="skill-group">` whose summary shows the group name and its skill count. The most technical groups come first, and the first four (Programming Languages, Software Development, Artificial Intelligence & Machine Learning, Databases) start open. An "Expand all" / "Collapse all" button (`#skills-toggle`, JavaScript only) sits above the list. The groups and skills come from the list the owner supplied in November 2026, plus the earlier skills kept from the project details and later additions the owner supplied. Show the official logo next to each language and tool that has one. Plain text where no official logo exists. Do not substitute a similar or generic logo.
- Organizations: MAIA Vice President, Director of Events, and Badminton volunteer, in this order. They use the same compact bars and dialog as Experience, in two groups (Leadership, Volunteering), with the organization as the name and the role below. Do not create an Accomplishments section unless the owner asks for it.
- Education: one compact block with the degree first, the dates, and "Expected Dec 2027" as a tag.
- Contact: email is the most prominent item, with the copy button beside it, then LinkedIn and GitHub.

## Site notice
- A small card (`#site-notice`, `role="status"`, `aria-label="Site notice"`) says the site may not have the latest information and points recruiters to the résumé submitted with the application. Keep that wording unless the owner changes it.
- With JavaScript it fades up 0.7 s after load at the bottom-left of the content column on desktop (clear of the sidebar, the side diagram, and back to top), and across the bottom of the screen on mobile, where back to top moves above it (`--notice-height`). It never blocks the page.
- The × button (44px, keyboard focusable) and Esc close it. Esc closes the mobile menu or the details dialog first. Once closed, it stays closed for the visit (`sessionStorage` key `site-notice-closed`). Closing it while it has focus moves focus to the current view's heading.
- Without JavaScript it shows as a plain note above the content, without the × button.

## Visual style
- Font: Lexend from Google Fonts for all headings and body text. IBM Plex Mono is allowed for small labels only. No serif fonts anywhere.
- Colours: a navy accent (`--accent`) and a small amber secondary (`--warm`) for badges, the status pills, bullets, and diagram dots.
- Text links must look like links: classic blue (`--link`), underlined, with a different hover colour (`--link-hover`), in both themes. This covers the sidebar links, Contact links, "Visit my GitHub", and the project dialog's `.detail-links` and `.demo-box` links. Buttons, icon links, and nav items are not text links.
- All colours are CSS variables at the top of `styles.css`. Never hard-code a colour in a component, or it will break a theme.
- If the main colours change, also update `THEME_COLORS` in `script.js`, the `theme-color` tags in `index.html`, `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, and `og-image.png`.
- All text must meet WCAG AA contrast in both themes: 4.5:1, or 3:1 for large text. Do not lower text contrast with `opacity`.
- Skill logos keep their official colours. In dark mode each sits on a small light tile (`--icon-plate`) so dark logos stay visible.
- MacEwan logo: `.org-logo`, a small rounded-square tile left of each MacEwan role and organization. The theme variables `--org-logo`, `--org-logo-plate`, and `--org-logo-size` choose the file: the maroon mark on white in light mode, and the white mark on maroon in dark mode. Both files in `assets/` are unmodified downloads from macewan.ca (`/framework/images/favicon.svg` and `/framework/images/apple-touch-icon.png`). Do not recolour, redraw, or edit them.
- Experience and Organizations tool tags (`.tags`) use `--tag-bg`, `--tag-text`, and `--tag-line`, and are deliberately stronger than the project tags (`.tech`).
- No bento grids, gradients, glassmorphism, 3D effects, or parallax.

## Light and dark themes
- Default to the visitor's system setting. A choice made with the toggle is saved in `localStorage` under `theme` and wins from then on. The small script in `<head>` applies it before the first paint.
- The dark variables exist twice in `styles.css` (the system media query and `[data-theme="dark"]`). Change both together.
- Dark mode is designed, not inverted: tinted near-black surfaces, lighter accent, and soft shadows. Check every new component in both themes.
- Switching uses a circular View Transition from the toggle, a simple fade where that is unsupported, and no animation for reduced motion.

## Diagrams
- Every section without bars has its own small labelled diagram, and every bar in Experience, Projects, and Organizations has its own, set with `data-diagram` and defined in `DIAGRAMS` in `script.js`. Each has data dots travelling along the lines, always including an amber one. Labels come from the owner's supplied content, kept short. Do not invent facts or architecture details.
- Captions are plain titles with no `//` prefix.
- On views with bars, the diagram follows the active bar. The active bar comes from scroll position, hover, click, or keyboard focus, and whichever happened last wins. Scrolling and hovering wait a moment for the bar to settle (`settleOnCard`), so the diagram never flickers while slim bars pass by. The active bar gets a subtle accent border and soft shadow, so it is clear which one the diagram belongs to. Do not add a coloured stripe on its edge.
- Wide screens (1240px and up): fixed on the right, in space reserved by `--diagram-space`. Narrow screens: the short `chain` version, above the section heading. Bars do not get one: on narrow screens their diagram shows in the dialog only. Never on the left. The dialog also draws the full diagram, to the right of the text on wider screens and below it on phones.
- Diagrams must never overlap text and must keep `pointer-events: none`. Everything must fit inside the 240 by 440 box.
- Keep lines subtle using `--diagram-opacity`, but keep labels readable at AA contrast.
- Switching crossfades and redraws the diagram. Animation stays in CSS, with no JavaScript animation loop. It pauses when the tab is hidden or the diagram is off screen. Under reduced motion it shows a static diagram with no transition.

## Motion
- Allowed: the quick view change, the `.reveal` fade-up, the sliding nav bar, hover transitions, the details dialog's quick fade-up, the skill group expand, the site notice's fade, the cursor ring, the theme transition, and the diagrams.
- `.reveal` may animate only `opacity` and `translate`, so it never shifts layout.
- No bouncing, typing effects, or count-ups. Numbers must be readable immediately.
- Everything must switch off under `prefers-reduced-motion: reduce`. Put CSS motion inside the `no-preference` media block, and check `reduceMotion` in `script.js`.
- The page must stay fully readable without JavaScript: hide content only under the `.js` class or `data-view`.

## Custom cursor
- A small accent dot with a soft ring that trails it. The dot must follow the mouse instantly, so keep it as a real browser cursor image (`cursorImage` in `script.js`, applied through `--cursor-default` and `--cursor-link`).
- The ring (`.cursor-ring`) is a decorative element with `pointer-events: none`, moved by `transform` in a `requestAnimationFrame` loop that stops once it has caught up. It grows over links, buttons, summaries, and labels, shrinks while the mouse is pressed, fades out over text and form fields, and hides when the mouse leaves the window, when a touch or pen is used, and while the details dialog is open (the dialog is in the browser's top layer, so only the dot shows there). Only its size, opacity, and fill animate, in CSS.
- Keep the cursor image within 32 by 32 pixels, or browsers restrict it near the window edges.
- Links, buttons, and summaries use the slightly larger dot. Over actual text the normal text cursor shows, and text fields use the native cursor.
- Colours are read from `--accent` and `--page`, so it follows the theme. Never shown for touch or reduced-motion visitors. Browsers that do not support SVG cursors show the normal cursor.

## Accessibility
- Preserve the skip link, visible keyboard focus, semantic headings, the theme toggle's label, and the Menu button's `aria-expanded` state and Escape key behaviour.
- A view change moves focus to the new view's heading. The browser tab title is always just the owner's full name, on every view. The link-preview title (`og:title`) stays "[full name] — AI & Software Development".
- The details dialog is a native `<dialog>` opened with `showModal()`, labelled by its title. Keep Tab inside it. The X button, Esc, and a click outside all close it, and focus returns to the button that opened it. The browser's back button also closes it. Dragging a text selection out of the panel must not close it. The page behind does not scroll while it is open. The overlay covers the full window width, and nothing behind it moves when it opens or closes: a new fixed element must add `--scrollbar-offset` to its `right` value, and viewport-based sizes must use `calc(N * var(--vw))` rather than `vw`.
- Skill logos are decorative (`alt=""`), because the label beside them names the skill.
- Touch targets should be at least 44px on mobile.

## Technical constraints
- Use plain HTML, CSS, and JavaScript in `index.html`, `styles.css`, and `script.js`.
- External resources are limited to Google Fonts and skill logos from `cdn.jsdelivr.net`, with the version pinned in the address and `loading="lazy"`. Do not add other dependencies, frameworks, or a build step unless explicitly requested. Local images go in `assets/`. Project screenshots go in `assets/projects/<project>/` as WebP or optimized PNG, at most about 1400px wide, with `width`, `height`, `loading="lazy"`, and descriptive alt text. Copy them only from each project repository's own generated screenshot folder (GHOAT's are real captures from its browser build), prefer the light theme, and never use an image that shows secrets, terminals, browser bookmarks, other tabs, or personal information.
- Preserve GitHub Pages compatibility, including the empty `.nojekyll` file, and keep the page fast.
- Keep visible content in `index.html` at the repository root. Do not add a résumé file to the repository: anything committed here can be opened by its URL.
- Keep the page title, meta description, Open Graph tags, and favicon links in `<head>` accurate. `og:image` and `og:url` must be absolute `https://ved-cmpt.github.io/` URLs.

## Content constraints
- The owner's supplied content, the résumé (no longer published here), and the owner's private detail notes are the sources of truth. The newest supplied content wins. Do not invent experience, achievements, metrics, project links, certifications, or skills. Use only details supplied by the owner.
- For SafeSite, SafetyPulse, SiteRoof, DocRoof, and GHOAT, the only sources are their public repositories (README, `docs/`, and release notes at `github.com/ved-cmpt/SafeSite`, `/SafetyPulse`, `/SiteRoof`, `/DocRoof`, `/GHOAT`). Test counts come from `docs/qa.md` (SafeSite, SafetyPulse), `docs/STATUS.md` (SiteRoof), and the README (DocRoof).
- For Offshoot, IknowServiceAI, and ClaimWillow, the owner's private project detail files are an allowed source alongside the owner's résumé, together with the public repositories' README, `docs/`, and release notes (`github.com/ved-cmpt/offshoot`, `/iknowserviceai`, `/ClaimWillow`). Take test counts from the final README, release notes, or latest CI run on main, and leave out any number that cannot be confirmed there.
- Those private notes must never be saved or copied into this repository.
- Tower of Finance stays as the last project. Add a play link only once a signed-out visitor can open the game and the page shows no faculty name. Unity, Jetpack Compose, React, FastAPI, PostgreSQL, Docker, and pytest come from the résumé's project lists or Tower of Finance, not its Skills section. Java, TypeScript, COBOL, Angular, Spring Boot, ASP.NET Core, SQLAlchemy, Render, Neon, Vitest, Playwright, Selenium, Cucumber, Testcontainers, GitHub Actions, and Maven come from the Offshoot, IknowServiceAI, and ClaimWillow details. GML, T-SQL, HTML5, Tailwind CSS, EF Core, SQL Server, Azure SQL Database, Pydantic, SciPy, xUnit, Docker Compose, and GameMaker were added at the owner's request. COBOL, T-SQL, GML, ASP.NET Core, EF Core, xUnit, Neon, and Testcontainers stay plain text because no official logo is available on the allowed CDN, and so do Microsoft 365 and Google Workspace.
- Every number on the site must appear in the owner's résumé, those notes, or (for the deployed projects and GHOAT) their public repositories. Stats must also match the Experience section.
- Do not add the owner's phone number to the site's HTML, CSS, or JavaScript.

## Names and privacy
- Never publish the name, initials, or contact details of a professor, supervisor, co-author, or other faculty member anywhere: visible text, alt text, metadata, comments, file names, commits, or pull requests. Do not link to a page that shows them.
- The owner's first and last name appear only on the website's own pages. Never put them in this file, the README, any other repository, or a commit or pull request.
- Never name an AI tool or its vendor as an author in a commit, pull request, branch, or file, and add no "generated with" or co-author lines.

## Accuracy rules
- Use "co-developed", "contributed", or "supported" for team work. Duck Duck Defer states the owner's role (Frontend Software Developer / Business Analyst) and lists DuckBot, backend security, Cloud Functions, notifications, and gamification as team-built system features, not as the owner's own work.
- Unpublished research: never publish findings or results of an ongoing study. No correlations, percentages, significance counts, scores, densities, home counts, site size, or conclusions, in text or in a diagram. Allowed: the size of public datasets, the number of sources reviewed, methods, and tools. The SAAF paper and the Tower of Finance player evaluation are the exceptions. Report the evaluation with its limits: five players, perceptions only, no test of financial knowledge or behaviour.
- World Bank: use "Turned 7,700+ raw World Bank records into 5,350 validated observations, in work covering 161 economies." Do not call the 161 economies a separate dataset, and do not put "over five years" or "country-year" next to these numbers.
- Product recalls: "four reusable measures" and approximately 9,700 records are confirmed. OaSIS: a public Government of Canada dataset covering 900 occupations, with methods and tools only.
- Decision Sciences: the proposal is early-stage and not approved. Use only: "Contributing to an early-stage proposal with a community partner on immersive learning and feedback for students." Never name the outside company, its products, or any headset brand on the site, in a repository file, or in a commit or pull request.
- Planned work stays in the future tense. The independent studies are planned for Winter 2027: do not claim enrolment or credits, and never call the UAV chapters or the music game paper published or accepted.
- Do not publish these until the owner confirms them: exact formulas for the four recall measures; the number or names of framework stages or criteria; the name of the Duck Duck Defer award; deployment or release status for Duck Duck Defer or Movie Rental; user counts or performance figures; named events, attendance, or partnerships for the club roles; or the names of courses tutored.
- The SAAF paper is "accepted for SeGAH 2026". Do not call it published or peer-reviewed, or link to it, until the final citation is confirmed. Do not call any manuscript published. The Tower of Finance paper is coursework.
- Do not show Google Pay as a real payment feature. Describe conceptual flows (Movie Rental) as conceptual, not as verified traces of the code. The flows for the deployed projects and GHOAT come from their repositories' architecture and design documents.
- IknowServiceAI's knowledge retrieval is PostgreSQL full-text search. Do not call it RAG or vector search.
- Offshoot, IknowServiceAI, ClaimWillow, SafeSite, SafetyPulse, SiteRoof, and DocRoof are solo projects. Use the owner's approved role wording for each, which credits AI-assisted implementation honestly. Never name the AI coding tool or its vendor.
- GHOAT: describe what the owner built from the README's "What I built" list. Never call it a solo project or say it was built from scratch. Say that 1 of 5 planned heists is playable until the repository changes.
- SafetyPulse must say that it does not assess legal compliance and that its records are fictional. SafeSite's Alberta figures are counts of accepted claims, not rates or risk levels, and stay apart from demo data. SiteRoof's ERP is a mock. DocRoof's metadata extraction is rules-based: never call it AI.
- Do not add the ridge gap waveguide explainer or VintageNote to the site.
- Label live Gemini results as small samples: Offshoot's extraction covered 2 programs and its live migration 1 module; IknowServiceAI's live sample was 10 cases. Phrase the IknowServiceAI evaluation as: "Held all 22 sensitive cases for review and produced zero invented citations on a 43-case evaluation set; a live Gemini sample also held 3 of 3."
- The demo logins and passwords for Offshoot, IknowServiceAI, and ClaimWillow are public on purpose. Never publish anything from their `.env` files (API keys, connection strings, secrets) or their local agent files and private notes. Never mention any employer, job posting, or interviewer in connection with these projects, or Offshoot's former working names.
