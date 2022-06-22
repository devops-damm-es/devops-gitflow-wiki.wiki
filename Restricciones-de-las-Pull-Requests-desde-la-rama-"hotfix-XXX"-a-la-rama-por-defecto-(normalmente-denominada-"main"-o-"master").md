Con la finalidad de resolver cualquier conflicto de merge (o de desarrollo) antes de incorporar cualquier corrección "urgente" a la rama por defecto, es imprescindible que la rama "hotfix/XXX" incorpore todos los cambios actuales de la rama por defecto (normalmente denominada "main" o "master"), realizando un merge con origen "main" y destino "hotfix/XXX".

Por tanto, si se intenta realizar una Pull Request desde "hotfix/XXX" a "main" sin que la rama de hotfix tenga todos los cambios de main:

![image](https://user-images.githubusercontent.com/87982355/174986161-4ee761d7-f9d7-4ee7-93a5-ba249ea23931.png)

Aparecerá el siguiente error en la Pull Request:

![image](https://user-images.githubusercontent.com/87982355/174989622-bc445524-5616-45cb-a892-9631d8c8fd8d.png)

Y, si entramos al detalle de la Github Action "Damm DevOps - Giflow pull request restriction / Verify Giflow pull request restriction (pull_request_restriction)":

![image](https://user-images.githubusercontent.com/87982355/174989742-660f458b-d339-4711-a7dd-c335038baf91.png)

Aparece el mensaje "Pull request is not allowed: Source branch has commits behind target branch".

Para solventar tal situación, se debe realizar un merge con origen "main" y destino "hotfix/XXX", tal y como aparece en el siguiente diagrama:

![image](https://user-images.githubusercontent.com/87982355/174991370-9f98ae2b-276e-4d89-a0dd-2ae4eba9d73e.png)
