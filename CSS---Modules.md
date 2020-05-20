### Index
* [TL;DR](#tldr)
* [Empty files](#emptyfiles)
* [advertising.scss](#advertisingscss)
* [alert.scss](#alertscss)
* [animation.scss](#animationscss)
* [article.scss](#articlescss)
* [button.scss](#buttonscss)
* [focus.scss](#focusscss)
* [form.scss](#formscss)
* [list.scss](#listscss)
* [logotype.scss](#logotypescss)
* [modal.scss](#modalscss)
* [navigation.scss](#navigationscss)
* [pagination.scss](#paginationscss)
* [slideshow.scss](#slideshowscss)
* [social-media.scss](#socialmediascss)
* [svg.scss](#svgscss)
* [table.scss](#tablescss)
* [tabs.scss](#tabsscss)
* [tooltip.scss](#tooltipscss)
* [utilities.scss](#utilitiesscss)
* [video.scss](#videoscss)

---

### TL;DR
* The empty files are only there to organize.
* Files with CSS have predefined ids or classes and some expect a basic HTML structure.
* Properties with `null` values expects to get defined.
* You can rewrite or delete any module. They are only there to provide a basic styles.

---

### Empty files
* [advertising.scss](#advertisingscss)
* [animation.scss](#animationscss)
* [article.scss](#articlescss)
* [list.scss](#listscss)
* [logotype.scss](#logotypescss)
* [pagination.scss](#paginationscss)
* [social-media.scss](#socialmediascss)
* [tabs.scss](#tabsscss)
* [video.scss](#videoscss)

---

### [advertising.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/advertising.scss)
* This file is empty but remember that [`$z-index`](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss) map has an `advertising` key.

---

### [alert.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/alert.scss)
* This file has the basics for an alert message.
* It expects the following HTML structure: `dialog.alert.error.fixed[aria-role="alertdialog"]>p{Error alert message}+button.close-button[type="button"]>svg`.
* `dialog[aria-role="alertdialog"]` is the correct semantic option for the alerts, even though it's not supported by Firefox nor Safari yet.
* `.error`, `.success` and `.warning` are the different predefined kinds of alert. They are also at [_variables.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss).
* `.fixed` sets `position: fixed` to the alert.
* `.close-button` only positions the element. The other properties are in [button.scss](#button.scss)
* `.heading` simply inherits `color`. This class is first defined at [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss).

---

### [animation.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/animation.scss)
* Empty file where to put all your `@keyframes`.

---

### [article.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/article.scss)
* Empty file where to put the styles for the different types of articles.

---

### [button.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/button.scss)
* `.button` and `.close-button` are predefined classes.
* The classes have a few default basic properties with `null` value.
* Note that `.close-button` has the `fill` property, as it expects to have an `svg` for the icon.

---

### [focus.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/focus.scss)
* This file should handle `:focus`, thus `outline` declarations too. Take a look at [reset.scss](https://github.com/FAAREIA/ALFA/wiki/reset.scss#excluded-properties) for more information.
* `[tabindex="-1"]` can't be focused with TAB navigation but can be with JS. Setting `outline: 0` handle this case.

---

### [form.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/form.scss)
* `.form-control` is the predefined class for most of the form controls.
* `.form-control.file` are two predefined classes to make `input[type="file"]` customized.
* `.form-control.file` CSS expects this basic HTML structure: `.form-control.file[data-file][data-placeholder="Choose a file"]>input.form-control[type="file"]`.
* `.form-control.file` requires [`input-file.js`](###################) to update `[data-file]` attribute on file selection.
* `.form-description` is the predefined class for a form control description.
* `.form-group` is the container class for labels and form controls.
* There are a few predefined styles for `input[type="checkbox"]`, `input[type="radio"]`, `label[for]`, `select[multiple]` and `textarea`.

---

### [list.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/list.scss)
* Empty file where to put the styles for the different types of list.

---

### [logotype.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/logotype.scss)
* Empty file where to put the styles for the logotype.

---

### [modal.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/modal.scss)
* It has predefined classes.
* It expects the following HTML structure: `dialog.modal>.content+button.close-button[type="button"]>svg`
* `dialog` is the correct semantic option for the modals, even though it's not supported by Firefox nor Safari yet.

---

### [navigation.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/navigation.scss)
* `#burger` and `#nav` are predefined ids.
* `#burger` expects this basic HTML structure: `button#burger[type="button"]>span+span{Open or close navigation}+span`.
* `#nav` expects this basic HTML structure: `nav#nav>ol`.

---

### [pagination.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/pagination.scss)
* Empty file where to put the styles for the different types of pagination.

---

### [slideshow.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/slideshow.scss)
* `.slideshow` and `.images` are predefined classes.
* It expects this basic HTML structure: `.slideshow>ul.images`.
* `.slideshow` has `display: grid` to easily organize and overlay all the possible elements of a slideshow.

---

### [social-media.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/social-media.scss)
* Empty file where to put the styles for the different types of social media buttons.

---

### [svg.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/svg.scss)
* `max-height` and `max-width` are set to `100%` so that the SVG don't overflow its container.

---

### [table.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/table.scss)
* `.table-overflow` avoids `table` overflow if it's too wide for it's container.
* `table` has a default `border-collapse: collapse`, since 99% of the possible use cases will need this for styling.

---

### [tabs.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/tabs.scss)
* Empty file where to put the styles for the different types of tabs.

---

### [tooltip.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/tooltip.scss)
* `.tooltip`, `.bottom`, `.left`, `.right` and `.top` are predefined classes.
* `.bottom`, `.left`, `.right` and `.top` are the available positions.
* It expects this basic HTML structure: `span.tooltip.left[data-tooltip="Short text"]{hello tooltip}`.

---

### [utilities.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/utilities.scss)
* `.hide` is the only predefined class.

---

### [video.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/video.scss)
* Empty file where to put the styles for the videos.