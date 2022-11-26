# DataPool
## Información
Para el manejo del repositorio de datos se implementó una clase `DataPool` que permite el manejo de las diferentes fuentes disponibles para generar datos.

La clase se encarga de recibir un origen de datos y la carga util del mismo. Siendo el origen de datos un valor del enumerador `PoolOrigin` y la carga útil una url o un archivo json. 

## enum PoolOrigin
### Describe los posibles valores del origen del pool de datos.
```
export const PoolOrigin = {
	APriori: 0,
	Pseudo: 1,
	Random: 2
}
```

## método prepare
