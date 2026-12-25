# Nisikanta Sahoo — Portfolio

A single-page personal portfolio website for **Nisikanta Sahoo**, Python Developer.

Built as one self-contained `index.html` file — all HTML, CSS and JavaScript are inline, with no build step, framework or external dependency. The profile photo (`nisi_profile_pic.jpg`) sits next to it and is loaded with a relative path.

## Live site

Once GitHub Pages is enabled for this repository, the site is served from the repository root (`index.html`) at:

```
https://<your-github-username>.github.io/<repository-name>/
```

## Sections

- Home (hero with photo, role and social links)
- About
- Experience
- Projects
- Skills
- Education (including certifications)
- Contact

The sticky navigation jumps to each section, highlights the active section while scrolling, and collapses into a hamburger menu on small screens.

## Features

- Responsive layout for desktop and mobile
- Scroll-spy navigation and scroll-reveal animations (respects `prefers-reduced-motion`)
- Clickable GitHub and LinkedIn profile links (open in a new tab)
- Contact by email opens the visitor's mail client with `nisikanta4593@gmail.com` pre-filled as the recipient
- Working phone link (`tel:`) and printable-style resume content in `R1A.pdf`

## Project structure

```
.
├── index.html          # The entire site (HTML + CSS + JS inline)
├── nisi_profile_pic.jpg # Profile photo used in the hero
├── R1A.pdf             # Resume (source content, optional to keep)
├── README.md
└── .gitignore
```

## Run locally

No installation needed. Just open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch** and select branch `main`, folder `/ (root)`.
4. Save and wait a minute — the site goes live at the URL above.
5. Recommended: add the live link to the **Website** field of this repository's About section.

## Editing content

Everything lives in `index.html`:

- Text content is in the `<section>` blocks (search for `id="home"`, `id="about"`, `id="experience"`, etc.).
- Colors are CSS variables at the top of the `<style>` block (`--navy`, `--accent`, …).
- To change the social links, search for `linkedin.com/in/nisikanta-sahoo-271231107` and `github.com/nisikanta9`.

## Contact

- Email: [nisikanta4593@gmail.com](mailto:nisikanta4593@gmail.com)
- LinkedIn: [nisikanta-sahoo-271231107](https://www.linkedin.com/in/nisikanta-sahoo-271231107)
- GitHub: [nisikanta9](https://www.github.com/nisikanta9)
