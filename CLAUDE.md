# Patricia Gómez – director's website

Static website (plain HTML + Bootstrap), built on the "Archiark" template by Untree.co.
Live at www.patriciagomez.co.uk (see `CNAME`), hosted on GitHub Pages from the `main` branch
of github.com/patriciaflorrick/Directorsite-medio.

**Pushing to `main` publishes the site live.** Always preview locally and ask before pushing.

## Structure
- `index.html`, `about.html`, `productions.html`, `assisting.html`, `services.html`, `contact.html` – main pages
- One HTML page per production (e.g. `carmen.html`, `orfeo.html`, `patience.html`, `susanna.html`).
  New production pages are made by copying an existing one and swapping text/images.
- `images/<production>/` – photos for each production page
- `css/style.css` – site styles (compiled from `scss/style.scss` by Prepros; no Sass installed on this Mac,
  so small style changes can go straight into `css/style.css`, keeping `scss/` in step where practical)
- `js/` – template scripts (AOS, glightbox, tiny-slider, etc.); rarely need changes
- `commentedout.html` – parked snippets, not a live page

## Preview
`python3 -m http.server 8080` from the project root, then open http://localhost:8080
(configured in `.claude/launch.json` as "site").

## Conventions
- Keep the same header/nav/footer markup across all pages; when adding a page, add it to the nav on every page.
- Give every image a meaningful `alt` (production name + company).
- Don't commit `.DS_Store` files.

## Web-sized photos
Pages use resized copies in `images/web/full/` (max 2400px: top-of-page photos and lightbox links)
and `images/web/thumb/` (max 1200px: gallery and inline photos). Originals in `images/<production>/`
are kept untouched. When adding a photo, add both web versions (JPEG, quality ~80, EXIF orientation applied).
