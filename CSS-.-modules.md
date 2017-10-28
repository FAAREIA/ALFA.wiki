### Index
* [advertising.scss](#advertisingscss)
* [alert.scss](#alertscss)
* [animation.scss](#animationscss)
* [article.scss](#articlescss)
* [button.scss](#buttonscss)
* [form.scss](#formscss)
* [legals.scss](#legalsscss)
* [list.scss](#listscss)
* [logotype.scss](#logotypescss)
* [modal.scss](#modalscss)
* [navigation.scss](#navigationscss)
* [pagination.scss](#paginationscss)
* [print.scss](#printscss)
* [progress-bar.scss](#progress-barscss)
* [slideshow.scss](#slideshowscss)
* [social-media.scss](#social-mediascss)
* [svg.scss](#svgscss)
* [table.scss](#tablescss)
* [tabs.scss](#tabsscss)
* [tooltip.scss](#tooltipscss)
* [utilities.scss](#utilitiesscss)
* [video.scss](#videoscss)

---

### [advertising.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/advertising.scss)
The styles for the different kind of advertisings are defined here.

---

### [alert.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/alert.scss)
Site's alerts are defined here.
* `.error`, `.success` and `.warning` are for the different kind of alerts
* `.fixed` makes the alert to be over the site content
* The structure must be: `.alert.error.fixed>p{Example of alert text}+button[type="button"].close>(svg[aria-hidden="true"]>use[xlink:href="img/constant.svg#cross"])+{ Close}`
* You must include the [constant.js](https://github.com/FAAREIA/ALFA/wiki/js#constantjs) file for the close button to work
* To show an alert, add `.fade-in` to `.alert`

---

### [animation.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/animation.scss)
Site's animations are defined here.
* The `fade-in` animation is predefined

---

### [article.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/article.scss)
The styles for the different type of articles are defined here.

---

### [button.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/button.scss)
Site's buttons are defined here.
* The `.close` button is predefined and it's structure must be `button[type="button"].close>(svg[aria-hidden="true"]>use[xlink:href="img/constant.svg#cross"])+{ Close}`. Also you can change `#cross` to `#cross-thin` if you need a thinner icon

---

### [form.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/form.scss)
Form's styles are defined here.
* The code expects that every group of `label + .form-control` is within a `div` container
* Input's description have a predefined class: `.description`
* `.form-control` simulates an `input`
* For an `input[type="file"]` be styled and work, you must include [input-file.js](https://github.com/FAAREIA/ALFA/wiki/js#input-filejs) file and respect the following structure `div>label[for]{Upload file}+.form-control.input-file[data-file="No file selected..."]>input.form-control[id][type="file"]`

---

### [legals.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/legals.scss)
Site's legal styles are defined here.

---

### [list.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/list.scss)
The styles for the different type of lists are defined here.

---

### [logotype.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/logotype.scss)
Site's logotype is defined here.
* The `index.html` file has the example for the expected structure

---

### [modal.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/modal.scss)
Site's modal is defined here.
* Modal's structure must be: `.modal[data-modal="ID"]>(div>p{Example of modal text})+button[type="button"].close>(svg[aria-hidden="true"]>use[xlink:href="img/constant.svg#cross-thin"])+{ Close}`
* To call a modal you must make a button with the following structure: `button[type="button"][data-modal="ID"]{Example of modal button}`
* You must include [constant.js](https://github.com/FAAREIA/ALFA/wiki/js#constantjs) file to make it work
* To show a modal, add `.fade-in` to `.modal`

_In case you require more functionalities, you will need to write your own code or download a plugin._

---

### [navigation.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/navigation.scss)
The different navigation blocks styles are defined here, like the main `nav` or the footer links list.
For the responsive menu to work, it needs:
* A button `button[type="button"].responsive-menu>span{Toggle navigation}`
* [constant.js](https://github.com/FAAREIA/ALFA/wiki/js#constantjs) file
* Respect the main navigation structure, basicaly `#header nav`. The `index.html` file has the example for the expected structure

---

### [pagination.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/pagination.scss)
The styles for the different type of paginations are defined here.
* By default it includes a number and a shape pagination
* The structure to follow it's deduced from the file

---

### [print.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/print.scss)
The styles for the printing are defined here.

---


### [progress-bar.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/progress-bar.scss)
The styles for the different kind of progress bars are defined here.

---

### [slideshow.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/slideshow.scss)
The styles for the different type of slideshows are defined here.
* Some styles are predefined and the structure to follow is: `.slideshow>(ul.slides>li)+(ol.pagination.shape>li>button[type="button"]{1})+(button.previous[type="button"]>(svg[aria-hidden="true"]>use[xlink:href="img/constant.svg#arrow-left"])+{ Previous})+(button.next[type="button"]>(svg[aria-hidden="true"]>use[xlink:href="img/constant.svg#arrow-right"])+{ Next})`

---

### [social-media.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/social-media.scss)
The styles for the different type of social media blocks are defined here.
* The code expects the following structure: `ul.social-media>li.facebook>a[href="#" target="_blank"]>(svg[aria-hidden="true"]>use[xlink:href="img/constant.svg#iso-facebook"])+{ Facebook}`
* Within the file you will see a map with `key: value`. The `key` name is used to define the class and get the background color. The `value` is used to define the svg width
* In case there is a second social media block with other sizes, the initial map should be modified

---

### [svg.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/svg.scss)
Optimal settings for an `svg`.
* The `.inline` class is predefined

---

### [table.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/table.scss)
The styles for the different kind of tables are defined here.
* The `.table-overflow` class is predefined

---

### [tabs.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/tabs.scss)
Site's tabs are defined here.
For them to work, they need:
* Buttons with the following structure: `.tabs>ul>(li>button.active[type="button"][data-tab="ID-1"]{Tab #1})+(li>button[type="button"][data-tab="ID-2"]{Tab #2})`
* Grouped content with the following structure: `.tabs-content>(.tab-panel.fade-in[data-tab="ID-1"]>h2.hide{Tab #1}+p{Lorem ipsum...})+.tab-panel[data-tab="ID-2"]>h2.hide{Tab #2}+p{Lorem ipsum...}`
* [tabs.js](https://github.com/FAAREIA/ALFA/wiki/js#tabsjs) file
* `.fade-in` must be initially setted to show the default tab

_In case you require more functionalities, you will need to write your own code or download a plugin._

---

### [tooltip.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/tooltip.scss)
Site's tooltips are defined here.
* The code expects the following structure: `.tooltip.top[data-tooltip="Example of tooltip text"]{Lorem ipsum}`
* The following classes are predefined: `.top`, `.right`, `.bottom`, `.left` and `.large`

_In case you require more functionalities, you will need to write your own code or download a plugin._

---

### [utilities.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/utilities.scss)
Utility classes are defined here.
* The `.fade-in` and `.hide` classes are predefined

---

### [video.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/video.scss)
The styles for a video are defined here.
* To put a video as a background you have the predefined class `.video-background` which must be the container of the `video`
* To make a responsive video you have the predefined class `.video-responsive` which must be the container of the `video` or `iframe`. Also there are three predefined classes for aspect ratio: `.ar-4-3`, `.ar-16-9` and `.ar-21-9`