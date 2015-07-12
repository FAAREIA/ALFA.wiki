## constante.svg
Aquí van todos los íconos e imágenes vectoriales que posea el sitio.
* La implementación del sprite de SVG esta dada por `<use>` y `<symbol>`.
* La biblioteca [SVG for Everybody](https://github.com/jonathantneal/svg4everybody) debe ser incluida para que se renderizen los vectores del sprite.
* Los vectores con degradé no pueden estar en `constante.svg` y deben ser un archivo `svg` propio, ya que aún hoy en día hay navegadores que no llaman al degradé desde el sprite.

***

## favicon.svg
Si bien hoy en día casi ningun navegador lo soporta, los que si lo hacen deberían aprovecharlo.