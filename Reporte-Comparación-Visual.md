# Semana 6

## Reporte Comparación visual.

Con el fin de realizar la comparación visual de cada uno de los pasos generados de una versión a otra se ha realizado una modificación al reporte inicial generado por la aplicación Resemblejs, que permite realizar la comparación de imágenes inicialmente tomadas haciendo uso de la aplicación playwright.

Por tanto, se realizo una modificación con el fin de dada las 2 rutas de las imágenes a compara de las versiones en proceso de regresión visual, A aplicación lee la estructura de carpetas y archivos, con este insumo realiza la construcción del reporte html comparando de cada escenario el paso a paso realizado.

Para llevar a cabo esta ejecución debemos cumplir con las siguientes premisas.

1. Ubicar el directorio donde se han generado las imágenes tomadas de cada versión. Como se ha indicado an pasos anteriores para ejecución de los escenarios de cada herramienta. un ejemplo de esta estructura es la siguiente.

![image](https://user-images.githubusercontent.com/111307672/202924058-15262c74-ea35-49fd-b709-0885c0fb72a2.png)

Una vez termine la ejecución veremos algo lo siguiente.
![image](https://user-images.githubusercontent.com/111307672/202926674-e5bcef64-e2dc-474a-8f2d-48d6291aecd5.png)

El proceso anterior generara una carpeta con un consecutivo en la carpeta "result", del proyectó. Creara una carpeta por cada ejecución que hagamos.
![image](https://user-images.githubusercontent.com/111307672/202926763-74115b63-2761-4284-bfb1-df59f5bbe526.png)

Una forma facil de llegar a este reporte es danco clic derecho encima de la carpeta generado y luego dando clic en la opcion "Mostrar en el explorador de archivos"
![image](https://user-images.githubusercontent.com/111307672/202926802-0ddaba40-5667-4503-a613-3b276a557cd2.png)





Esta imagen podemos identificar la carpeta "screenshots" en la raíz del proyecto allí es donde la ejecución de las pruebas por ejemplo con "Kranken", a dejado depositaba nuestras screenshots de cada paso, identifiado con la versión en la aplicación objeto de las pruebas en este caso Ghost versiones (3.42) y (5.22.10).
![image](https://user-images.githubusercontent.com/111307672/202924324-de5dcb3a-922d-4833-aea7-05f5d2225df5.png)

Si ingresamos a una de las versiones encontraremos los subdirectorios con las funcionalidades en pruebas. Ejemplo (Member, Post, Page, Tags ..)

![image](https://user-images.githubusercontent.com/111307672/202924595-274acafb-31c9-4c01-b0d0-328352d26299.png)

Y dentro de cada una de estas encontramos los escenarios generados para cada funcionalidad. Ejemplo (CreateMember, CreateMemberIncorrect)

![image](https://user-images.githubusercontent.com/111307672/202924694-27d0dbdc-06fe-4538-a19f-a262ec7a86af.png)

Por ultimo, dentro de estos encontramos las imágenes que se van a comparar.
![image](https://user-images.githubusercontent.com/111307672/202924991-1a7e415b-ac80-49ed-8f6e-fe94f7222600.png)

## Ejecutar Reporte

Para esto una vez descargado el repositorio y generadas las pruebas para cada versión ya sea con Kraken o Cypress. Debemos abrir con la aplicación VSCode la carpeta del proyecto "TestResemble".

![image](https://user-images.githubusercontent.com/111307672/202925174-06cfecea-e1a3-44e8-841b-350aafbbcfe5.png)

Una vez cargado el proyecto en visual studio code.

![image](https://user-images.githubusercontent.com/111307672/202925257-dbb71b16-d665-46a2-b36a-a1fc163efc32.png)

Ubicamos el archivo config.json

![image](https://user-images.githubusercontent.com/111307672/202925383-1e7be9f6-3c13-4dc3-9d15-bc696c8b244f.png)

En este debemos cambiar tres parámetros
* titulo: En este podemos colocar el titulo que tendrá nuestro reporte al momento de generarlo. Ejemplo (Ghost)
* versionBefore: Esta se configura la ruta donde encontramos los pantallazos de la versión uno a comparar. Ejemplo (../screenshots/Version 5.22.10), como vemos en este caso es una ruta relativa ya que la carpeta raíz donde se encuentran las imagenes esta un nivel anterior donde esta el archivo de configuración.
* versionAfter: Esta se configura la ruta donde se encuentra los pantallazos de la versión dos a comparar. Ejemplo (../screenshots/Version 3.42), como vemos en este caso es una ruta relativa ya que la carpeta raíz donde se encuentran las imagenes esta un nivel anterior donde esta el archivo de configuración.

Una vez terminados los cambios guardamos y cerramos el archivo.

Teniendo lo anterior listo ahora simplemente corremos nuestro reporte para que sea generado. para esto abrimos una venta de comandos desde visual studio code.
![image](https://user-images.githubusercontent.com/111307672/202926495-8db378b5-4e1c-4c88-b349-7146ec061dca.png)

Esto nos desplegara la consola de comandos 

![image](https://user-images.githubusercontent.com/111307672/202926542-1a7f80fb-b7fa-41bb-9ccd-c9bed4020b95.png)

Si es la primera vez que ejecuta estas pruebas del proyecto, se deben de instalar las dependencias con el comando `NPM INSTALL`

![image](https://user-images.githubusercontent.com/32427075/202928876-996ee810-3038-4dbc-afbb-230512cf44b7.png)

En donde ingresamos el comando "node index.js"

![image](https://user-images.githubusercontent.com/111307672/202926568-d2df8341-a171-4c58-bf00-4f82f0128235.png)

 Esto iniciara el proceso de generación del reporte.

![image](https://user-images.githubusercontent.com/111307672/202926645-da8fc07d-fe8a-498d-8c0a-cd65a123c62e.png)

Una vez terminado el proceso.

![image](https://user-images.githubusercontent.com/111307672/202926877-c34019b1-145a-4ac6-9c06-22b261da8448.png)

Generara una carpeta en el directorio "result" del proyecto, generara una por cada ejecución que hagamos.

![image](https://user-images.githubusercontent.com/111307672/202926923-95772519-9a46-48d0-835b-84553334bcea.png)

Una manera fácil de ir a la ruta del reporte es dando clic derecho a la carpeta del reporte generado y luegp dando clic en la opción "Mostrar en el explorador de archivos"

![image](https://user-images.githubusercontent.com/111307672/202926979-937a85ab-93db-4ced-a782-b8ace018491b.png)

ingresamos a la carpeta.

![image](https://user-images.githubusercontent.com/111307672/202927009-1d2e1057-2196-4f58-848c-ba968b65bbdb.png)

allí encontraremos las imágenes que han sido comparadas y un archivo con nombre "report.html" al cual damos doble clic y se abrirá en el navegador.

![image](https://user-images.githubusercontent.com/111307672/202927102-1fb6b884-c5ad-4009-ba32-7af7ce28b397.png)

En este reporte podemos navegar en la comparacion de los pantallazos de cada uno de los pasos generados en los escenarios de pruebas. También podemos determinar el porcentaje de diferencia entre una y otra y en que lugar de esta las podemos ver.

![image](https://user-images.githubusercontent.com/111307672/202927168-afc443b2-c927-45b6-9607-a45df7a1ad21.png)



