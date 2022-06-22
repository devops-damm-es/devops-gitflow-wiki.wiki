Cuando se realiza un merge desde la rama "hotfix/XXX" hacia la rama por defecto (normalmente denonimada "main" o "master"), es necesario recomponer la rama "develop" para que siga conteniendo todos los desarrollos de la rama por defecto.

Esta tarea de recomposición de la rama "develop" la realiza automáticamente las Github Actions.

Los pasos que realizan las Github Actions al detectar un merge de una rama "hotfix/XXX" en la rama por defecto son:

* Renombra la actual rama "develop" a "feature/Develop_branch_until_hotfix_[XXX]_[marca de fecha/hora]"
* Crea una nueva rama "develop" a partir de la rama por defecto

