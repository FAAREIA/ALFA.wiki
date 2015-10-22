Por defecto se incluyen los siguientes módulos:

## animacion.scss
Aquí se definen las animaciones del sitio.

***

## articulo.scss
Aquí se definen los estilos de los tipos de artículo del sitio.

***

## boton.scss
Aquí se definen los estilos de los botones del sitio e inicialmente el botón `.cerrar`, el cual semánticamente se recomienda que sea `button[type="button"].cerrar>(svg>use[xlink:href="img/constante.svg#cruz"])+{ Cerrar}`

***

## emergente.scss
Aquí se define el estilo de un bloque emergente, como un formulario o una imagen.

Lo requerido para su funcionamiento es:
* Incluir el archivo `constante.js`.
* Un botón `button[type="button"][data-emergente="ID"]{Texto}`.
* Un contenedor con la siguiente estructura: `.emergente[data-emergente="ID"]>div>p{Texto de ejemplo}+button[type="button"].cerrar>(svg>use[xlink:href="img/constante.svg#cruz"])+{ Cerrar}`

_En caso de requerir algo más complejo como agrupar y navegar entre imágenes deben bajar un plugin._

***

## formulario.scss
Aquí se definen los estilos de un formulario y lo siguiente:
* Cada grupo de `label + input / select / textarea` va estar contenido dentro de un `div`.
* Las descripciones van como `.descripcion`.
* `.campo` simula un `input`.
* Para poder estilizar un `input[type="file"]` deben incluir el archivo `input-file.js` y respetar la siguiente estructura `div>label{Subir archivo}+.campo.input-file[data-archivo="Seleccione un archivo..."]>input[type="file"]`

***

## impresion.scss
Aquí se definen los ajustes para una impresión.

***

## isologotipo.scss
Aquí se define el logo del sitio. La semántica correcta con o sin `a` es: `h1>a[href="/"]>(svg>use[xlink:href="img/constante.svg#logo"])+{ Documento}`

***

## legales.scss
Aquí se define el estilo de los legales, habitualmente ubicados al pie del sitio con `small`.

***

## lista.scss
Aquí se definen los estilos de los listados en el sitio.

***

## mensaje.scss
Aquí se definen los estilos de los mensajes.
* `.alerta`, `.error` y `.satisfactorio` son para los distintos tipos de mensaje.
* `.fixed` es para que el mensaje quede sobre el sitio.
* La estructura a seguir es `.mensaje.error.fixed>p{Texto de ejemplo}+button[type="button"].cerrar>(svg>use[xlink:href="img/constante.svg#cruz"])+{ Cerrar}`
* Para que el botón de cerrar funcione, deben incluir el archivo `constante.js`

***

## nav.scss
Aquí se definen los estilos de los distintos bloques de navegación, como el `nav` principal del sitio o el listado de links del footer.

Para hacer funcionar el menú responsivo es necesario:
* Incluir el archivo `constante.js` el cual pone y saca `.abierta`
* Un botón `button[type="button"].menu-responsivo>span{Abrir o cerrar menú}`
* Respetar la semántica de la navegación principal: `nav>ul>li>a{Sección}*2`

***

## paginado.scss
Aquí se definen los estilos de paginación. Por defecto se incluye una paginado de formas como en un slideshow y uno de números. La semántica a seguir se deduce del archivo.

***

## publicidad.scss
Aquí se definen los estilos de las publicidades del sitio.

***

## redes-sociales.scss
Aquí se definen los estilos de todos los bloques de redes sociales del sitio.

* La estructura a respetar es: `ul.redes-sociales>li.facebook>a[href="#"][target="_blank"]>(svg>use[xlink:href="img/constante.svg#iso-facebook"])+{ Facebook}`.
* En el mapa se define la clase (key), de la cual también se desprende el fondo, y ancho del `svg` (valor). En caso de que haya un segundo bloque de redes sociales con otros tamaños, el loop inicial no va a servir excepto que modifiquen el mapa y el loop.

***

## slideshow.scss
Aquí se definen los estilos de un slideshow.

La estructura a respetar es: `.slideshow > .slides + .paginado.formas + button.anterior[type="button"] + button.siguiente[type="button"]`

***

## solapas.scss
Aquí se define el estilo de las solapas, las cuales dividen grupos de contenidos.

Lo requerido para su funcionamiento es:
* Incluir el archivo `solapas.js`.
* Una navegación con botones: `nav.solapas>ul>li>button[type="button"][data-solapa="ID-1"].activa{Solapa #1}`
* Un contenedor con bloques de contenido agrupados: `.solapas>section[data-solapa="ID-1"].activa>h2.solo-lectura{Solapa #1}+p{Lorem ipsum...}`

Tengan en cuenta que `.activa` solo va para la solapa inicialmente visible y que el `h2` puede ser otro `h#` dependiendo de la semántica.

_En caso de requerir algo más complejo deben bajar un plugin._

***

## solo-lectura.scss
Clase a utilizar para elementos que semánticamente deben estar pero visualmente no.

***

## svg.scss
Configuración óptima para un svg. También se define `.inline`.

***
		
## tabla.scss
Aquí se definen los estilos para las tablas.

***

## tooltip.scss
Aquí se define el estilo de un tooltip simple.
* La estructura a respetar es: `.tooltip.superior[data-tooltip="Texto de ejemplo"]{Lorem ipsum}`.
* Las clases para posicionar el tooltip son: `.superior`, `derecha`, `inferior` e `izquierda`.

_En caso de necesitar algo más complejo, como un tooltip con foto, título y texto, deberán maquetarlo y estilizarlo._

***

## video.scss
Aquí se definien los estilos para los videos mediante dos clases:
* `.video-fondo` para poner de fondo un video
* `.video-responsivo` para hacer responsivo un video 4:3 o 16:9.