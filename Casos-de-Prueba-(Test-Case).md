
***
## ÍNDICE
* OBJETIVO........3
* MATERIAL........3
* Desarrollo:.....4
* Resultado......	18
* Conclusión......19


TABLA DE ILUSTRACIONES.
 
* Ilustración 1 Diseño del grafo del Login.	4
* Ilustración 2 Cuenta de Test rail .	6
* Ilustración 3 Creación de la cuenta de Test Rail.	6
* Ilustración 4 Conformación de cuenta.	7
* Ilustración 5 Confirmación de cuenta desde correo electrónico.	8
* Ilustración 6 Acuerdo de procesamiento de datos.	8
* Ilustración 7 Agregación de proyecto.	9
* Ilustración 8 Proyecto.	9
* Ilustración 9 Nombre del proyecto.	10
* Ilustración 10 Pestaña de Bienvenida.	10
* Ilustración 11 Proyecto creado.	11
* Ilustración 12 Agregación de sección.	11
* Ilustración 13 Registro de Usuario.	12
* Ilustración 14 Casos de prueba.	12
* Ilustración 15 Agregación de caso de prueba.	13
* Ilustración 16 Condiciones	13
* Ilustración 17 Componentes de caso de prueba	14
* Ilustración 18 Prueba de funcionamiento	14
* Ilustración 19 Prueba de funcionamiento	15
* Ilustración 20 Ejecución de pruebas y resultados	16
* Ilustración 21Pestaña de pruebas	16
* Ilustración 22 Pestaña de pruebas	17
* Ilustración 23 Porcentaje de pruebas realizadas	17
* Ilustración 24 grafica de prueba	18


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

23. Damos clic en pasar y siguiente para poder iniciar el test para poder hacer la prueba en la página web

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/2385e196c25435f720c31eb5af52b2c7eb2ca488/Wiki-imagenes/Imagen22.PNG)

24. Vamos a rellenar el formulario de registro con nuestros datos para nuestro proyecto.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/2385e196c25435f720c31eb5af52b2c7eb2ca488/Wiki-imagenes/Imagen23.PNG)

25. Como podemos ver,  si ingresamos un correo electrónico ya registrado nos marcara un error de correo electrónico, con lo cual podemos ver que el sistema de validación está funcionando. 

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/2385e196c25435f720c31eb5af52b2c7eb2ca488/Wiki-imagenes/Imagen24.PNG)

26. Agregando un correo electrónico no registrado, lo cual quiere decir que ya se ha validado.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/2385e196c25435f720c31eb5af52b2c7eb2ca488/Wiki-imagenes/Imagen25.PNG)

27. Podremos ver los usuarios registrados en la base de datos así como su información.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/2385e196c25435f720c31eb5af52b2c7eb2ca488/Wiki-imagenes/Imagen26.PNG)

28. Vamos que la prueba duro 50 segundos menos de lo esperado, ya que lo esperado era 6 minutos.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen27.PNG)

29. Como podemos ver ya se registró los comentarios así como la versión de la prueba y vemos que se le puso la etiqueta de aprobado.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen28.PNG)

30. Para esta parte nos dirigimos al recuadro remarcado donde insertaremos la o las condiciones previas, de igual manera los pasos necesarios y por ultimo insertaremos el resultado esperado después de ejecutar el caso de prueba.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen29.PNG)

31. Pasamos a la página web y tratamos que un campo en este caso sea de nombre, pondremos caracteres diferentes, nos mandara un mensaje de error.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen30.PNG)

32. Vemos que al darle en aceptar en el mensaje de error nos marcara en rojo el nombre que pusimos, el error que tiene recarga la página lo cual no debería de hacer,  no debe recargar hasta que el usuario le dé en el botón de registrar.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen31.PNG)

33. Detenemos la prueba, el estado marcara a fallido y agregamos el comentario de que al momento de registrar los datos y hacer la validación se validó correctamente solamente que se recargo cuando no debería de hacerlo, registramos el comentario y la versión así como la etiqueta la cual será la BG1.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen32.PNG)

34. Vemos que se registró que tenemos un Error.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen33.PNG)

35. Abrimos una tarea y se la asignamos a dos personas las cuales se encargaran de corregir el error y la agregamos dentro del lienzo en progreso para corregirla.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen34.PNG)

36. Registramos los casos que nos hacen falta las cuáles serán las de “logueo” y  “recuperación de contraseñas”  y hacemos nuevamente la prueba.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen35.PNG)

37. Para logueo se puede acceder correctamente

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen36.PNG)

38. En estado le ponemos que fue aprobado.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen37.PNG)

39. De igual manera hacemos la prueba para que todos los casos sean aprobados.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/31b01a2bfb26b46fd50be5b0c6182dd9b3957c7d/Wiki-imagenes/Imagen38.PNG)

Resultado.

40. Como podemos ver, nos marca un 100% de casos aprobados.

![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/6bc5476a4a3cbdd09ef98d854b79258d4ad9a379/Wiki-imagenes/Imagen24.PNG)

41. Como podemos ver de la prueba que hicimos no tenemos defectos y la prueba salió correctamente.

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


