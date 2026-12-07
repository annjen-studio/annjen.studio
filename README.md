# annjen.studio

The annjen studio website: one static page linking the studio's projects.

- `index.html` — the whole site (styles inline).
- `fonts/` — self-hosted Cormorant Garamond and Jost (SIL Open Font License, see the `OFL-*.txt` files).

Hosted on Cloudflare Pages, which deploys every push to `main`. No build step: the output directory is the repo root.

To add a project, copy the Planner `<article class="card">` block in `index.html` and change the logo, name, description and link.
