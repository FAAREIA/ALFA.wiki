## Index
* [TL;DR](#tldr)
* [_functions.scss](#_functionsscss)
* [_mixins.scss](#_mixinsscss)
* [_variables.scss](#_variablesscss)
* [initial.scss](#initialscss)
* [reset.scss](#resetscss)

---

## TL;DR

* [_functions.scss](#_functionsscss) explains the default functions.
* [_mixins.scss](#_mixinsscss) explains the default mixins.
* [_variables.scss](#_variablesscss) explains the default variables. All of them are maps.
* [initial.scss](#initialscss) explains the file and its declarations.
* [reset.scss](#resetscss) explains the details of every reseted property and why some were left out.

---

## [_functions.scss](#)

* This file is where you put all your functions.
* If you don't understand a function, please read the SCSS file for full understanding.
* It has only 2 predefined functions:

#### `@function get-map-key`
* It accepts 2 arguments (`$map`, `$keys`).
* This function returns the value of the last `$keys` item.

#### `@function set-fz-relative-length`
* It accepts 3 arguments (`$font-size`, `$lengths`, `$unit: null`). Note that the last one has a default value.
* This function returns one or multiple values based on `$font-size` and `$lengths`. The math is: `$length / $font-size`
* `$font-size` and `$lengths` must be unitless numbers.
* `$unit` must be an unquoted string.
* `fz` stands for `font-size`.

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
* If you don't understand a mixin, please read the SCSS file for full understanding.
* It has only 2 predefined mixins:

#### `@mixin declare-custom-property`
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

#### `@mixin declare-font-face`
* Creates a `@font-face` declaration for every font declared in `$font-face` at [_variables.scss](#_variablesscss).
* It doesn't accept any arguments.

---

## [_variables.scss](#)

* Feel free to add, modify, remove and/or rename anything from this file.
* If you modify a map, check [initial.scss](#initialscss) for missing maps and/or keys.

#### `$animation-duration`
* The old `$transition-duration` was renamed to a more generic way since transitions are animations too.
* There are some predefined keys.

#### `$border-radius`
* There are some predefined keys without value.

#### `$color-scheme`
* This map has another 3 maps, each one represents the available values of `prefers-color-scheme` media feature.
* There are predefined keys without value in the `no-preference` map. The other two were left empty.

#### `$easing-function`
* This is an empty map, ready to get filled with easing functions used in transitions and animations.

#### `$font-face`
* VER WIKI
* `@mixin declare-font-face` uses this map.

#### `$font-family`
* There are some predefined keys with an empty list value. The keys are the same as in `$font-face` map.
* The default value is a list because you always need a backup font and you must separate them by comma.
* `@mixin declare-font-face` use these keys.

#### `$grid`
* There are some predefined keys without value.
* `baseline` refers to the vertical rhythm of the site, think of it as the `line-height` of a paragraph. If you have a good designer, all the things of your site should lean on these virtual horizontal lines.
* `column-gap` refers to the space in between columns.
* `column-width` refers to the width of 1 or multiple columns of your design. Fill it with any valid value of `grid-template-columns` property, just remember to do the corresponding adjustment at [initial.scss](#initialscss).
* `columns` is a map that refers to the number of columns used on your design. It has some predefined keys without value.
* `row-gap` refers to the space in between rows.

#### `$z-index`
* There are some predefined keys with values.

---

## [initial.scss](#)

**Remember that all `null` values are there to get defined**. Some are mandatory, like the `font-size` of `body`, and others like those of `::selection` are not.

In this file we can see the use of some custom properties like:
* `--c-header`, `--c-link` and `--c-text` are from the `$color-scheme` map of [_variables.scss](#_variablesscss).
* `--ff-header` and `--ff-text` are from the `$font-family` map of [_variables.scss](#_variablesscss).
* `--gd-baseline`, `--gd-column-gap`, `--gd-column-width`, `--gd-columns` and `--gd-row-gap` are from the `$grid` map of [_variables.scss](#_variablesscss).

Also:
* `@include declare-font-face` creates a `@font-face` declaration for every font declared in `$font-face` at [_variables.scss](#_variablesscss).
* `:root` initialy declare some custom properties from multiple maps located at [_variables.scss](#_variablesscss).
* `:root` has `font-size: 62.5%` so that `1rem` is `10px`.
* The body has `null` as the `font-size` value.
* `img` has `display: block` so that if it doesn't load, it occupies it's layout space. **This ONLY happens if `height` and `width` are set in HTML attributes or CSS**. If this declaration is annoying you, just remove it.
* `.grid` has default grid declarations, adjust them to your needs. Note that `var(--gd-columns)` is not defined here, it's defined at ##########.
* Feel free to add `.h4, h4`, `.h5, h5` and `.h6, h6` if you need them. Don't forget to add them also in `.heading, dt, h1, h2, h3, legend, th`.
* `.heading, dt, h1, h2, h3, legend, th` have `null` as the `font-weight` value.

---

## [reset.scss](#)

#### `a`
* Removed default `text-decoration` since, even if you end up using it, not every link will have this property.

#### `blockquote, body, dd, dialog, dl, fieldset, figure, h1, h2, h3, h4, h5, h6, hr, ol, p, pre, textarea, ul`
* Removed default `margin`.

#### `button, input, pre, select, textarea`
* These tags didn't inherit `font-family` from the body.

#### `button, input, select, small, textarea`
* These tags didn't inherit `font-size` from the body.

#### `button[type="button"]`
* Removed default `background-color` with `background` shorthand only for `[type="button"]`.
* If `button` has another type, or it doesn't have a type at all (defaults to `[type="submit"]`), you will surely define its style in its corresponding module.

#### `button[type="button"], fieldset, hr, iframe`
* Removed default `border`.
* If `button` has another type, or it doesn't have a type at all (defaults to `[type="submit"]`), you will surely define its style in its corresponding module.
* In HTML5 `hr` represents a thematic break between paragraph-level elements. This tag is not only a visual separator.
* `dialog`, `input`, `progress`, `select` and `textarea` also have a default `border` value but in case you use them, you will override this property in its corresponding module, either to reset it or to define its style.

#### `button:not(:disabled), input[type="reset"]:not(:disabled), input[type="submit"]:not(:disabled)`
* Added `cursor: pointer` to non-disabled buttons.

#### `fieldset, legend, ol, ul`
* Removed default `padding`.
* `button`, `dialog`, `input`, `option`, `select`, `td`, `textarea` and `th` also have a default `padding` value but in case you use them, you will override this property in its corresponding module, either to reset it or to define its style.

#### `ol, ul`
* Removed default `list-style` since not every list will have this property.

#### Left out properties
* `line-height` should be reseted in `input`, `optgroup` (if you can), `option` (if you can), `select` and `textarea` but it's planned that you do it directly at `modules/form.scss`.
* `button` also has a default `line-height` and should be reseted, but keep in mind that if it's less than its `height`, `line-height` is ignored.
* `outline` was not reseted for accessibility reasons. These tags have it by default: `a`, `button`, `iframe`, `input`, `select`, `summary`, `textarea` and `video`. If you want to change it, add the modification at `modules/focus.scss`.