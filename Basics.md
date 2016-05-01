### Details to consider
* The CSS files are written in [SASS](http://sass-lang.com/)
* The examples for HTML codes are written in [Emmet](http://emmet.io/)
* The grid system is like bootstrap's but it does not use `float`, it uses `display: inline-block`. You can easily change it if you want to, but note that there are multiple disadvantages
* `display: inline-block` grid system requires the tag to be closed in a new line. This is only for the tags that are columns
* Icons and logos are designed to be implemented in an SVG sprite through `<use>` and `<symbol>` tags
* [SVG for Everybody](https://github.com/jonathantneal/svg4everybody) library must be included for the SVG sprite to work crossbrowser
* The [CSS modules](https://github.com/FAAREIA/ALFA/wiki/CSS-.-modules) have multiple types of predefined styles and structures but they can be easily changed.
* Will not support IE8.

-

### `display: inline-block` grid system example:

`<div class="columns">`

`<div class="col-m-4"></div`

`><div class="col-m-2"></div`

`><div class="col-m-6"></div>`

`</div>`

_Note the alternative method for writing the closing tag in the newline._