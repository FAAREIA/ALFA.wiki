### Index
* [_functions.scss](#_functionsscss)
* [_mixins.scss](#_mixinsscss)
* [_variables.scss](#_variablesscss)
* [initial.scss](#initialscss)
* [reset.scss](#resetscss)

---

========================================
/core/_variables.scss
========================================

* Feel free to add, modify, remove and/or rename any key to the maps with predefined keys.
* Feel free to add, modify, remove and/or rename a map.

### $animation-duration
* The old `$transition-duration` was renamed to a more generic way since transitions are animations too.
* There are some predefined keys.

---

### $border-radius
* There are some predefined keys without value.

---

### $color-scheme
* This map has another 3 maps, each one represents the available values of `prefers-color-scheme` media feature.
* There are predefined keys without value in the `no-preference` map. The other two were left empty.
* The gray scale was removed to encourage the use of named colors.

---

### $easing-function
* This is an empty map, ready to get filled with easing functions used in transitions and animations.

---

### $font-face
VER WIKI

---

### $font-family
* There are some predefined keys without value.

---

### $grid
* There are some predefined keys without value.
* `baseline` refers to the vertical rhythm of the site, think of it as the `line-height` of a paragraph. If you have a good designer, all the things of your site should lean on these virtual horizontal lines.
* `column-gap` refers to the space in between columns.
* `column-width` refers to the width of 1 or multiple columns of your design. But you can go further and put any valid value of `grid-template-columns` property, just remember to do the corresponding adjustment at `core/layout.scss`.
* `columns` is a map that refers to the number of columns used on your design. It has some predefined keys without value.
* `row-gap` refers to the space in between rows.

---

### $z-index
* There are some predefined keys with values.



========================================
/core/reset.scss
========================================

### a
Removed default `text-decoration` since, even if you end up using it, not every link will have this property.

---

### blockquote, body, dd, dialog, dl, fieldset, figure, h1, h2, h3, h4, h5, h6, hr, ol, p, pre, textarea, ul
Removed default `margin`.

---

### button, input, pre, select, textarea
These tags didn't inherit `font-family` from the body.

---

### button, input, select, small, textarea
These tags didn't inherit `font-size` from the body.

---

### button[type="button"]
Removed default `background-color` with `background` shorthand.

---

### button[type="button"], fieldset, hr, iframe
Removed default `border`.
In HTML5 `hr` represents a thematic break between paragraph-level elements. This tag is not only a visual separator.
`dialog`, `input`, `progress`, `select` and `textarea` also have a default `border` value but in case you use them, you will override this property in its corresponding module, either to reset it or to define its style.

---

### button:not(:disabled), input[type="reset"]:not(:disabled), input[type="submit"]:not(:disabled)
Added `cursor: pointer` to non-disabled buttons.

---

### fieldset, legend, ol, ul
Removed default `padding`.
`button`, `dialog`, `input`, `option`, `select`, `td`, `textarea` and `th` also have a default `padding` value but in case you use them, you will override this property in its corresponding module, either to reset it or to define its style.

---

### ol, ul
Removed default `list-style` since not every list will have this property.

---

### Aside
* `line-height` also should be reseted on `input`, `optgroup` (if you can), `option` (if you can), `select` and `textarea` but it's planned that you do it directly at `modules/form.scss`. In `button` tags, `line-height` is ignored if it's less than it's `height`.
* `outline` was not reseted for accessibility reasons. These tags have it by default: `a`, `button`, `iframe`, `input`, `select`, `summary`, `textarea` and `video`. If you want to change it, add the modification at `modules/focus.scss`.



========================================
/core/_mixins.scss
========================================

### declare-custom-property
* This mixin defines custom properties from a map or a single key.
* It has 4 arguments (`$prefix`, `$map`, `$keys: null`, `$key-name-index: 1`). Note that the last two have a default value.
* `$prefix` is the "group name" of the CSS variable.
* `$map` is the map where the keys and values are extracted.
* `$keys` is a list of 1 or multiple values.
* `$key-name-index` indicates which key of `$keys` will serve as part of the name, **ONLY if the last item of `$keys` is NOT a map**.

**Example #1:**
Create a custom property from each key of the `$z-index` map.
```
	@include declare-custom-property("z", $z-index);

	CSS output:

	--z-content: 300;
	--z-dropdown: 400;
	--z-sticky: 500;
	--z-fixed: 600;
	...
```

**Example #2:**
Create a custom property from each key of the `no-preference` submap.
```
	@include declare-custom-property("c", $color-scheme, "no-preference");

	CSS output:

	--c-primary: #FFFFFF;
	--c-secondary: #000000;
	--c-tertiary: #FFFFFF;
	--c-header: #000000;
	...
```

**Example #3:**
Create a custom property from a specific key of the `no-preference` submap.
Here the number `2` refers to `primary`, as `"no-preference" "primary"` is a list of 2 items.
```
	@include declare-custom-property("c", $color-scheme, "no-preference" "primary", "2");
	@include declare-custom-property("c", $color-scheme, ("no-preference" "primary"), 2);
	@include declare-custom-property("c", $color-scheme, ("no-preference", "primary"), 2);

	CSS output:

	--c-primary: #FFFFFF;
	--c-primary: #FFFFFF;
	--c-primary: #FFFFFF;
```

**Example #4:**
Create a custom property from a deep map.
In this example `$key-name-index` argument is ignored since the last item of `$keys` is a map.
```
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

	CSS output:

	--bdrs-normal: 0.8rem;
```

* The mixin takes `$map` and loops over the `$keys` argument, if any. If the last item of `$keys` is a map, the mixin will create a custom property for each key. If not, it will create a single one.
* If a key has an invalid value like `null`, it won't render.
_Please read the SASS file for full understanding._

### declare-font-face
* Creates a `@font-face` declaration for every font declared in `$font-face` at [core/_variables.scss](#_variables).
* It doesn't accept any arguments.
_Please read the SASS file for full understanding._



========================================
/modules/_functions.scss
========================================

* This file is where you put all your functions.
* It has only 2 predefined functions.

### get-map-key
* It accepts 2 arguments: `$map`, `$keys`.
* This function returns the value of the last `$keys` item.

### set-fz-relative-length
* It accepts 3 arguments: `$font-size`, `$lengths` and `$unit: null`. Note that the last one has a default value.
* This function returns one or multiple values based on `$font-size` and `$lengths`. The math is: `$length / $font-size`
* `$font-size` and `$lengths` must be unitless numbers.
* `$unit` must be an unquoted string.

**Example #1:**
We want a 2.1rem line-height, but we want it to be relative to this tag, not to the `:root` `font-size` value.
```
	h1 {
		font-size: 4.8rem;
		line-height: set-fz-relative-length(4.8, 2.1);
	}

	CSS output:

	h1 {
		font-size: 4.8rem;
		line-height: 0.4375;
	}
```

**Example #2:**
We need to set multiple margins based on the `font-size` of the tag.
```
	.paragraph {
		font-size: 2rem;
		margin: set-fz-relative-length(2, 1 2 0 1.5, em);
	}

	CSS output:

	.paragraph {
		font-size: 2rem;
		margin: 0.5em 1em 0 0.75em;
	}
```



========================================
/core/initial.scss
========================================

**Remember that all `null` values are there to get defined**. Some are mandatory, like the `font-size` of `body`, and others like those of `::selection` are not.
In this file we can see the use of some custom properties like:
* `--c-header`, `--c-link` and `--c-text` are from the `$color-scheme` map.
* `--ff-header` and `--ff-text` are from the `$font-family` map.
* `--g-baseline` is from the `$grid` map.

* `:root` has `font-size: 62.5%` so that `1rem` is `10px`.
* Initialy we declare some custom properties at `:root`.
* `@include declare-custom-property("c", $color-scheme, "no-preference")` is by default. If you use a `dark` and `light` color scheme, maybe you don't need this `no-preference` submap.
* We also create custom properties for the `$grid` map, but `columns` is excluded since #########. Also `column-width` is included but this will depend on the flexibility of its value.
* The body has `null` as the `font-size` value.
* Feel free to add `.h4, h4`, `.h5, h5` and `.h6, h6` if you need them. Don't forget to add them also where the `.heading, dt, h1, h2, h3, legend, th` is defined.
* `.heading, dt, h1, h2, h3, legend, th` have `null` as the `font-weight` value.
* `img` with `display: block`. If the image didn't load and it has `height` and `width` set in HTML attributes or CSS, it will occupy it's space in the layout. If this declaration is annoying you, just remove it.