### Index
* [TL;DR](#tldr)
* [Excluded properties and tags](#excluded-properties-and-tags)
* [Reseted properties](#reseted-properties)

---

### TL;DR
* Here we explain the details of every reseted property and why some were [excluded](#excluded-properties).

---

### Excluded properties and tags

* #### `line-height`
  * These tags have it by default: `button`, `input`, `optgroup`, `option`, `select` and `textarea`.
  * Keep in mind that `input`, `optgroup`, `option` and `select` ignores this property. 
  * `button` only ignores this property if its value is less than its `height`.
  * `button` `line-height` should be defined in its corresponding module.
  * In [form.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/form.scss) `line-height` is defined for `.form-control` and `textarea`.

* #### `outline`
  * This property was not reseted for accessibility reasons.
  * These tags have it by default: `a`, `button`, `iframe`, `input`, `select`, `summary`, `textarea` and `video`.
  * If you want to change it, add the modification at [focus.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/focus.scss).

* #### `<sub>` and `<sup>`
  * These tags were not reseted since if you end up using them, you will have to define them.

---

### Reseted properties

* #### `a`
  * Removed default `text-decoration` since, even if you end up using it, not every link will have this property.

* #### `blockquote, body, dd, dialog, dl, fieldset, figure, h1, h2, h3, h4, h5, h6, hr, ol, p, pre, textarea, ul`
  * Removed default `margin`.

* #### `button, input, select, small, textarea`
  * These tags didn't inherit `font-size` from the body.

* #### `button, input, select, textarea`
  * These tags didn't inherit `font-family` from the body.
  * `pre` has a default `font-family` value but if you use it, you will define it in its corresponding module.

* #### `button[type="button"]`
  * Removed default `background-color` with `background` shorthand only for `[type="button"]`.
  * If `button` has another `type`, or it doesn't have a `type` at all (defaults to `[type="submit"]`), you will surely define its style in its corresponding module.

* #### `button[type="button"], fieldset, hr, iframe`
  * Removed default `border`.
  * If `button` has another `type`, or it doesn't have a `type` at all (defaults to `[type="submit"]`), you will surely define its style in its corresponding module.
  * In HTML5 `hr` represents a thematic break between paragraph-level elements. This tag is not only a visual separator.
  * `dialog`, `input`, `progress`, `select` and `textarea` also have a default `border` value but in case you use them, you will override this property in its corresponding module, either to reset it or to define its style.

* #### `button:not(:disabled), input[type="reset"]:not(:disabled), input[type="submit"]:not(:disabled)`
  * Added `cursor: pointer` to non-disabled buttons.

* #### `fieldset, legend, ol, ul`
  * Removed default `padding`.
  * `button`, `dialog`, `input`, `option`, `select`, `td`, `textarea` and `th` also have a default `padding` value but in case you use them, you will override this property in its corresponding module, either to reset it or to define its style.

* #### `pre`
  * Added `overflow-x: auto` so that it doesn't generate a body overflow on small devices.

* #### `ol, ul`
  * Removed default `list-style` since not every list will have this property.