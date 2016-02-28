ALFA is a CSS framework to use any kind of proyects.

## Details to consider

* The CSS files are written in [SASS](http://sass-lang.com/documentation/).
* The examples for HTML codes are written in [Emmet](http://emmet.io/).
* The grid system uses `display: inline-block`, it does not use `float: left`. It can be easily changed if you want to.
* The logotype and icons are designed to be implemented in a SVG sprite, through `<use>` and `<symbol>` tags. The [svg4everybody](https://github.com/jonathantneal/svg4everybody) library must be used for SVG sprite to work crossbrowser.
* The [modules](https://github.com/FAAREIA/ALFA/wiki/CSS-.-modules) contains multiple types of predefined structures but they can be easily changed.
* Will not support IE8.

## Grid system with `display: inline-block`
##### Three columns example:

`<div class="columns">`

&nbsp;&nbsp;&nbsp;&nbsp;`<div class="col-m-4"></div`

&nbsp;&nbsp;&nbsp;&nbsp;`><div class="col-m-4"></div`

&nbsp;&nbsp;&nbsp;&nbsp;`><div class="col-m-4"></div>`

`</div>`

_Note the alternative method for writing the closing tag in the newline._