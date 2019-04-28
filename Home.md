### Index
* [Introduction](#introduction)
* [Grid system](#grid-system)
* [css](#css)
* [img](#img)
* [js](#js)
* [.htaccess](#htaccess)
* [index.html](#indexhtml)
* [robots.txt](#robotstxt)
* [sitemap.xml](#sitemapxml)

---

### Introduction
**ALFA is a CSS framework for any kind of project**.

It has multiple base files which will help you to start and the main idea is that YOU style your site so there are very little predefined styles and HTML structures.

It is very important that you read the whole documentation so you know all the files that makes ALFA.

---

### Grid system
* The grid system is like bootstrap's but it does not use `float`, it uses `display: inline-block`. You can easily change it if you want to, but note that there are multiple disadvantages
* `display: inline-block` grid system requires the tag to be closed in a new line. This is only for the tags that are columns
* `.column` centers the tag and establishes its width to the site's full width
* `.columns` is the container class for the columns. However, you can have columns without a `.columns` container but they will not have any gutter

**Example for the `display: inline-block` grid system**
```
<div class="col-m-6"></div
><div class="col-m-6"></div>
```

**Example for `.column` and `.columns`**
```
<div class="column">
	<div class="columns">
		<div class="col-m-4"></div
		><div class="col-m-2"></div
		><div class="col-m-6"></div>
	</div>
</div>
```

---

### [css](CSS)
Folder for the SASS files. [Read more](CSS).

---

### [img](img)
Folder for images. [Read more](img).

---

### [js](js)
Folder for javascripts. [Read more](js).

---

### [.htaccess](https://github.com/FAAREIA/ALFA/blob/master/.htaccess)
Basic `.htaccess` file. By default it includes a commented expires and redirection code.

---

### [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html)
Basic html file to create the page you need. Here you will see the main structure of a page but you must complete it and even delete what you don't need. For example you will have to:
* Choose between a `.png` or `.svg` favicon
* Check which `.js` file you need in the page you are creating and also complete or delete the Google Tag Manager script
* Delete or complete OpenGraph meta tags

---

### [robots.txt](https://github.com/FAAREIA/ALFA/blob/master/robots.txt)
Basic `robots.txt` file.

---

### [sitemap.xml](https://github.com/FAAREIA/ALFA/blob/master/sitemap.xml)
Empty `sitemap.xml` file.