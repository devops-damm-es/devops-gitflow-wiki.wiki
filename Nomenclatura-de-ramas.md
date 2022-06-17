# main (o master)

Rama principal del desarrollo donde el compilado del código fuente contenido debe ser el mismo código que hay en producción (en el caso que el código fuente deba compilarse).

# develop

Rama donde se integrarán los diferentes desarrollos (realizados en las ramas "feature/XXX") ya finalizados.

En función de la tecnología, el código fuente contenido se desplegará en el entorno de integración "INT".

# feature/XXX

Rama donde se realizan las nuevas funcionalidades.

Deben partir de la rama "develop".

Como buena práctica, la nomenclatura debe ser descriptiva (añadiendo la referencia a la User Story. Ejemplo: "feature/STRY001_Nueva_funcionalidad")

En función de la tecnología, el código fuente contenido se desplegará en el entorno de desarrollo "DEV".

# release/XXX

Rama utilizada para realizar una marca en la rama "develop", a modo de corte para una entrega próxima.

No se deben realizar commits en las ramas de release.

Deben partir de la rama "develop".

Como buena práctica, la nomenclatura debe ser descriptiva (añadiendo una referencia a la Demanda, Épica o User Story. Ejemplo: "release/DMND001_Nueva_demanda")

En función de la tecnología, el código fuente contenido se desplegará en el entorno de preproducción "PRE" (o "UAT").

# hotfix/XXX

Rama utilizada para realizar una corrección “urgente” en producción en el caso que la rama "develop" contenga desarrollos que la hagan estar por delante de la rama "main" (o "master").

Deben partir de la rama "main" (o "master").

Como buena práctica, la nomenclatura debe ser descriptiva (añadiendo la referencia a la User Story o Incidencia. Ejemplo: "hotfix/INC001_Nueva_incidencia")