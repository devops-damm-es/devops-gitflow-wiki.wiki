Con la finalidad de resolver cualquier conflicto de merge (o de desarrollo) antes de incorporar cualquier corrección "urgente" a la rama por defecto, es imprescindible que la rama "hotfix/XXX" incorpore todos los cambios actuales de la rama por defecto (normalmente denominada "main" o "master"), realizando un merge con origen "main" y destino "hotfix/XXX".

Por tanto, si se intenta realizar una Pull Request desde "hotfix/XXX" a "main" sin que la rama de hotfix tenga todos los cambios de main:

![image](https://user-images.githubusercontent.com/87982355/174986161-4ee761d7-f9d7-4ee7-93a5-ba249ea23931.png)


