Pasos a seguir para configurar un repositorio de Github:

# 1. Revisión de la nomenclatura de ramas

La configuración de las tres Github Actions implica que solamente pueden existir ramas con la nomenclatura anteriormente definida.

Por tanto, antes de configurar el repositorio, es necesario renombrar o borrar aquellas ramas que no cumplan con la nomenclatura.

# 2. Revisión de permisos

Es necesario asegurar que el usuario con el que se accede al repositorio de Github tiene la posibilidad de acceder a la opción de "Settings".

Debe aparecer el siguiente icono en el listado de opciones (recuadro azul):

![image](https://user-images.githubusercontent.com/87982355/175907224-b8eee91d-17d4-4a08-ba81-b525e5d1a28c.png)

# 3. Configuración de las Pull Requests

Para que las tres Github Actions funcionen, es imprescindible desactivar las opciones de "squash merging" y de "rebase merging".

Para tal efecto, seleccionaremos la opción de "Settings". Seguidamente la opción de "General".

En el apartado de "Pull Requests", seleccionaremos "Allow merge commits" y desactivaremos las opciones de "Allow squash merging" y "Allow rebase merging". Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175919331-e7488716-5c1b-4ea1-ab89-422d9afa8f1a.png)

# 4. Configuración del "Personal Access Token"

Para que las Github Actions puedan manipular el repositorio, es necesario configurar un "Secret" a nivel de "Actions". 

Para tal efecto, seleccionaremos la opción de "Settings". Seguidamente la opción de "Actions" (Hay que desplegar la opción de "Secrets").

Y presionaremos sobre "New repository secret". Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175908585-1dae9c1b-bec9-4896-885c-5e6391da4ea7.png)

Aparecerá la pantalla de "New secret". Escribiremos "ADMIN_PAT_TOKEN" en la opción de "Name" y, en la opción de "Value", el "Personal access token" del usuario propietario del repositorio. Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175909579-bf426196-7a84-401b-b548-985fe4775bc9.png)

Los permisos del "Personal access token" deben ser los siguientes. Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175911824-3fb186cd-aae1-440a-a564-d193589d9d8d.png)

# 5. Añadir Github Actions

Las Github Actions son archivos YAML donde se especifica la ejecución de una serie de acciones según el evento que suceda en el repositorio.

Para añadir las tres Github Actions:

* Crear una rama "feature/Add_Github_Actions" a partir de la rama "develop".
* Añadir los ficheros siguientes a la carpeta raíz ".github/workflows" (Generar las carpetas si no están generadas):
  * [branch-naming-restriction.yml](https://raw.githubusercontent.com/devops-damm-es/devops-gitflow-wiki/main/.github/workflows/branch-naming-restriction.yml)
  * [hotfix-branch-merge.yml](https://raw.githubusercontent.com/devops-damm-es/devops-gitflow-wiki/main/.github/workflows/hotfix-branch-merge.yml)
  * [pull-request-restriction.yml](https://raw.githubusercontent.com/devops-damm-es/devops-gitflow-wiki/main/.github/workflows/pull-request-restriction.yml)
* El resultante final debería quedar así (Adjunto captura de la estructura de ficheros):
  * ![image](https://user-images.githubusercontent.com/87982355/175950506-5dc3d527-3565-4280-aafb-1e48899bf271.png)
* Realizar una Pull Request (o un merge directo) con origen "feature/Add_Github_Actions" y destino "develop"
* Realizar una Pull Request (o un merge directo) con origen "develop" y destino la rama por defecto del repositorio (normalmente denominada "main" o "master").

# 6. Configuración de las reglas de protección de las ramas

Para acceder a la opción de configuración de las reglas de protección de las ramas, seleccionaremos "Settings". Seguidamente la opción de "Branches". Adjunto captura (ejemplo de cómo debería quedar al finalizar la configuración):

![image](https://user-images.githubusercontent.com/87982355/175916151-75c730a7-c9bd-4ca2-9a9c-da0b3eff36af.png)

Se deberán configurar las siguientes reglas de protección en las siguientes ramas:

## Rama "develop"

* Branch name pattern: _develop*_
* Require a pull request before merging: _Si_
* Require approvals: _Si_
* Required number of approvals before merging: _1_
* Dismiss stale pull request approvals when commits are pushed: _Si_
* Require review from Code Owners: _No_
* Require status checks to pass before merging: _Si_
* Require branches to be up to date before merging: _Si_
* Search for status checks in the last week for this repository: _Verify Gitflow pull request restriction_
* Require conversation resolution before merging: _Si_
* Require signed commits: _No_
* Require linear history: _No (Desactivado)_
* Require deployments to succeed before merging: _No_
* Include administrators: _No_
* Allow force pushes: _No_
* Allow deletions: _No_

## Rama por defecto (normalmente denominada "main" o "master")

* Branch name pattern: _main (o master)_
* Require a pull request before merging: _Si_
* Require approvals: _Si_
* Required number of approvals before merging: _1_
* Dismiss stale pull request approvals when commits are pushed: _Si_
* Require review from Code Owners: _No_
* Require status checks to pass before merging: _Si_
* Require branches to be up to date before merging: _Si_
* Search for status checks in the last week for this repository: _Verify Gitflow pull request restriction_
* Require conversation resolution before merging: _Si_
* Require signed commits: _No_
* Require linear history: _No (Desactivado)_
* Require deployments to succeed before merging: _No_
* Include administrators: _No_
* Allow force pushes: _No_
* Allow deletions: _No_

## Ramas "feature/XXX"

* Branch name pattern: _feature/**_
* Require a pull request before merging: _No_
* Require status checks to pass before merging: _No_
* Require conversation resolution before merging: _No_
* Require signed commits: _No_
* Require linear history: _No (Desactivado)_
* Require deployments to succeed before merging: _No_
* Include administrators: _No_
* Allow force pushes: _No_
* Allow deletions: _Si_

## Ramas "release/XXX"

* Branch name pattern: _release/**_
* Require a pull request before merging: _No_
* Require status checks to pass before merging: _No_
* Require conversation resolution before merging: _No_
* Require signed commits: _No_
* Require linear history: _No (Desactivado)_
* Require deployments to succeed before merging: _No_
* Include administrators: _No_
* Allow force pushes: _No_
* Allow deletions: _Si_

## Ramas "hotfix/XXX"

* Branch name pattern: _hotfix/**_
* Require a pull request before merging: _No_
* Require status checks to pass before merging: _No_
* Require conversation resolution before merging: _No_
* Require signed commits: _No_
* Require linear history: _No (Desactivado)_
* Require deployments to succeed before merging: _No_
* Include administrators: _No_
* Allow force pushes: _No_
* Allow deletions: _Si_