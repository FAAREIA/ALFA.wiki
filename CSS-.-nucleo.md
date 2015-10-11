## _colores
Aquí se definen los colores a utilizar en el sitio. **Agreguen su paleta de colores**.

***

## _funciones.scss
Archivo donde van las funciones SASS. Inicialmente se definen 7 funciones:
* c(). Hace referencia a `$color`.
* ff(). Hace referencia a `$fuente`.
* grilla(). Hace referencia a `$grilla`.
* mapa(). Devuelve el valor de una clave de un mapa, caso contrario arroja `@error`.
* trsdu(). Hace referencia a `$transicion`.
* w(). Calcula un ancho en base a X columnas. El valor devuelto puede ser en `%` o `px`.
* z(). Hace referencia a `z-index`.

***

## _grilla.scss
Aquí se define la grilla del sitio y los media-queries.

El ancho de la caja del sitio se calcula en base al `columnas`, `ancho` y `calle` del mapa `grilla`. La `calle` debe ser un número divisible por 2.

***

## _mixins.scss
Archivo con mixins preparados.

***

## _fuentes.scss
Aquí se definen las fuentes a utilizar en el sitio.

El mapa `$fuente-local` es para las fuentes que se cargan localmente. Si la clave `encabezado` es `null`, el código no generará el css correspondiente. Las claves de `texto` tienen el ejemplo de como cargar una fuente y sus variables, lean el código para entender por completo la lógica.

***

## _variables.scss
Aquí se definien las variables generales del sitio, como el border-radius, la ruta de las fuentes e imágenes, el mapa de duraciones de una transición y el mapa de z-index.

***

## maqueta.scss
Aquí se define la maqueta y el manejo de columnas, **el cual no utiliza float sino un display: inline-block**, lo que requiere un cierre de tags pegados. Ej:

`<div class="col-m-6"></div`

`><div class="col-m-6"></div>`

En caso de querer cambiarlo por `float: left`, haganlo pero tengan en cuenta que posee desventajas.

`.columna` hace que el tag adquiera el ancho de la caja del sitio, por ejemplo 984px, y un `padding-left` y `padding-right` para que el contenido tenga un aire con respecto al borde del navegador.

`.columnas` hace que el tag adquiera un margen negativo a los costados para que las columnas dentro tengan una separación. Si la separación no es necesaria como en un encabezado donde a la izquierda estan las secciones y a la derecha un buscador, el sistema de grillas funciona igual por fuera de `.columnas` pero sin padding a los costados.

***

## reset.scss
Reset de propiedades CSS.

***

## semantica.scss
Propiedades base para encabezados y textos.