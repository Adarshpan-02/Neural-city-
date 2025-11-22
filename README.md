# Neural City

Live demo: https://neural-city.netlify.app

A single-page, static web experience called "Neural City" — a visual/interactive demo built with plain HTML, CSS, and JavaScript. This repository currently contains the source used to publish the live site on Netlify (index.html).

---

## Table of contents
- About
- Features
- Tech stack
- Project structure
- Run locally
- Development & maintenance
- Deployment
- Accessibility & performance
- Contributing
- License
- Author / Contact
- Acknowledgements

---

## About
Neural City is a compact static site intended to showcase visuals and interactions implemented with vanilla web technologies. The repository is lightweight and contains a single page (index.html) that includes markup, styles, and scripts.

This README documents what the project is, how to run and develop it locally, and recommended improvements for maintainability.

---

## Features
- Static single-page site with no build step
- Responsive layout for desktop and mobile
- Visual and interactive sections implemented in HTML/CSS/JavaScript
- Easy to host on Netlify, GitHub Pages, Vercel, or other static hosts

---

## Tech stack
- HTML5
- CSS3
- JavaScript (vanilla)
- Hosted on Netlify (static deployment)

---

## Project structure (current)
- index.html — Main and only page (contains markup, inline styles and scripts)
- README.md — This file

Suggested structure when the project grows:
- assets/ — images, fonts, icons
- css/ — stylesheets (e.g., css/styles.css)
- js/ — JavaScript modules (e.g., js/app.js)
- LICENSE — license file specifying reuse permissions

---

## Run locally
These steps let you preview the site locally.

Option A — Quick preview (no server)
1. Clone the repository:
   git clone https://github.com/Adarshpan-02/Neural-city-.git
2. Open `index.html` in your browser.

Option B — Serve with a simple static server (recommended)
- Python 3:
  1. cd into the project folder (where index.html is located)
  2. python -m http.server 8000
  3. Open http://localhost:8000 in your browser

- Node (live-server):
  1. npm i -g live-server
  2. cd into the project folder
  3. live-server
  4. Open the URL printed by live-server (typically http://127.0.0.1:8080)

---

## Development & maintenance
- The site is currently a single HTML file. For better maintainability and collaboration:
  - Extract inline CSS into `css/styles.css`.
  - Extract inline JavaScript into `js/app.js`.
  - Move images and fonts into an `assets/` directory and reference them from HTML/CSS.
- Use semantic HTML5 elements and ARIA attributes for better accessibility.
- Use version control (git) and small focused commits for changes.
- Add meaningful comments and split complex scripts into smaller functions.

Code snippet: move inline styles/scripts to external files
- Create `css/styles.css` and `js/app.js` and link them from `index.html`:
  <link rel="stylesheet" href="css/styles.css">
  <script src="js/app.js" defer></script>

---

## Deployment
- Netlify (current live host):
  - Connect the GitHub repo to Netlify and set the publish directory to the repo root (if index.html is at the root).
  - No build step is required for a pure static site.
  - Alternatively use Netlify Drop and drag the project folder into Netlify.

- GitHub Pages:
  - Settings → Pages → Source: main branch, root folder.

- Vercel, Surge, Amazon S3 + CloudFront or any static host all work similarly.

---

## Accessibility & performance
- Add alt attributes to all images.
- Ensure keyboard navigability for interactive elements.
- Use semantic landmarks (header, main, nav, footer) and skip links.
- Minify and compress assets (CSS/JS) when the project grows.
- Use modern image formats (WebP) and lazy-loading for large images.

---

## Contributing
Contributions are welcome. Suggested workflow:
1. Fork the repository.
2. Create a feature branch: git checkout -b feature/your-feature
3. Make changes and commit with clear messages.
4. Push to your fork and open a pull request.

Please include screenshots and steps to reproduce for UI changes. Keep PRs focused and include a short description of the change.

Suggested commit message used here: "add detail"

---

## License
No LICENSE file is included by default. The repository owner may choose a license. If you want me to add a standard license (MIT, Apache-2.0, GPL-3.0), tell me which one and I will add it.

---

## Author / Contact
Owner: @Adarshpan-02
Live site: https://neural-city.netlify.app

---

## Acknowledgements
- Built and maintained by the project owner.
- Thanks to Netlify for hosting.
