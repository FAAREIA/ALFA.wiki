## _colores
Aquí se definen los colores a utilizar en el sitio. **Agreguen su paleta de colores**.

***

## _funciones.scss
Archivo donde van las funciones SASS. Inicialmente se definen 3 funciones, una para los colores, otra para calcular el ancho en base a X columnas y una para los z-index.

***

## _grilla.scss
Aquí se define la grilla del sitio y los media-queries. Está pensado para un sistema de columnas simple y doble. La grilla es siempe una sola pero el contenido base puede ir en 12 columnas y algún bloque destacado en 16 por ejemplo.

El ancho de la caja del sitio se forma en base al primer valor definido en "columnas" en el mapa "grilla", su ancho y su calle, la cual debe ser un número divisible por 2.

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

`.columna` hace que el tag adquiera el ancho de la caja del sitio, por ejemplo: 984px.

`.columnas` hace que el tag adquiera un margen negativo a los costados para que las columunas dentro tengan una separación. Si la separación no es necesaria porque los tags necesitan estar pegadas o porque simplemente no hay separación como en un encabezado donde a la izquierda estan las secciones y a la derecha un buscador, el sistema de grillas funciona igual por fuera de `.columnas` pero sin padding a los costados.

***

## reset.scss
Reset de propiedades CSS.

***

## semantica.scss
Propiedades base para encabezados y textos.