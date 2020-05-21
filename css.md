### Index
* [TL;DR](#tldr)
* [_styles.scss](#_stylesscss)

---

### TL;DR
* The CSS is written in [Sass](https://sass-lang.com/).
* The examples for HTML structures are written in [Emmet](https://emmet.io/).
* Empty files are only there to organize.
* Files with css provides very basic styles, there are only a few exceptions related to forms.
* Every property with `null` value, is there to be defined.
* Every predefined id, class, style or structure can be changed.
* Remember, ALFA is useful in custom projects. If you have a generic one, don't use it and use any other library which resolves whatever you need with one class.

---

### [_styles.scss](https://github.com/FAAREIA/ALFA/blob/master/css/_styles.scss)
* This file contains a comment block and a list of files to compile.
* In the comment block you will find:
  * ALFA version.
  * Which implementation was used to compile the `CSS`.
  * A unique compilation ID.
  * The version of the `CSS`, which should be equal to the one in [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html).
* Note that the last item `@use "pages/.scss"` is invalid since the [pages](https://github.com/FAAREIA/ALFA/wiki/pages) folder is empty.