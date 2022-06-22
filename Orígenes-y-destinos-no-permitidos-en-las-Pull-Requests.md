En la metodología Gitflow, los orígenes y destinos de las Pull Requests están enfocados a proteger las ramas "develop" y la rama por defecto (normalmente denominada "main" o "master").

Por tanto, las combinaciones siguientes no están permitidas:

* De "feature/XXX" a la rama por defecto (normalmente denominada "main" o "master")
* De "hotfix/XXX" a "develop"
* De la rama por defecto (normalmente denominada "main" o "master") a "develop"

En el caso de realizar una Pull Request con alguna de las combinaciones anteriores, aparecerá el siguiente error en la Pull Request:

![image](https://user-images.githubusercontent.com/87982355/174976041-0e6c91dd-c608-4014-8f65-de4cd905a067.png)

Y, si entramos al detalle de la Github Action "Damm DevOps - Giflow pull request restriction / Verify Giflow pull request restriction (pull_request_restriction)":

![image](https://user-images.githubusercontent.com/87982355/174976212-999ffdfa-bbe5-4da2-984b-07b97aac34d7.png)

Aparece el mensaje "Pull request is not allowed: Git pull request between source and target branches is not allowed".

Por otro lado, si que se permite realizar Pull Requests entre features o entre hotfixes.