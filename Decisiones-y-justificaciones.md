# Decisiones y justificaciones

En esta página recogemos las principales decisiones que hemos ido tomando durante la planificación de Subsonic Festival y los motivos por los que hemos elegido cada una de ellas.

| ID | Decisión | Justificación | Fecha |
|---|---|---|---|
| D-01 | Utilizar Scrum | Hemos elegido Scrum porque es el marco de trabajo que seguimos en la práctica y nos permite organizar las tareas por sprints. | 01/10/2026 |
| D-02 | Organizar el trabajo en cuatro sprints de una semana | Al principio planteamos una planificación de seis semanas, pero después de revisar las estimaciones y la distribución de las tareas decidimos trabajar con cuatro sprints. | 11/10/2026 |
| D-03 | Modificar la distribución inicial de las entregas | Inicialmente habíamos planteado tres releases de dos semanas. Finalmente, hemos organizado las historias de usuario en cuatro sprints, teniendo en cuenta su prioridad y las dependencias entre ellas. | 11/10/2026 |
| D-04 | Priorizar las historias de usuario con MoSCoW | Nos permite diferenciar los requisitos más importantes de aquellos que pueden dejarse para más adelante si no disponemos de tiempo suficiente. | 11/10/2026 |
| D-05 | Revisar las estimaciones de las historias de usuario | Después de comparar las estimaciones individuales y realizar la revisión de planificación, ajustamos el esfuerzo total de 135 a 115 horas, ya que nos dimos cuenta de que podríamos reutilizar las distintas estructuras de las vistas. | 11/10/2026 |
| D-06 | Estimar la disponibilidad del equipo | Para realizar la planificación hemos considerado 6,25 horas semanales por persona, ya que acordamos que el tiempo destinado a la realización del proyecto se haría en momentos donde pudiésemos estar la mayoría del grupo presente, esto da a una hora y quince minutos diarios. Esto supone 31,25 horas semanales entre los cinco integrantes y 125 horas en total. | 11/10/2026 |
| D-07 | Revisar las dependencias entre requisitos | Durante la revisión detectamos que algunas historias necesitaban tener otras completadas previamente. Por eso añadimos dependencias a US-008, US-011, US-014 y US-016. | 11/10/2026 |
| D-08 | Dejar un margen de tiempo en la planificación | Las historias de usuario suman 115 horas y la capacidad estimada del equipo es de 125 horas. Las 10 horas restantes sirven como margen ante posibles imprevistos, aunque el último sprint está bastante ajustado. | 11/10/2026 |
| D-09 | Utilizar Excel para organizar la planificación | Hemos utilizado un Excel para reunir las historias de usuario, sus estimaciones, prioridades, responsables, sprints y dependencias. También hemos incluido la planificación inicial y un diagrama de Gantt para visualizar mejor el reparto del trabajo. | 11/10/2026 |
| D-10 | Incluir las tareas de gestión dentro de las 115 horas | Para reflejar las reuniones en ProjectLibre sin superar el límite de 6,25 h semanales ni aumentar el coste del proyecto, hemos reservado 0,5 h semanales por persona (10 h en total para gestión y 105 h para ejecución de historias). | 14/10/2026 |
| D-11 | Definir el calendario en ProjectLibre de miércoles a martes | Siguiendo el guion de la práctica, hemos configurado cuatro sprints de una semana (del 14/10/2026 al 10/11/2026), trabajando de lunes a viernes de 09:00 a 10:15 (75 minutos diarios = 6,25 h/semana por integrante). | 14/10/2026 |
| D-12 | Reajustar el reparto interno del Sprint 3 (IT-003) | Al pasar las tareas al calendario diario de ProjectLibre, vimos que concentrar 6 h de US-006 en una sola persona hacía que no se pudiese acabar a tiempo US-007. Por eso repartimos US-003, US-006, US-007 y US-014 entre varios miembros, manteniendo las mismas horas semanales de cada uno y un total de 23 h por integrante en el proyecto. | 14/10/2026 |
| D-13 | Generar dos vistas en ProjectLibre (por Sprints y por Épicas) | Hemos trasladado la planificación a dos archivos: uno organizado por iteraciones (`IT-001` a `IT-004`) y otro agrupado funcionalmente por gestión y épicas (`EP-001` a `EP-007`), manteniendo en ambos las mismas 115 horas, hitos de cierre y costes. | 14/10/2026 |
| D-14 | Fijar las tarifas por rol y el coste final en 3.795 € | Hemos asignado tarifas por hora justificadas según la responsabilidad de cada rol: Tech Lead (40 €/h), Product Owner (35 €/h), DevOps/QA (35 €/h), Scrum Master (30 €/h) y Developer (25 €/h). Con 23 horas asignadas a cada miembro, el presupuesto final comprometido es de 3.795 € (frente a un máximo de 4.125 € si se usaran las 125 h de capacidad). | 14/10/2026 |


---

## Resumen 

Después de pasar los datos a ProjectLibre en la cuarta semana, el proyecto queda organizado de la siguiente manera:

* **Horas totales:** 115 horas en total (105 horas para desarrollar las historias de usuario y 10 horas para las reuniones de Scrum), por lo que nos siguen quedando 10 horas libres de margen sobre las 125 horas que tenemos disponibles.
* **Reparto del trabajo:** Cada miembro del equipo hace exactamente **23 horas** repartidas en las 4 semanas, sin pasar nunca del límite de 6,25 horas a la semana ni tener dos tareas a la misma hora.
* **Coste del proyecto:** **3.795 €** en total (Javi López: 805 € | Alfonso Guillén: 690 € | Manuel Lorenzo: 920 € | Juan Antonio Jara: 805 € | Raúl Arias: 575 €).
* **Posibles problemas que hemos tenido en cuenta:**
  1. *El Sprint 4 va muy justo de tiempo (31 de 31,25 horas disponibles):* Revisaremos cómo vamos al acabar el Sprint 3 y, si surge algún imprevisto, la historia `US-018` es de prioridad *Could*, por lo que podríamos recortar por ahí si hiciera falta.
  2. *Historias que dependen unas de otras en la misma semana (`US-006` y `US-007` en el Sprint 3):* Lo hemos solucionado haciendo `US-006` entre tres personas los primeros días del sprint para que `US-007` pueda empezar justo después sin retrasarse.