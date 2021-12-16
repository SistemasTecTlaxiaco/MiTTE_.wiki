### Los repositorios son sistemas de información que preservan y organizan materiales científicos y académicos como apoyo a la investigación y el aprendizaje, a la vez que garantizan el acceso a la información
### Los repositorios son sitios remotos donde se almacena el código de nuestros proyectos que son accesibles por cualquier miembro del equipo de desarrollo y en ocasiones de forma pública. Es el repositorio central del proyecto el único lugar de donde se debería copiar o clonar el código para cualquiera de los servidores anteriormente mencionados. En los últimos años el uso de repositorios y herramientas de control de versiones ha sido parte fundamental del desarrollo de cualquier proyecto a gran o pequeña escala, GitHub y Bitbucket son los servicios más usados para esta tarea.

## Git en el servidor - Configurando Git en un servidor
### Para configurar por primera vez un servidor de Git, hay que exportar un repositorio existente en un nuevo repositorio vacío - un repositorio que no contiene un directorio de trabajo. Esto es generalmente fácil de hacer. Para clonar el repositorio con el fin de crear un nuevo repositorio vacío, se ejecuta el comando clone con la opción --bare. Por convención, los directorios del repositorio vacío terminan en .git, así:
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/22.jpg)

### Deberías tener ahora una copia de los datos del directorio Git en tu directorio my_project.git. Esto es más o menos equivalente a algo así:
![](https://github.com/SistemasTecTlaxiaco/MiTTE_/blob/main/Wiki-imagenes/23.jpg)

### Hay un par de pequeñas diferencias en el archivo de configuración; pero para tú propósito, esto es casi la misma cosa. Toma el repositorio Git en sí mismo, sin un directorio de trabajo, y crea un directorio específicamente para él solo.


