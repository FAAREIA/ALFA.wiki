### Index
* [TL;DR](#tldr)
* [Details](#details)
* [Used custom properties](#)

---

### TL;DR
* This file is where you put all your site main declarations.
* **Remember that all `null` values are there to get defined**. Some are required, like the `line-height` of `.h1, h1`, and others like those of `::selection` are not.

---

### Details
* [`@include declare-font-face`](https://github.com/FAAREIA/ALFA/wiki/_mixins.scss#mixin-declare-font-face) creates a `@font-face` declaration for every font declared in [`$font-face`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-face).
* `:root` initialy declare some custom properties from multiple maps of [_variables.scss](https://github.com/FAAREIA/ALFA/wiki/_variables.scss).
* `:root` has `font-size: var(--fz--root)` so that `1rem` is `10px` and it's easier to set `rem` values.
* `img` has `display: block` so that if it doesn't load, it occupies it's layout space. **This ONLY happens if `height` and `width` are set in HTML attributes or CSS**.
* `.grid` has default grid declarations, adjust them to your needs.
* `--gd--columns` is declared at [`max-width-77.99em.scss`](https://github.com/FAAREIA/ALFA/wiki/media#max-width-7799emscss) and [`min-width-78em.scss`](https://github.com/FAAREIA/ALFA/wiki/media#min-width-78emscss).
* Feel free to add `.h4, h4`, `.h5, h5` and `.h6, h6` if you need them.
* `.heading, dt, h1, h2, h3, legend, th` have `null` as the `font-weight` value.

---

### Used custom properties
* [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme):
  * `--c--header`
  * `--c--link`
  * `--c--text`
* [`$font-family`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-family):
  * `--ff--header`
  * `--ff--text`
* [`$font-size`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-size):
  * `--fz--h1`
  * `--fz--h2`
  * `--fz--h3`
  * `--fz--root`
  * `--fz--text`
* [`$grid`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#grid):
  * `--gd--baseline`
  * `--gd--column-gap`
  * `--gd--column-width`
  * `--gd--row-gap`