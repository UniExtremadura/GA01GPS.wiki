# Informe de Práctica 3: Desarrollo e Integración (GPS)

## 1. Organización del código y Jira

Para esta práctica hemos montado todo el flujo de trabajo usando el estándar **GitFlow**.

* **Ramas y merges:** 
  Dejamos `main` solo para el código limpio y final, y usamos `develop` como nuestra base de operaciones. Cada Historia de Usuario (HU) la hemos programado en su propia rama aislada (`feature/US-XXX`). Al terminar, el volcado a `develop` siempre lo hemos hecho con `git merge --no-ff`. Esto es clave porque es lo que genera los "nudos" en el grafo de GitHub (Network Graph) para que se vea claramente quién ha programado cada cosa y cuándo se ha integrado.

* **Smart Commits:** 
  Para no tener que estar moviendo las tarjetas de Jira a mano, hemos usado *Smart Commits*. Añadiendo comandos como `#time 2h`, `#comment` y `#done` directamente en el mensaje del commit, el tablero de Jira se iba actualizando solo[cite: 8].

## 2. Mis Historias de Usuario (Responsable principal)

Me ha tocado encargarme del sistema de login y de todo el bloque de proveedores (tanto la vista pública como el CRUD del administrador). En estas historias he programado tanto el frontend como el backend:

* **US-002: Inicio y cierre de sesión**
  Era una historia base ("cimiento"), ya que sin esto el resto de compañeros no podían controlar quién entraba a sus partes. Monté el frontend del login y la verificación en el backend para establecer el rol del usuario.

* **US-015: Consulta pública de proveedores**
  La parte visible para cualquier usuario. Hice un HTML público (`proveedores.html`) y los endpoints de lectura (`GET`) en FastAPI que filtran y devuelven solo los proveedores que tienen el estado "disponible".

* **US-016: Gestión de proveedores (Panel Admin)**
  La parte privada. Monté un panel de control separado para poder hacer el CRUD completo (crear, editar y borrar o deshabilitar proveedores). Para protegerlo, metí un middleware de seguridad en el backend (`Depends(verificar_admin)`) que rechaza automáticamente cualquier petición que no venga de un administrador.

## 3. Subtareas de apoyo a otros compañeros

Además de mi parte, he colaborado en ramas de otros compañeros para sacar adelante funcionalidades cruzadas:

* **US-004 (Gestión de usuarios)**
  Como yo me encargaba del login, ayudé en esta historia implementando el sistema de seguridad en las rutas del backend para bloquear a cualquiera que no fuera administrador.

* **US-013 (Comprar servicios)**
  Me encargué de la lógica pura del backend en FastAPI. Hice el endpoint que, antes de dejarte comprar un servicio, comprueba matemáticamente si está disponible y te lo asocia a tu ID de usuario, manejando los mensajes de error si algo falla.

* **US-019 (Registro de incidencias)**
  Hice la base de esta historia. Preparé el formulario HTML del frontend y el endpoint `POST` que recibe la incidencia, valida que los textos no estén vacíos y guarda el ticket en la base de datos con el estado "Pendiente", dejándolo listo para que el admin lo gestione en la siguiente subtarea.

## 4. Retrospectiva: Problemas y soluciones técnicas

Durante estos sprints nos encontramos con un par de líos técnicos que supimos resolver sin cargarnos la metodología:

1. **Dependencias mal planificadas:** 
   En el Excel original programamos la US-004 (que necesita ser administrador) para el Sprint 1, pero mi US-002 (el login que te da ese rol de admin) iba para el Sprint 2. Para no bloquear el código de los compañeros en el primer sprint, "mockeamos" (simulamos) el rol de administrador temporalmente. Lo dejamos documentado en la Retrospectiva como lección aprendida para arreglarlo al juntar las piezas.

2. **Susto con el grafo de GitFlow:** 
   Cerramos administrativamente los sprints en Jira antes de volcar las ramas de código a `develop`. Las ramas se quedaron flotando y parecía un caos. En lugar de borrar ramas o forzar las cosas (lo que habría roto el historial para la evaluación), fuimos metiendo cada historia terminada a `develop` de forma ordenada haciendo los `merge --no-ff`. Al final salvamos el Network Graph y quedó perfecto.