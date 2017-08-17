# Markdown

[Markdown](https://daringfireball.net/projects/markdown/syntax), en particular
[GitHub Flavored Markdown](https://guides.github.com/features/mastering-markdown/)
es el formato más común en la currícula. Si no estás familiarizada con Markdown,
acá tienes un
[Cheat Sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
muy útil.

Para facilitar la chamba de validar las convenciones a nivel de Markdown, el
repo incluye una _tarea_ que verifica el _estilo_ del Markdown usando un linter.
Esta tarea se ejecuta automáticamente al enviar un pull request (via Travis CI).
Alternativamente, también la puedes ejecutar directamente en tu copia local.
Para esto hay dos opciones:

1. Instalar las dependencias del repo con `npm` (asume que tienes Node.js
   instalado).

   ```sh
   npm install
   npm run test
   ```

2. Usar el linter directamente sobre los archivos o carpetas que te interesen.

   ```sh
   npm install -g Laboratoria/mdlint
   ```

   ```sh
   mdlint README.md
   ...
   mdlint 09-paradigms/README.md
   ...
   ```

   ```sh
   mdlint 09-paradigms -v
   ```
