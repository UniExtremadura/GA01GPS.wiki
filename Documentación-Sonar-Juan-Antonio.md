# Práctica 4 — SonarCloud con GitHub Actions (Juan Antonio Jara)

**Fork:** https://github.com/juaantt123/GA01GPS
**SonarCloud:** https://sonarcloud.io/project/overview?id=juaantt123_GA01GPS

## Paso 1 · Fork del proyecto

Se creó el fork público `juaantt123/GA01GPS` a partir del repositorio del grupo y se clonó en local:

```bash
cd ~/Desktop
git clone https://github.com/juaantt123/GA01GPS
cd GA01GPS
```

En el fork se activó GitHub Actions desde la pestaña **Actions**. Como `main` no tenía el código (estaba en `develop`), se esperó a que el grupo fusionara `develop` en `main` y después se actualizó el fork con `git pull origin main`.

## Paso 2 · Configuración de SonarCloud

1. Se inició sesión en SonarCloud con GitHub y se creó la organización `juaantt123` (plan Free).
2. Se importó el proyecto `GA01GPS`, con la Project Key `juaantt123_GA01GPS`.
3. Se desactivó el **análisis automático** en *Administration → Analysis Method* y se eligió **GitHub Actions**.
4. Se generó un token en SonarCloud y se guardó en GitHub como secreto `SONAR_TOKEN` (*Settings → Secrets and variables → Actions*).

## Paso 3 · Integración con GitHub Actions

En la rama `config/sonarcloud` se añadieron dos ficheros.

`sonar-project.properties`:

```properties
sonar.organization=juaantt123
sonar.projectKey=juaantt123_GA01GPS
sonar.projectName=GA01GPS - Subsonic Festival
sonar.sources=.
sonar.tests=tests
sonar.exclusions=tests/**,**/test_*.py,**/__pycache__/**,**/*.pyc,docs/**
sonar.python.version=3.12
sonar.sourceEncoding=UTF-8
```

`.github/workflows/sonar.yml`:

```yaml
name: SonarCloud
on:
  push:
    branches: [ main ]
  pull_request:
    types: [ opened, synchronize, reopened ]
  workflow_dispatch:
jobs:
  sonar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: SonarSource/sonarqube-scan-action@v5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Se integró en `main` mediante la **PR #1**. El check salió en verde.

## Paso 4 · Análisis inicial (línea base)

El primer análisis desde GitHub Actions, antes de modificar el código, dio **24 incidencias**. La mayoría eran de **Reliability**:

- promesas sin gestionar en ficheros JavaScript;
- encabezados `h1`/`h2` vacíos en páginas HTML.

## Paso 5 · Corrección de 5 incidencias

Por indicación del profesor, se eligieron 5 incidencias de entre las del proyecto que no hubiera corregido ningún compañero. Para cada una se siguió el mismo proceso:

```bash
git switch main
git pull origin main
git switch -c fix/sonar-<descripcion>
# corrección en VSCode
git add <fichero>
git commit -m "Sonar: <descripción>"
git push -u origin fix/sonar-<descripcion>
```

Después se abrió una Pull Request contra `main` del fork. En su descripción se incluyen la regla, el fichero, la línea y el enlace a la incidencia de SonarCloud. Cuando el check de SonarCloud salía en verde, se hacía el merge.

| PR | Fichero | Incidencia | Corrección |
|---|---|---|---|
| #2 | `view/servicios.js` (L142) | Promesa sin gestionar | `loadServices();` → `void loadServices();` |
| #3 | `view/merchandising.js` (L142) | Promesa sin gestionar | `loadProducts();` → `void loadProducts();` |
| #4 | `view/servicios.html` (L44) | Encabezado `h2` vacío | Se añade el texto "Detalle del servicio" |
| #5 | `view/merchandising.html` (L43) | Encabezado `h2` vacío | Se añade el texto "Producto" |
| #6 | `view/perfil.html` (L3) | Encabezado `h1` vacío | Se añade el texto "Bienvenido" |

Ninguna corrección cambia el comportamiento de la aplicación:

- Las funciones `loadServices` y `loadProducts` ya gestionan sus errores con `try/catch`. El `void` solo indica que no esperar la promesa es intencionado.
- Los textos de los encabezados se siguen sustituyendo desde JavaScript al cargar la página, pero ya nunca quedan vacíos para los lectores de pantalla.

## Paso 6 · Análisis final

Tras el último merge, el análisis de `main` pasó de **24 a 19 incidencias**. En la pestaña **Activity** de SonarCloud se ve la bajada.

## Problemas encontrados

- **Token en un fichero:** el valor del token acabó por error en `sonar-project.properties`. Se revocó y se generó uno nuevo.
- **PR en el repositorio equivocado:** una PR se fusionó por error en el repositorio del grupo en vez de en el fork, porque GitHub propone por defecto el repositorio original como base. Se deshizo con **Revert** y se repitió en el fork. A partir de ahí, las PRs se abrieron con el enlace `https://github.com/juaantt123/GA01GPS/compare/main...<rama>`.