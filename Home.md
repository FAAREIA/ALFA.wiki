### Index
* [Introduction](introduction)
* [Grid system](gridsystem)
* [.htaccess](htaccess)
* [index.html](indexhtml)
* [robots.txt](robotstxt)
* [sitemap.xml](sitemapxml)

---

### [Introduction]()
ALFA is a CSS framework for any kind of proyect. It has multiple base files which will help you to start.

---

### [Grid system]()
* The grid system is like bootstrap's but it does not use `float`, it uses `display: inline-block`. You can easily change it if you want to, but note that there are multiple disadvantages
* `display: inline-block` grid system requires the tag to be closed in a new line. This is only for the tags that are columns
* `.column` centers the tag and establishes its width to the site's full width
* `.columns` is the container class for the columns. However, you can have columns without a `.columns` container but they will not have any gutter

-

**Example for the `display: inline-block` grid system**

`<div class="col-m-6"></div`

`><div class="col-m-6"></div>`

-

**Example for `.columns`**

`<div class="columns">`

`<div class="col-m-4"></div`

`><div class="col-m-2"></div`

`><div class="col-m-6"></div>`

`</div>`

---

### [.htaccess](https://github.com/FAAREIA/ALFA/blob/master/.htaccess)
Basic `.htaccess` file. By default it's included a commented redirection code.

---

### [index.html](https://github.com/FAAREIA/ALFA/blob/master/index.html)
Basic html file. Here you will see the main structure of a page.

---

### [robots.txt](https://github.com/FAAREIA/ALFA/blob/master/robots.txt)
Basic `robots.txt` file

---

### [sitemap.xml](https://github.com/FAAREIA/ALFA/blob/master/sitemap.xml)
Empty `sitemap.xml` file