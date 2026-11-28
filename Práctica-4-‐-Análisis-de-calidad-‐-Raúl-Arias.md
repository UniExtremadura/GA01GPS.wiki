<html>
<body>
<!--StartFragment--><h1><span>Práctica 4 – Integración de SonarCloud con GitHub Actions</span></h1><h2><span>1. Introducción</span></h2><p><span>Para esta cuarta práctica he trabajado sobre el proyecto Subsonic Festival, desarrollado durante las prácticas anteriores de la asignatura.</span></p><p><span>El objetivo de esta práctica ha sido aprender a utilizar SonarCloud para analizar la calidad del código, detectar incidencias y corregirlas mediante ramas independientes y Pull Requests, utilizando GitHub Actions para automatizar los análisis.</span></p><h2><span>2. Configuración del entorno</span></h2><p><span>Lo primero que hice fue crear un fork del repositorio GA01GPS en mi cuenta personal de GitHub y clonarlo en local. De esta manera, he podido trabajar de forma independiente sin modificar el repositorio original del grupo.</span></p><p><span>A continuación, configuré SonarCloud siguiendo los pasos de la guía proporcionada por el profesor:</span></p><ul><li><p><span>Creación de una organización personal en SonarCloud.</span></p></li><li><p><span>Importación del repositorio de GitHub.</span></p></li><li><p><span>Creación del secreto </span><code><span>SONAR_TOKEN</span></code><span>.</span></p></li><li><p><span>Configuración del archivo </span><code><span>sonar-project.properties</span></code><span>.</span></p></li><li><p><span>Creación del workflow </span><code><span>.github/workflows/sonar.yml</span></code><span>.</span></p></li><li><p><span>Desactivación del análisis automático de SonarCloud para utilizar GitHub Actions.</span></p></li></ul><p><span>Con esta configuración, cada vez que se realiza un push a main o se crea o actualiza una Pull Request, se ejecuta automáticamente un análisis del código.</span></p><p><span>Los componentes que tenía asignados eran Servicios e Incidencias. Durante la práctica también realicé algunas correcciones relacionadas con Espacios y con la configuración del propio workflow de GitHub Actions.</span></p><h2><span>3. Análisis inicial</span></h2><p><span>Una vez terminada la configuración, realicé un primer análisis mediante SonarCloud para conocer el estado del código antes de comenzar con las correcciones.</span></p><p><span>Los resultados iniciales fueron los siguientes:</span></p>
Indicador | Resultado inicial
-- | --
Incidencias de seguridad | 1
Incidencias de fiabilidad | 23
Incidencias de mantenibilidad | 6
Calificación de seguridad | C
Calificación de fiabilidad | C
Calificación de mantenibilidad | A
Duplicación de código | 0 %

<p><span>Al comparar ambos análisis se puede observar una mejora en los resultados de seguridad, fiabilidad y mantenibilidad.</span></p><p><span>Estos valores corresponden al conjunto del código analizado, por lo que no deben atribuirse exclusivamente a mi aportación individual.</span></p><p><span>En cuanto a mi trabajo, he realizado cinco Pull Requests relacionadas con problemas de seguridad, accesibilidad y gestión de promesas, superando todas ellas las comprobaciones automáticas.</span></p><p><span>Además, desde la pestaña Activity de SonarCloud se puede consultar el historial de los análisis realizados y la evolución de las diferentes métricas del proyecto.</span></p><h2><span>7. Conclusiones</span></h2><p><span>Esta práctica me ha servido para aprender a utilizar SonarCloud y a integrarlo con GitHub Actions.</span></p><p><span>Antes de realizarla, no conocía en profundidad cómo funcionaban las herramientas de análisis estático de código. Durante la práctica he podido comprobar cómo detectan problemas que pueden pasar desapercibidos durante el desarrollo, como las promesas sin gestionar o los problemas de accesibilidad.</span></p><p><span>También he aprendido a interpretar las incidencias, consultar el código afectado y aplicar las modificaciones necesarias para solucionarlas.</span></p><p><span>Me parece interesante que el análisis se ejecute automáticamente al crear una Pull Request, ya que permite detectar posibles problemas antes de integrar los cambios en el proyecto.</span></p><p><span>En general, considero que utilizar este tipo de herramientas durante el desarrollo ayuda a mejorar la calidad del código y facilita su mantenimiento.</span></p><h2><span>8. Enlaces</span></h2><ul><li><p><a href="https://github.com/UniExtremadura/GA01GPS"><span>Repositorio original del grupo</span></a></p></li><li><p><a href="https://github.com/rauularias/GA01GPS"><span>Repositorio personal de GitHub</span></a></p></li><li><p><a href="https://sonarcloud.io/project/overview?id=rauularias_GA01GPS"><span>Proyecto SonarCloud</span></a></p></li><li><p><a href="https://github.com/rauularias/GA01GPS/pulls?q=is%3Apr+is%3Amerged"><span>Pull Requests realizadas</span></a></p></li><li><p><a href="https://github.com/rauularias/GA01GPS/actions"><span>GitHub Actions</span></a></p></li><li><p><a href="https://sonarcloud.io/project/issues?id=rauularias_GA01GPS"><span>Incidencias de SonarCloud</span></a></p></li><li><p><a href="https://sonarcloud.io/project/activity?id=rauularias_GA01GPS"><span>Activity de SonarCloud</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Práctica 4 – Integración de SonarCloud con GitHub Actions

