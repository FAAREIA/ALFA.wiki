Archivos base para empezar cualquier tipo de proyecto.

## Detalles a tener en cuenta

* El CSS esta desarrollado sobre [SASS](http://sass-lang.com/documentation/).
* Los ejemplos de estructuras HTML estan ejemplificados para funcionar con [Emmet](http://emmet.io/).
* El sistema de grillas funciona con `display: inline-block` lo cual requiere que el cierre de tag de las columnas esten pegados. Lo pueden cambiar a `float: left` facilmente si lo desean.
* El logo y los íconos del proyecto estan pensados para su implementación en un sprite SVG, mediante `<use>` y `<symbol>`
* En encabezado y footer del sitio estan planteados como `header#encabezado` y `footer#pie`.
* En los módulos hay varios tipos de estructura predefinidas pero facilmente pueden ser alteradas.
* No soporta ni soportará IE8.

## Sistema de grilla con `display: inline-block`
### Dos columnas
El cierre de tag de la primer columna va pegado a la segunda columna.

`<div class="columnas">`

`<div class="col-m-6"></div`

`><div class="col-m-6"></div>`

`</div>`

### Tres columnas
El cierre de tag de las columnas, va pegado a la próxima columna.

`<div class="columnas">`

`<div class="col-m-4"></div`

`><div class="col-m-4"></div`

`><div class="col-m-4"></div>`

`</div>`