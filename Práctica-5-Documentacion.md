# Práctica 5 — Monitorización con Grafana Cloud

## Objetivo

En esta práctica hemos utilizado Grafana Cloud para observar el comportamiento de un componente de Subsonic Festival durante su ejecución. Hemos conectado la API de entradas y creado un dashboard que muestra la actividad recibida, los tiempos de respuesta y los códigos HTTP.

## Componente monitorizado

El componente seleccionado ha sido la **API de entradas**, desarrollada con FastAPI. Para recoger las métricas HTTP hemos utilizado OpenTelemetry, que envía los datos a Grafana Cloud.

La API se ejecuta en un ordenador local. Mientras permanece encendida, puede recibir peticiones y enviar nuevas métricas. Cuando se detiene, Grafana conserva los datos recibidos durante el periodo de retención disponible, pero no recibe actividad nueva.

## Configuración de Grafana Cloud

Creamos una cuenta gratuita en Grafana Cloud y configuramos la conexión mediante OpenTelemetry. Para la conexión utilizamos:

- La dirección **OTLP** proporcionada por nuestra instancia de Grafana Cloud.
- Un token con permisos para enviar telemetría.
- El nombre de servicio `gps-ga01-entradas` para identificar la API.

<img width="1703" height="616" alt="Captura de pantalla 2026-12-02 101811" src="https://github.com/user-attachments/assets/5a5e1219-8cf7-4c72-965e-2649e4da1684" />



El token se introduce al arrancar la API y se mantiene fuera de los archivos del repositorio.

<img width="1412" height="850" alt="Captura de pantalla 2026-12-02 101848" src="https://github.com/user-attachments/assets/ae7c3f2f-be3b-45ae-90a0-649a4db1b851" />


## Arranque de la API

Preparamos la configuración de monitorización en la carpeta `monitoring`. Desde PowerShell, en la raíz del proyecto, iniciamos la API con:

```powershell
.\monitoring\start-entradas.ps1
```

El script solicita el token de Grafana Cloud. Una vez introducido, la API queda disponible en:

```text
http://127.0.0.1:8000/docs
```

La terminal debe permanecer abierta mientras se deseen generar nuevas métricas.

## Generación de tráfico

Para comprobar el funcionamiento del dashboard generamos peticiones reales a varias rutas de la API mediante el script:

```powershell
.\monitoring\generate-traffic.ps1
```

El script consulta la página principal, el listado de entradas y las entradas disponibles. También solicita una entrada inexistente para provocar una respuesta `404` de forma intencionada y comprobar el panel de errores. Estas peticiones no realizan compras ni modifican el stock.

En una de las pruebas se realizaron **240 peticiones**: 180 recibieron una respuesta `200` y 60 recibieron una respuesta `404` intencionada.

<img width="970" height="567" alt="Captura de pantalla 2026-12-02 104303" src="https://github.com/user-attachments/assets/d8e870ac-d8b1-4faa-ad3b-58eb865b4aba" />


## Dashboard

Creamos un dashboard con cuatro visualizaciones:

1. **Peticiones por segundo y ruta:** muestra la actividad recibida por cada ruta.
2. **Latencia p95:** muestra una estimación del percentil 95 del tiempo de respuesta.
3. **Respuestas 4xx/5xx:** muestra el porcentaje de respuestas de error observado.
4. **Peticiones por código HTTP:** muestra las peticiones agrupadas por código de respuesta.

<img width="957" height="557" alt="Captura de pantalla 2026-12-02 105536" src="https://github.com/user-attachments/assets/b3661666-2053-4708-b17c-ccc6c6ba5a4a" />


Comprobamos que el dashboard mostraba actividad de las pruebas. Para verla con más detalle seleccionamos un intervalo reciente, como **Last 15 minutes**. Si se consulta más tarde, es necesario elegir un intervalo que incluya el momento en que se generó el tráfico.

<img width="1405" height="840" alt="Captura de pantalla 2026-12-11 114950" src="https://github.com/user-attachments/assets/bb76baa6-b8b2-4324-8979-d713f7ca59ef" />


## Acceso público

El dashboard se ha compartido mediante un enlace externo para que pueda consultarse sin iniciar sesión:

**Enlace público:** https://loyalprairie149.grafana.net/public-dashboards/e33736432946464c806ee4e63557cf3a

Se ha habilitado la selección del intervalo de tiempo para que quien acceda pueda consultar el periodo de la prueba.

<img width="926" height="583" alt="Captura de pantalla 2026-12-11 114756" src="https://github.com/user-attachments/assets/074f634d-8214-4004-b0d7-c8c0b832aae6" />


## Resultado

La prueba permitió comprobar que la API de entradas recibe peticiones y que Grafana Cloud puede mostrar sus métricas de actividad y tiempo de respuesta. Las respuestas `404` visibles en los paneles fueron generadas intencionadamente durante la prueba.