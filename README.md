# mikedotai.github.io

Source for https://mikedotai.github.io/, the Mike.ai studio page.

Plain HTML and CSS, no build step. `.nojekyll` turns off GitHub's Jekyll build, so every file here is served exactly as it is (and is public).

| File | What it is |
|---|---|
| `index.html` | All page content: header, hero with the index, the three bands (Channels, VersaTale, Commissions), closing call to action, footer |
| `style.css` | Colors (CSS variables at the top), layout, responsive rules |
| `favicon.svg` | Browser tab icon (ember dot) |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll |

## Preview locally

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Then open http://127.0.0.1:4173. Opening `index.html` straight from disk won't load the styles, because the page links `/style.css` from the site root.

## Page structure

Every block in `index.html` starts with a comment.

1. **Announcement** (`<!-- ANNOUNCEMENT -->`): the pill above the headline. It currently points down to VersaTale.
2. **Index** (`<!-- INDEX -->`): three rows in the hero, one per band. Each row has a number, name, category, status and a link to its band's `id`.
3. **Bands** (`<!-- 01 CHANNELS -->`, `<!-- 02 VERSATALE -->`, `<!-- 03 COMMISSIONS -->`): one full-width section per index row. Each band's heading carries the same number as its index row.

When you change a band's name or status, change its index row too.

Backgrounds and sides alternate: `band--tile` gives the lighter background, `band--flip` puts the text on the right. Keep them alternating if you add or remove a band.

## Statuses

A status is a dot plus a word.

- **Live** (ember, filled dot): `<span class="status status--live"><span class="dot" aria-hidden="true"></span>Live</span>`. In the index, also add `index__row--live` to the row's `<a>`.
- **Not out yet** (grey, hollow dot): `<span class="status"><span class="dot" aria-hidden="true"></span>In progress</span>`

## When VersaTale launches

In the VersaTale band:

- Replace the `Status` row's status with the Live version above, and change `Launch` from `Not announced` to the date or `Out now`.
- Add a `Website` row to the `specs` list: `<div><dt>Website</dt><dd><a href="https://example.com" target="_blank" rel="noopener">example.com</a></dd></div>`
- Replace the `Get VersaTale news on X` button with a real link, for example `<a class="btn btn--fill" href="https://example.com" target="_blank" rel="noopener">Open VersaTale</a>`.
- Remove the blinking caret (`<span class="caret" ...>`) from the line inside the dashed frame (`wip__line`).
- Remove the dashed frame, which means "not out yet": change `<div class="band__media wip">` to `<div class="band__media">`. The spec list then stands on its own with its normal top and bottom lines.

In the index row: add `index__row--live` and switch the status to Live.

In the announcement: swap the text (for example `New` / `VersaTale is out`) and point it at the new link.

## Change the commissions email

The address appears four times: the hero's `Email for work` button, the Commissions frame (big link and `Reach out` button), and the footer. Search for `themikeai@proton.me` and replace all of them. The big link's visible text is written `themikeai@<wbr>proton.me` (the `<wbr>` lets it break after the `@` on narrow phones), so search for `proton.me` too and keep a `<wbr>` after the `@` in the new address.

## Fonts

Archivo (text and headings, one variable file covers weights 400 and 500) and Fragment Mono (numbers and labels) are self-hosted in `fonts/`, with their SIL Open Font License texts next to them. Keep those `.txt` files when you move or copy the fonts.

- The `@font-face` rules are at the top of `style.css`. The two `latin` files are preloaded in the `<head>` of `index.html`; if you rename a font file, change both places.
- `Archivo Fallback` is Arial resized to Archivo's measurements, so the page doesn't jump when the web font loads. If you swap Archivo for another font, delete that fallback block or re-measure it.
- Only weights 400 and 500 exist. Don't use `font-weight: 600` or `700` (or `<strong>` expecting bold): the page turns off faux bold, so heavier weights won't show.

## Publish

Commit and push to `main`. GitHub Pages rebuilds in about a minute.

Browsers cache `style.css` for up to 10 minutes. Whenever you change it, bump the version in `index.html` (`/style.css?v=8` → `?v=9`) so visitors get the new file with the new HTML instead of a mismatched page.

Design tooling files (`PRODUCT.md`, `DESIGN.md`, `.impeccable/`) stay local: they are listed in `.gitignore`, because anything committed to this repo is published with the website.
