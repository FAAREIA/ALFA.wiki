### Index
* [TL;DR](#tldr)
* [max-width-77.99em.scss](#max-width-7799emscss)
* [min-width-78em.scss](#min-width-78emscss)
* [prefers-color-scheme-dark.scss](#prefers-color-scheme-darkscss)
* [prefers-color-scheme-light.scss](#prefers-color-scheme-lightscss)
* [prefers-reduced-motion-reduce.scss](#prefers-reduced-motion-reducescss)
* [print.scss](#printscss)

---

### TL;DR
* This folder is for the styles that loads conditionally. **This will save a lot of KB to your users and will improve the critical render path**.
* These files, except from `prefers-reduced-motion-reduce.scss`, are conditionally loaded by [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html).

---

### [max-width-77.99em.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/max-width-77.99em.scss)
* This file is for tablet and mobile styles. Split them if you need it.
* Feel free to modify the boundaries from where tablet begins and mobile ends.
* By default it creates a custom property for the number of columns of the grid for tablet only. Mobile columns are included as a default value in `.grid` at [initial.scss](https://github.com/FAAREIA/ALFA/blob/master/css/core/initial.scss).

---

### [min-width-78em.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/min-width-78em.scss)
* This file is for desktop styles only.
* Feel free to modify the boundary from where desktop begins. Don't forget to modify [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html) if you do so.
* By default it creates a custom property for the number of columns of the grid.

---

### [prefers-color-scheme-dark.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-color-scheme-dark.scss)
* Creates the custom properties for the `dark` [$color-scheme](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss) map.
* If `dark` is the default color scheme, you should modify the lines which loads it at [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html).

---

### [prefers-color-scheme-light.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-color-scheme-light.scss)
* Creates the custom properties for the `light` [$color-scheme](https://github.com/FAAREIA/ALFA/blob/master/css/core/_variables.scss) map.
* If `light` is not the default color scheme, you should modify the lines which loads it at [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html).

---

### [prefers-reduced-motion-reduce.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/prefers-reduced-motion-reduce.scss)
* Empty file where to put the changes on animations and transitions if the user prefers a reduced motion.

---

### [print.scss](https://github.com/FAAREIA/ALFA/blob/master/css/media/print.scss)
* This file contains a basic override of styles for printing.
* `*` properties makes the printing economic.
* `break-inside: avoid` prevents a title to be split in two pages.
* The rest of the styles, just expose the `href`, `title` and `cite` attributes.