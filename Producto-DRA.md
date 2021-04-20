# INDICE 

***
# LISTA DE FIGURAS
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







 
