# byvfx.github.io

Source for [byvfx.github.io](https://byvfx.github.io), Brandon Young's portfolio of software and engineering work.

VFX work is on [byvfx.com](https://byvfx.com).

## Pages

- `/` is the homepage: project gallery, research, field notes, VFX tools, and smaller projects.
- `/notes/blood-panel/` is Field Note 001 about Blood and Houdini.
- `/clippa/` is the Clippa case study.

The site is static HTML for GitHub Pages (`.nojekyll`). IBM Plex is loaded from the local files in `fonts/`.

## Rebuild

From the repo root:

```bash
python3 tools/build_home.py
python3 tools/build_case.py
```

`tools/build_home.py` writes `index.html` from `tools/home.template.html`. Edit the homepage in the template. Its visuals live in images/portfolio/.

`tools/build_case.py` points `clippa/index.html` at the local fonts, `site.css`, and `clippa/restyle.css`. It replaces the old top nav with the shared nav, the Work / Clippa breadcrumb (GitHub and Docs links kept), and the prev/next links. It does not change the case-study text or markup. Running it again on an already restyled page leaves that page as it is.
