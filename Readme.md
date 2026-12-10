# Sathvik Maddukuri – Portfolio Website

A responsive, single-page personal portfolio for **Sathvik Maddukuri**, a third-year engineering student in Chennai who is building a foundation in **DevOps, cloud computing and software development**. The whole site lives in one `index.html` file: no build step, no dependencies, no installation.

**Live site:** `https://<your-username>.github.io/<repo-name>/` *(update after deploying)*

---

## Features

- **Skills as a CI/CD pipeline** – an interactive Code → Build → Test → Deploy → Operate pipeline. Click a stage (or use the left/right arrow keys) to see the skills behind it, colour-coded as *working knowledge* or *learning now*.
- **Responsive layout** – adapts from phones to desktops using CSS Grid and Flexbox.
- **Light / dark theme** – follows the system preference, with a manual toggle button in the header.
- **Accessible by design** – semantic HTML, ARIA roles for the pipeline tabs, keyboard navigation, visible focus outlines and `prefers-reduced-motion` support.
- **Print-friendly** – navigation and buttons are hidden when the page is printed.
- **Safe-area aware** – works edge to edge on notched phones.

## Sections

| Section | What it shows |
| --- | --- |
| Hero | Introduction, "open to internships" status, quick facts, call-to-action buttons |
| Skills | Interactive delivery-pipeline skill map |
| Project | Personal Portfolio Website (HTML, CSS, JavaScript) |
| Certificates | Cloud Computing, Security & Blockchain – Electronics & ICT Academy, IIT Roorkee |
| What I'm looking for | Role sought, what I bring, what I want to learn |
| Learning roadmap | Path from programming foundations to an internship |
| About | Education, languages and strengths |
| Contact | Email, phone, LinkedIn and GitHub |

## Tech stack

- **HTML5** – semantic structure
- **CSS3** – custom properties (design tokens), Grid, Flexbox, media queries
- **Vanilla JavaScript** – pipeline tabs and theme toggle (no frameworks or libraries)
- **Google Fonts** – Bricolage Grotesque and Instrument Sans (with system-font fallbacks, so the site still works offline)

## Project structure

```
.
├── index.html   # the entire site: markup, styles and scripts
└── README.md    # this file
```

## Run locally

No installation is needed. Either:

1. Double-click `index.html` to open it in any modern browser, **or**
2. Serve it with a local server:

   ```bash
   # Python 3
   python -m http.server 8000
   ```

   Then visit <http://localhost:8000>.

## Deploy for free with GitHub Pages

1. Create a new repository on GitHub, for example `portfolio`.
2. Upload `index.html` and `README.md`.
3. Go to **Settings → Pages**.
4. Under *Build and deployment*, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then click **Save**.
5. After a minute your site is live at `https://<your-username>.github.io/portfolio/`.

## Customising the content

- **Text and links** – edit the HTML inside `<main>` in `index.html`.
- **Skills pipeline** – edit the `S` array at the bottom of the file. Each stage has a name (`n`), tagline (`t`), status (`s`: `"done"` or `"run"`), heading (`h`), description (`d`) and skill chips (`c`).
- **Colours** – change the CSS variables in the `:root` block at the top of the `<style>` section (light and dark values are defined separately).
- **Contact details** – update the `mailto:`, `tel:` and profile links in the hero, contact section and footer.

## Contact

- **Email:** sathvikmaddukur1319@gmail.com
- **LinkedIn:** [Sathvik Maddukuri](https://www.linkedin.com/in/maddukuri-sai-sathvik-52aa05404)
- **GitHub:** [sathvikmaddukuri1319-svg](https://github.com/sathvikmaddukuri1319-svg)

---

© 2026 Sathvik Maddukuri. Chennai, India.
