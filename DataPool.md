# DataPool
## Información
Para el manejo del repositorio de datos se implementó una clase `DataPool` que permite el manejo de las diferentes fuentes disponibles para generar datos.

La clase se encarga de recibir un origen de datos y la carga util del mismo. Siendo el origen de datos un valor del enumerador `PoolOrigin` y la carga útil una url o un archivo json. 

A partir de estos parámetros se gestionará un arreglo en memoria al cual se accede para obtener los datos según son solicitados utilizando la expresión `DataPool.get("fieldName")` donde fieldName corresponde al nombre del campo cargado desde el payload o carga útil.

Si el conjunto de datos contiene más de un registro, la clase escogerá de manera aleatoria un registro de los disponibles y este será el utilizado para entregar datos relacionados al escenario de prueba.

## enum PoolOrigin
Describe los posibles valores del origen del pool de datos.
```
export const PoolOrigin = {
	APriori: 0,
	Pseudo: 1,
	Random: 2
}
```

## Método prepare(origin, payload)
```
Parámetros: 
- origin: PoolOrigin
- payload: carga útil para como entrada de datos, puede representar una URL o un archivo de tipo JSON
```
Ejemplo de uso:
`DataPool.prepare(PoolOrigin.APriori, fileData)`

## Método get(fieldName)
```
Parámetros: 
- fieldName: string, representa el nombre del campo a obtener desde el conjunto de datos
```
Ejemplo de uso:
`DataPool.get("MetaDataTitle")`

## Utilización
Para implementar el DataPool, debemos invocar la preparación del mismo a partir de la expresión `DataPool.prepare(origin, payload)` con los parámetros correspondientes según sea el caso. Esta invocación debe ser realizada en el paso `beforeEach` de un escenario de pruebas de Cypress

Para utilizar un campo debemos usar la expresión `DataPool.get("fieldName")` donde fieldName corresponde al nombre del campo cargado desde el payload o carga útil.

## Estrategias de generación de datos.
### A-priori
Esta técnica busca obtener un conjunto de datos antes de la ejecución de los escenarios mediante la carga de archivos de tipo `JSON`.

Para la generación de estos archivos utilizamos Mockaroo, que nos permite crear schemas de datos y luego generar registros a partir de este schema.

<img width="689" alt="image" src="https://user-images.githubusercontent.com/5178713/204127376-e6cdbbd2-3e64-4719-9862-5dc4a41fb8bd.png">

En la imagen se muestra un schema de datos que contiene 5 campos con diferentes tipos de datos asociados a cada uno.

<img width="1028" alt="image" src="https://user-images.githubusercontent.com/5178713/204127395-d1a2331c-c07e-4660-9b9f-1424c0dc1ac0.png">

En la imagen se muestra un conjunto de datos generados a partir del schema presentado anteriormente
### Implementación desde DataPool
Debemos utilizar la expresión `cy.readFile` para leer el archivo desde Cypress y luego entregarlo al DataPool con la expresión `DataPool.prepare`
```
cy.readFile('./mocks/13.json').then((fileData) => {
     DataPool.prepare(PoolOrigin.APriori, fileData);
})
```

### Escenarios

[Escenarios generados - Documento Excel para descargar](https://github.com/slozano95/pruebas_semana5/blob/main/generacionDatos/Reporte_120_Escenarios.xlsx)

***

### Pseudo-aleatorio dinámico
Esta técnica busca obtener un conjunto de datos de forma dinámica y aleatoria, para este caso utilizamos Mockaroo para generar un schema y obtenemos los datos directamente desde la URL expuesta del schema creado. Esto nos permite realizar ajustes sobre el schema sin necesidad de descargar un nuevo archivo JSON.
<img width="641" alt="image" src="https://user-images.githubusercontent.com/5178713/204127889-37608aa1-ab52-4446-80e9-dd3d0faaf1a0.png">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/5178713/204127891-67d21c7b-0759-478e-af2b-cda0bc1025fe.png">

La imagen muestra un comando curl que permite obtener los datos desde la URL, para nuestro caso, no se utiliza el comando curl sino unicamente la URL generada por Mockaroo
### Implementación desde DataPool
Debemos utilizar la expresión `DataPool.prepare` con el `PoolOrigin.Pseudo` y la URL de Mockaroo de la cual se obtendrán los datos.
```
var mockarooUrl = "https://my.api.mockaroo.com/users.json?key=79ad7410";
await DataPool.prepare(PoolOrigin.Pseudo, mockarooUrl);
```

### Escenarios

[Escenarios generados - Documento Excel para descargar](https://github.com/slozano95/pruebas_semana5/blob/main/generacionDatos/Reporte_120_Escenarios.xlsx)

***

### Aleatorio
Esta técnica busca generar datos de forma aleatoria mediante la definición de un schema que representa los tipos de datos a generar y su tamaño

Un schema de ejemplo es:
```
[{
    "title": "string_3",
    "url": "string_3",
    "body": "string_10",
    "twitter_title": "string_301"
}]
```
Donde el nombre del campo se mantiene, y el contenido representa un tipo de dato separado por un `_` del tamaño del dato a generar.
Para el caso anterior, tenemos 4 campos, todos de tipo string y sus tamaños serían respectivamente: 3 caracteres, 3 caracteres, 10 caracteres y 301 caracteres.

Cada tipo de dato se mapea dentro del `DataPool` a una expresión de generación de datos de la librería `faker-js` como se muestra a continuación:

<img width="514" alt="image" src="https://user-images.githubusercontent.com/5178713/204128261-e67faf28-09b3-40bc-9481-83dcf20fa7d0.png">

### Implementación desde DataPool
Debemos utilizar la expresión `cy.readFile` para leer el archivo desde Cypress y luego entregarlo al DataPool con la expresión `DataPool.prepare`
```
cy.readFile('./mock_structs/90.json').then((fileData) => {
    DataPool.prepare(PoolOrigin.Random, fileData);
})
```

### Escenarios

[Escenarios generados - Documento Excel para descargar](https://github.com/slozano95/pruebas_semana5/blob/main/generacionDatos/Reporte_120_Escenarios.xlsx)

***