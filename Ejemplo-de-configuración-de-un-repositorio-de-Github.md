# Nomenclatura de ramas

La configuración de las tres Github Actions implica que solamente pueden existir ramas con la nomenclatura anteriormente definida.

Por tanto, antes de configurar el repositorio, es necesario renombrar o borrar aquellas ramas que no cumplan con la nomenclatura.

# Revisión de permisos

Es necesario asegurar que el usuario con el que se accede al repositorio de Github tiene la posibilidad de acceder a la opción de "Settings".

Debe aparecer el siguiente icono en el listado de opciones (recuadro azul):

![image](https://user-images.githubusercontent.com/87982355/175907224-b8eee91d-17d4-4a08-ba81-b525e5d1a28c.png)

# Configuración del "Personal Access Token"

Para que las Github Actions puedan manipular el repositorio, es necesario configurar un "Secret" a nivel de "Actions". 

Para tal efecto, seleccionaremos la opción de "Settings". Seguidamente la opción de "Actions" (Hay que desplegar la opción de "Secrets").

Y presionaremos sobre "New repository secret". Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175908585-1dae9c1b-bec9-4896-885c-5e6391da4ea7.png)

Aparecerá la pantalla de "New secret". Escribiremos "ADMIN_PAT_TOKEN" en la opción de "Name" y, en la opción de "Value", el "Personal access token" del usuario propietario del repositorio. Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175909579-bf426196-7a84-401b-b548-985fe4775bc9.png)

Los permisos del "Personal access token" deben ser los siguientes. Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175911824-3fb186cd-aae1-440a-a564-d193589d9d8d.png)

# Configuración de las reglas de protección de las ramas

Para acceder a la opción de configuración de las reglas de protección de las ramas, seleccionaremos "Settings". Seguidamente la opción de "Branches". Adjunto captura:

![image](https://user-images.githubusercontent.com/87982355/175916151-75c730a7-c9bd-4ca2-9a9c-da0b3eff36af.png)

Se deberán configurar las siguientes reglas de protección en las siguientes ramas:

## Rama "develop"

