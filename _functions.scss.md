### Index
* [TL;DR](#tldr)
* [`@function get-map-key`](#function-get-map-key)
* [`@function set-font-relative-length`](#function-set-font-relative-length)
* [Functions used through files](#functions-used-through-files)

---

### TL;DR
* This file is where you put all your functions.
* If you don't understand a function, please [read the SCSS file](https://github.com/FAAREIA/ALFA/blob/master/css/core/_functions.scss).

---

#### [`@function get-map-key`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_functions.scss)
* It accepts 2 arguments (`$map`, `$keys`).
* It returns the value of the last `$keys` item.

---

#### [`@function set-font-relative-length`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_functions.scss)
* It accepts 3 arguments (`$reference-value`, `$lengths`, `$unit: null`). Note that the last one has a default value.
* It returns one or multiple values. The math is: `($length / $reference-value) + $unit`.
* `$reference-value` and `$lengths` must be unitless numbers.
* `$unit` must be an unquoted string.

**Example #1:**

We want a `2.1rem` `line-height`, but we want it to be relative to `h1` tag, not to the `:root` `font-size` value.
```SCSS
h1 {
	font-size: 4.8rem;
	line-height: set-font-relative-length(4.8, 2.1);
}
```
```CSS
h1 {
	font-size: 4.8rem;
	line-height: 0.4375;
}
```

**Example #2:**

We need to set margins based on the `font-size` of the tag.
```SCSS
.paragraph {
	font-size: 2rem;
	margin: set-font-relative-length(2, 1 2 0 1.5, em);
}
```
```CSS
.paragraph {
	font-size: 2rem;
	margin: 0.5em 1em 0 0.75em;
}
```

---

### Functions used through files
* [`@function get-map-key`](#function-get-map-key)
  * [_mixins.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss)
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)