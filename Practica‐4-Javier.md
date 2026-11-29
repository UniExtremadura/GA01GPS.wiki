# Práctica 4 — SonarCloud con GitHub Actions

**Alumno:** Javier López Rodríguez  
**Fork:** https://github.com/haberiiu/GA01GPS  
**Proyecto SonarCloud:** https://sonarcloud.io/project/overview?id=haberiiu_GA01GPS

## 1. Preparación del fork

Trabajé en mi fork personal de `GA01GPS` para realizar la práctica sin modificar directamente el repositorio compartido del grupo. Antes de corregir las incidencias, comprobé que las ramas y las Pull Requests apuntaran a `haberiiu/GA01GPS`.

<img width="632" height="232" alt="image" src="https://github.com/user-attachments/assets/6527e1da-e7bd-4619-b05c-97b43f703443" />


## 2. Configuración de SonarCloud y GitHub Actions

Creé el proyecto `haberiiu_GA01GPS` en SonarCloud. Desactivé el análisis automático y configuré el análisis mediante GitHub Actions. El token de SonarCloud se guardó en GitHub como secreto `SONAR_TOKEN`.

Añadí `sonar-project.properties` con la organización, la clave del proyecto, las rutas de análisis y las exclusiones. También añadí `.github/workflows/sonarcloud.yml` para ejecutar el análisis desde GitHub Actions. Comprobé que el flujo se ejecutaba correctamente.

## 3. Corrección de cinco incidencias

Para cada incidencia preparé el cambio en una rama de corrección y lo integré en `main` de mi fork mediante una Pull Request.

| Pull Request | Archivo | Incidencia | Corrección |
|---|---|---|---|
| [[#1](https://github.com/haberiiu/GA01GPS/pull/1)](https://github.com/haberiiu/GA01GPS/pull/1) | `admin/admin-entradas.js` | Promesa de carga sin marcar como gestionada | Añadí `void` a la llamada a `loadEntries()`. |
| [[#2](https://github.com/haberiiu/GA01GPS/pull/2)](https://github.com/haberiiu/GA01GPS/pull/2) | `view/admin-espacios.html` | Encabezado vacío | Añadí «Detalle del espacio» al encabezado `h2`. |
| [[#3](https://github.com/haberiiu/GA01GPS/pull/3)](https://github.com/haberiiu/GA01GPS/pull/3) | `view/admin-dashboard.html` | Encabezado vacío | Añadí «Panel de administración» al encabezado `h1`. |
| [[#4](https://github.com/haberiiu/GA01GPS/pull/4)](https://github.com/haberiiu/GA01GPS/pull/4) | `view/admin-incidencias.js` | Promesa de carga sin marcar como gestionada | Añadí `void` a la llamada inicial a `cargarIncidencias()`. |
| [[#5](https://github.com/haberiiu/GA01GPS/pull/5)](https://github.com/haberiiu/GA01GPS/pull/5) | `view/admin-servicios.js` | Promesa sin marcar como gestionada | Añadí `void` a la llamada a `act()` del formulario. |

Los textos de los encabezados ofrecen contenido accesible desde que se carga el HTML. En los archivos JavaScript, `void` indica que esas llamadas asíncronas se inician intencionadamente sin esperar su resultado en ese punto.

Aqui pongo las incidencias en status 'fixed' en el proyecto sonar:
<img width="861" height="730" alt="image" src="https://github.com/user-attachments/assets/f09a63bf-0000-4dbb-b146-e3dbe3cefb18" />


## 4. Comprobación

Revisé la ejecución del flujo en la pestaña **Actions** de mi fork y las incidencias correspondientes en SonarCloud después de integrar los cambios. Las correcciones se hicieron en mi fork para poder comprobar el análisis de `main`.

Estas son las pull request vistas desde github:
<img width="1345" height="442" alt="image" src="https://github.com/user-attachments/assets/3fe31543-9bd6-406e-b5fd-257eb2b3360c" />


## 5. Problema encontrado y solución

Al principio se abrió y fusionó por error una Pull Request en el repositorio compartido del grupo, debido a que GitHub había seleccionado ese repositorio como destino. El cambio se revirtió allí y se volvió a realizar en mi fork. Después comprobé el repositorio de destino antes de crear las siguientes Pull Requests.