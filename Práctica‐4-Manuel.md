# Práctica 4 — SonarCloud con GitHub Actions

**Alumno:** Manuel Lorenzo Mata  
**Proyecto:** GA01GPS

## 1. Preparación del trabajo

Revisé las incidencias detectadas por SonarCloud en las funcionalidades de consulta de espacios y disponibilidad de merchandising.

Los archivos sobre los que trabajé fueron `view/espacios.html`, `view/espacios.js`, `view/merchandising.html` y `view/merchandising.js`. Realicé las modificaciones desde el editor de GitHub y guardé las correcciones mediante commits.

## 2. SonarCloud y GitHub Actions

El proyecto dispone de configuración de análisis mediante `sonar-project.properties` y GitHub Actions. La autenticación con SonarCloud utiliza el secreto `SONAR_TOKEN`.

Utilicé el listado de incidencias de SonarCloud para localizar los archivos y las líneas afectadas. Las correcciones se centraron en dos tipos de problemas: encabezados HTML vacíos y llamadas asíncronas sin gestión explícita del rechazo de sus promesas.

## 3. Corrección de incidencias

| Archivo | Incidencia | Corrección |
| --- | --- | --- |
| `view/espacios.html` | Encabezado vacío en el detalle del espacio. | Añadí «Detalle del espacio» al encabezado `h2` con identificador `detalle-titulo`. |
| `view/espacios.js` | Promesa sin gestión explícita del rechazo al confirmar una reserva. | Añadí `.catch()` a `tramitarReserva(true)` para mostrar un mensaje de error si falla la operación. |
| `view/espacios.js` | Promesa sin gestión explícita del rechazo al consultar espacios desde el formulario. | Añadí `.catch()` a `cargarEspacios()` para informar del fallo y mostrar la opción de reintentar. |
| `view/espacios.js` | Llamadas asíncronas en la carga inicial, el restablecimiento de filtros y el reintento. | Creé `cargarEspaciosSeguro()`, que incorpora un manejador `.catch()`, y la utilicé en esos puntos. |
| `view/merchandising.html` | Encabezado vacío en el detalle del producto. | Añadí «Detalle del producto» al encabezado `h2` con identificador `detail-name`. |
| `view/merchandising.js` | Promesa sin gestión explícita del rechazo en la carga inicial del catálogo. | Añadí `.catch()` a `loadProducts()` para mostrar un mensaje de error y habilitar el reintento. |

Los textos iniciales de los encabezados permiten que tengan contenido accesible desde la carga del HTML. Conservé sus identificadores para que JavaScript siga actualizándolos con el nombre del espacio o del producto seleccionado.

En JavaScript, los manejadores `.catch()` gestionan posibles rechazos de las promesas y muestran información al usuario cuando falla una operación.

## 4. Registro de los cambios

Las modificaciones se guardaron con los siguientes mensajes de commit:

- `Corrige encabezado vacío en el detalle de espacios`
- `Gestiona errores de la promesa al confirmar una reserva`
- `Gestiona errores al cargar espacios desde el formulario`
- `Gestiona errores en la carga inicial y recarga de espacios`
- `Corrige encabezado vacío en el detalle de merchandising`
- `Gestiona errores en la carga inicial del catálogo`

## 5. Comprobación y dificultades encontradas

Las correcciones quedaron guardadas mediante commits. Queda pendiente confirmar que el análisis del último commit se ejecuta correctamente y que las incidencias correspondientes desaparecen de SonarCloud.

Durante el trabajo surgió una duda porque no aparecían Pull Requests después de guardar los cambios. Se aclaró que un commit no crea automáticamente una Pull Request: esta requiere una rama de origen y una rama de destino.

Al contrastar posteriormente las correcciones del equipo, se detectaron coincidencias con cambios realizados por otros compañeros en espacios y merchandising. La comprobación final debe realizarse sobre la versión integrada que se vaya a entregar.