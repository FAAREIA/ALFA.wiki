## _colores
Aquí se definen los colores a utilizar en el sitio. Agreguen su paleta de colores.

***

## _funciones.scss
Archivo donde van las funciones SASS.

***

## _grilla.scss
Aquí se define la grilla del sitio y los media-queries. Primeramente está pensado para un sistema de columnas simple y no uno complejo en donde coexisten 12 y 16 columnas por ejemplo.

La calle de las columnas debe ser un número divisible por 2.

***

## _mixins.scss
Archivo con mixins preparados.

***

## _tipografias.scss
Aquí se definen las tipografías a utilizar en el sitio.

Las variables `$tipografia-encabezado` y `$tipografia-texto` llevan el nombre de la familia en el css.

Si la tipografía se carga localmente es necesario completar las variables `-local`, siguiendo el ejemplo de `$tipografia-texto-local`. Mientras `$tipografia-encabezado-local` sea null, no habrá carga local. Es necesario que lean el .scss para entender por completo la lógica.

***

## _variables.scss
Aquí se definien las variables generales del sitio, como el border-radius, el tiempo de transicion y la ruta de las img.

***

## maqueta.scss
Aquí se define la maqueta y el manejo de columnas, **el cual no utiliza float sino un display: inline-block**, lo que requiere un cierre de tags pegados. Ej:

`<div class="col-m-6"></div`

`><div class="col-m-6"></div>`

En caso de querer cambiarlo por `float: left`, haganlo pero tengan en cuenta que posee desventajas.

***

## reset.scss
Reset de propiedades CSS.

***

## semantica.scss
Propiedades base para encabezados y textos.