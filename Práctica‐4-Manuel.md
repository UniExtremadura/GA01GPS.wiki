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

Las correcciones y la configuración de los tests quedaron registradas mediante commits en mi fork personal.

El historial puede consultarse en:
https://github.com/pinuspinacus/GA01GPS/commits/main/

## 5. Tests y cobertura

Para comprobar las funcionalidades modificadas, incorporé diez tests automatizados de JavaScript en `tests-js/frontend.test.cjs`, utilizando el ejecutor de tests de Node.js y jsdom.

Los tests comprueban:

- La carga, los filtros, el detalle y el reintento de espacios.
- La consulta de disponibilidad y confirmación de reservas.
- La carga, búsqueda y detalle de merchandising.
- Los productos agotados o con disponibilidad sin confirmar.
- La presentación de mensajes de error ante fallos de red o de interfaz.

Añadí `package.json` y `package-lock.json` con las dependencias y los comandos de ejecución. Utilicé c8 para generar el informe `coverage/lcov.info`.

Configuré `sonar-project.properties` para importar ese informe y actualicé `.github/workflows/sonar.yml` para instalar las dependencias y ejecutar los tests antes del análisis.

## 6. Resultado final

La ejecución final de GitHub Actions terminó correctamente. SonarCloud analizó el commit `7b8e3eb5` y mostró los siguientes resultados:

| Indicador | Resultado |
| --- | --- |
| Quality Gate | Passed |
| Cobertura del código nuevo | 100 % |
| Líneas nuevas a cubrir | 29 |
| Incidencias nuevas | 0 |
| Tests automatizados | 10 superados |

El fallo anterior del Quality Gate se debía a una cobertura del código nuevo del 0 %, inferior al 80 % requerido. Tras incorporar los tests y enviar el informe de cobertura, el proyecto superó ese umbral.

Estos resultados corresponden al código nuevo. La reducción de las incidencias originales debe contrastarse con el análisis inicial y el historial de Activity.

## 7. Dificultades encontradas

Inicialmente, el archivo `frontend.test.cjs` se subió a la raíz del repositorio, mientras que el comando de tests esperaba encontrarlo dentro de `tests-js`. Esto provocó un fallo en GitHub Actions.

Lo resolví moviendo el archivo a `tests-js/frontend.test.cjs`. La siguiente ejecución completó los tests y el análisis correctamente.

Las correcciones se guardaron mediante commits directos. Este registro no acredita las cinco Pull Requests fusionadas que solicita la guía, por lo que esa parte del proceso debe comprobarse por separado.

## 8. Enlaces

- Repositorio personal: https://github.com/pinuspinacus/GA01GPS
- Proyecto SonarCloud: https://sonarcloud.io/project/overview?id=pinuspinacus_GA01GPS