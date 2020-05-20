### Index
* [TL;DR](#tldr)
* [Details](#details)
* [Used custom properties](#)

---

### TL;DR
* This file is where you put all your site main declarations.
* **Remember that all `null` values are there to get defined**. Some are mandatory, like the `font-size` of `body`, and others like those of `::selection` are not.

---

### [Details](#details)
* [`@include declare-font-face`](https://github.com/FAAREIA/ALFA/wiki/_mixins.scss#mixin-declare-font-face) creates a `@font-face` declaration for every font declared in [`$font-face`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-face).
* `:root` initialy declare some custom properties from multiple maps of [_variables.scss](https://github.com/FAAREIA/ALFA/wiki/_variables.scss).
* `:root` has `font-size: 62.5%` so that `1rem` is `10px`.
* The body has `null` as the `font-size` value.
* `img` has `display: block` so that if it doesn't load, it occupies it's layout space. **This ONLY happens if `height` and `width` are set in HTML attributes or CSS**.
* `.grid` has default grid declarations, adjust them to your needs. Also note that:
  * `var(--gd--columns, get-map-key($grid, "columns" "mobile"))` has a default value.
  * `--gd--columns` is declared at [`max-width-77.99em.scss`](https://github.com/FAAREIA/ALFA/wiki/media#max-width-7799emscss) and [`min-width-78em.scss`](https://github.com/FAAREIA/ALFA/wiki/media#min-width-78emscss).
* Feel free to add `.h4, h4`, `.h5, h5` and `.h6, h6` if you need them. Don't forget to also add them in `.heading, dt, h1, h2, h3, legend, th`.
* `.heading, dt, h1, h2, h3, legend, th` have `null` as the `font-weight` value.

---

### [Used custom properties](#used-custom-properties)
* `--c--header`, `--c--link` and `--c--text` are from [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme).
* `--ff--header` and `--ff--text` are from [`$font-family`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-family).
* `--gd--baseline`, `--gd--column-gap`, `--gd--column-width` and `--gd--row-gap` are from [`$grid`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#grid).