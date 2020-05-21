### Index
* [index.html](#indexhtml)
* [robots.txt](#robotstxt)
* [sitemap.xml](#sitemapxml)

---

### [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html)
* This files serves like a template for other htmls.
* `html` have a default `lang` attribute. The missing `dir` attribute, defaults to `dir="ltr"`.
* `initial-scale=1` sets the initial zoom of the document.
* `minimum-scale=1` sets the minimum zoom of the document.
* `viewport-fit=cover` makes the document fill up the device display. Use safe area inset variables to ensure the content don't get covered by the device.
* `width=device-width` sets the width of the document to the device width.
* If you don't load fonts from Google Fonts, you should delete:
  * `<link rel="preconnect" href="https://fonts.gstatic.com">`
  * `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=">`
* If you don't load Google Analytics scripts, you should delete:
  * `<link rel="preconnect" href="https://www.google-analytics.com">`
  * `<script defer src="/js/gtag.js"></script>`
  * `<script defer src="https://www.googletagmanager.com/gtag/js?id=UA-#########-#"></script>`
* Multiples files have a semantic versioning query string so they don't get stale.
* There are many stylesheets loaded conditionally. [Check media for more information](https://github.com/FAAREIA/ALFA/wiki/media).
* Note that the `light` color scheme is the default one because it also applies on `no-preference`.
* Read more about the [favicon](https://github.com/FAAREIA/ALFA/wiki/img#faviconsvg) and the [pinned tab icon](https://github.com/FAAREIA/ALFA/wiki/img#pinned-tab-iconsvg)..
* `body` have some predefined structures, ids and classes. Feel free to change them if you want. Note that `#burger` and `#nav` are the only ones used in another file: [navigation.scss](https://github.com/FAAREIA/ALFA/blob/master/css/modules/navigation.scss).

---

### [robots.txt](https://github.com/FAAREIA/ALFA/blob/master/robots.txt)
* It has the basic configuration to allow crawling.
* Check out [https://www.robotstxt.org/](https://www.robotstxt.org/) for more information.

---

### [sitemap.xml](https://github.com/FAAREIA/ALFA/blob/master/sitemap.xml)
* Empty file where to put all your urls.
* Check out [https://www.sitemaps.org/](https://www.sitemaps.org/) for more information.