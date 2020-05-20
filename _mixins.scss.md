### Index
* [TL;DR](#tldr)
* [`@mixin declare-custom-property`](#mixin-declare-custom-property)
* [`@mixin declare-font-face`](#mixin-declare-font-face)
* [Mixins used through files](#mixins-used-through-files)

---

### TL;DR
* This file is where you put all your mixins.
* If you don't understand a mixin, please [read the SCSS file](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss).

---

#### [`@mixin declare-custom-property`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss)
* It accepts 4 arguments (`$prefix`, `$map`, `$keys: null`, `$key-name-index: 1`). Note that the last two have a default value.
* It creates custom properties from a map or a single key. It uses [`@function get-map-key`](https://github.com/FAAREIA/ALFA/wiki/_functions.scss#function-get-map-key).
* `$prefix` is the "group name" of the CSS variable.
* `$map` is the map where the keys and values are extracted.
* `$keys` is a list of 1 or multiple values.
* `$key-name-index` indicates which key of `$keys` will serve as part of the custom property name, **ONLY if it is NOT a map**.

**Example #1:**

Create a custom property from each key of [`$z-index`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#z-index).
```SCSS
@include declare-custom-property("z", $z-index);
```
```CSS
--z--content: 300;
--z--dropdown: 400;
--z--sticky: 500;
--z--fixed: 600;
...
```

**Example #2:**

Create a custom property from each key of the `light` map in [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme). Note that `$key-name-index` argument is ignored.
```SCSS
@include declare-custom-property("c", $color-scheme, "light", 8);
```
```CSS
--c--primary: #FFFFFF;
--c--secondary: #000000;
--c--tertiary: #FFFFFF;
--c--header: #000000;
...
```

**Example #3:**

Create a custom property from a specific key of the `light` map in [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme).

```SCSS
@include declare-custom-property("c", $color-scheme, "light" "primary", 2);
@include declare-custom-property("c", $color-scheme, "light" "primary", 1);
```
```CSS
--c--primary: #FFFFFF;
--c--light: #FFFFFF;
```

---

#### [`@mixin declare-font-face`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss)
* It doesn't accept any arguments.
* Creates a `@font-face` declaration for every font declared in [`$font-face`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-face).
* This mixin also uses [`$font-family`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-family) keys.

---

### Mixins used through files
* [`@mixin declare-custom-property`](#mixin-declare-custom-property):
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)
  * [max-width-77.99em.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/max-width-77.99em.scss)
  * [min-width-78em.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/min-width-78em.scss)
  * [prefers-color-scheme-dark.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-color-scheme-dark.scss)
  * [prefers-color-scheme-light.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-color-scheme-light.scss)
* [`@mixin declare-font-face`](#mixin-declare-font-face):
  * [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss)