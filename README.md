# alessandromarchese.github.io

Source of my academic website: <https://alessandromarchese.github.io>

GitHub Pages builds the site with Jekyll on every push to `main`.

| File | Contents |
|---|---|
| `index.html` | Page content: research, publications, background, contact |
| `_includes/figures/` | One SVG figure per paper |
| `_layouts/default.html` | Page shell and structured data for search engines |
| `_config.yml` | Page title and description |
| `assets/site.css` | Styles, including dark mode |
| `robots.txt`, `sitemap.xml` | Search engine files |

To add a paper, copy an `<article class="paper">` block in `index.html` and add its figure to `_includes/figures/`.
