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

## 4. Registro de los cambios y Pull Requests

Las primeras correcciones de espacios y merchandising se guardaron mediante commits directos. Posteriormente realicé cinco Pull Requests con correcciones adicionales, cada una vinculada a sus incidencias de SonarCloud y fusionada en main de mi fork.

| Pull Request | Archivo | Corrección |
| --- | --- | --- |
| [#1](https://github.com/pinuspinacus/GA01GPS/pull/1) | `view/admin-espacios.html` | Añadí contenido al encabezado del detalle del espacio. |
| [#2](https://github.com/pinuspinacus/GA01GPS/pull/2) | `view/servicios.html` | Añadí contenido al encabezado del detalle del servicio. |
| [#3](https://github.com/pinuspinacus/GA01GPS/pull/3) | `view/perfil.html` | Añadí «Mi perfil» al encabezado vacío. |
| [#4](https://github.com/pinuspinacus/GA01GPS/pull/4) | `view/admin-proveedores.html` | Asocié la etiqueta del nombre del proveedor con su campo mediante el atributo for. |
| [#5](https://github.com/pinuspinacus/GA01GPS/pull/5) | `view/admin-proveedores.html` | Asocié las etiquetas de servicio, contacto y estado con sus controles. |

El historial completo puede consultarse en:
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

El análisis posterior a la última fusión corresponde al commit `e998009541a4e7e676062120187538d8deb736f4`.

| Indicador | Resultado |
| --- | --- |
| GitHub Actions | Ejecución completada correctamente |
| Quality Gate | Passed |
| Cobertura del código nuevo | 100 % |
| Líneas nuevas a cubrir | 29 |
| Incidencias nuevas | 0 |
| Incidencias registradas como corregidas | 18 |
| Incidencias abiertas en el proyecto completo | 6 |
| Pull Requests fusionadas | 5 |
| Tests automatizados | 10 superados |

El historial de SonarCloud permite comprobar la evolución desde las 23 incidencias del análisis inicial hasta las 6 abiertas del análisis final. Durante este periodo también se detectó un aviso adicional en un test preexistente.

El fallo inicial del Quality Gate por falta de cobertura quedó resuelto al incorporar los tests y enviar el informe LCOV desde GitHub Actions.

El 100 % de cobertura corresponde al código nuevo, no al proyecto completo.

## 7. Dificultades encontradas

Inicialmente, `frontend.test.cjs` se subió a la raíz del repositorio, mientras que el comando de tests esperaba encontrarlo dentro de `tests-js`. Lo resolví moviéndolo a `tests-js/frontend.test.cjs`.

Las primeras correcciones se guardaron directamente mediante commits. Para completar el proceso de trabajo solicitado, realicé después cinco correcciones adicionales mediante ramas y Pull Requests dirigidas a main de mi fork.

Finalmente comprobé que las cinco PRs estaban fusionadas, que GitHub Actions completaba los tests y el análisis, y que SonarCloud mostraba el Quality Gate superado.

## 8. Enlaces

- Repositorio personal: https://github.com/pinuspinacus/GA01GPS
- Proyecto SonarCloud: https://sonarcloud.io/project/overview?id=pinuspinacus_GA01GPS