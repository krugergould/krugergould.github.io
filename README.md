# krugergould.github.io

Kruger Gould's personal site, served by GitHub Pages at https://krugergould.github.io.

## What's here

- `index.html`: the home page (based on the Aerial template by HTML5 UP, CCA 3.0).
- `projects/`: a page for each project, plus `projects/index.html`, a gallery that links to all of them.
- `projects/portfolio/`: an about page.
- `css/`, `fonts/`, `sass/`: the home page's styles and icons.

Every project page is one self-contained HTML file with inline CSS and no trackers. Some projects live in private repos, so their pages link back to the gallery instead of to GitHub.

## Run it locally

No build step. From the repo root:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 and http://localhost:8000/projects/.

## Update a project page

Each page's source is the landing page in that project's own repo. Copy the newer file over `projects/<name>/index.html`, then check its links: anything pointing at a private repo or at files outside the page should go to `/projects/` instead.
