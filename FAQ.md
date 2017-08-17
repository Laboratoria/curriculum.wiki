## FAQ

* Cómo instalo las herramientas de verificación de estilo y estructura?

```sh
npm install
```

* Cómo actualizo el master de mi fork con los cambios más recientes de este repo?

```sh
# si todavía no has añadido este repo como `remote` lo puedes añadir así
git remote add upstream git@github.com:Laboratoria/curricula-js.git
# asegúrate de estar en `master`
git checkout master
# descarga cambios...
git pull upstream master
```

* Cómo actualizo mi rama (branch) con los cambios más recientes en `master`?

```sh
git checkout <mi-rama>
git merge master
```
