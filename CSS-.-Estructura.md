La estructura de los archivos CSS se divide en las siguientes carpetas.

**Es importante destacar que las propiedades con el valor `0px`, `c("negro")` y `c("blanco")`, estan pensadas para que las definan en base al diseño a seguir. Existen algunas propiedades definidas, como en el módulo de `mensaje.scss`, pero la idea es que también las cambien.**
## bibliotecas
Aquí van los estilos correspondientes a las bibliotecas utilizadas.

## modulos
Cada módulo es un bloque de código CSS reutilizable en el sitio.

## nucleo
Aquí se define la verdadera base del CSS como funciones, variables, mixins, grilla, colores, tipografías, maqueta y semántica.

## pantallas
Aquí van los <code>.scss</code> de cada pantalla. Si la misma posee multiples partes, se recomienda crear una subcarpeta y modularizarla.

## beta.scss
Contiene la versión de ALFA, la del CSS del proyecto y la de SASS. Importa todos los `.scss` y deja un espacio en donde poner ajustes de máxima urgencia.

## SASS - Compressed.bat
En usuarios Windows, al ejecutar el archivo se generará el CSS minificado.

## SASS - Watch.bat
En usuarios Windows, al ejecutar el archivo, SASS ya estará atento a las actualizaciones.

***

Siguiendo la lógica de las carpetas, para empezar un proyecto primero es necesario definir "nucleo", luego los estilos generales del sitio en "modulos" y finalmente crear las pantallas.