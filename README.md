# 1mether.me

Personal homepage of He "Linda" Huang — typography-first design, zero build step, zero dependencies.

- Bodoni Moda + Inter (+ Noto Serif SC on the sub-pages) via Google Fonts
- Palette: burgundy ink `#5b1026` on `#f3eee9` paper, old-gold accent `#c99a2e`
- Served via GitHub Pages from `master`; `1mether.me` via the CNAME file

## Pages

The three pages stand on their own and don't link to each other.

- `/` — homepage, English only
- `/links` — 乙醚 · 一点点关于我：links + 参战记录（演唱会 / 剧场 / 喜剧 / 球赛 attendance logs）. 中 / EN switch.
- `/projects` — 乙醚 · 项目. 中 / EN switch.
- `/resume.pdf` — resume

`/links` and `/projects` share `css/common.css`. Bilingual text is written as
`<span class="zh">…</span><span class="en" lang="en">…</span>`; the button in the
top bar switches between them (`?lang=en` / `?lang=zh` also works).

### Adding a show to 参战记录

Add one `<li>` at the top of `<ul class="list" id="list">` in `links/index.html`:

```html
<li data-k="theatre"><time>2026.12.20</time><span><b>Show name</b><small>Venue</small></span></li>
```

`data-k` is `concert`, `theatre`, `comedy` or `ball`. The counts, the year × month
chart and the filters are all built from the list.

## Deploy

Push to `master`, GitHub Pages picks it up.
