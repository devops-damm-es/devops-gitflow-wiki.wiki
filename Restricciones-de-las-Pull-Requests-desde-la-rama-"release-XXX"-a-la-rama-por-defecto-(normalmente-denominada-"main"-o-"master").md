Con la finalidad de conseguir versiones inmutables del software entre los diferentes entornos (INT, UAT o QA o PRE y PRO), no se permite realizar commits sobre la rama "release/XXX".

Por tanto, si se intenta realizar una Pull Request desde "release/XXX" a "main" (o "master") y la rama "release/XXX" tiene commits que no están en la rama "develop":

![image](https://user-images.githubusercontent.com/87982355/174752688-93631312-f7b0-49d2-aff8-9492366c93b9.png)
