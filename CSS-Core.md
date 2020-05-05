## Index
* [_functions.scss](#_functionsscss)
* [_mixins.scss](#_mixinsscss)
* [_variables.scss](#_variablesscss)
* [initial.scss](#initialscss)
* [reset.scss](#resetscss)

---

## [_functions.scss](#)

* This file is where you put all your functions.
* It has only 2 predefined functions.

#### `get-map-key`
* It accepts 2 arguments (`$map`, `$keys`).
* This function returns the value of the last `$keys` item.

#### `set-fz-relative-length`
* It accepts 3 arguments (`$font-size`, `$lengths`, `$unit: null`). Note that the last one has a default value.
* This function returns one or multiple values based on `$font-size` and `$lengths`. The math is: `$length / $font-size`
* `$font-size` and `$lengths` must be unitless numbers.
* `$unit` must be an unquoted string.

**Example #1:**

We want a 2.1rem line-height, but we want it to be relative to `h1` tag, not to the `:root` `font-size` value.
```scss
h1 {
	font-size: 4.8rem;
	line-height: set-fz-relative-length(4.8, 2.1);
}

// CSS output:

h1 {
	font-size: 4.8rem;
	line-height: 0.4375;
}
```

**Example #2:**

We need to set margins based on the `font-size` of the tag.
```scss
.paragraph {
	font-size: 2rem;
	margin: set-fz-relative-length(2, 1 2 0 1.5, em);
}

// CSS output:

.paragraph {
	font-size: 2rem;
	margin: 0.5em 1em 0 0.75em;
}
```

---

## [_mixins.scss](#)

* This file is where you put all your mixins.
* It has only 2 predefined mixins.

#### `declare-custom-property`
* This mixin defines custom properties from a map or a single key.
* It accepts 4 arguments (`$prefix`, `$map`, `$keys: null`, `$key-name-index: 1`). Note that the last two have a default value.
* `$prefix` is the "group name" of the CSS variable.
* `$map` is the map where the keys and values are extracted.
* `$keys` is a list of 1 or multiple values.
* `$key-name-index` indicates which key of `$keys` will serve as part of the name, **ONLY if the last item of `$keys` is NOT a map**.
* This mixin takes `$map` and loops over the `$keys` argument, if any. If the last item of `$keys` is a map, the mixin will create a custom property for each key. If not, it will create a single one.
* If a key has an invalid value like `null`, it won't render.

**Example #1:**

Create a custom property from each key of the `$z-index` map.
```scss
@include declare-custom-property("z", $z-index);

// CSS output:

--z-content: 300;
--z-dropdown: 400;
--z-sticky: 500;
--z-fixed: 600;
...etc
```

**Example #2:**

Create a custom property from each key of the `no-preference` submap.
```scss
@include declare-custom-property("c", $color-scheme, "no-preference");

// CSS output:

--c-primary: #FFFFFF;
--c-secondary: #000000;
--c-tertiary: #FFFFFF;
--c-header: #000000;
...etc
```

**Example #3:**

Create a custom property from a specific key of the `no-preference` submap.

Here the number `2` refers to `primary`, as `"no-preference" "primary"` is a list of 2 items.
```scss
@include declare-custom-property("c", $color-scheme, "no-preference" "primary", "2");
@include declare-custom-property("c", $color-scheme, ("no-preference" "primary"), 2);
@include declare-custom-property("c", $color-scheme, ("no-preference", "primary"), 2);

// CSS output:

--c-primary: #FFFFFF;
--c-primary: #FFFFFF;
--c-primary: #FFFFFF;
```

**Example #4:**

Create a custom property from a deep map. Note that `$key-name-index` argument is ignored since the last item of `$keys` is a map.
```scss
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

// CSS output:

--bdrs-normal: 0.8rem;
```

_Please read the SASS file for full understanding._

#### `declare-font-face`
* Creates a `@font-face` declaration for every font declared in `$font-face` at [_variables.scss](#_variablesscss).
* It doesn't accept any arguments.

_Please read the SASS file for full understanding._

---

## [_variables.scss](#)

* Feel free to add, modify, remove and/or rename anything from the maps.
* If you modify a map, check [initial.scss](#initialscss) for missing maps and/or keys.

#### `$animation-duration`
* The old `$transition-duration` was renamed to a more generic way since transitions are animations too.
* There are some predefined keys.

---

### `$border-radius`
* There are some predefined keys without value.

---

### `$color-scheme`
* This map has another 3 maps, each one represents the available values of `prefers-color-scheme` media feature.
* There are predefined keys without value in the `no-preference` map. The other two were left empty.

---

### `$easing-function`
* This is an empty map, ready to get filled with easing functions used in transitions and animations.

---

### `$font-face`
VER WIKI

---

### `$font-family`
* There are some predefined keys without value. They are related to `$font-face` map.

---

### `$grid`
* There are some predefined keys without value.
* `baseline` refers to the vertical rhythm of the site, think of it as the `line-height` of a paragraph. If you have a good designer, all the things of your site should lean on these virtual horizontal lines.
* `column-gap` refers to the space in between columns.
* `column-width` refers to the width of 1 or multiple columns of your design. Fill it with any valid value of `grid-template-columns` property, just remember to do the corresponding adjustment at [initial.scss](#initialscss).
* `columns` is a map that refers to the number of columns used on your design. It has some predefined keys without value.
* `row-gap` refers to the space in between rows.

---

### `$z-index`
* There are some predefined keys with values.