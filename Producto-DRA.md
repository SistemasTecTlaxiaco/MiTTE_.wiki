INDICE
 
1. INTRODUCCIÓN
1. PARTICIPANTES DEL PROYECTO
1. ALCANCE DE LA ARQUITECTURA
1. OBJETIVOS DE LA ARQUITECTURA
1. RESTRICCIONES DE LA ARQUITCTURA
1. INTERFAZ GRAFICA (Mockups en adobe XD)
1. COLORES
1. VISTA DE INICIO DE SESION
1. VISTA DE PAGINA DE INICIO
1. VISTA GENERAL DEL PRODUCTO
1. DIAGRAMAS DE CLASES
1. DIAGRAMAS DE SECUENCIAS
1. VISTA DE DATOS
1. DIAGRAMA DE COMPONENTES 
1. DIAGRAMA DE ESTADOS
   * Usuario
   * Administrador
1. DIAGRAMA DE DESPLIEGUE
1. VISTA MODELO-CONTROLADOR
   * Modelos
   * vistas
   * Funcionamiento
   * Ventajas de MVC
1. RESULTADO
1. CONCLUSION
1. BILBIOGRAFIAS

***
# LISTA DE FIGURAS
* Ilustración 1 colores
* Ilustración 2 pagina de inicio de sesión 
* Ilustración 3 pagina de inicio
* Ilustración 4 Formulario para recuperar contraseña
* Ilustración 5 Formulario para registrarse
* Ilustración 6 pagina de introducción 
* Ilustración 7 barra de tareas
* Ilustración 8 pagina principal de archivos
* Ilustración 9 pagina de archivos
* Ilustración 10 pagina de cursos
* Ilustración 11 historial de archivos
* Ilustración 12 Notificaciones
* Ilustración 13 menú desplegable
* Ilustración 14 configuración de cuenta
* Ilustración 15 edición de fotografía de perfil
* Ilustración 16 actualización de información personal
* Ilustración 19 Pagina de archivos de postgrado 

***

# INTRODUCCION
En este documento presentamos información detallada sobre los aspectos generales del sistema a desarrollar desde un punto de vista arquitectónico, teniendo en cuenta el tipo de modelo de arquitectura mas conveniente para el desarrollo de la misma (en este caso el modelo vista-controlador). De esta manera, nos permitirá como equipo de desarrollo considerar los factores involucrados, los aspectos a mejorar y establecer un alcance para entregar un producto de calidad. Para la realización de nuestro documento de arquitectura, se tomaron en cuenta todos los puntos de nuestro documento de Especificación del Sistema (DRS) validados previamente por el cliente: desde los objetivos generales, los objetivos específicos y los objetivos del sistemas hasta los requisitos funcionales y no funcionales; dejando en claro que también se consulto cada aspecto del prototipo presentado en nuestro documento de arquitectura previamente con el cliente. De esta manera nos aseguramos de entregar un producto de calidad y que satisfaga las necesidades básicas del cliente sin exagerar en el diseño del producto.
***
# PARTICIPANTES DEL PROYECTO

