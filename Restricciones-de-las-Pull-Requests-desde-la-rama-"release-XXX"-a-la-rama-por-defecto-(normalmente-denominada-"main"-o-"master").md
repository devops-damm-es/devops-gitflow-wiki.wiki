Con la finalidad de conseguir versiones inmutables del software entre los diferentes entornos (INT, UAT o QA o PRE y PRO), no se permite realizar commits sobre la rama "release/XXX".

Por tanto, si se intenta realizar una Pull Request desde "release/XXX" a "main" (o "master") y la rama "release/XXX" tiene commits que no están en la rama "develop":

![image](https://user-images.githubusercontent.com/87982355/174752688-93631312-f7b0-49d2-aff8-9492366c93b9.png)

Aparecerá el siguiente error en la Pull Request:

![image](https://user-images.githubusercontent.com/87982355/174801162-15528ffb-e5c4-4d89-81e7-f717f50af46b.png)

Y, si entramos al detalle de la Github Action "Damm DevOps - Giflow pull request restriction / Verify Giflow pull request restriction (pull_request_restriction)":

![image](https://user-images.githubusercontent.com/87982355/174801337-0863a90b-f63b-4733-8afe-125647c0e255.png)

Aparece el mensaje "Pull request is not allowed: Release branch has commits that not in develop branch".

Si el commit se considera importante y se debe incorporar al desarrollo, se recomienda crear una nueva rama "feature/XXX" a partir de la rama "release/XXX" y seguir el ciclo de Gitflow.

Se recomienda borrar la rama "release/XXX" para evitar posibles confusiones.