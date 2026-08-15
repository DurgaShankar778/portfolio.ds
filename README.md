# Vaddi Durga Shankar — Personal Portfolio

A modern, single-page developer portfolio with a dark/glassmorphism UI, built with plain HTML, CSS, and vanilla JavaScript. No frameworks, no build step — just open the file in a browser.

**Live site:** [add your link here once deployed]

## About

This is the personal portfolio of **Vaddi Durga Shankar**, a 3rd-year B.Tech student specializing in AI & ML at Vignan. The site introduces who I am, what I'm learning, and the projects I've built.

## Features

- 🌑 Dark/glassmorphism UI with a light-mode toggle
- ✨ Animated hero — gradient name text, a rotating role line ("Software Developer" → "AI/ML Engineer" → "Problem Solver" → "B.Tech Student"), all centered on the page
- 👤 Circular profile photo frame with a spinning gradient ring and floating tech chips (Python / ML / JS / AI)
- 📌 Sticky glass navigation with active-section highlighting as you scroll
- 🛠️ Interactive skill cards with animated progress bars that fill in on scroll
- 📂 Project cards with tags, GitHub, and Live Demo buttons, with hover lift/glow effects
- 🎓 Connected-node education timeline
- 🌐 GitHub, LinkedIn, and Email buttons (hero + Contact section)
- 📄 Resume button in the nav
- ⬆️ Scroll-to-top button that appears after scrolling
- 🎞️ Smooth scroll-reveal animations on every section
- 📱 Fully responsive — tested down to mobile
- Respects `prefers-reduced-motion` for accessibility

## Tech stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox, backdrop-filter for glass effects)
- Vanilla JavaScript (no dependencies) — theme toggle, rotating role text, scroll-reveal via `IntersectionObserver`, animated skill bars, active-nav highlighting, scroll-to-top
- Google Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) (headings), [Inter](https://fonts.google.com/specimen/Inter) (body), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (labels/code accents)

## Project structure

```
.
├── index.html    # entire site — markup, styles, and script in one file
└── README.md     # this file
```

## Running locally

No installation required.

1. Download or clone this repository.
2. Open `index.html` directly in any web browser.

That's it — there's no build step, package manager, or server needed.

## Deployment

The site is a single static HTML file, so it can be hosted anywhere that serves static files.

**GitHub Pages (recommended)**
1. Push this repository to GitHub.
2. Go to the repo's **Settings → Pages**.
3. Under **Branch**, select `main` and folder `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

**Netlify Drop (fastest, no account needed)**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag `index.html` onto the page.
3. Get an instant live link.

## Customization

All editable content is marked with `<!-- EDIT: ... -->` comments directly in `index.html`. Look for these to update:

- Profile photo (currently a placeholder circle with initials "DS" — swap in an `<img>` tag, instructions are in the comment at the top of the file)
- Resume link (nav button + Contact button)
- Skill percentages (`data-pct` attribute on each `.skill-bar-fill`)
- Projects (title, description, tags, GitHub link, live demo link)
- Education timeline entries
- Contact email, GitHub, and LinkedIn links

Colors, fonts, and spacing are controlled by CSS custom properties at the top of the `<style>` block in `index.html`, under `:root` (and the `[data-theme="dark"]` / `[data-theme="light"]` blocks for theme-specific values).

## Known limitation

The dark/light theme toggle currently resets to dark on page reload — it doesn't persist your choice. To make it remember the last-selected theme across visits once you're hosting the site for real, add a few lines using `localStorage` in the theme-toggle script at the bottom of `index.html`.

## To-do

- [ ] Add real profile photo
- [ ] Add resume PDF and link it
- [ ] Add a live demo link for the Smart Railway Gate project
- [ ] Fill in the second, placeholder project card (or remove it)
- [ ] Confirm B.Tech end year (currently 2025–2028, which is 3 years — B.Tech is usually 4)

## Contact

- Email: shankardurga778@email.com
- LinkedIn: [vaddi-durga-shankar](https://www.linkedin.com/in/vaddi-durga-shankar-b24068338)
- GitHub: [DurgaShankar778](https://github.com/DurgaShankar778)

## License

Feel free to fork and adapt this for your own portfolio.
