Welcome to the pruebas_semana5 wiki!

## Pros y contras de las herramientas para pruebas E2E Kraken vs Cypress

### Kraken
Al realizar el ejercicio de pruebas E2E con la herramienta kraken, se tuvieron muchos inconvenientes con la instalación de la herramienta presenta muchas incompatibilidades al momento de su ejecución por ejemplo  el hecho de instalar android studio solo para poder usar la opción de ejecución web, es bastante engorroso, por otra parte la poca documentación que se encuentra de la herramienta no permite superar errores que al parecer son comunes en la herramienta.

En cuanto a la estructuración de la prueba en si es bastante interesante usando cucumber para detallar el caso de prueba en lenguaje natural, presenta una facilidad en cuenta al detalle de la prueba mucho mas cercano al entendimiento de cualquier persona no técnica. La ejecución es rápida y no representa un consumo de recurso de sistema importante, por otro lado, se evidencia que el reporte generado por al herramienta en cada una de sus ejecuciones las evidencias generadas pueden llegar a ser un problema de consumo de espacio en disco duro del dispositivo, ya que si el numero de pruebas posee bastantes grande este reporte puede tornarse muy pesado. Podemos ver un ejemplo de las ejecuciones para este ejercicio con estos 20 escenarios el consumo. 
![image](https://user-images.githubusercontent.com/111307672/201492438-33fe86df-fb93-41b7-84b1-fb75b650befe.png)


### Cypress


