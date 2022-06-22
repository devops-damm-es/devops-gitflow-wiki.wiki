En la metodología Gitflow, los orígenes y destinos de las Pull Requests están enfocados a proteger las ramas "develop" y la rama por defecto (normalmente denominada "main" o "master").

Por tanto, las combinaciones siguientes no están permitidas:

* De "feature/XXX" a la rama por defecto (normalmente denominada "main" o "master")
* De "hotfix/XXX" a "develop"
* De la rama por defecto (normalmente denominada "main" o "master") a "develop"

En el caso de realizar