| *Nombre*                      |  *Rol* |
| --- | --- |
| [Jaciel García Santiago](https://github.com/Jaci14)         | Líder y programador :computer: |
| [Marcos Jonathan García Núñez](https://github.com/MarcosJonathan17)   | Diseñador :sparkles:|
| [Antonio Cruz Chávez](https://github.com/antoniio)           | Analista :question:|
| [David Juan Feria Ortiz](https://github.com/DavidFeria01)    | Tester :mag: |


***

# ALCANCE DE LA ARQUITECTURA
Al hablar de la arquitectura de software nos referimos a los lineamientos que nos ayudarán a la construcción de nuestra aplicación. Estos lineamientos permiten tener una guía para los desarrolladores, analistas, diseñadores y todo aquel que tenga un rol dentro del equipo de desarrollo del sistema con el objetivo de cumplir con todos los requerimientos de la aplicación. Gracias a ello podemos trazar un camino a seguir, definir las tecnología, servidores y base de datos a utilizar así como definir los atributos de calidad del sistema y el alcance que esta tendrá.

En este caso, nuestro alcance lo definiremos a partir de los objetivos del sistema, los requisitos funcionales y los requisitos no funcionales validados con el cliente, haciendo hincapié a sus necesidades pero sin rebasar el limite de lo realista, optando así por un diseño simple, elegante y funcional que no afecte el rendimiento de la aplicación (conservando así la propuesta de valor y los objetivos generales planteados al principio de nuestro proyecto). Al realizar un análisis profundo de las necesidades del sistema y de lo requerido por el usuario final pudimos encontrar que la mejor vía de implementación (del sistema) seria a través de una plataforma web(sitio web), ya que esta no requiere de ningún ejecutable de instalación haciéndola así una plataforma portable y confiable, la cual, pueda ser visitada desde cualquier navegador (compatible con la tecnología de programación) y desde cualquier sitio sin solicitar mayores requisitos como el tipo de sistema operativo requerido o el modelo del dispositivo a utilizar. Cabe recalcar que para definir un alcance especifico se tomo en cuenta los tipos de usuario que utilizaran el sistema, en este caso, estudiantes y profesores, los cuales muchas no cuentan con un mismo dispositivo (factor importantes a considerar si se desea optimizar para sacarle el provecho máximo al sistema), incluso muchos de ellos  hoy en día no cuentan con un dispositivo móvil para acceder a una aplicación móvil.

Cabe recalcar que el sistema solo requerirá de un registro previo a través de un formulario para administrar la información del usuario, así como los permisos necesarios para recordar al usuario y sus preferencias, cuidando que la información personal como su dirección, teléfono y correo electrónico no sea visible al menos que el usuario así lo requiera, de esta manera el usuario podrá modificar los parámetros de la seguridad de sus datos así como su información personal en caso de que sus datos sean erróneos o hayan cambiado. Por otro lado, el administrador tendrá la facultad de eliminar los datos del usuario (dar de baja) si este incumple con algunas de las reglas de la plataforma, teniendo así un control para la calidad de la información y el nulo uso de la piratearía. Además de ello,  el administrador será el responsable de los cursos del sistema y la verificación de los datos escolares del alumno así como de las publicaciones del sistema. Se pretende que el sistema pueda escalar a corto y a mediano plazo implementándolo dentro del instituto tecnológico de Tlaxiaco y a largo plazo con su implementación en distintas universidades del estado.

Sumándole a lo anterior, se opto que el sistema sea desarrollado solamente como una aplicación web sin el objetivo de adaptarlo a una aplicación móvil, ya que de esta manera podremos obtener una escalabilidad mucho mas fluida sin descuidar la calidad de la información proporcionada por la plataforma web y sin perder el interés de los usuarios finales y demás interesados. 

***

# OBJETIVOS DE LA ARQUITECTURA
Los objetivos de arquitectura son aquellos requisitos que se definieron para el sistema de información (cabe destacar que no solo se toman en cuenta los requisitos funcionales, también requisitos no funcionales  o atributos de calidad son de gran importancia)


| *objetivos*                      |  *descripción* |
| --- | --- |
| Funcionabilidad | El sistema esta diseñado de tal manera que al usar la plataforma, esta tendrá la capacidad de albergar una gran cantidad de usuarios y archivos dentro del sistema; además de ello, debe mostrar y descargar archivos publicados previamente por otros usuarios (que estén registrados en el sistema) y hacer modificaciones en los archivos que el propio usuario ha cargado en el sistema.|
| Eficiencia  | El sistema será capaz de mantenerse estable bajo el uso prolongado de la misma o al recibir varias visitas a la vez. La plataforma no deberá desperdiciar recursos del sistema, ya que, al ser programada específicamente con programación orienta a objetos y con tecnologías hibridas (para obtener o enviar información al servidor) esta deberá estar optimizada para ser eficiente en deferentes entornos o plataformas. |
| Interoperabilidad | La plataforma debe ser capaz de comunicarse con otras plataformas o sistemas para intercambiar  o compartir información, en este caso, el Aula virtual del Instituto Tecnológico de Tlaxiaco, ya que algunos cursos de retroalimentación del sistema podrán ser tomadas en cuenta como actividades de entrega|
| Portabilidad| La plataforma esta diseñada para ser programada con PHP y utilizar MySQL como gestor de base de datos dentro del servidor web, así como se hará uso de JavaScript para establecer las funciones de la misma (utilizando laravel para Back-end y Angular para el  Front-end), esto con la finalidad  de que la plataforma sea funcional en diversos sistemas operativos y navegadores web, es por ello que la plataforma debe ser capaz de adaptase en diferentes dispositivos (ordenador o dispositivo móvil) haciéndolo así un sistema portátil|
| Mantenible |  El sistema debe cumplir con su función, con objetivos planteados y tener la capacidad de seguir evolucionando según los contratiempos, necesidades o especificaciones|
| Reusabilidad | El sistema esta diseñado de tal forma que su estructura y parte de sus componentes puede ser utilizados en futuras aplicaciones o otros sistemas similares, ya que, esta estará diseñada a través Laravel y Angular |
| Modificabilidad | El sistema tiene que ser capaz de adaptarse a cambios futuros si así se requiere, ya sea por contratiempos, para la implementación de un nuevo componente, por la migración de datos entre sistemas gestores (hablando de escalabilidad) o por la implementación de nuevas tecnologías de desarrollo (para mejorar el desempeño, diseño y funcionalidad)|
| Escalabilidad | El sistema debe ser capaz de soportar una buena cantidad de trafico de usuarios y tener el mismo rendimiento que con pocos usuarios, es decir, debe ser capaz de escalar al recibir nuevos usuarios y registros sin tener perdida de performance ni funcionalidad, manteniendo la eficiencia y la rapidez en el acceso|
| confiabilidad | El sistema debe mantenerse operativo por un lago periodo de tiempo sin causar daños físicos o económicos incluso en el caso de fallos. En la parte de usuario la plataforma debe mantenerse estable si se usa por un prolongado periodo de tiempo y en el caso de que ocurra algún error al momento de publicar esta debe recordar lo hecho y salvar el archivo sin dañarlo|
| Integridad| El sistema no debe de contener alteraciones inapropiadas de información o scripts maliciosos, ya que, se estará trabajando con datos escolares y personales del usuario. El sistema debe ser integro con el usuario manteniendo la correctitud y completitud de la información de la base de datos y el dominio|
| Seguridad| El sistema debe ser seguro ante cualquier ataque cibernéticos y todas las comunicaciones entre cliente-servidor deben ser autentificadas a través de Json Web Token (JWT), es decir, ante claves cifradas. Las contraseñas deben de mantenerse seguras en cada inicio de sesión o registro de usuario usando el método Bcrypt para la encriptación y validación.| 

***
# Restricciones de Arquitectura
Las restricciones de arquitectura son aquellas limitaciones derivadas de las tecnologías disponibles para implementar un sistema, imponen condiciones sobre la arquitectura y limitan el rango de alternativas de decisión del arquitecto, haciendo mas fácil la toma de decisiones.
 
| *Restricción*  |  *Descripción/ Requerimientos* |
| ---            | ---                            |
| Negocio | Es importante mantener una constante comunicación tanto con el cliente como con el equipo de desarrolla para ser rentable el sistema a corto y a largo plazo, y así mantener un impacto positivo al sector que esta dirigido (en este caso a instituciones), en este caso, El sistema debe de emplearse como un complemento al Aula Virtual del Instituto Tecnológico de Tlaxiaco, ya que se pretende que esta funja como una herramienta de apoyo docente y como un espacio educativo para la consulta de información a través de proyectos educativos.|
| Desarrollo |El sistema debe ser desarrollado en PHP, JavaScript y MySQL por motivos de compatibilidad del servidor y navegador web con los lenguajes ya mencionados. De igual manera, se debe de utilizar Framework y bibliotecas compatibles con las tecnologías de desarrollo para la correcta optimización y estructuración de la plataforma web|
| Tiempo | El sistema debe de cumplir con el plazo establecido y acordado con el cliente, la primera versión debe terminada en los próximos 2 meses|
| Consideraciones de diseño | RNF-08 Usabilidad:  El sistema debe de ser amable con el usuario y fácil de usar, esta debe ser diseñada de una practica para que el usuario comprenda de manera inmediata la funcionalidad del sistema.  EL sistema debe de considerar una arquitectura vista controlador con una arquitectura lógica de dos capas.  El sistema debe ser simple, minimalista, funcional y elegante, sin utilizar colores sofocantes que dañen la vista del usuario.   El sistema debe estar desarrollado con angular 10.1.4 y laravel 8.7.0​ 30 o versiones mas recientes|
| Rendimiento| RNF-01 Eficiencia   el sistema debe ser eficiente con un alto desempeño en cuanto rendimiento, consumo de recursos y otras operaciones.        RNF-02 Tiempo de respuesta:   El sistema debe de tener un buen rendimiento en cuanto tiempo de respuesta, debe de responder en por lo menos 3 segundos.   RNF-04 Robustez:  El sistema debe de tener la capacidad para recuperarse, restablecer el nivel de rendimiento y recuperar los datos afectados durante un fallo. |
| Soporte| El sistema debe de correr sobre cualquier navegador usando el protocolo www y http en su versión mas actual. El sistema debe de implementar plugin que permitan su compatibilidad con navegadores|
| Costos| El sistema no debe de sobrepasar el presupuesto establecido en el costo del producto, en caso de contratiempos o eventos no presupuestados (como la caída del peso nacional) se debe de consultar con el cliente sobre la posible eliminación de servicios que causes un costo mayor o sobre la ampliación del presupuesto|

***
# INTERFAZ GRAFICA (Mockups en adobe XD)

## COLORES
Como primera instancia, se definió una paleta de colores que van de acuerdo a los logotipos representativos del Instituto Tecnológico de Tlaxiaco, conservando a si la esencia de la misma y preservando los valores institucionales que definen a cada individuo (estudiante o profesor) de esta institución. Para obtener una percepción de la misma, se le consulto previamente al cliente del proyecto sobre el uso de la paleta de colores (combinaciones, estilos y tendencias) y se adaptaron a sus recomendaciones para satisfacer sus necesidades (conservando el estilo y la elegancia de la misma) primarias y con ello entregar un producto de calidad. 

![Colores](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/colores.png)

## VISTA DE INICIO DE SESION
Como pagina inicial, se opto por direccionar al usuario a la pagina de inicio de sesión, la cual contiene un formulario con los campos o controladores (input) "correo electrónico" y  "contraseña", en este caso, se opto por un diseño básico el cual contendrá el logotipo de institucional y el logotipo de la aplicación, de igual manera se puede ver a simple vista el botón de inicio de sesión (la cual, permitirá loguear al usuario) y un enlace de hipervínculo en caso de que el usuario haya olvidado su contraseña (esto para facilitar el acceso a la plataforma).  

![login](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/login1.png)

## VISTA DE PAGINA DE INICIO
En la pagina de inicio se tendrá una pequeña introducción del objetivo de la plataforma, así como una vista previa de (a través un componente de carretes) de los archivos mas destacado y cursos mejor valorados de la plataforma para incitar al alumno a visitar dicha publicación. 

![pagina principal](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Principal.png)

## VISTA GENERAL DEL PRODUCTO
A continuación, mostraremos cada uno de los componentes que conforman la plataforma para la navegación, la visualización de archivos y la modificación de los mismo.  

![Recuperar contraseña](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Contrase%C3%B1a1.png)

![Registro](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Registro.png)

![principal](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Principal.png)

![Barra](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Barra.png)

![Archivos principal](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/ArchivoPrincipal.png)

![Sección archivos](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Archivos1.png)

![Sección curso](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/SesionCurso.png)

![Historial](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/SeccionHistorial.png)

![sección notificaciones](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Notificaciones.png)

![Menú despegable](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/MenuDesplegable.png)

![Configuración cuenta](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Configuracion%20cuenta.png)

![Editar Fotografía ](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/EditarFotografia.png)

![Información básica](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Informacion%20basica.png)

![Pagina de Postgrados](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Posgrados.png)

***
# DIAGRAMAS DE CLASES
![Diagrama de clases](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Diagrama%20de%20clases.bmp)
***

# DIAGRAMAS DE SECUENCIAS
![Diagrama de secuencia](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/WhatsApp%20Image%202021-03-08%20at%2011.19.05%20AM.jpeg)
***
# VISTA DE DATOS (Diagrama relacional)
![Diagrama relacional](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/WhatsApp%20Image%202021-04-21%20at%2011.39.48%20AM%20(1).jpeg)
***
# DIAGRAMA DE COMPONENTES 
![Diagrama de componentes](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/WhatsApp%20Image%202021-04-20%20at%207.21.19%20PM%20(1).jpeg)

***
# DIAGRAMA DE ESTADOS
## Usuario
![Diagrama de estados](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/WhatsApp%20Image%202021-04-20%20at%207.25.29%20PM.jpeg)

## Administrador
![Diagrama de estados Admi](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Domain%20Model3.bmp)
***

# DIAGRAMA DE DESPLIEGUE
![Diagrama de componente](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/WhatsApp%20Image%202021-04-20%20at%207.21.30%20PM.jpeg)
***

# VISTA MODELO-CONTROLADOR
![Diagama vista-controlador](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/Modelo-Vista-Controlador-MVC-e1563542027578.png)

El **modelo Vista controlador** o **MVC** es una propuesta de arquitectura del software utilizada para separar el código por sus distintas responsabilidades, manteniendo distintas capas que se encargan de hacer una tarea muy concreta, lo que ofrece beneficios diversos.
 se usa inicialmente en sistemas donde se requiere el uso de interfaces de usuario, aunque ya en practica se puede utilizar el mismo patrón de arquitectura para distintos tipos de aplicaciones. Surge de la necesidad de crear software más robusto con un ciclo de vida más adecuado, donde se potencie la facilidad de mantenimiento, reutilización del código y la separación de conceptos.

Su fundamento es la separación del código en tres capas diferentes, acotadas por su responsabilidad, en lo que se llaman **Modelos**, **Vistas** y **Controladores**.
### Modelos
Es la capa donde se trabaja con los datos, por tanto contendrá mecanismos para acceder a la información y también para actualizar su estado. Los datos los tendremos habitualmente en una base de datos, por lo que en los modelos tendremos todas las funciones que accederán a las tablas y harán los correspondientes selects, updates, inserts, etc.
### vistas
Las vistas, como su nombre nos hace entender, contienen el código de nuestra aplicación que va a producir la visualización de las interfaces de usuario, o sea, el código que nos permitirá renderizar los estados de nuestra aplicación en HTML. En las vistas nada más tenemos los códigos HTML y PHP que nos permite mostrar la salida.
Contiene el código necesario para responder a las acciones que se solicitan en la aplicación, como visualizar un elemento, realizar una compra, una búsqueda de información, etc.
### Controladores
Aunque en realidad es una capa que sirve de enlace entre las vistas y los modelos, respondiendo a los mecanismos que puedan requerirse para implementar las necesidades de nuestra aplicación. Sin embargo, su responsabilidad no es manipular directamente datos, ni mostrar ningún tipo de salida, sino servir de enlace entre los modelos y las vistas para implementar las diversas necesidades del desarrollo.
### Funcionamiento

![Vista](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/111115_0034_ModeloVista1.png)

Los controladores, con su lógica de negocio, hacen de puente entre los modelos y las vistas. Pero además en algunos casos los modelos pueden enviar datos a las vistas. A continuación describiremos el funcionamiento de MVC a a través de un sencillo ejemplo:
1. El usuario realiza una petición. En nuestro caso desea modificar el nombre de una tabla.
1. El controlador recibe dicha petición (de la interfaz gráfica) y procede a ejecutar la acción pertinente enviando los datos al Modelo.
1. El Modelo realiza las modificaciones con la base de datos (mysql, postgresql, sqlite).
1. Luego, devuelve al controlador los cambios solicitados.
1. Cuando el Controlador recibe todos los datos del cambio, envía una respuesta a la Vista.
1. La Vista aplica la modificación en la interfaz del navegador mostrando al usuario.
### Ventajas de MVC
Implementar dicho patrón en nuestros proyectos puede beneficiarnos en lo siguientes puntos:
Organización modular. Podrás dividir la lógica del programa haciendo la aplicación más escalable.
Puedes hacer abstracción de datos para facilitar la realización de consultas a la base de datos. Esto se da en el caso de los framework como Ruby on Rails, ASP NET, etc.
Código más organizado y legible. Siendo ideal si trabajas en equipo o para continuar el trabajo de otro programador.
Este patrón se implementa hace muchos años y lo utilizan grandes empresas debido a su correcto diseño y extensibilidad.

***

# RESULTADO

![Vista de datos](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/WhatsApp%20Image%202021-04-21%20at%2011.48.35%20AM.jpeg)

Como resultado pudimos lograr una interfaz sencilla, elegante, funcional y agradable a la vista del usuario (sin exagerar en los tonos utilizados), con el correcto equilibrio entre la información y los espacios en blanco utilizados (esto para no dañar la vista del lector); Gracias a la investigación previa sobre los diseños UI/UX mas aceptados por los usuarios y las tendencias de hoy en día, así como con la ayuda y opinión del cliente (el cual siempre estuvo dispuesto a participar) se logro establecer una paleta de colores que van acordes con el logotipo de la institución así como el uso de una tipografía adecuada que no dañe el aspecto de la interfaz grafica. En cuanto a la estructura de la misma se tuvo que hacer uno de los diagramas presentados en esta documentación de arquitectura para no perder el objetivo y la funcionalidad de la misma.
***

# CONCLUSION
La documentación de arquitectura de software es documento de suma importancia, ya que básicamente representa el esqueleto y es la base para el  correcto desarrollo de un sistema. Como nos pudimos dar cuenta, el objetivo principal de esta es crear una guía fácilmente entendible que sirva como referencia o punto de apoyo para los nuevos desarrolladores del equipo, además, esta nos ayuda a crear una estructura adecuada para que la aplicación o sistema sea fácilmente escalable, modificable y funcional, permitiendo así, hacer cambios en el sistema de manera rápida y sencilla. Otro punto importante a destacar, es que es sumamente necesario la utilización del documento de especificación de requisitos (DRA), ya que a través de ella podremos obtener los requisitos funcionales y no funcionales recabados previamente con el cliente; requisitos de información que son sumamente necesarios para definir el alcance de la arquitectura y sus objetivos, así como es sumamente necesario para la construcción de los diagramas de estado y de despliegues, de esta manera obtendremos como resultado un prototipo funcional y acorde a lo solicitado por el cliente. Cabe destacar que la documentación de arquitectura de software es un documento que esta en constante actualización(es decir, es altamente modificable) debido a cambios técnicos que van surgiendo durante el desarrollo del sistema, es por ello que siempre al realizar o crear este tipo de documentos o incluso al realizarle alguna modificación se tiene que consultar previamente con el equipo de desarrollo y documentar los cambios hechos en la misma, de esta manera se mantiene organizada toda la documentación para proveer y servir como una fuente de referencia para los analistas, diseñadores y programadores.

***

# BILBIOGRAFIAS
1. Fernando Barraza A. (2021). _Modelado y Diseño de Arquitectura de Software_. Cali, Colombia: Pontificia Universidad Javeriana de Cali. 
Recuperado de: http://cic.javerianacali.edu.co/wiki/lib/exe/fetch.php?media=materias:s2_conceptosdemodelado.pdf
1. Hanan Rodríguez (2014). _Documento de arquitectura de software_. Quito, Ecuador: Repositorio CEDIA.
Recuperado de: http://repositorio.cedia.org.ec/bitstream/123456789/952/1/Documento%20de%20Arquitectura%20CAD-CAM.pdf
1. Hugo F. Sarasty E.(2015). _Documentacion y análisis de los principales frameworks de arquitectura de software en aplicaciones empresariales (pp.28-30)_. Argentina, buenos aires: Universidad nacional de la plata. recuperado de: http://sedici.unlp.edu.ar/bitstream/handle/10915/52183/Documento_completo..pdf?sequence=3&isAllowed=y#:~:text=La%20arquitectura%20del%20software%20Se,dentro%20de%20un%20sistema%20inform%C3%A1tico.
1. Uriel Hernández (2015).MVC (Model, View, Controller). Ciudad de México, México: Código Facilito. Recuperado de:
https://codigofacilito.com/articulos/mvc-model-view-controller-explicado
1. Miguel A. Álvarez (2020). Qué es MVC. Valencia, España: Desarrolloweb. recuperado de: https://desarrolloweb.com/articulos/que-es-mvc.html









 
