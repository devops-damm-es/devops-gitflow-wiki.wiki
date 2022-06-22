En la metodología Gitflow, los orígenes y destinos de las Pull Requests están enfocados a proteger las ramas "develop" y la rama por defecto (normalmente denominada "main" o "master").

Por tanto, las combinaciones siguientes no están permitidas:

* De "feature/XXX" a la rama por defecto (normalmente denominada "main" o "master")
* De "hotfix/XXX" a "develop"
* De la rama por defecto (normalmente denominada "main" o "master") a "develop"

En el caso de realizar una Pull Request con alguna de las combinaciones anteriores, aparecerá el siguiente error en la Pull Request:

![image](https://user-images.githubusercontent.com/87982355/174976041-0e6c91dd-c608-4014-8f65-de4cd905a067.png)
