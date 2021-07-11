# SPRINT 2

## FASE 1. Diseño de panel principal y pestañas. 
#### Diseño correspondiente a la pagina principal y pestañas (posgrados, investigaciones y proyectos).
En la siguiente ilustración se puede apreciar el diseño y la apariencia de la pagina principal de nuestro sistema, en la cual se procederá a realizar las pruebas en la siguiente fase del sprint
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/dise%C3%B1o1-sprint2.png)
_Ilustración 1. Diseño de pagina principal_

### Diseño de pestaña subir archivos.
En la siguiente ilustración se puede apreciar el diseño que se le otorgo a la pagina "subir archivos"; esta fue construida bajo un diseño simple y entendible, la cual puede recibir mejoras en los siguientes sprint y/o actualizaciones.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/dise%C3%B1o2-sprint2.png)
_Ilustración 2. Diseño de pagina "subir archivos"_

***
## FASE 2. Codificación del panel principal y pestañas

### Código correspondiente a la vista del modulo "principal".(misma estructura que las pestañas: investigación, posgrados y proyectos)
Se codifico la vista de la pagina principal en un lapso máximo de 6 días para cumplir con tiempos programados en el sprint 2. El equipo de desarrollo se dividió en dos para la codificación de otras paginas.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/vista1-sprint2.png)
_Ilustración 5. Codificación de la "vista principal"_

### Código correspondiente a la vista del modulo "subir archivos"
de la misma manera se codifico la vista de la pagina "subir archivos" en un lapso máximo de 6 días (En el mismo lapso de la codificación del modulo principal).  
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/vista2-sprint2.png)
_Ilustración 6. Codificación de la vista "subir archivos"_
***

## FASE 3. PRUEBAS
### Prueba de la pagina principal y pestañas del menú
Después de la codificación se realizaron las pruebas pertinentes, se comenzó probando la pagina principal, en la que se obtuvieron resultados positivos.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/prueba1-sprint2.png)
_Ilustración 8. prueba de la pagina principal_

resultado:
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/prueba1-1-sprint2.png)
_Ilustración 8. Archivo abierto correctamente_

### Prueba de la pagina "subir archivos".
Después de ello se realizaron las pruebas del modulo, subir archivos, en esta se detectaron algunos problemas que fueron corregidos
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/prueba2-sprint2.png)
_Ilustración 9. Prueba del modulo "subir archivos"_

## PRUEBAS EN TEST RAIL
En este sprint continuaremos con las prueba en el Teste Rail, primeramente, procederemos a crear otro caso de prueba, en esta ocasión crearemos el caso de prueba de las secciones o pestañas de nuestro menú.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test1-sprint2.png)
_Ilustración 11. Sprint 2. Panel de casos de prueba_

#### Creación de primer caso de prueba (del segundo sprint).
posteriormente, en la ventana que se muestra en la imagen, procederemos a rellenar el formularios del caso de prueba (incluiremos el nombre del caso,  la prioridad del caso, el tipo de caso, los minutos estimados etc.), después de ello, procederemos a asignarle la precondición del caso, los pasos (o step) que tendrán los casos y los resultados esperados (postcondición)
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test2-sprint2.png)
_Ilustración 12. Sprint 2. Formulario para la creación del caso de prueba_

### Ejecución del primer caso de prueba (del segundo sprint).
Nos dirigimos a la prueba creada en el sprint anterior, para realizar el test del primer caso. Ya estando en el panel, seleccionamos el caso de prueba y posteriormente la ejecutamos.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test3-sprint2%20.png)
_Ilustración 13. Prueba sprint 2. Ejecución del primer caso de prueba_

### Prueba de Funcionamiento del caso 
Nos dirigimos hacia nuestra aplicación web y procedemos a realizar la prueba en cada una de las secciones comenzando por la pagina principal.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test4-sprint2.png)
_Ilustración 14.Sprint 2. Realización de la prueba del caso_

#### Finalización de la prueba.
Al finalizar la prueba de funcionamiento nos dirigimos nuevamente en el test rail y detenemos la ejecución del caso, como podemos observar, en este caso, la asignaremos como una prueba fallida ya que algunas de las publicaciones no abren los pdfs correspondientes, por lo que debemos etiquetarlas como una prueba fallida (es decir, hemos detectado un bug). Le asignamos el comentario de la situación, la versión y el identificador para la prueba fallida.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test5-sprint2%20.png)
_Ilustración 15. Sprint2. Detención de la prueba y asignación de estado_

### Prueba 1 Fallida
como podemos observar, el estado de la prueba ya se asigno como fallida, en este caso se le pasa el test al codificador para la realización de las correcciones.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test6-sprint2%20.png)
_Ilustración 17. Sprint 2. Prueba fallida_

#### Creación del segundo caso de prueba (del sprint 2)
Nos dirigimos nuevamente al panel y creamos una nueva prueba, en este caso le asignaremos el nombre "upload de archivo", le daremos una prioridad, le asignaremos el tipo de prueba, una estimación etc., después de ello procedemos a otorgarles las precondiciones, los pasos y las postcondiciones.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test7-sprint2%20.png)
_Ilustración 18. Sprint 2. Creación de segundo caso de prueba del segundo sprint_

#### Ejecución del segundo caso de prueba (del sprint 2)
nos dirigimos al panel de las pruebas y ejecutamos el segundo caso de prueba de este sprint, posteriormente, nos dirigimos a la pestaña o pagina "subir archivos" y empezamos a realizar las pruebas.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test8-sprint2.png)
_Ilustración 19.Sprint 2. Ejecución del segundo caso de prueba_

#### Finalización de prueba, prueba exitosa. 
Al finalizar la prueba nos dirigimos al test rail y detenemos la prueba. En este caso la etiquetaremos como prueba aprobada, ya que, esta si cumple con los pasos requeridos y el resultado es el esperado. Procedemos a asignarle el comentario correspondiente, la version, y la asignamos a quien ejecuto la prueba.  
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/test9-sprint2.png)
_Ilustración 20. Sprint 2. Finalización del caso de prueba_

### Resultados.
 Hasta este punto podremos ver que tenemos que tenemos un 67% de pruebas aprobadas, un 22% de pruebas fallidas, y el 1% de pruebas que se deben volver a ejecutar. En este caso, seguiremos realizando sprint para encontrar el mayor numero de bugs y procederemos a corregir los ya encontrados. Se pretende ir mejorando el numero de casos aprobados.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Captura%20de%20pantalla%20(2496).png)
_Ilustración 21. Sprint 2. Resultado de los test de este sprint_

# Presentación con el cliente

### Segunda presentación con el cliente

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/e5d5ddb8ae31dfd302197313e9be2bf2a0aff44f/Wiki-imagenes/Presentacion3.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/e5d5ddb8ae31dfd302197313e9be2bf2a0aff44f/Wiki-imagenes/Presentacion4.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/e5d5ddb8ae31dfd302197313e9be2bf2a0aff44f/Wiki-imagenes/Presentacion5.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/e5d5ddb8ae31dfd302197313e9be2bf2a0aff44f/Wiki-imagenes/Presentacion6.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/1d2f424e08d7f817d73a2ac414dd4c4c52cfc380/Wiki-imagenes/Presentacion7.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/1d2f424e08d7f817d73a2ac414dd4c4c52cfc380/Wiki-imagenes/Presentacion8.PNG)

_Ilustración 22. Sprint 2. Integrantes del equipo_

