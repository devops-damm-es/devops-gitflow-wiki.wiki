Con la finalidad de resolver cualquier conflicto de merge (o de desarrollo) antes de incorporar cambios a la rama "develop", es imprescindible que la rama "feature/XXX" incorpore todos los cambios actuales de "develop" (realizando un merge con origen "develop" y destino "feature/XXX").

Por tanto, si se intenta realizar una Pull Request desde "feature/XXX" a "develop" sin que la rama de feature tenga todos los cambios de develop:

![image](https://user-images.githubusercontent.com/87982355/174618695-c6783f66-fd75-44a6-aad1-4e9856331dce.png)

Aparecerá el siguiente error en la Pull Request:

![image](https://user-images.githubusercontent.com/87982355/174621118-fe60ae4b-94f2-4cbc-b2ff-45e71cf5ae0c.png)

Y, si entramos al detalle de la Github Action "Damm DevOps - Giflow pull request restriction / Verify Giflow pull request restriction (pull_request_restriction)":

![image](https://user-images.githubusercontent.com/87982355/174621481-27cee1c8-fd76-45a8-9d18-0c6ae29f1396.png)

Aparece el mensaje "Pull request is not allowed: Source branch has commits behind target branch".

Para solventar tal situación, se debe realizar un merge con origen "develop" y destino "feature/XXX", tal y como aparece en el siguiente diagrama:

![image](https://user-images.githubusercontent.com/87982355/174622956-1ecd28d1-f38d-4067-b1e4-bc1067f5ae80.png)
