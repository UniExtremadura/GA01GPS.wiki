# Informe de Práctica 3: Desarrollo e Integración (GPS)

## 1. Organización del código y Jira

Durante esta práctica hemos trabajado utilizando la metodología GitFlow para organizar el desarrollo del proyecto Subsonic Festival y facilitar la integración del código de todos los integrantes.

**Ramas y merges:** Hemos utilizado la rama `main` para mantener la versión estable del proyecto y `develop` como rama principal de desarrollo. Para cada Historia de Usuario (US) creamos una rama independiente `feature`, de manera que cada grupo de subtareas pudiera desarrollarse sin interferir con el trabajo de los demás. Una vez terminadas las historias, realizamos los merges a `develop` utilizando `git merge --no-ff`, conservando así el historial de integración.

**Organización en Jira:** Cada historia se dividió en varias subtareas que se repartieron entre los integrantes del equipo. Aunque cada historia tenía un responsable principal, esto no significaba que esa persona tuviera que desarrollar todas sus subtareas. En mi caso, he sido responsable de cuatro historias, participando directamente en algunas de sus implementaciones y supervisando el desarrollo de las restantes.

**Smart Commits:** Para relacionar el trabajo realizado en GitHub con Jira, utilizamos Smart Commits incluyendo comandos como `#time`, `#comment` y `#done` en los mensajes de los commits. De esta forma podíamos registrar el tiempo dedicado, añadir comentarios y actualizar el estado de las subtareas.

## 2. Mis Historias de Usuario (Responsable principal)

Durante la práctica he sido responsable de las historias US-003, US-008, US-014 y US-019. Mi función consistía en organizar el trabajo de estas historias, comprobar que las subtareas se completaban y colaborar en su desarrollo cuando me correspondía.

### US-003: Consulta y modificación del perfil

Esta historia estaba relacionada con la posibilidad de que los usuarios consultaran y modificaran sus datos personales.

El trabajo se dividió entre varios compañeros. Una parte consistía en implementar la consulta del perfil y otra en permitir su modificación.

En mi caso, participé en la implementación de la modificación del perfil mediante una petición `PUT` en FastAPI, incluyendo las validaciones necesarias para comprobar los datos introducidos. También trabajé en las pruebas para verificar que las modificaciones se realizaban correctamente.

Al finalizar, comprobamos el funcionamiento de las operaciones y su integración con el resto del sistema de usuarios.

### US-008: Gestión de entradas por administrador

Esta historia permitía que los administradores gestionaran las entradas del festival desde un panel específico.

El desarrollo incluía tanto la interfaz de administración como las operaciones del backend y sus correspondientes validaciones.

Mi participación se centró en la validación de las operaciones y el control de permisos. Preparé las comprobaciones necesarias para asegurar que únicamente los usuarios autorizados pudieran realizar acciones administrativas y que los datos de las entradas fueran correctos.

También se realizaron pruebas para verificar el comportamiento del sistema ante operaciones válidas e intentos de acceso no autorizados.

### US-014: Validación de permisos y gestión de servicios

Esta historia estaba relacionada con la administración de los servicios disponibles en el festival.

El trabajo de mis compañeros incluía las operaciones de creación, consulta, modificación y deshabilitación de servicios, además de su interfaz de administración.

Mi subtarea consistió en comprobar que estas operaciones funcionaran correctamente. Para ello, preparé pruebas automatizadas destinadas a verificar los permisos de administrador, la validación de los datos, la correcta actualización de los servicios y el rechazo de operaciones realizadas por usuarios sin autorización.

También documenté las comprobaciones realizadas para dejar constancia de la validación de esta funcionalidad.

### US-019: Gestión y seguimiento de incidencias

Esta historia permitía registrar incidencias relacionadas con el festival y realizar su seguimiento desde el sistema.

El desarrollo se repartió entre diferentes subtareas, incluyendo el registro de incidencias y las operaciones de gestión por parte de los administradores.

En mi caso, participé en la parte de gestión administrativa de incidencias, trabajando sobre las operaciones del backend y la interfaz correspondiente.

También preparé pruebas para comprobar que las incidencias podían consultarse y gestionarse correctamente, verificando las validaciones y las restricciones de acceso.

Como responsable de la historia, también debía asegurarme de que las distintas partes desarrolladas por el equipo quedaran integradas.

## 3. Subtareas de apoyo a otros compañeros

Además de las historias de las que era responsable, también he participado en otras historias lideradas por mis compañeros. Esto nos permitió repartir mejor el trabajo y avanzar en diferentes funcionalidades del proyecto.

**US-002 — Inicio y cierre de sesión:** Participé en la parte relacionada con el cierre de sesión, trabajando sobre la funcionalidad que permite finalizar la sesión del usuario.

**US-007 — Consulta de entradas adquiridas:** Trabajé en la visualización del listado de entradas compradas por un usuario, preparando los archivos del frontend y las pruebas correspondientes. También participé en la verificación de los criterios de aceptación de la historia.

**US-010 — Validación de disponibilidad de espacios:** Me encargué de preparar pruebas para comprobar el funcionamiento de las reservas de espacios, incluyendo la disponibilidad, las reservas duplicadas y las restricciones de acceso. También documenté las evidencias de las pruebas.

**US-011 — Validación de permisos y disponibilidad de espacios:** Participé en la comprobación de los permisos de administrador y en la validación de las operaciones relacionadas con los espacios. Para ello, preparé pruebas automatizadas y documentación de las comprobaciones realizadas.

En estas historias no era el responsable principal, pero colaboré desarrollando las subtareas que tenía asignadas y subiendo los cambios a sus respectivas ramas.

## 4. Retrospectiva: Problemas y soluciones técnicas

Durante el desarrollo de la práctica nos encontramos con algunas dificultades relacionadas principalmente con el trabajo en equipo, la integración del código y la gestión de las ramas.

**Trabajo simultáneo en distintas historias:** Al estar varios compañeros trabajando sobre el mismo repositorio, era importante mantener cada funcionalidad en su rama correspondiente. Esto nos permitió evitar que los cambios de una historia afectaran directamente a otras que todavía estaban en desarrollo.

**Cambios entre ramas:** En algunos momentos tuvimos problemas al cambiar de una rama a otra porque existían archivos modificados o sin seguimiento. Para solucionarlo utilizamos herramientas de Git como `git stash`, que permitían guardar temporalmente los cambios y continuar trabajando sin perder el código.

**Integración del trabajo de los compañeros:** Como las historias estaban divididas en subtareas, era necesario comprobar que el código desarrollado por diferentes integrantes funcionara conjuntamente. Por eso, además de implementar funcionalidades, dedicamos parte del trabajo a realizar pruebas y validar los permisos y las operaciones del backend.

**Organización de los commits:** También tuvimos que prestar atención a realizar los Smart Commits con la clave correcta de cada subtarea, registrar las horas y subir los cambios a la rama correspondiente antes de realizar los merges.

**Valoración final:** Considero que esta práctica nos ha servido para entender mejor cómo se organiza un proyecto de software en equipo. No se trataba únicamente de programar funcionalidades, sino también de repartir tareas, coordinarse con otros compañeros, utilizar Jira para el seguimiento y mantener un repositorio organizado mediante GitFlow.

Además, trabajar tanto como responsable de algunas historias como desarrollador de subtareas en otras me ha permitido conocer las dos partes del proceso: la gestión del trabajo y su implementación técnica.