![image](https://user-images.githubusercontent.com/87982355/174274129-affac435-800b-4d5e-97f0-383f903d6e95.png)
***

Bienvenidos a la Wiki de Damm DevOps Gitflow.

En esta Wiki se explicará la metodología Gitflow a la que obliga el uso combinado de las tres Github Actions:

* [https://github.com/devops-damm-es/branch-naming-restriction](https://github.com/devops-damm-es/branch-naming-restriction)
* [https://github.com/devops-damm-es/pull-request-restriction](https://github.com/devops-damm-es/pull-request-restriction)
* [https://github.com/devops-damm-es/hotfix-branch-merge](https://github.com/devops-damm-es/hotfix-branch-merge)

Para tal efecto, empezaremos explicando brevemente [[qué es Gitflow y en qué casos está recomendado|¿Qué es Gitflow y en qué casos está recomendado?]] (hay mucha información por internet y no merece la pena profundizar) y sus [[beneficios|Beneficios de Gitflow]], siguiendo por, entrando ya en materia, la [[nomenclatura de ramas|Nomenclatura de ramas]] (controladas por las Github Actions).

En el caso que se realice una subida de una rama que no cumpla la nomenclatura, las Github Actions se encargarán de borrar del repositorio Git remoto la rama, manteniendo la rama en el repositorio Git local, donde se podrá renombrar o descartar. La rama no podrá volver a subirse al quedar invalidada.

A continuación, se explicará el concepto de [[solicitud de incorporación de cambios (o Pull Request)|Solicitud de incorporación de cambios (o Pull request)]] (también existe infinidad de información por internet).

En la metodología Gitflow, las Pull Requests tienen una serie de [[orígenes y destinos definidos|Orígenes y destinos de las Pull Requests]]. Y, mediante las Github Actions, se evitan [[orígenes y destinos no permitidos|Orígenes y destinos no permitidos en las Pull Requests]].

De cara a mantener la rama "develop" lo más estable posible, las Github Actions mantienen una serie de [[restricciones|Restricciones de las Pull Requests desde la rama "feature/XXX" a la rama "develop"]].

La rama "develop" normalmente será utilizada para desplegarse en entornos de integración (o INT). Esta rama, por su naturaleza, está recibiendo desarrollos de forma regular.

Una vez que en la rama "develop" están todos los desarrollos previstos de un Sprint (o de un proyecto, o de evolutivo, etc.) se debe realizar una rama de "release/XXX" para poder desplegar en los entornos de preproducción (PRE o UAT o QA, en función de la metodología de test que se realice). 

Igual que en las ramas de "feature/XXX", las ramas de "release/XXX" mantienen una serie de [[restricciones en las Pull Requests|Restricciones de las Pull Requests desde la rama "release XXX" a la rama por defecto (normalmente denominada "main" o "master")]] controladas por las Github Actions.

Y, para ir finalizado, nos queda la rama por defecto (normalmente denominada "main" o "master"), donde el compilado del código fuente contenido debe ser el mismo código que hay en producción (en el caso que el código fuente deba compilarse).

La rama por defecto permite Pull Requests desde las ramas "release/XXX", "develop" o "hotfix/XXX". Esta última, con una serie de [[restricciones|Restricciones de las Pull Requests desde la rama "hotfix/XXX" a la rama por defecto (normalmente denominada "main" o "master")]] gestionadas por las Github Actions.

En la metodología Gitflow, la rama "develop" siempre debe contener todos los desarrollos de la rama por defecto, junto con el desarrollo pendiente. Y, para poder cumplir esta premisa, cuando se realiza un merge desde "hotfix/XXX" a la rama por defecto, las Github Actions realizan una [[maniobra para poder cumplirla|Recomposición de la rama "develop" cuando se realiza un merge desde la rama "hotfix XXX" hacia la rama por defecto]].