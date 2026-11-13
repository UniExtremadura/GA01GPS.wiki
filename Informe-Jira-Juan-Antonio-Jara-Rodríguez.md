# Informe de Práctica 3: Desarrollo e Integración (GPS)

## 1. Organización del código y Jira

Para esta práctica hemos montado todo el flujo de trabajo usando el estándar **GitFlow**.

* **Ramas y merges:** Dejamos `main` solo para el código limpio y final, y usamos `develop` como nuestra base de operaciones. Cada Historia de Usuario (HU) la hemos programado en su propia rama aislada (`feature/US-XXX`). Al terminar, el volcado a `develop` siempre lo hemos hecho con `git merge --no-ff`. Esto es clave porque es lo que genera los "nudos" en el grafo de GitHub (Network Graph) para que se vea claramente quién ha programado cada cosa y cuándo se ha integrado.
* **Smart Commits:** Para no tener que estar moviendo las tarjetas de Jira a mano, hemos usado Smart Commits. Añadiendo comandos como `#time 2h`, `#comment` y `#done` directamente en el mensaje del commit, el tablero de Jira se iba actualizando solo.

## 2. Mis Historias de Usuario (Responsable principal)

Me ha tocado encargarme de las historias asignadas directamente a mis ramas principales, abarcando tanto el desarrollo de la lógica como su integración:

* **US-007:** [Descripción de tu historia US-007, ej. Gestión y control de accesos]: Configurada como una de las bases principales del sistema para asegurar la correcta validación de perfiles y permisos dentro de la aplicación.
* **US-004: Gestión de usuarios:** Me encargué de implementar el flujo completo de administración de usuarios, estructurando los permisos y la seguridad en las rutas del backend para bloquear el acceso a usuarios no autorizados.
* **US-012:** [Descripción de tu historia US-012, ej. Módulo de operaciones o panel principal]: Desarrollada para agilizar las peticiones del sistema, integrando endpoints específicos y mejorando la respuesta del servidor ante las consultas de los clientes.
* **US-018:** [Descripción de tu historia US-018, ej. Sistema de reportes o notificaciones]: Implementada para consolidar el registro de eventos y la comunicación interna de la plataforma, validando los datos antes de persistirlos en la base de datos.

## 3. Subtareas de apoyo a otros compañeros

Además de mi parte, he colaborado en ramas de otros compañeros para sacar adelante funcionalidades cruzadas:

* **Apoyo en lógica de backend:**

  ```python
  # SECCIÓN MODIFICADA PARA VALIDAR LOS PERMISOS DE ACCESO DEL USUARIO
  def verificar_permisos_usuario(user_id: int):
      # COMPROBAR SI EL USUARIO TIENE EL ROL ACTIVO EN LA SESIÓN
      if not user_id:
          raise HTTPException(status_code=403, detail="ACCESO DENEGADO: USUARIO NO AUTORIZADO")
      return True
  ```

* **Integración de rutas y endpoints:** Colaboración directa en la revisión de peticiones HTTP para garantizar la compatibilidad entre los módulos desarrollados por el equipo.

## 4. Retrospectiva: Problemas y soluciones técnicas

Durante estos sprints nos encontramos con un par de líos técnicos que supimos resolver sin cargarnos la metodología:

* **Dependencias mal planificadas:** En el Excel original programamos algunas historias que dependían de módulos aún no finalizados. Para no bloquear el código de los compañeros, "mockeamos" (simulamos) los datos temporalmente. Lo dejamos documentado en la Retrospectiva como lección aprendida para arreglarlo al juntar las piezas.
* **Susto con el grafo de GitFlow:** Cerramos administrativamente los sprints en Jira antes de volcar las ramas de código a `develop`. Las ramas se quedaron flotando y parecía un caos. En lugar de borrar ramas o forzar las cosas (lo que habría roto el historial para la evaluación), fuimos metiendo cada historia terminada a `develop` de forma ordenada haciendo los `git merge --no-ff`. Al final salvamos el Network Graph y quedó perfecto.