## 1. Introducción

Para esta cuarta práctica he trabajado sobre el proyecto Subsonic Festival, desarrollado durante las prácticas anteriores de la asignatura.

El objetivo de esta práctica ha sido aprender a utilizar SonarCloud para analizar la calidad del código, detectar incidencias y corregirlas mediante ramas independientes y Pull Requests, utilizando GitHub Actions para automatizar los análisis.

## 2. Configuración del entorno

Lo primero que hice fue crear un fork del repositorio GA01GPS en mi cuenta personal de GitHub y clonarlo en local. De esta manera, he podido trabajar de forma independiente sin modificar el repositorio original del grupo.

A continuación, configuré SonarCloud siguiendo los pasos de la guía proporcionada por el profesor:

- Creación de una organización personal en SonarCloud.
- Importación del repositorio de GitHub.
- Creación del secreto `SONAR_TOKEN`.
- Configuración del archivo `sonar-project.properties`.
- Creación del workflow `.github/workflows/sonar.yml`.
- Desactivación del análisis automático de SonarCloud para utilizar GitHub Actions.

Con esta configuración, cada vez que se realiza un push a main o se crea o actualiza una Pull Request, se ejecuta automáticamente un análisis del código.

Los componentes que tenía asignados eran Servicios e Incidencias. Durante la práctica también realicé algunas correcciones relacionadas con Espacios y con la configuración del propio workflow de GitHub Actions.

## 3. Análisis inicial

Una vez terminada la configuración, realicé un primer análisis mediante SonarCloud para conocer el estado del código antes de comenzar con las correcciones.

Los resultados iniciales fueron los siguientes:

| Indicador | Resultado inicial |
|---|---:|
| Incidencias de seguridad | 1 |
| Incidencias de fiabilidad | 23 |
| Incidencias de mantenibilidad | 6 |
| Calificación de seguridad | C |
| Calificación de fiabilidad | C |
| Calificación de mantenibilidad | A |
| Duplicación de código | 0 % |

Desde el apartado Issues pude consultar las diferentes incidencias, los archivos afectados, su gravedad y las recomendaciones de SonarCloud para solucionarlas.

A partir de este análisis, seleccioné problemas relacionados con la seguridad, la accesibilidad y la gestión de promesas en JavaScript.

Para realizar cada corrección seguí el siguiente procedimiento:

1. Seleccionar una incidencia en SonarCloud.
2. Crear una rama independiente desde main.
3. Modificar el código afectado.
4. Realizar el commit correspondiente.
5. Subir los cambios a GitHub.
6. Crear una Pull Request.
7. Comprobar el resultado del análisis de SonarCloud.
8. Integrar los cambios en main.

## 4. Correcciones realizadas

### Corrección 1. Seguridad en la dependencia de SonarCloud

- Archivo: `.github/workflows/sonar.yml`
- Rama: `fix/sonar-dependency-sha`
- Tipo: Seguridad.
- Gravedad: Alta.

La primera incidencia estaba relacionada con la versión de una dependencia utilizada en GitHub Actions.

SonarCloud recomendaba utilizar el identificador completo del commit en lugar de una etiqueta de versión, ya que esta podría modificarse.

Código anterior:

    uses: SonarSource/sonarqube-scan-action@v5

