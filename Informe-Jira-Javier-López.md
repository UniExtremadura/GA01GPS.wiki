# Informe individual de Práctica 3: Desarrollo e Integración (GPS)

## 1. Organización del código y seguimiento en Jira

Durante la práctica trabajé en las historias y subtareas que Jira me asignó. Organicé los cambios en ramas de funcionalidad y vinculé los commits a las incidencias con Smart Commits (`#time`, `#comment` y `#done`).

Para integrar el trabajo en `develop` utilicé merges `--no-ff`, que conservan en el historial de GitHub la rama de origen y el momento de integración. También comprobé las ramas con `git status` y actualicé la información remota con `git fetch origin`.

## 2. Historias principales asignadas

Tengo asignadas como responsable estas historias:

- **US-001 — Registro de usuario (SCRUM-56).**
- **US-005 — Consulta de entradas disponibles (SCRUM-86).**
- **US-011 — Gestión de espacios (SCRUM-65).**
- **US-013 — Gestión de servicios del usuario (SCRUM-93).**
- **US-017 — Consulta de productos de merchandising (SCRUM-40).**

## 3. Subtareas asignadas y trabajo realizado

Según el reparto y el estado de Jira, trabajé en las siguientes subtareas:

- **US-001:** SCRUM-57, formulario de registro de usuario.
- **US-005:** SCRUM-87, visualización de entradas disponibles.
- **US-006:** SCRUM-90, interfaz de adquisición simulada de entradas.
- **US-008:** SCRUM-36, gestión y actualización de entradas.
- **US-011:** SCRUM-66, creación y modificación de espacios.
- **US-013:** SCRUM-94, interfaz de gestión de servicios del usuario.
- **US-014:** SCRUM-69, creación de servicios.
- **US-017:** SCRUM-41, visualización del catálogo de merchandising.
- **US-018:** SCRUM-49, diseño del catálogo; SCRUM-50, gestión administrativa de productos; y SCRUM-51, validación de sus datos.

En la subtarea **SCRUM-66** implementé las operaciones administrativas para crear y modificar espacios, junto con validaciones de campos, capacidad y nombres duplicados. Añadí pruebas para comprobar la creación, modificación, permisos y errores; las seis pruebas ejecutadas finalizaron correctamente.

En **SCRUM-69** preparé el formulario de alta de servicios, sus validaciones y mensajes de resultado, además de pruebas para el registro, los permisos y los datos inválidos. El trabajo se subió a la rama `feature/SCRUM-33-US-014-Gestión-de-servicios`, que después aparece integrada en `develop`.

Para **SCRUM-49** definí el modelo de producto de merchandising y preparé datos ficticios para el catálogo. Después trabajé en las subtareas SCRUM-50 y SCRUM-51, centradas en la gestión administrativa y la validación de los datos.

## 4. Colaboración e integración con el equipo

Mis aportaciones cubrieron distintas áreas del proyecto: registro de usuarios, entradas, espacios, servicios y merchandising. Para las tareas compartidas, trabajé en las ramas de sus historias y participé en la integración de los cambios en `develop`.

Durante la integración de SCRUM-65 resolví un conflicto en `view/admin-dashboard.html`, conservando tanto el acceso a la gestión de espacios como el acceso a la gestión de servicios.

## 5. Retrospectiva: problemas y aprendizajes

Una de las principales dificultades fue distinguir entre `git fetch`, que actualiza la información de las ramas remotas, y `git pull`, que además intenta integrar esos cambios en la rama local. Algunas sincronizaciones generaron commits de merge locales que no eran necesarios. Aprendí a usar `git pull --ff-only` cuando solo necesito avanzar una rama atrasada y a comprobar la rama actual antes de ejecutar un merge.

También aprendí a revisar los conflictos antes de completar un merge y a conservar los cambios necesarios de ambas ramas. Finalmente, ejecuté las pruebas de la subtarea de espacios antes de integrar su rama en `develop`.