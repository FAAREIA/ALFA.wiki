Por defecto se incluyen los módulos base de un sitio.

## boton.scss
Aquí se definen los estilos de los botones del sitio.

La semántica correcta para el botón cerrar es: `<button type="button" class="cerrar"><svg><use xlink:href="img/constante.svg#cruz"/></svg> Cerrar</button>`

## emergente.scss
Aquí se define el estilo de un bloque emergente, como por ejemplo un formulario o una imagen.

Lo requerido por un bloque emergente es:
* Incluir el archivo `constante.js` el cual posee el código del emergente.
* Un botón `<button type="button" data-emergente="ID">Lorem</button>`.
* Un div con la siguiente estructura: `<div class="emergente" data-emergente="ID">`
	`<div>`
		`<p>Lorem ipsum.</p>`
		`<button type="button" class="cerrar"><svg><use xlink:href="img/constante.svg#cruz"/></svg> Cerrar</button>`
	`</div>`
`</div>`
En caso de requerir algo más complejo, deben bajar un plugin como el colorbox.</p>