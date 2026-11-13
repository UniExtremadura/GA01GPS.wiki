# Informe individual de la Práctica 3
**Desarrollo e Integración · GPS · Subsonic Festival (GA01GPS)**

## 1. Organización del código y Jira

En el equipo seguimos GitFlow. Reservamos `main` para las versiones estables, usamos `develop` como rama de integración y trabajamos cada historia de usuario en su propia rama `feature`. Al integrar una historia en `develop` usamos `git merge --no-ff` para que su incorporación quedara visible en el historial de GitHub.

Para relacionar el trabajo con Jira usamos la clave de la incidencia en los mensajes de commit y los comandos de Smart Commits, como `#time` para registrar el tiempo, `#comment` para dejar constancia del trabajo y `#done` para cerrar la tarea cuando correspondía.

## 2. Mi historia de usuario principal

**US-009 — Consulta y filtrado de espacios disponibles (SCRUM-30).** Me encargué de la consulta de espacios disponibles del festival y de los filtros del listado. El usuario puede ver la oferta de espacios y acotar los resultados según sus criterios antes de elegir uno. Trabajé esta funcionalidad en su propia rama y la revisé siguiendo los criterios de aceptación de la historia.

## 3. Subtareas y apoyo a otros compañeros

**US-005 — Consulta de entradas disponibles.** Trabajé en la vista del listado de entradas. Conecté el JavaScript de la página con la API de entradas disponibles y preparé la presentación de los nombres e iconos de los distintos tipos de entrada.

**US-006 — Adquisición simulada de entradas.** Me encargué de la subtarea de adquisición simulada. Trabajé en el flujo que permite al usuario seleccionar una entrada disponible y confirmar la operación dentro de la plataforma.

**US-014 — Consulta, modificación y eliminación de servicios (SCRUM-33).** Desarrollé la parte del panel de administración que permite listar los servicios, abrir su ficha, editar sus datos y dar de baja un servicio. La baja lo retira de la oferta e impide nuevas adquisiciones. Las comprobaciones de la API cubrieron los cambios en el catálogo, el rechazo de datos inválidos y el bloqueo de nuevas adquisiciones tras la baja.

**US-017 — Consulta de disponibilidad de productos de merchandising (SCRUM-40).** Trabajé en la subtarea de consultar la disponibilidad de los productos y mostrar su estado. Incluí el caso de los productos sin existencias para que el usuario pudiera distinguirlos de los que estaban disponibles.

**US-010 — Reserva de un espacio (SCRUM-31).** Integré en `develop` la rama remota de mi compañero, que incluía su trabajo sobre la disponibilidad de las franjas, el control de reservas duplicadas, la validación de la sesión y los avisos al usuario. Resolví el conflicto de integración en `Espacios/main.py` y publiqué el merge en GitHub con el commit `04ff975`.

## 4. Retrospectiva y problemas de integración

Durante la integración de US-010 apareció un conflicto porque la rama de reservas y `develop` habían modificado `Espacios/main.py`. Revisé ambas versiones y conservé la configuración que necesitaba la gestión de espacios de `develop`, además de conectar las rutas de reservas. El conflicto me hizo ver que, cuando dos historias comparten el mismo archivo, hay que revisar qué necesita cada funcionalidad antes de dar por resuelto el merge.

También revisé un `push` anterior que había publicado un commit de merge generado al actualizar `develop`. Comparé los dos commits con `git diff --stat` y comprobé que los archivos eran idénticos. Esa comprobación me ayudó a distinguir los cambios del historial de los cambios efectivos en el código y a identificar qué merge seguía pendiente.