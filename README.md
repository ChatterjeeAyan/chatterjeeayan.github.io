# chatterjeeayan.github.io

Personal website of Ayan Chatterjee, served by GitHub Pages at <https://chatterjeeayan.github.io>.

It is a plain static site with no build step:

| Path | Purpose |
|---|---|
| `index.html` | All page content |
| `assets/site.css` | Styles (light and dark mode) |
| `images/portrait.jpg` | Profile photo |
| `files/cv/cv.pdf` | CV linked from the site (replace this file to update it, then change the `?v=` tag on the CV links in `index.html`, `cv/` and `resume/` so browsers fetch the new copy) |
| `404.html`, `about/`, `projects/`, `publications/`, `cv/`, … | Not-found page and redirects from the old site's URLs |
| `.nojekyll` | Tells GitHub Pages to serve files as-is, without Jekyll |

To preview locally, run `python3 -m http.server` and open <http://localhost:8000>.
