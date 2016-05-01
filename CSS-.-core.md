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

### colors.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/colors.scss)
Site's colors are defined here.

---

### fonts.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/fonts.scss)
Site's fonts are defined here.
* `$font-family` map defines the fonts that will be used on the site
* `$local-font` map is used to generate all the `@font-face` declarations. This map must be only used if you load your fonts locally.

-

**Example for `$local-font` based in a Google Font family**

`"header" : "OpenSans",`

`"header-style" : italic normal normal,`

`"header-variant" : "LightItalic" "Regular" "Bold",`

`"header-weight" : 300 400 700,`

`"text" : null,`

`"text-style" : null,`

`"text-variant" : null,`

`"text-weight" : null`

_Please read the SASS file for better understanding._

---

### functions.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/functions.scss)
SASS's functions are defined here.
* `bdrs()` loads a value from `$border-radius` map
* `c()` loads a value from `$color` map
* `ff()` loads a value from `$font-family` map
* `grid()` loads a value from `$grid` map
* `map()` is a helper function
* `trsdu()` loads a value from `$transition-duration` map
* `w()` calculates the width in percentage of X colmuns. The width unit can be switched to pixels if you declare `"px"` as a second argument.
* `z()` loads a value from `$z-index` map

_Please read the SASS file for better understanding._

---

### grid.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/grid.scss)
Site's grid and media queries are defined here.
* Base grid is predefined
* Base media queries widths and gutters are predefined

---

### layout.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/layout.scss)
Site's layout is defined here.
* The grid system is like bootstrap's but it does not use `float`, it uses `display: inline-block`. You can easily change it if you want to, but note that there are multiple disadvantages
* `display: inline-block` grid system requires the tag to be closed in a new line. This is only for the tags that are columns.
* `.column` centers the tag and establishes its width to the site's full width.
* `.columns` is the container class for the columns. However, you can have columns without a `.columns` container but they will not have any gutter.

-

**Example for the `display: inline-block` grid system**

`<div class="col-m-6"></div`

`><div class="col-m-6"></div>`

-

**Example for `.columns`**

`<div class="columns">`

`<div class="col-m-4"></div`

`><div class="col-m-2"></div`

`><div class="col-m-6"></div>`

`</div>`

_Please read the SASS file for better understanding._

---

### mixins.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/mixins.scss)
Site's mixins are defined here.
* There are two predefined mixins, one for `background` and the other one for `background-image`

_Please read the SASS file for better understanding._

---

### reset.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/reset.scss)
File to reset default styles from browsers.

---

### semantic.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/semantic.scss)
Predefined base styles for headings, paragraphs, etc.

_Please read the SASS file for better understanding._

---

### variables.scss [check file](https://github.com/FAAREIA/ALFA/blob/master/css/core/variables.scss)
SASS's variables are defined here.
There are four predefined maps:
* `$border-radius`
* `$path`
* `$transition-duration`
* `$z-index`