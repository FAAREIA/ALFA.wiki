### Index
* [core](#core)
* [libraries](#libraries)
* [modules](#modules)
* [pages](#pages)
* [beta.scss](#betascss)
* [SASS - Compressed.bat](#sass---compressedbat)
* [SASS - Watch.bat](#sass---watchbat)

---

### BEFORE YOU READ NOTE THAT...
* The CSS files are written in [SASS](http://sass-lang.com/)
* The examples for HTML codes are written in [Emmet](http://emmet.io/)
* Every predefined style or structure can be changed
* Every value with `null`, `0rem`, `black`, `white` or `red` is planned to be defined by you

---

### [core](CSS-.-core)
Here you will find the real base files.

---

### libraries
This folder is for any library that requires its own CSS. The idea is to place the original file here and to modify what you need in another file placed as a module or within a page SASS file.

---

### [modules](CSS-.-modules)
Every module is a reusable CSS block. If a piece of CSS is used in more than one page, a module must be created for it.

---

### [pages](https://github.com/FAAREIA/ALFA/tree/master/css/pages/)
Here you will define the styles for every site's page. Modules will define you almost everything, but here you will also define unique page's blocks or redefine some declarations of a module.

---

### [beta.scss](https://github.com/FAAREIA/ALFA/blob/master/css/beta.scss)
Base file to compile all the SASS files.
Here you will find:
* ALFA version
* SASS version
* A place where to version your CSS file
* A declaration for the SASS imports
* A place where to write your "express CSS code"

---

### [SASS - Compressed.bat](https://github.com/FAAREIA/ALFA/blob/master/css/SASS%20-%20Compressed.bat)
Generates a minified CSS in Windows users.

---

### [SASS - Watch.bat](https://github.com/FAAREIA/ALFA/blob/master/css/SASS%20-%20Watch.bat)
Watch the SASS files and update the CSS in Windows users.