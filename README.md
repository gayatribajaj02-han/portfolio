# Gayatri Bajaj — Portfolio

A single-file, dark-themed developer portfolio built with vanilla HTML, CSS, and JavaScript — featuring an animated neural-network canvas background, a typewriter hero effect, and scroll-triggered reveal animations.

**Live demo:** (https://gayatribajaj02-han.github.io/portfolio/)

---

## ✨ Features

- **Interactive neural-network background** — a canvas animation of connected, drifting nodes that respond to mouse movement (built with `requestAnimationFrame`, no external libraries)
- **Typewriter hero effect** — cycles through role titles (`IT Student`, `Full-Stack Developer`, `AI Enthusiast`, `Hackathon Builder`)
- **Scroll progress bar** — fixed top indicator tracking scroll depth
- **Scroll-reveal animations** — sections and skill bars fade/slide into view via `IntersectionObserver`
- **Animated skill bars** — fill to their target percentage when scrolled into view
- **Fully responsive** — collapsible hamburger nav and single-column layout below 768px
- **Zero dependencies** — no frameworks, no build step, just static files

## 📐 Sections

| # | Section | Contents |
|---|---------|----------|
| — | Hero | Name, animated role, achievement highlight, CTA buttons, social links |
| 01 | About | Bio + stat cards (CGPA, hackathons, internship days, projects shipped) |
| 02 | Skills | Programming Languages, AI/ML & Data, Frameworks & Libraries, Tools & Databases (animated progress bars) |
| 03 | Projects | ReUse BMC, Emergency Alert Platform |
| 04 | Experience | Web Development Internship — Innovations Hub |
| 05 | Certifications | Internship, Syrus Hackathon, Genesis Hackathon |
| 06 | Achievements | GDG participation, hackathon record, academic excellence, AI integration experience |
| 07 | Contact | Email, LinkedIn, GitHub |

## 🛠️ Tech Stack

- **Structure:** semantic HTML5
- **Styling:** vanilla CSS3 (custom properties, CSS Grid/Flexbox, gradients, `backdrop-filter`)
- **Interactivity:** vanilla JavaScript (Canvas API, Intersection Observer API)
- **Fonts:** [Space Mono](https://fonts.google.com/specimen/Space+Mono) & [Outfit](https://fonts.google.com/specimen/Outfit) via Google Fonts

No build tools, package managers, or frameworks are required.

## 🚀 Getting Started

Since this is a single static HTML file, there's nothing to install or build.

```bash
# Clone the repo
git clone https://github.com/gayatribajaj02-han/GITS.git
cd GITS

# Open directly in a browser
open gayatri_bajaj_portfolio.html   # macOS
# or just double-click the file
```

For a smoother local dev experience (e.g. live reload), you can optionally serve it:

```bash
npx serve .
# or
python -m http.server 8000
```

## 🌐 Deployment

Being a single static file, it deploys anywhere for free:

- **GitHub Pages:** push to a repo, enable Pages on the `main` branch
- **Netlify / Vercel:** drag-and-drop the file or connect the repo
- **Any static host:** upload `gayatri_bajaj_portfolio.html` as `index.html`

## 📁 Project Structure

```
.
└── gayatri_bajaj_portfolio.html   # everything — markup, styles, and scripts in one file
```

## ✏️ Customization

All content lives in one file, so updates are straightforward:

- **Colors/theme:** edit the CSS custom properties in `:root` (`--bg`, `--blue`, `--purple`, `--cyan`, etc.)
- **Typewriter roles:** edit the `roles` array in the script section
- **Skill percentages:** update the `data-pct` attribute on each `.skill-fill` element
- **Projects/Experience/Certifications:** edit the corresponding `<section>` markup directly

## 📬 Contact

- **Email:** gayatribajaj02@gmail.com
- **LinkedIn:** [gayatri-bajaj](https://www.linkedin.com/in/gayatri-bajaj-ba8b77246/)
- **GitHub:** [@gayatribajaj02-han](https://github.com/gayatribajaj02-han/GITS)

## 📄 License

This project is personal portfolio content. Feel free to use the code structure/animations as a reference for your own portfolio, but please don't reuse the personal content, copy, or branding as-is.

---

Designed & built by **Gayatri Bajaj** — IT Student | Full-Stack Developer | AI Enthusiast
