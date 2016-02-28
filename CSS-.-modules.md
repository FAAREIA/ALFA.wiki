## animation.scss
Site animations are defined here.

***

## article.scss
Article styles are defined here.

***

## button.scss
Buttons styles are defined here and initially the `.close` button, which semantically must be `button[type="button"].close>(svg>use[xlink:href="img/constant.svg#cross"])+{ Close}`

***

## modal.scss
Modal style is defined here.

It requires:
* `constant.js` file.
* A button `button[type="button"][data-modal="ID"]{Text}`.
* A container with the following semantic: `.modal[data-modal="ID"]>div>p{Example text}+button[type="button"].close>(svg>use[xlink:href="img/constant.svg#cross"])+{ Close}`

_In case you require more functionalities, you must download a plugin or write your own code._

***

## form.scss
Form styles are defined here and the code expects:
* Each group of `label + input / select / textarea` will be within a `div` container.
* Descriptions have a `.description`.
* `.form-element` simulates an `input`.
* For an `input[type="file"]` to be styled and work, you must include `input-file.js` file and respect the following semantic `div>label{Upload file}+.form-element.input-file[data-file="No file selected..."]>input[type="file"]`

***

## print.scss
Print styles overrides are defined here.

***

## logotype.scss
Site logotype is defined here. It expects the following semantic, with or without `a`: `h1>a[href="/"]>(svg>use[xlink:href="img/constant.svg#logo"])+{ Document}`

***

## legals.scss
Site legals styles are defined here. They expects to be within `#footer`.

***

## list.scss
Site lists styles are defined here.

***

## alert.scss
Alerts styles are defined here.
* `.error`, `.success` and `.warning` are for the different kind of alerts.
* `.fixed` makes the alert to be over the site content.
* The semantic to follow is: `.alert.error.fixed>p{Example text}+button[type="button"].close>(svg>use[xlink:href="img/constant.svg#cross"])+{ Close}`
* For the close button to work, you must include the `constant.js` file.

***

## nav.scss
The different navigation blocks styles are defined here, like the main `nav` or the footer links list.

For the responsive menu to work, it needs:
* `constant.js` file.
* A button `button[type="button"].responsive-menu>span{Toggle navigation}`
* Respect the main navigation semantic within `#header`: `nav>ul>li>a{Section}`

***

## pagination.scss
Pagination styles are defined here. By default includes a shape and a number pagination. The semantic to follow it's deduced from the file.

***

## advertising.scss
Site advertisings styles are defined here.

***

## social-media.scss
Social media blocks styles are defined here.

* Respect the following semantic: `ul.social-media>li.facebook>a[href="#"][target="_blank"]>(svg>use[xlink:href="img/constant.svg#iso-facebook"])+{ Facebook}`.
* Within the SASS file you will see a map with `key: value`. The `key` name is used to define the class and get the background color. The `value` is used to define the svg width.
* In case there is a second social media block with other sizes, the initial map must be modified as the loop.

***

## slideshow.scss
Slideshow styles are defined here.

The semantic to follow is: `.slideshow > .slides + .pagination.shape + button.previous[type="button"] + button.next[type="button"]`

***

## tabs.scss
Tabs styles are defined here.

They require:
* `tabs.js` file.
* A navigation with buttons: `nav.tabs>ul>li>button[type="button"][data-tab="ID-1"].active{Tab #1}`
* A container with grouped content: `.tabs>section[data-tab="ID-1"].active>h2.screen-read{Tab #1}+p{Lorem ipsum...}`
* `.active` must be initially setted for the default tab to show.

_In case you require more functionalities, you must download a plugin or write your own code._

***

## screen-read.scss
Utility class to hide element without `display: none;` declaration.

***

## svg.scss
Optimal settings for an svg. `.inline` is also defined by default.

***
		
## table.scss
Table styles are defined here.

***

## tooltip.scss
Tooltip styles are defined here.
* Respect the following semantic: `.tooltip.top[data-tooltip="Example text"]{Lorem ipsum}`.
* The following classes are setted by default: `.top`, `right`, `bottom` e `left`.

_In case you require more functionalities, you must download a plugin or write your own code._

***

## video.scss
Video styles are defined here. By default two classes are defined:
* `.video-background` to make a video a background
* `.video-responsive` to make a responsive video. By default two aspects ratio clases are defined: `ar-4:3` and `ar-16:9`.