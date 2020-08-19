### Index
* [TL;DR](#tldr)
* [`$animation-duration`](#animation-duration)
* [`$border-radius`](#border-radius)
* [`$color-scheme`](#color-scheme)
* [`$easing-function`](#easing-function)
* [`$font-face`](#font-face)
* [`$font-family`](#font-family)
* [`$font-size`](#font-size)
* [`$grid`](#grid)
* [`$z-index`](#z-index)
* [Variables used through files](#variables-used-through-files)

---

### TL;DR
* Feel free to add, modify, remove and/or rename anything from this file.
* Please [read the SCSS file](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss) for full understanding.

---

#### [`$animation-duration`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* The old `$transition-duration` was renamed to a more generic way since transitions are animations too.
* It has some predefined keys without value.

---

#### [`$border-radius`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* It has some predefined keys without value.

---

#### [`$color-scheme`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* Each submap represents the available values of `prefers-color-scheme` media feature. `no-preference` was excluded since it's like a default value.
* There are predefined keys without value in the `light` submap.

---

#### [`$easing-function`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* This is an empty map, ready to get filled with easing functions used in transitions and animations.

---

#### [`$font-face`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* In this map you can set the fonts you want to load and for which family.
* The submaps names must be the same as in [`$font-family`](#font-family).

**Full example:**

```SCSS
// Some values are in parentheses so they are treated as 1 item of the list.

$font-face: (
	"alternative": (
		"font-display": swap,
		"font-stretch": null,
		"font-style": normal,
		"font-variant": null,
		"font-variation-settings": null,
		"font-weight": 800,
		"src": url("https://example.com/path/font.woff2") format("woff2"),
		"unicode-range": null
	),
	"header": (
		"font-display": swap block block,
		"font-stretch": null null null,
		"font-style": normal normal italic,
		"font-variant": null null null,
		"font-variation-settings": null null null,
		"font-weight": 400 700 700,
		"src":	(url("../fonts/Roboto-Regular.ttf") format("truetype"))
			(url("../fonts/Roboto-Bold.ttf") format("truetype"))
			(url("../fonts/Roboto-BoldItalic.ttf") format("truetype")),
		"unicode-range": null null null
	),
	"text": (
		"font-display": fallback optional,
		"font-stretch": normal condensed,
		"font-style": normal italic,
		"font-variant": (no-common-ligatures proportional-nums) small-caps,
		"font-variation-settings": normal ("wght" 400, "wdth" 300),
		"font-weight": 400 900,
		"src":	(local("Cairo Regular"), url("../fonts/Cairo-Regular.ttf") format("truetype"))
			(local("Cairo Black"), url("../fonts/Cairo-Black.ttf") format("truetype")),
		"unicode-range": U+ff?? (U+000-49F, U+2000-27FF, U+2900-2BFF, U+1D400-1D7FF)
	)
);
```

---

#### [`$font-family`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* It has some predefined keys with an empty list value. They are the same as in [`$font-face`](#font-face).
* The default value is a list because you always need a backup font and you must separate them by comma.

---

#### [`$font-size`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* It has some predefined keys and only one has its value.
* Feel free to add the remaining `h4`, `h5`, `h6` if you need to.
* `root` has a default value of `62.5%` so that `1rem` is `10px` and it's easier to set `rem` values.

---

#### [`$grid`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* It has some predefined keys without value.
* `baseline` refers to the vertical rhythm of the site, think of it as the `line-height` of a paragraph. If you have a good designer, all the things of your site should lean on these virtual horizontal lines.
* `column-gap` refers to the space in between columns.
* `column-width` refers to the width of 1 or multiple columns of your design. Fill it with any valid value of [`grid-template-columns`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns) property.
* `columns` is a map that refers to the number of columns used on your design. It has some predefined keys without value.
* `row-gap` refers to the space in between rows.

---

#### [`$z-index`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss)
* It has some predefined keys with value.

---

### Variables used through files
* [`$animation-duration`](#animation-duration):
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)
* [`$border-radius`](#border-radius):
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)
* [`$color-scheme`](#color-scheme):
  * [prefers-color-scheme-dark.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-color-scheme-dark.scss)
  * [prefers-color-scheme-light.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-color-scheme-light.scss)
* [`$font-face`](#font-face):
  * [_mixins.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss)
* [`$font-family`](#font-family):
  * [_mixins.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss)
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)
* [`$grid`](#grid):
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)
  * [max-width-77.99em.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/max-width-77.99em.scss)
  * [min-width-78em.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/min-width-78em.scss)
* [`$z-index`](#z-index):
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)