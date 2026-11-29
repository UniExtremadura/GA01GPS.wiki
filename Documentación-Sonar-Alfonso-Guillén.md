# Análisis de Calidad y Mejora del Código con SonarCloud (Trabajo Práctico 4)

## 1. Objetivo y Alcance
Documentación del proceso individual de integración continua de análisis estático mediante **SonarCloud** y **GitHub Actions** sobre el repositorio bifurcado (*fork*) del proyecto **GA01GPS**, con el fin de evaluar la salud del código y resolver incidencias de calidad siguiendo el flujo de trabajo basado en ramas y *Pull Requests*.

* **Repositorio individual (Fork):** `https://github.com/aguillenf05/GA01GPS`
* **Proyecto en SonarCloud:** `aguillenf05_GA01GPS`
* **Componente analizado:** Vistas HTML de administración (`view/admin-proveedores.html`)

---

## 2. Configuración del Entorno e Integración Continua

### 2.1. Preparación del Fork y SonarCloud
1. Se realizó un *fork* público del repositorio principal del proyecto (`UniExtremadura/GA01GPS`) bajo la cuenta individual `aguillenf05`.
2. Se vinculó el repositorio en **SonarCloud** creando el proyecto `aguillenf05_GA01GPS` y desactivando el análisis automático para delegar la ejecución en GitHub Actions.
3. Se generó un token de autenticación en SonarCloud y se almacenó de forma segura en GitHub bajo **Settings → Secrets and variables → Actions** con el nombre `SONAR_TOKEN`.

### 2.2. Archivos de Configuración Añadidos
* **`sonar-project.properties`:** Define la clave del proyecto (`sonar.projectKey=aguillenf05_GA01GPS`), la organización (`sonar.organization=aguillenf05`) y la codificación de fuentes (`UTF-8`).
* **`.github/workflows/sonar.yml`:** Flujo de trabajo de GitHub Actions que dispara el escáner oficial de SonarCloud ante cada `push` en la rama `main` y ante cada `pull_request` abierta o actualizada.

---

## 3. Línea Base Inicial
Tras integrar el *workflow* en `main`, se ejecutó el primer análisis completo del proyecto antes de aplicar modificaciones funcionales o de calidad, estableciendo la línea base inicial en el panel **Activity** de SonarCloud.

---

## 4. Resolución de Incidencias

### 4.1. Incidencias Seleccionadas
Del listado generado por SonarCloud en la sección **Issues**, se seleccionaron **5 incidencias de fiabilidad y accesibilidad** localizadas en el formulario del componente `view/admin-proveedores.html` (severidad *Medium*):

| Archivo | Líneas | Regla / Descripción de SonarCloud | Categoría |
| :--- | :--- | :--- | :--- |
| `view/admin-proveedores.html` | L56, L60, L64 | *A form label must be associated with a control and have accessible text.* | Reliability / Accessibility |
| `view/admin-proveedores.html` | L57, L61 | *Associate a valid label to this input field.* | Reliability / Accessibility |

### 4.2. Flujo de Desarrollo Aplicado
1. **Creación de rama específica:** Se creó la rama `fix/sonar-labels-admin-proveedores` a partir de `main`.
2. **Corrección del código:** Se asociaron explícitamente todas las etiquetas `<label>` de los campos del formulario (`Nombre`, `Servicio`, `Contacto` y `Estado`) mediante el atributo `for` vinculado al `id` correspondiente de cada control (`prov-nombre`, `prov-servicio`, `prov-contacto` y `prov-estado`).
3. **Pull Request y Verificación Automática:**
   * Se abrió la *Pull Request* hacia `aguillenf05:main` documentando la corrección.
   * El *workflow* de GitHub Actions analizó la rama de la PR y SonarCloud validó que el *Quality Gate* pasaba en verde sin introducir nuevos problemas.
4. **Fusión (*Merge*):** Una vez verificado el análisis automático, se realizó el *merge* de la rama a `main`.

---

## 5. Resultados y Verificación en SonarCloud
Tras fusionar la *Pull Request* en `main`:
1. GitHub Actions ejecutó automáticamente un nuevo análisis completo sobre la rama principal.
2. En la pestaña **Issues** de SonarCloud se verificó que las **5 incidencias** de `view/admin-proveedores.html` pasaron a estado resuelto/cerrado.
3. En la sección **Activity** del proyecto se refleja la evolución positiva con la reducción del número total de incidencias abiertas respecto a la línea base inicial.