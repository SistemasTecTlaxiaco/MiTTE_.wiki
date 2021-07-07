
***
## ÍNDICE

***
## OBJETIVO
Aprender a utilizar las distintas técnicas empleadas para el calculo de la complejidad ciclomática de un algoritmo (técnicas como la creación de un grafo y la técnica de las regiones) y con ello poder determinar la cantidad de casos de prueba a realizar en un modulo especifico, esto con el objetivo general de encontrar los diversos bugs (que pudiera presentar el algoritmo de un modulo) de una manera mas fácil, además, con ello también se busca simplificar la complejidad de un algoritmo para hacerla mas eficiente en el entorno de productividad, además de ello, .


***
## DESCRIPCIION DE LA PRÁCTICA 
Aprender a utilizar diversas técnicas empleadas para el calculo de la complejidad ciclomatica de un algoritmo y con ello determinar la cantidad de casos de prueba.


***
## MATETRIALES 
* Internet
* Computadora
* Página de TestRail
* Github



***
## PROCEDIMIENTO
Diseñar el grafo de login para calcular la complejidad por medio de la técnica de las regiones y determinar el número de caminos que ejecuta el login.
1. De acuerdo al login implementado en nuestro proyecto se definió el siguiente grafo.
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/8aa9b2a1dcc7e730115acfbff5159295ea25b49b/Wiki-imagenes/Imagen%201.PNG)

Utilizar las fórmulas matemáticas para determinar la complejidad ciclomática y determinar cuántos casos de prueba se debe hacer al login.
2. Fórmula clásica para el cálculo de la complejidad ciclomática
* V(G)=a-n+2
* VG=complejidad ciclomática           A=22
* A=Arco entre los nodos               N=17
* N=Número de nodos. 

* V(G)=a-n+2
* V(G)=22-17+2
* V(G)=5+2
* V(G)=7

Dar de alta una cuenta de Test rail para capturar el Caso de Prueba (Test Case)

3. Nos dirigimos a la página de TestRail y damos en opción Prueba TestRail.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/8aa9b2a1dcc7e730115acfbff5159295ea25b49b/Wiki-imagenes/Imagen2.PNG)

4. Ahora nos redirige a la siguiente ventana donde vamos a crear nuestra cuenta, rellenamos el formulario con los datos que pude, una vez echo eso TestRail nos permitirá crear una cuenta para prueba gratuita de 14 días ya que solo es una prueba.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen3.PNG)

5. Ya que hemos creado la cuenta, vamos a verificar nuestro correo electrónico donde podremos verificar que hemos creado la cuenta como medio de seguridad. 

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen4.PNG)

6. Damos clic en confirmar para que nuestra cuenta ya quede validada

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen5.PNG)

7. Vamos a ingresar nuestro nombre completo con la cual creamos la cuenta para después habilitar la casilla  y le damos a enviar.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen6.PNG)

Redactar el Test Case en Test Rail.
8. Ahora vamos a agregar nuestro proyecto con la cual vamos a trabajar. Para poder agregar un proyecto nos dará por defecto la opción de “Agregar Proyecto”.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen7.PNG)

9. Rellenamos lo que nos pide para agregar nuestro proyecto.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen8.PNG)

10. Vamos a darle un nombre a nuestro proyecto, también una leve descripción y ya por último  creamos el proyecto.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen9.PNG)

11. Nos aparecerá una ventana de bienvenida así que solo la cerramos o le damos en próximo.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/b39d6703d013fe844734142520d16a5ec218cb9f/Wiki-imagenes/Imagen10.PNG)

12. Nos mostrara un pequeño mensaje de que se ha creado el proyecto.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen11.PNG)

13. Ahora vamos a dirigirnos a la pestaña de casos de prueba y le damos clic al botón de “Agregar sección”.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen12.PNG)

14. Vamos a rellenar lo que nos pide para poder agregar nuestra sección y que llevara de nombre “Registro de Usuarios”.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen13.PNG)

15. Vamos a agrega un caso de prueba como se muestra en la imagen y también nos daremos cuenta se agregó nuestra sección.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen14.PNG)

16. Una vez  Agregados los casos de prueba, rellenamos el recuadro remarcado.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen15.PNG)

Precondición, Paso 1, Pasó 2, Pasó 3 y Postcondición

17. Vamos a agregar la o las condiciones previas, así como los pasos necesarios para ejecutar el caso de prueba.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen16.PNG)

18. Nos mostrara los componentes de nuestro caso de prueba.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen17.PNG)

19. Ahora vamos a agregar una prueba de funcionamiento.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen18.PNG)

20. Rellenamos lo que nos pide para la  prueba de funcionamiento.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen19.PNG)

Se debe se correr el Test Case si hubiese algún error se captura una incidencia en GitHub en el Tablero de Kanban y se debe asignar el bug a algún miembro del equipo y arreglarlo.

21. En a la pestaña de “EJECUCIÓN DE PRUEBAS Y RESULTADOS”, donde encontraremos nuestro proyecto vamos a realizar el caso de prueba.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen20.PNG)

22. En esta parte vamos a realizar las pruebas.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Imagen21.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura1.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura2.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura3.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura4.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura5.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura6.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura7.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura8.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura9.PNG)

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/262afc90e77f9cbecf1e6279e792857b14c1a473/Wiki-imagenes/Captura10.PNG)

Resultado.

24. Como podemos ver, nos marca un 100% de casos aprobados.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/6bc5476a4a3cbdd09ef98d854b79258d4ad9a379/Wiki-imagenes/Imagen24.PNG)

25. Como podemos ver de la prueba que hicimos no tenemos defectos y la prueba salió correctamente.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/6bc5476a4a3cbdd09ef98d854b79258d4ad9a379/Wiki-imagenes/Imagen25.PNG)

Conclusión

En esta práctica se lleva a cabo lo visto en la información teórica se elaboró el grafo de nuestra página web así como la implementación de la fórmula :v(G)=1+nps que nos sirve para comprender la complejidad ciclomática (la cantidad de casos de prueba necesarios a realizar para verificar la calidad y funcionalidad de una página web), utilizamos TestRail  que es una herramienta que nos permite gestionar todo el proceso de prueba de nuestro proyecto, desde los detalles de los casos de prueba, los requisitos previos, los pasos a realizar y los resultados esperados.

***
## DISEÑO DEL GRAFO DEL LOGIN

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/8aa9b2a1dcc7e730115acfbff5159295ea25b49b/Wiki-imagenes/Imagen%201.PNG)

***
## CALCULO DE LA COMPLEJIDAD CICLOMATICA DEL MODULO DE LOGUEO

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/2ee48fe197d3e9f46522241cf45a2f3cc4200186/Wiki-imagenes/Formulas.PNG)

***
Dar de alta una cuenta de Test rail para capturar el Caso de Prueba (Test Case) 
***


