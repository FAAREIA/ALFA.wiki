### Index
* [colors.scss](#colorsscss)
* [fonts.scss](#fontsscss)
* [functions.scss](#functionsscss)
* [grid.scss](#gridscss)
* [layout.scss](#layoutscss)
* [mixins.scss](#mixinsscss)
* [reset.scss](#resetscss)
* [semantic.scss](#semanticscss)
* [variables.scss](#variablesscss)

---

### [colors.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/colors.scss)
All colors are defined here.
There are some predefined keys in the map:
* Site´s primary, secondary and tertiary colors
* Header, link and text colors
* Alerts colors
* Gray scale colors
* Brands colors

---

### [fonts.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/fonts.scss)
Site's fonts are defined here.
* `$font-family` map defines the font families that will be used on the site.
* `$font-face` map is used to generate all the needed `@font-face` declarations.

-

**Example for `$font-face`**

```
$font-face					:	(
	"alternative"			:	(
		"src"				:	null,
		"stretch"			:	null,
		"style"				:	null,
		"unicode-range"		:	null,
		"variant"			:	null,
		"weight"			:	null
	),
	"header"				:	(
		"src"				:	((local("Bevan"), url("Bevan.woff") format("woff")), ),
		"stretch"			:	null,
		"style"				:	normal,
		"unicode-range"		:	null,
		"variant"			:	null,
		"weight"			:	700
	),
	"text"					:	(
		"src"				:	(url("../fonts/Bitter-Italic.ttf") format("truetype")) (url("../fonts/Bitter-Regular.ttf") format("truetype")) (url("../fonts/Bitter-Bold.ttf") format("truetype")),
		"stretch"			:	normal null normal,
		"style"				:	italic normal normal,
		"unicode-range"		:	U+0-10FFFF U+4?? (U+0025-00FF, U+4??),
		"variant"			:	small-caps (common-ligatures small-caps) null,
		"weight"			:	400 400 700
	)
);
```

_Note that when you only have one `src` you must follow the `header src` example to avoid a "bug" where SASS doesn't identify the one-value list._

_Please read the SASS file for better understanding._

---

### [functions.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/functions.scss)
SASS's functions are defined here.
* `bdrs()` loads a value from `$border-radius` map defined in [variables.scss](#variablesscss)
* `c()` loads a value from `$color` map defined in [colors.scss](#colorsscss)
* `em()` returns one or multiple `em` values based on a unitless font-size value
* `ff()` loads a value from `$font-family` map  defined in [fonts.scss](#fontsscss)
* `grid()` loads a value from `$grid` map  defined in [grid.scss](#gridscss)
* `lh()` returns a unitless value based on a unitless font-size value
* `map()` is a helper function
* `trsdu()` loads a value from `$transition-duration` map defined in [variables.scss](#variablesscss)
* `w()` calculates the width in percentage of X colmuns. The width unit can be switched to pixels if you declare `"px"` as a second argument
* `z()` loads a value from `$z-index` map defined in [variables.scss](#variablesscss)

_Please read the SASS file for better understanding._

---

### [grid.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/grid.scss)
Site's grid and media queries are defined here.
* Base grid is predefined
* Base media queries widths and gutters are predefined

---

### [layout.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/layout.scss)
Site's layout is defined here.
* The grid system is like bootstrap's but it does not use `float`, it uses `display: inline-block`. You can easily change it if you want to, but note that there are multiple disadvantages
* `display: inline-block` grid system requires the tag to be closed in a new line. This is only for the tags that are columns
* `.column` centers the tag and establishes its width to the site's full width
* `.columns` is the container class for the columns. However, you can have columns without a `.columns` container but they will not have any gutter

-

**Example for the `display: inline-block` grid system**
```
<div class="col-m-6"></div
><div class="col-m-6"></div>
```
-

**Example for `.column` and `.columns`**
```
<div class="column">
	<div class="columns">
		<div class="col-m-4"></div
		><div class="col-m-2"></div
		><div class="col-m-6"></div>
	</div>
</div>
```

_Please read the SASS file for better understanding._

---

### [mixins.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/mixins.scss)
Site's mixins are defined here.
* There are two predefined mixins, one for `background` and the other one for `background-image`

_Please read the SASS file for better understanding._

---

### [reset.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/reset.scss)
File to reset default styles from browsers.

---

### [semantic.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/semantic.scss)
Predefined base styles for headings, paragraphs, etc.

_Please read the SASS file for better understanding._

---

### [variables.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/variables.scss)
SASS's variables are defined here.
There are four predefined maps:
* `$border-radius`
* `$path`
* `$transition-duration`
* `$z-index`