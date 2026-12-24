# mikedotai.github.io

Source for https://mikedotai.github.io/, the Mike.ai links page.

Plain HTML and CSS, no build step. `.nojekyll` turns off GitHub's Jekyll build, so every file here is served exactly as it is (and is public).

| File | What it is |
|---|---|
| `index.html` | The whole page: links to X, YouTube and GitHub |
| `style.css` | Colors (CSS variables at the top), layout, responsive rules |
| `favicon.svg` | Browser tab icon (ember dot) |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll |

## Preview locally

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Then open http://127.0.0.1:4173. Opening `index.html` straight from disk won't load the styles, because the page links `/style.css` from the site root.

## Fonts

Archivo (one variable file covers weights 400 and 500) is self-hosted in `fonts/`, with its SIL Open Font License text next to it. Fragment Mono is still in the folder but the page no longer uses it. Keep those `.txt` files when you move or copy the fonts.

- The `@font-face` rules are at the top of `style.css`. The `archivo-latin` file is preloaded in the `<head>` of `index.html`; if you rename a font file, change both places.
- `Archivo Fallback` is Arial resized to Archivo's measurements, so the page doesn't jump when the web font loads. If you swap Archivo for another font, delete that fallback block or re-measure it.
- Only weights 400 and 500 exist. Don't use `font-weight: 600` or `700` (or `<strong>` expecting bold): the page turns off faux bold, so heavier weights won't show.

## Publish

Commit and push to `main`. GitHub Pages rebuilds in about a minute.

Browsers cache `style.css` for up to 10 minutes. Whenever you change it, bump the version in `index.html` (`/style.css?v=9` → `?v=10`) so visitors get the new file with the new HTML instead of a mismatched page.

Design tooling files (`PRODUCT.md`, `DESIGN.md`, `.impeccable/`) stay local: they are listed in `.gitignore`, because anything committed to this repo is published with the website.
