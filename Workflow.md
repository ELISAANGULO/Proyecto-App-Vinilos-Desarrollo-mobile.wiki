# Objetivo

A continuación se indicara el flujo seleccionado para el proyecto de vinilos mobile

# Repositorios

Nombre | Ubicación (url/directorio) | Propósito |
------ | ---------------------------| --------- | 
Team tu musica | *[Backend]() *[Mobile](https://github.com/ELISAANGULO/Proyecto-App-Vinilos-Desarrollo-mobile)| Control de versiones de la aplicación, repositorio documental e información del proyecto|
Github| [Github](https://github.com/ELISAANGULO/Proyecto-App-Vinilos-Desarrollo-mobile) | Seguimiento y control del product backlog|

# Esquema flujos

![image](https://user-images.githubusercontent.com/65684643/217714482-297a3896-6421-4d5f-ba2d-a6f690a0df43.png)

# Ramas

Nombre rama | Propósito|
----------- | ---------|
Master / Main | Esta rama contiene el paquete de funcionalidades entregadas al cliente.
Release       | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.
Desarrollo    | En esta rama se integran los cambios desarrollados en cada feature.
Features      | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario y será nombrada teniendo encuenta el ID de la historia de usuario a la que pertenezca Ej: feature/AE001.

# Acuerdos

|Acción | Quién | Cuándo | Dónde|
|------| ------| ------| ------|
|Clonar el repositorio central | El equipo de desarrolladores | Al iniciar el proyecto | A la maquina local de cada desarrollador|
|Crear la rama Feature de la siguiente manera "Feature"/"nombre HU"| Desarrollador responsable de la HU| En el desarrollo | Maquina local del desarrollador y en el git remoto|
|Desarrollar la rama feature en el escritorio local| Desarrollador responsable de la HU| En el desarrollo | Maquina local del desarrollador |
|Realizar las pruebas unitarias para la HU solo para Backend, verificar que las pruebas pasen y hacer commit y push al proyecto remoto| Desarrollador responsable de la HU| Al finalizar el desarrollo de la feature. Verificar que se corrieron y se pasaron todos los tests | Maquina local del desarrollador y en el proyecto remoto |
| Pull request para generar autorización para hacer merge a la rama develop| Desarrollador responsable de la HU | Generación de pull request| Repositorio remoto |
| Crear rama release desde la rama develop | Desarrollador responsable de la HU |al crear la rama release para subir el proyecto| Repositorio remoto |
| Pull request para generar autorización para hacer merge a la rama maste| Desarrollador responsable de la HU | Generación de pull request para subir a la rama master| Repositorio remoto |   