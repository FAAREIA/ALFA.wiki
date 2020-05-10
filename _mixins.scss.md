* This file is where you put all your mixins.
* If you don't understand a mixin, please [read the SCSS file](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss) for full understanding.
* It has only 2 predefined mixins:

---

#### [`@mixin declare-custom-property`](#mixin-declare-custom-property)
* This mixin defines custom properties from a map or a single key. It uses [`@function get-map-key`](https://github.com/FAAREIA/ALFA/wiki/_functions.scss#function-get-map-key).
* It accepts 4 arguments (`$prefix`, `$map`, `$keys: null`, `$key-name-index: 1`). Note that the last two have a default value.
* `$prefix` is the "group name" of the CSS variable.
* `$map` is the map where the keys and values are extracted.
* `$keys` is a list of 1 or multiple values.
* `$key-name-index` indicates which key of `$keys` will serve as part of the name, **ONLY if the last item of `$keys` is NOT a map**.
* This mixin takes `$map` and loops over the `$keys` argument, if any. If the last item of `$keys` is a map, the mixin will create a custom property for each key. If not, it will create a single one.
* If a key has an invalid value like `null`, it won't render.

**Example #1:**

Create a custom property from each key of the [`$z-index`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#z-index).
```SCSS
@include declare-custom-property("z", $z-index);
```
```CSS
--z-content: 300;
--z-dropdown: 400;
--z-sticky: 500;
--z-fixed: 600;
...
```

**Example #2:**

Create a custom property from each key of the `no-preference` map in [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme).
```SCSS
@include declare-custom-property("c", $color-scheme, "no-preference");
```
```CSS
--c-primary: #FFFFFF;
--c-secondary: #000000;
--c-tertiary: #FFFFFF;
--c-header: #000000;
...
```

**Example #3:**

Create a custom property from a specific key of the `no-preference` map in [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme).

Here the number `2` refers to `primary`, as `"no-preference" "primary"` is a list of 2 items.
```SCSS
@include declare-custom-property("c", $color-scheme, "no-preference" "primary", "2");
@include declare-custom-property("c", $color-scheme, ("no-preference" "primary"), 2);
@include declare-custom-property("c", $color-scheme, ("no-preference", "primary"), 2);
```
```CSS
--c-primary: #FFFFFF;
--c-primary: #FFFFFF;
--c-primary: #FFFFFF;
```

**Example #4:**

Create a custom property from a deep map. Note that `$key-name-index` argument is ignored since the last item of `$keys` is a map.
```SCSS
$border-radius: (
	"theme": (
		"dark": (
			"large": (
				"normal": 0.8rem
			)
		)
	)
);

@include declare-custom-property("bdrs", $border-radius, "theme" "dark" "large", 2);
```
```CSS
--bdrs-normal: 0.8rem;
```

---

#### [`@mixin declare-font-face`](#mixin-declare-font-face)
* Creates a `@font-face` declaration for every font declared in [`$font-face`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-face) map.
* This mixin also uses [`$font-family`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-family) keys.
* It doesn't accept any arguments.