Código corregido:

    uses: SonarSource/sonarqube-scan-action@2f77a1ec69fb1d595b06f35ab27e97605bdef703

Para obtener el SHA correspondiente a la versión utilicé el comando `git ls-remote`.

Una vez realizado el cambio, creé la Pull Request y comprobé que el análisis se completaba correctamente.

[[Pull Request 1](https://github.com/rauularias/GA01GPS/pull/1)](https://github.com/rauularias/GA01GPS/pull/1)

### Corrección 2. Accesibilidad del encabezado de espacios

- Archivo: `view/espacios.html`
- Rama: `fix/accesibilidad-espacios`
- Tipo: Fiabilidad y mantenibilidad.

En este caso, SonarCloud detectó que había un encabezado HTML vacío, lo que podía provocar problemas de accesibilidad con los lectores de pantalla.

Para solucionarlo, añadí un texto descriptivo al encabezado, manteniendo su identificador original, ya que se utilizaba desde JavaScript.

Código anterior:

    <h2 id="detalle-titulo"></h2>

Código corregido:

    <h2 id="detalle-titulo">Detalle del espacio</h2>

Tras realizar el cambio, la Pull Request superó las comprobaciones automáticas.

[[Pull Request 2](https://github.com/rauularias/GA01GPS/pull/2)](https://github.com/rauularias/GA01GPS/pull/2)

### Corrección 3. Promesas asíncronas en la reserva de espacios

- Archivo: `view/espacios.js`
- Rama: `fix/promesas-espacios`
- Tipo: Fiabilidad.
- Gravedad: Media.

La siguiente incidencia estaba relacionada con las llamadas a la función asíncrona `tramitarReserva()`.

SonarCloud indicaba que no se estaba gestionando explícitamente la promesa devuelta por esta función.

Para corregirlo, añadí `async` y `await` en los eventos de consulta y confirmación de reservas.

Código anterior:

    consultar.addEventListener('click', () => tramitarReserva(false));

    reservaForm.addEventListener('submit', (evento) => {
        evento.preventDefault();
        if (!confirmar.disabled) tramitarReserva(true);
    });

Código corregido:

    consultar.addEventListener('click', async () => {
        await tramitarReserva(false);
    });

    reservaForm.addEventListener('submit', async (evento) => {
        evento.preventDefault();
        if (!confirmar.disabled) await tramitarReserva(true);
    });

La función ya disponía de un bloque `try/catch` para gestionar los errores de las peticiones, por lo que mantuve esa parte del código.

[[Pull Request 3](https://github.com/rauularias/GA01GPS/pull/3)](https://github.com/rauularias/GA01GPS/pull/3)

### Corrección 4. Promesas en la carga de espacios

- Archivo: `view/espacios.js`
- Rama: `fix/promesas-carga-espacios`
- Tipo: Fiabilidad.
- Gravedad: Media.
- Líneas afectadas: 213 y 216.

En el mismo archivo encontré otras dos incidencias relacionadas con la función `cargarEspacios()`.

En este caso, en lugar de utilizar `await`, utilicé el método `catch` para controlar posibles errores durante la ejecución de la función y mostrar un mensaje al usuario.

Código anterior:

    cargarEspacios();

Código corregido:

    cargarEspacios().catch(error => mensaje(error.message, true));

Realicé este cambio tanto en el evento de envío del formulario como en la carga inicial de los espacios.

Como ambas incidencias estaban relacionadas con la misma función, decidí incluir las dos modificaciones en una única Pull Request.

[[Pull Request 4](https://github.com/rauularias/GA01GPS/pull/4)](https://github.com/rauularias/GA01GPS/pull/4)

### Corrección 5. Promesas en la carga de servicios

- Archivo: `view/servicios.js`
- Rama: `fix/promesas-servicios`
- Tipo: Fiabilidad.
- Gravedad: Media.
- Línea afectada: 142.

La última corrección estaba relacionada con la función asíncrona `loadServices()` del componente Servicios.

El problema era similar al anterior, ya que se estaba llamando a una función asíncrona sin gestionar explícitamente la promesa devuelta.

Código anterior:

    loadServices();

Código corregido:

    loadServices().catch(error => toast(error.message));

Añadí el método `catch` para gestionar posibles errores durante la carga de servicios y mostrar una notificación al usuario.

[[Pull Request 5](https://github.com/rauularias/GA01GPS/pull/5)](https://github.com/rauularias/GA01GPS/pull/5)

## 5. Pull Requests realizadas

En total, he realizado cinco Pull Requests en mi repositorio personal, utilizando una rama independiente para cada corrección.

| Pull Request | Corrección | Commit | Análisis |
|---|---|---|---|
| #1 | Seguridad de la dependencia | f48b7389 | Superado |
| #2 | Accesibilidad del encabezado | 61a5282e | Superado |
| #3 | Promesas en la reserva de espacios | b6bfa156 | Superado |
| #4 | Promesas en la carga de espacios | 54827cd2 | Superado |
| #5 | Promesas en la carga de servicios | 5c1442b | Superado |

Las cinco Pull Requests han superado las comprobaciones automáticas de GitHub Actions y SonarCloud.

Durante este proceso tuve algún problema al crear las Pull Requests, ya que GitHub seleccionaba inicialmente el repositorio original del grupo como destino.

Para solucionarlo, comprobé que tanto el repositorio como la rama de destino fueran los correctos, realizando las integraciones sobre main de mi fork personal.

## 6. Análisis final y evolución del proyecto

Una vez realizadas las correcciones, consulté nuevamente SonarCloud para comprobar el estado del código y compararlo con los resultados obtenidos al inicio de la práctica.

| Indicador | Análisis inicial | Análisis final |
|---|---:|---:|
| Incidencias de seguridad | 1 | 0 |
| Incidencias de fiabilidad | 23 | 18 |
| Incidencias de mantenibilidad | 6 | 5 |
| Calificación de seguridad | C | A |
| Calificación de fiabilidad | C | C |
| Calificación de mantenibilidad | A | A |
| Duplicación de código | 0 % | 0 % |

Al comparar ambos análisis se puede observar una mejora en los resultados de seguridad, fiabilidad y mantenibilidad.

Estos valores corresponden al conjunto del código analizado, por lo que no deben atribuirse exclusivamente a mi aportación individual.

En cuanto a mi trabajo, he realizado cinco Pull Requests relacionadas con problemas de seguridad, accesibilidad y gestión de promesas, superando todas ellas las comprobaciones automáticas.

Además, desde la pestaña Activity de SonarCloud se puede consultar el historial de los análisis realizados y la evolución de las diferentes métricas del proyecto.

## 7. Conclusiones

Esta práctica me ha servido para aprender a utilizar SonarCloud y a integrarlo con GitHub Actions.

Antes de realizarla, no conocía en profundidad cómo funcionaban las herramientas de análisis estático de código. Durante la práctica he podido comprobar cómo detectan problemas que pueden pasar desapercibidos durante el desarrollo, como las promesas sin gestionar o los problemas de accesibilidad.

También he aprendido a interpretar las incidencias, consultar el código afectado y aplicar las modificaciones necesarias para solucionarlas.

Me parece interesante que el análisis se ejecute automáticamente al crear una Pull Request, ya que permite detectar posibles problemas antes de integrar los cambios en el proyecto.

En general, considero que utilizar este tipo de herramientas durante el desarrollo ayuda a mejorar la calidad del código y facilita su mantenimiento.

## 8. Enlaces

- [[Repositorio original del grupo](https://github.com/UniExtremadura/GA01GPS)](https://github.com/UniExtremadura/GA01GPS)
- [[Repositorio personal de GitHub](https://github.com/rauularias/GA01GPS)](https://github.com/rauularias/GA01GPS)
- [[Proyecto SonarCloud](https://sonarcloud.io/project/overview?id=rauularias_GA01GPS)](https://sonarcloud.io/project/overview?id=rauularias_GA01GPS)
- [[Pull Requests realizadas](https://github.com/rauularias/GA01GPS/pulls?q=is%3Apr+is%3Amerged)](https://github.com/rauularias/GA01GPS/pulls?q=is%3Apr+is%3Amerged)
- [[GitHub Actions](https://github.com/rauularias/GA01GPS/actions)](https://github.com/rauularias/GA01GPS/actions)
- [[Incidencias de SonarCloud](https://sonarcloud.io/project/issues?id=rauularias_GA01GPS)](https://sonarcloud.io/project/issues?id=rauularias_GA01GPS)
- [[Activity de SonarCloud](https://sonarcloud.io/project/activity?id=rauularias_GA01GPS)](https://sonarcloud.io/project/activity?id=rauularias_GA01GPS)