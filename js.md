### Index
* [app.js](#appjs)
* [gtag.js](#gtagjs)
* [input-file.js](#inputfilejs)

---

### [app.js](https://github.com/FAAREIA/ALFA/blob/master/js/app.js)
* `closeModal` function close the modal when `.close-button` is clicked.
* `closeModal` expects a css close animation to end, so it can remove the `open` attribute. Note that you must specify the animation name at `if (e.animationName !== ) return;`. If not, delete that line, it will throw an error.
* `closeModal` expects a `document fragment` (template node clone) as an argument but there is no other function to handle how to clone it or append it. [Read about `<template>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template).
* `openCloseNav` is a basic function to toggle `.open` on `#nav`.

---

### [gtag.js](https://github.com/FAAREIA/ALFA/blob/master/js/gtag.js)
* Empty file where to put your Google Analytics code.

---

### [input-file.js](https://github.com/FAAREIA/ALFA/blob/master/js/input-file.js)
* File to include when you use an `input[type="file"]` on your site, and you want to be styled. Check [form.scss](https://github.com/FAAREIA/ALFA/wiki/modules#formscss).