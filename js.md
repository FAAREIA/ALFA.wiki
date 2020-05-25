### Index
* [app.js](#appjs)
* [gtag.js](#gtagjs)
* [input-file.js](#inputfilejs)

---

### [app.js](https://github.com/FAAREIA/ALFA/blob/master/js/app.js)
* `closeModal` close the modal when `.close-button` is clicked or when the background of the modal is clicked.
* `closeModal` waits for the CSS close animation to end, so it can remove the `[open]`.
* `if (e.animationName !== ) return;` will throw an error if you don't put the close animation name.
* Note that `closeModal` expects a `document fragment` (template node clone) as an argument but there is no other function to handle how to clone it or append it. [Read about `<template>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template).
* `openCloseNav` is a basic function to toggle `.open` on `#nav`.

---

### [gtag.js](https://github.com/FAAREIA/ALFA/blob/master/js/gtag.js)
* Empty file where to put your Google Analytics code.

---

### [input-file.js](https://github.com/FAAREIA/ALFA/blob/master/js/input-file.js)
* File to include when you use an `input[type="file"]` and you want to be styled.
* Check [form.scss](https://github.com/FAAREIA/ALFA/wiki/modules#formscss) for more information.