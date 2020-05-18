* Feel free to add, modify, remove and/or rename anything from this file.
* If you modify a map, check [initial.scss](https://github.com/FAAREIA/ALFA/wiki/initial.scss#used-custom-properties) for missing maps and/or keys.
* Please [read the SCSS file](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss) for full understanding.

---

#### [`$animation-duration`](#animation-duration)
* The old `$transition-duration` was renamed to a more generic way since transitions are animations too.
* It has some predefined keys without value.

---

#### [`$border-radius`](#border-radius)
* It has some predefined keys without value.

---

#### [`$color-scheme`](#color-scheme)
* It has 2 maps, each one represents the available values of `prefers-color-scheme` media feature. `no-preference` was excluded since it's like a default value.
* There are predefined keys without value in the `light` map. The other is empty.

---

#### [`$easing-function`](#easing-function)
* This is an empty map, ready to get filled with easing functions used in transitions and animations.

---

#### [`$font-face`](#font-face)
* In this map you can set the fonts you want to load and for which family. Note that the submaps names are the same as the [`$font-family`](#font-family) keys.
* [`@mixin declare-font-face`](https://github.com/FAAREIA/ALFA/wiki/_mixins.scss#mixin-declare-font-face) uses this map.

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

#### [`$font-family`](#font-family)
* It has some predefined keys with an empty list value. These keys are the same as in `$font-face` map.
* The default value is a list because you always need a backup font and you must separate them by comma.
* [`@mixin declare-font-face`](https://github.com/FAAREIA/ALFA/wiki/_mixins.scss#mixin-declare-font-face) use these keys.

---

#### [`$grid`](#grid)
* It has some predefined keys without value.
* `baseline` refers to the vertical rhythm of the site, think of it as the `line-height` of a paragraph. If you have a good designer, all the things of your site should lean on these virtual horizontal lines.
* `column-gap` refers to the space in between columns.
* `column-width` refers to the width of 1 or multiple columns of your design. Fill it with any valid value of `grid-template-columns` property, just remember to do the corresponding adjustment at [initial.scss](https://github.com/FAAREIA/ALFA/wiki/initial.scss).
* `columns` is a map that refers to the number of columns used on your design. It has some predefined keys without value.
* `row-gap` refers to the space in between rows.

---

#### [`$z-index`](#z-index)
* It has some predefined keys without value.