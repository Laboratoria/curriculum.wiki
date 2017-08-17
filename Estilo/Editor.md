# Editor de texto

La mayoría del contenido (pero no todo) se desarrolla en archivos de texto
plano. Para manejar archivos de texto (`.md`, `.js`, `.html`, ...) vas a
necesitar un editor de texto. Puedes usar tu editor favorito, y si todavía no
tienes uno te recomendamos [Atom](https://atom.io/).

Para definir y mantener convenciones de uso de espacios y otras características
configurables en un editor de texto el repo incluye un archivo
[`.editorconfig`](https://github.com/Laboratoria/curricula-js/blob/master/.editorconfig),
que es un estándar para manejar este tipo de convenciones. Más info en
[editorconfig.org](http://editorconfig.org/).

Esta configuración funciona con la mayoría de editores populares (si usas Atom
puedes instalar el plugin recomendado con el comando `apm install editorconfig`).

En resumen, las convenciones son:

* `indent_style = space`: Usar espacios en vez de `tabs`.
* `indent_size = 2`: Cada `tab` se representa con 2 espacios.
* `charset = utf-8`: Usar juego de caracteres `utf-8`.
* `trim_trailing_whitespace = true`: Borrar espacios al final de las líneas.
* `insert_final_newline = true`: Los archivos siempre deben terminar con una
  línea en blanco.
