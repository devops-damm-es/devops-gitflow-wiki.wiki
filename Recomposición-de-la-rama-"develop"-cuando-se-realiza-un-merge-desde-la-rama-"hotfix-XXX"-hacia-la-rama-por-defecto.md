Cuando se realiza un merge desde la rama "hotfix/XXX" hacia la rama por defecto (normalmente denonimada "main" o "master"), es necesario recomponer la rama "develop" para que siga conteniendo todos los desarrollos de la rama por defecto.

Esta tarea de recomposición de la rama "develop" la realiza automáticamente las Github Actions.

Los pasos que realizan las Github Actions al detectar un merge de una rama "hotfix/XXX" en la rama por defecto son:

* Renombrar la actual rama "develop" a "feature/Develop_branch_until_hotfix_[XXX]_[marca de fecha/hora]"
* Crear una nueva rama "develop" a partir de la rama por defecto

La intención de crear la rama "feature/Develop_branch_until_hotfix_[XXX]_[marca de fecha/hora]" es para dejar claro que los desarrollos anteriormente probados y que ya estaban en develop deben integrarse con la nueva rama develop y verificar así su compatibilidad de merge y de funcionalidad.

Por tanto, pasamos de éste escenario:

![image](https://user-images.githubusercontent.com/87982355/175027764-ebc7a6c2-8888-4284-a1c3-9305138873e9.png)

A éste otro escenario:

![image](https://user-images.githubusercontent.com/87982355/175030510-1dcc73e0-3dd2-4e2f-a5cb-7c38ecdd85e7.png)

Las Pull Requests con destino la rama de "develop" pasan a tener como destino la rama "feature/Develop_branch_until_hotfix_[XXX]_[marca de fecha/hora]".

Por tanto, partiendo de la siguiente Pull Request:

![image](https://user-images.githubusercontent.com/87982355/175039251-6d663c8a-ab09-41c4-b5ab-7ff4463b6c77.png)

La Pull Request se actualiza de la siguiente forma:

![image](https://user-images.githubusercontent.com/87982355/175041127-0ba2e0d0-7f91-46eb-867a-9b89efdd7f43.png)

# ¿En qué situación quedan las ramas de "release/XXX"?

Hay dos situaciones:

* Ramas de "release/XXX" cuyos commits estén incluidos dentro de la rama por defecto actual.
* Ramas de "release/XXX" que partan de desarrollos nuevos incluidos en "develop" pero no mergeados en la rama por defecto.

Para el primer caso, las ramas de "release/XXX" no quedarán afectadas.

Para el segundo caso, las ramas de "release/XXX" no podrán incorporarse a la rama por defecto actual y deberán reconstruirse a partir de la nueva rama de develop y la rama "feature/Develop_branch_until_hotfix_[XXX]_[marca de fecha/hora]".

En todo caso, si se realizase una Pull Request con origen una rama de "release/XXX" del segundo caso y destino la rama por defecto, se mostraría un error al no incorporar el nuevo desarrollo mergeado en la rama por defecto.

Entonces, partiendo de la siguiente Pull Request:

![image](https://user-images.githubusercontent.com/87982355/175039922-6c4695d1-a50f-4805-8103-aca431be34a4.png)

La Pull Request queda de la siguiente forma:

![image](https://user-images.githubusercontent.com/87982355/175041545-22222e79-b0ad-4104-87ce-794fbe69e661.png)

Y, aún intentado resolver el error desde la rama por defecto hasta la rama de "release/XXX", seguirá apareciendo un error:

![image](https://user-images.githubusercontent.com/87982355/175046614-692b199d-e32a-4ee6-8bbf-90cf8729882f.png)

Y, si entramos al detalle de la Github Action "Damm DevOps - Giflow pull request restriction / Verify Giflow pull request restriction (pull_request_restriction)":

![image](https://user-images.githubusercontent.com/87982355/175046838-70580b1c-5396-47e9-97c9-7e098d58a023.png)

Aparece el mensaje "Pull request is not allowed: Release branch has commits that not in develop branch".