Por defecto se incluyen los módulos base de un sitio.

## boton.scss
Aquí se definen los estilos de los botones del sitio e inicialmente el botón `.cerrar`, el cual semánticamente se recomienda que sea `button[type="button"].cerrar>(svg>use[xlink:href="img/constante.svg#cruz"])+{ Cerrar}`

## emergente.scss
Aquí se define el estilo de un bloque emergente, como por ejemplo un formulario o una imagen.

Lo requerido por un bloque emergente es:
* Incluir el archivo `constante.js` el cual posee el código del emergente.
* Un botón `<button type="button" data-emergente="ID">Lorem</button>`.
* Un div con la siguiente estructura: `<div class="emergente" data-emergente="ID"><div><p>Lorem ipsum.</p><button type="button" class="cerrar"><svg><use xlink:href="img/constante.svg#cruz"/></svg> Cerrar</button></div></div>`

_En caso de requerir algo más complejo, como la agrupación de imágenes deben bajar un plugin._

## formulario.scss
Aquí se definen los estilos de un formulario.

Adicionalmente también se define:
* En las primeras línea del CSS se toma como base de que cada grupo de `label` + `input` va estar agrupado dentro de un `div`.
* La descripción de un input va como `.descripcion`.
* La clase `.campo` simula un input
* Para poder estilizar un `input[type="file"]` deben incluir el archivo `input-file.js` y respetar la siguiente estructura `<div class="campo input-file" data-archivo=""><input type="file" accept="image/*"></div>`

## impresion.scss
Aquí se definen los detalles a corregir cuando se imprime el sitio.

## isologotipo.scss
Aquí se define el logo del sitio. La semántica correcta con o sin `<a>` es: `<h1><a href="/"><svg><use xlink:href="img/constante.svg#logo"/></svg> Documento</a></h1>`

## legales.scss
Aquí se define el estilo de los legales, habitualmente ubicados al pie del sitio.

## lista.scss
Aquí se definen los estilos de listados en el sitio.

## mensaje.scss
Aquí se define el estilo de un mensaje.
* La clase `.fixed` es para que el mensaje quede sobre el sitio.</p>
* Las clases `.alerta` `.error` `.satisfactorio` son para los distintos tipos de mensaje.
* La estructura a seguir es: `<div class="mensaje error fixed"><p>Ut enim ad minim veniam.</p><button type="button" class="cerrar"><svg><use xlink:href="img/constante.svg#cruz"/></svg> Cerrar</button></div>`
* Para que el botón cerrar funcione, deben incluir el archivo `constante.js`

## nav.scss
Aquí se definen los estilos de los distintos bloques de navegación, como el `<nav>` principal del sitio o el listado de links del footer.

Para hacer funcionar el menú responsivo es necesario:
* Deben incluir el archivo `constante.js`, el cual pone y saca `.abierta`
* Tiene que haber un botón `<button type="button" class="menu-responsivo"><span>Abrir o cerrar menú</span></button>`
* Deben respetar la semántica de la navegación principal: `<nav><ul><li><a href="#">Sección</a></li><li><a href="#">Sección</a></li></ul></nav>`

## paginado.scss
Aquí se definen los estilos de paginación. Por defecto se incluye una página de formas como en un slideshow, y una de números.

La semántica a seguir es: `<ol class="paginado formas"><li><button type="button" class="activo">1</button></li><li><button type="button">2</button></li><li><button type="button">3</button></li></ol>`

## publicidad.scss
Aquí se definen los estilos de las publicidades del sitio.

## redes-sociales.scss
Aquí se definen los estilos de todos los bloques de redes sociales del sitio.

Inicialmente se define la siguiente estructura: `<ul class="redes-sociales"><li class="facebook"><a href="#" target="_blank"><svg><use xlink:href="img/constante.svg#iso-facebook"/></svg> Facebook</a></li><li class="twitter"><a href="#" target="_blank"><svg><use xlink:href="img/constante.svg#iso-twitter"/></svg> Twitter</a></li></ul>`
**Mediante las variables iniciales se define la clase del `<li>` y el color y ancho del `<svg>`. En caso de que en un bloque del sitio los iconos tengan otro tamaño, las variables iniciales no van servir.**

## slideshow.scss
Aquí se definen los estilos de un slideshow.

La estructura a respetar es: `.slideshow > ol.slides + ol.paginado.formas + button.anterior[type="button"] + button.siguiente[type="button"]`

## solo-lectura.scss
Clase a utilizar para elementos que semánticamente deben estar pero visualmente no.

## svg.scss
Configuración óptima para un svg.

`.inline` es de utilidad para iconos con texto al costado.
			
## tabla.scss
Aquí se definen los estilos para las tablas.

## video.scss
Aquí se definien los esilos para los videos y 2 clases de utilidad, `.video-fondo` para poner de fondo un video y `.video-responsivo` para hacer responsivo un video 4:3 o 16:9.