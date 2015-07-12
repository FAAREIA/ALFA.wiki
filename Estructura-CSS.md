La estructura de los archivos CSS se divide en:
## bibliotecas
Aquí van los `.css` correspondientes a las bibliotecas utilizadas.

## modulos
Cada módulo es un bloque de código CSS reutilizable en el sitio.

## nucleo
Aquí se define la verdadera base del CSS.

## pantallas
Aquí van los <code>.scss</code> de cada pantalla. Si la misma posee multiples partes, se recomienda crear una subcarpeta y modularizarla.


***


Siguiendo la lógica de las carpetas, para empezar un proyecto primero es necesario definir las funciones, variables, mixins, grilla, colores, tipografías y la semántica en la carpeta "nucleo"; luego definir los estilos generales del sitio en "modulos" y finalmente crear las pantallas.