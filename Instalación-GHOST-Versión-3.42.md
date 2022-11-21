**Pasos para Desplegar GHOST:**
1. Si no cuenta con una versión de Docker instalada en su maquina, deberá instalarla para desplegar la versión de GHOST 3.42:
    > https://www.docker.com/products/docker-desktop/

2. Una vez instalado Docker, siguiendo los pasos que el instalador establece, se verá la pantalla principal del aplicativo de la siguiente manera:

![image](https://user-images.githubusercontent.com/32427075/202938532-8b6266b1-18dc-473e-a18a-6134571ce6fa.png)

3. Posteriormente se deberá abrir una consola de comandos de acuerdo al sistema Operativo y ejecutar el siguiente comando:
    > Ejemplo Windows: docker run -d -e url=http://localhost:3001 -p 3001:2368 --name ghost_3.42 ghost:3.42

4. Se instalará mediante la linea de comandos la versión de Ghost, y posteriormente se visualizará en el contenedor docker

![image](https://user-images.githubusercontent.com/32427075/202939404-0950a020-00b7-4359-92f9-e4758a0b735d.png)

![image](https://user-images.githubusercontent.com/32427075/202939700-27ad81cb-f274-47aa-9063-06b9903ad789.png)

5. Se debe ingresar a la URL, generada por docker donde ha desplegado el aplicativo:

![image](https://user-images.githubusercontent.com/32427075/202940039-8603b6f1-8fa9-4f85-a472-a490769ffb4e.png)

Para nuestro ejemplo es: http://localhost:3001/

6. Ingresemos a la pagina de registro, para registrarnos como administradores en GHOST y poder llevar a cabo las pruebas Correspondientes:

¡ IMPORTANTE ! : Se debe crear el usuario bajo las siguientes credenciales, de lo contrario se deberá modificar el properties.json para las pruebas de KRAKEN con la información correspondiente.

- Email adress: **richardacevedo98@gmail.com**
- Password:    **0123456789**

![image](https://user-images.githubusercontent.com/32427075/202941511-ded7ee64-d9dd-42ef-b37d-3b67c941a307.png)

7. Por ultimo ya tendremos nuestra aplicacion GHOST en su version 3.42 instalado correctamente

![image](https://user-images.githubusercontent.com/32427075/202942099-26f785d9-ce53-4a5d-8e53-6989747d65db.png)

