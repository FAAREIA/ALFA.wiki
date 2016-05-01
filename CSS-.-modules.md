## Index
* [advertising.scss](#advertising.scss)
* [alert.scss](#alert.scss)
* [animation.scss](#animation.scss)
* [article.scss](#article.scss)
* [button.scss](#button.scss)
* [form.scss](#form.scss)
* [legals.scss](#legals.scss)
* [list.scss](#list.scss)
* [logotype.scss](#logotype.scss)
* [modal.scss](#modal.scss)
* [nav.scss](#nav.scss)
* [pagination.scss](#pagination.scss)
* [print.scss](#print.scss)
* [screen-read.scss](#screen-read.scss)
* [slideshow.scss](#slideshow.scss)
* [social-media.scss](#social-media.scss)
* [svg.scss](#svg.scss)
* [table.scss](#table.scss)
* [tabs.scss](#tabs.scss)
* [tooltip.scss](#tooltip.scss)
* [video.scss](#video.scss)

---

### advertising.scss
The styles for the different kinds of advertising are defined here.

---

### alert.scss
Site's alerts are defined here.
* `.error`, `.success` and `.warning` are for the different kinds of alerts
* `.fixed` makes the alert to be over the site content
* The semantic to follow is: `.alert.error.fixed>p{Example text}+button[type="button"].close>(svg>use[xlink:href="img/constant.svg#cross"])+{ Close}`
* You must include the `constant.js` file for the close button to work

---

### animation.scss
Site's animations are defined here.

---

### article.scss
The styles for the different type of articles are defined here.

---

### button.scss
Site's buttons are defined here.
* The `.close` button is predefined and it must be written `button[type="button"].close>(svg>use[xlink:href="img/constant.svg#cross"])+{ Close}`

---

### form.scss
Form's styles are defined here.
* The code expects that every group of `label + input`, `label + select` and `label + textarea` are within a `div` container
* Input's description have a predefined class: `.description`
* `.form-element` simulates an `input`
* For an `input[type="file"]` be styled and work, you must include `input-file.js` file and respect the following semantic `div>label{Upload file}+.form-element.input-file[data-file="No file selected..."]>input[type="file"]`

---

### legals.scss
Site's legal styles are defined here. Code expects it to be within `#footer`.

---

### list.scss
The styles for the different type of lists are defined here.

---

### logotype.scss
Site's logotype is defined here.
* The `index.html` file has the example for the expected semantic.

---

### modal.scss
Site's modal is defined here.
* Modal's structure must be: `.modal[data-modal="ID"]>div>p{Example text}+button[type="button"].close>(svg>use[xlink:href="img/constant.svg#cross"])+{ Close}`
* To call the modal you must make a button with the following semantic: `button[type="button"][data-modal="ID"]{Text}`
* You must include `constant.js` file to make it work
_In case you require more functionalities, you will need to write your own code or download a plugin._

---

### nav.scss
The different navigation blocks styles are defined here, like the main `nav` or the footer links list.
For the responsive menu to work, it needs:
* `constant.js` file.
* A button `button[type="button"].responsive-menu>span{Toggle navigation}`
* Respect the main navigation semantic within `#header`: `nav>ul>li>a{Section}`

---

### pagination.scss
The styles for the different type of paginations are defined here.
By default it includes a shape and a number pagination. The semantic to follow it's deduced from the file.

---

### print.scss
The styles for the printing are defined here.

---

### screen-read.scss
Utility class to hide an element without `display: none;` declaration.

---

### slideshow.scss
Slideshow's styles are defined here.
* The semantic to follow is: `.slideshow > .slides + .pagination.shape + button.previous[type="button"] + button.next[type="button"]`

---

### social-media.scss
Social media blocks styles are defined here.
* Respect the following semantic: `ul.social-media>li.facebook>a[href="#"][target="_blank"]>(svg>use[xlink:href="img/constant.svg#iso-facebook"])+{ Facebook}`.
* Within the SASS file you will see a map with `key: value`. The `key` name is used to define the class and get the background color. The `value` is used to define the svg width.
* In case there is a second social media block with other sizes, the initial map must be modified.

---

### svg.scss
Optimal settings for an `svg`.
* The `.inline` class is predefined

---

### table.scss
The styles for the different kind of tables are defined here.

---

### tabs.scss
Tab´s styles are defined here.
They require:
* `tabs.js` file.
* A navigation with buttons: `nav.tabs>ul>li>button[type="button"][data-tab="ID-1"].active{Tab #1}`
* A container with grouped content: `.tabs>section[data-tab="ID-1"].active>h2.screen-read{Tab #1}+p{Lorem ipsum...}`
* `.active` must be initially setted for the default tab to show.

_In case you require more functionalities, you must download a plugin or write your own code._

---

### tooltip.scss
Tooltip's styles are defined here.
* Respect the following semantic: `.tooltip.top[data-tooltip="Example text"]{Lorem ipsum}`.
* The following classes are setted by default: `.top`, `right`, `bottom` e `left`.

_In case you require more functionalities, you must download a plugin or write your own code._

---

### video.scss
Video styles are defined here. By default two classes are defined:
* `.video-background` to make a video a background
* `.video-responsive` to make a responsive video. By default two aspects ratio clases are defined: `ar-4:3` and `ar-16:9`.