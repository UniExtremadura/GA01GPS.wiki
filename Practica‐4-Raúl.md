# Práctica 4 – Integración de SonarCloud con GitHub Actions

## 1. Introducción

Para esta cuarta práctica he trabajado sobre el proyecto Subsonic Festival, desarrollado durante las prácticas anteriores de la asignatura.

El objetivo ha sido aprender a utilizar SonarCloud para analizar la calidad del código, detectar incidencias y corregirlas mediante ramas independientes y Pull Requests, utilizando GitHub Actions para automatizar los análisis.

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

Los componentes que tenía asignados inicialmente eran Servicios e Incidencias. Durante la práctica también realicé algunas correcciones relacionadas con Espacios y con la configuración del propio workflow de GitHub Actions.

<img width="1842" height="898" alt="image" src="https://github.com/user-attachments/assets/bee787c3-1f43-49bf-a767-4bb41ed8121d" />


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


<img width="1497" height="662" alt="Captura de pantalla 2026-11-25 110339" src="https://github.com/user-attachments/assets/198fd023-3043-451e-b18c-e14d60f27059" />


Desde el apartado Issues pude consultar las diferentes incidencias, los archivos afectados, su gravedad y las recomendaciones de SonarCloud para solucionarlas.

A partir de este análisis, seleccioné problemas relacionados con la seguridad, la accesibilidad y la gestión de promesas en JavaScript.

Para realizar las correcciones seguí el siguiente procedimiento:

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

```yaml
uses: SonarSource/sonarqube-scan-action@v5
```

Código corregido:

```yaml
uses: SonarSource/sonarqube-scan-action@2f77a1ec69fb1d595b06f35ab27e97605bdef703
```

Para obtener el SHA correspondiente a la versión utilicé el comando `git ls-remote`.

Una vez realizado el cambio, creé la Pull Request y comprobé que el análisis se completaba correctamente.

