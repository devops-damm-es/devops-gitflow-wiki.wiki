Con la finalidad de conseguir versiones inmutables del software entre los diferentes entornos (INT, UAT o QA o PRE y PRO), no se permite realizar commits sobre la rama "release/XXX".

Por tanto, si se intenta realizar una Pull Request desde "release/XXX" a "main" (o "master") y la rama "release/XXX" tiene commits que no están en la rama "develop":