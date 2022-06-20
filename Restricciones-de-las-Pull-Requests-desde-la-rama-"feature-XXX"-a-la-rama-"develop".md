Con la finalidad de resolver cualquier conflicto de merge antes de incorporar cambios a la rama "develop", es imprescindible que la rama "feature/XXX" incorpore todos los cambios actuales de "develop" (realizando un merge con origen "develop" y destino "feature/XXX").

Por tanto, si se intenta realizar una Pull Request desde "feature/XXX" a "develop" sin que la rama de feature tenga todos los cambios de develop:

![image](https://user-images.githubusercontent.com/87982355/174618695-c6783f66-fd75-44a6-aad1-4e9856331dce.png)

Aparecerá el siguiente error