[Pull Request 1](https://github.com/rauularias/GA01GPS/pull/1)

### Corrección 2. Accesibilidad del encabezado de espacios

- Archivo: `view/espacios.html`
- Rama: `fix/accesibilidad-espacios`
- Tipo: Fiabilidad y mantenibilidad.

En este caso, SonarCloud detectó que había un encabezado HTML vacío, lo que podía provocar problemas de accesibilidad con los lectores de pantalla.

Para solucionarlo, añadí un texto descriptivo al encabezado, manteniendo su identificador original, ya que se utilizaba desde JavaScript.

Código anterior:

```html
<h2 id="detalle-titulo"></h2>
```

Código corregido:

```html
<h2 id="detalle-titulo">Detalle del espacio</h2>
```

Tras realizar el cambio, la Pull Request superó las comprobaciones automáticas.

[Pull Request 2](https://github.com/rauularias/GA01GPS/pull/2)

### Corrección 3. Promesas asíncronas en la reserva de espacios

- Archivo: `view/espacios.js`
- Rama: `fix/promesas-espacios`
- Tipo: Fiabilidad.
- Gravedad: Media.

La siguiente incidencia estaba relacionada con las llamadas a la función asíncrona `tramitarReserva()`.

SonarCloud indicaba que no se estaba gestionando explícitamente la promesa devuelta por esta función.

Para corregirlo, añadí `async` y `await` en los eventos de consulta y confirmación de reservas.

Código anterior:

```javascript
consultar.addEventListener('click', () => tramitarReserva(false));

reservaForm.addEventListener('submit', (evento) => {
    evento.preventDefault();
    if (!confirmar.disabled) tramitarReserva(true);
});
```

Código corregido:

```javascript
consultar.addEventListener('click', async () => {
    await tramitarReserva(false);
});

reservaForm.addEventListener('submit', async (evento) => {
    evento.preventDefault();
    if (!confirmar.disabled) await tramitarReserva(true);
});
```

La función ya disponía de un bloque `try/catch` para gestionar los errores de las peticiones, por lo que mantuve esa parte del código.

[Pull Request 3](https://github.com/rauularias/GA01GPS/pull/3)

### Corrección 4. Promesas en la carga de espacios

- Archivo: `view/espacios.js`
- Rama: `fix/promesas-carga-espacios`
- Tipo: Fiabilidad.
- Gravedad: Media.
- Líneas afectadas: 213 y 216.

En el mismo archivo encontré otras dos incidencias relacionadas con la función `cargarEspacios()`.

En este caso, en lugar de utilizar `await`, utilicé el método `catch` para controlar posibles errores durante la ejecución de la función y mostrar un mensaje al usuario.

Código anterior:

```javascript
cargarEspacios();
```

Código corregido:

```javascript
cargarEspacios().catch(error => mensaje(error.message, true));
```

Realicé este cambio tanto en el evento de envío del formulario como en la carga inicial de los espacios.

Como ambas incidencias estaban relacionadas con la misma función, decidí incluir las dos modificaciones en una única Pull Request.

[Pull Request 4](https://github.com/rauularias/GA01GPS/pull/4)

### Corrección 5. Promesas en la carga de servicios

- Archivo: `view/servicios.js`
- Rama: `fix/promesas-servicios`
- Tipo: Fiabilidad.
- Gravedad: Media.
- Línea afectada: 142.

La última corrección estaba relacionada con la función asíncrona `loadServices()` del componente Servicios.

El problema era similar al anterior, ya que se estaba llamando a una función asíncrona sin gestionar explícitamente la promesa devuelta.

Código anterior:

```javascript
loadServices();
```

Código corregido:

```javascript
loadServices().catch(error => toast(error.message));
```

Añadí el método `catch` para gestionar posibles errores durante la carga de servicios y mostrar una notificación al usuario.

[Pull Request 5](https://github.com/rauularias/GA01GPS/pull/5)

## 5. Pull Requests realizadas

En total, he realizado cinco Pull Requests en mi repositorio personal, utilizando una rama independiente para cada corrección.

| Pull Request | Corrección | Rama | Análisis |
|---|---|---|---|
| [PR 1](https://github.com/rauularias/GA01GPS/pull/1) | Seguridad de la dependencia | fix/sonar-dependency-sha | Superado |
| [PR 2](https://github.com/rauularias/GA01GPS/pull/2) | Accesibilidad del encabezado | fix/accesibilidad-espacios | Superado |
| [PR 3](https://github.com/rauularias/GA01GPS/pull/3) | Promesas en la reserva de espacios | fix/promesas-espacios | Superado |
| [PR 4](https://github.com/rauularias/GA01GPS/pull/4) | Promesas en la carga de espacios | fix/promesas-carga-espacios | Superado |
| [PR 5](https://github.com/rauularias/GA01GPS/pull/5) | Promesas en la carga de servicios | fix/promesas-servicios | Superado |

Esta imagen muestra los pull request en git:

<img width="1532" height="677" alt="image" src="https://github.com/user-attachments/assets/5d0027a8-b355-4fcf-ad12-260de9db2b54" />

La siguiente imagen muestra los pull request en SonarCloud:

<img width="1385" height="461" alt="image" src="https://github.com/user-attachments/assets/139dd791-7a6c-4346-859e-8f7510ff4b76" />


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

Esta es la captura del resultado fianl del análisis:

<img width="1116" height="492" alt="image" src="https://github.com/user-attachments/assets/86b3dddf-8696-41ff-8c2b-3dd4acfc60de" />


Al comparar ambos análisis se puede observar una mejora en los resultados de seguridad, fiabilidad y mantenibilidad.

Estos valores corresponden al conjunto del código analizado y no deben atribuirse exclusivamente a mi trabajo individual, ya que el resto de los integrantes del grupo también ha trabajado en la resolución de incidencias.

En cuanto a mi aportación, he realizado cinco Pull Requests relacionadas con problemas de seguridad, accesibilidad y gestión de promesas, superando todas ellas las comprobaciones automáticas.

Desde la pestaña Activity de SonarCloud se puede consultar el historial de los análisis realizados y la evolución de las diferentes métricas.

<img width="1332" height="677" alt="image" src="https://github.com/user-attachments/assets/2f8a4e7d-01b5-4fcf-87c8-0fb9dded0846" />



### Pruebas locales

Para comprobar el funcionamiento de Servicios e Incidencias,
ejecuté las pruebas correspondientes mediante pytest.

El resultado fue de 32 pruebas superadas, ninguna fallida
y una advertencia.


## 7. Conclusiones

Esta práctica me ha servido para aprender a utilizar SonarCloud y a integrarlo con GitHub Actions.

Durante la práctica he podido comprobar cómo esta herramienta detecta problemas que pueden pasar desapercibidos durante el desarrollo, como las promesas sin gestionar o los problemas de accesibilidad.

También he aprendido a interpretar las incidencias, consultar el código afectado y aplicar las modificaciones necesarias para solucionarlas.

Me parece interesante que el análisis se ejecute automáticamente al crear una Pull Request, ya que permite detectar posibles problemas antes de integrar los cambios en el proyecto.

En general, considero que utilizar este tipo de herramientas durante el desarrollo ayuda a mejorar la calidad del código y facilita su mantenimiento.

## 8. Enlaces

- [Repositorio original del grupo](https://github.com/UniExtremadura/GA01GPS)
- [Repositorio personal de GitHub](https://github.com/rauularias/GA01GPS)
- [Proyecto SonarCloud](https://sonarcloud.io/project/overview?id=rauularias_GA01GPS)
- [Pull Requests realizadas](https://github.com/rauularias/GA01GPS/pulls?q=is%3Apr+is%3Amerged)
- [GitHub Actions](https://github.com/rauularias/GA01GPS/actions)
- [Incidencias de SonarCloud](https://sonarcloud.io/project/issues?id=rauularias_GA01GPS)
- [Activity de SonarCloud](https://sonarcloud.io/project/activity?id=rauularias_GA01GPS)