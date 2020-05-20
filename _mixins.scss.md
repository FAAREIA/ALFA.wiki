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

Create a custom property from each key of the `light` map in [`$color-scheme`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#color-scheme).
```SCSS
@include declare-custom-property("c", $color-scheme, "light");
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
--bdrs--normal: 0.8rem;
```

---

#### [`@mixin declare-font-face`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_mixins.scss)
* It doesn't accept any arguments.
* Creates a `@font-face` declaration for every font declared in [`$font-face`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-face).
* This mixin also uses [`$font-family`](https://github.com/FAAREIA/ALFA/wiki/_variables.scss#font-family) keys.