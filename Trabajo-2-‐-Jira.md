## Índice
1. [Introducción](#1-introducción)
2. [Proceso seguido para realizar la práctica](#2-proceso-seguido-para-realizar-la-práctica)
3. [Análisis de informe de Jira](#3-análisis-de-informe-de-Jira)
4. [Conclusiones](#4-conclusiones)
5. [Planificación y organización del grupo](#5-planificación-y-organización-del-grupo)

## 1. Introducción

El presente informe corresponde al **Segundo Trabajo Práctico** de la asignatura *Gestión de Proyectos Software (GPS)*, cuyo objetivo principal es **gestionar el progreso del desarrollo de un proyecto software mediante la herramienta JIRA**.

Este trabajo da continuidad a la **Primera Práctica (Planificación del Proyecto)**, en la que se definió la empresa simulada, el equipo de trabajo, la metodología de desarrollo (*Scrum*), la planificación inicial y la estimación de esfuerzo y costes del proyecto **BeatSphere**, una plataforma web orientada a la gestión, exploración y distribución de música digital.

En esta segunda práctica, el propósito no es desarrollar el producto, sino **trasladar la planificación elaborada previamente al entorno de JIRA**, configurando de forma estructurada los elementos necesarios para la gestión ágil del proyecto:

- Creación de la organización `GC05-GPS25` en JIRA.  
- Creación y configuración del proyecto `GC05-GPS25`.  
- Definición de épicas, historias de usuario y tareas.  
- Asignación de responsabilidades a cada miembro del equipo.  
- Creación y configuración de los sprints definidos en la planificación inicial.

Este informe documenta el **proceso seguido para la configuración del proyecto en JIRA**, la **introducción y detalle de las tareas**, la **asignación de requisitos** entre los miembros del equipo y el **análisis del progreso** a partir de los informes que proporciona JIRA. Finalmente, se extraen las **conclusiones** sobre la utilidad de JIRA para la gestión ágil de proyectos.

## 2. Proceso seguido para realizar la práctica

A continuación se resume, de forma clara y concisa, el proceso que seguimos en JIRA para trasladar la planificación del Trabajo 1 y poner en marcha la gestión del proyecto **BeatSphere**.

### Creación del proyecto:
- Se creó la organización **`GC05-GPS25`** en Jira Cloud.  
- Se configuró un **proyecto Scrum** con **Time Tracking** activado para registrar estimaciones y tiempo consumido.  
- Se habilitaron las vistas principales: **Backlog**, **Tablero Scrum**, **Cronograma** e **Informes**.

### Estructura del proyecto:
- Se crearon **3 épicas** principales:  
  - *Gestión de Usuarios y Autenticación*  
  - *Gestión de Contenido y Reproducción*  
  - *Infraestructura, Microservicios y Extras*  
- Se añadieron **10 historias de usuario (HU1–HU10)** y se asociaron a sus respectivas épicas y sprints.  
- Las **tareas** derivadas se registraron con **estimación en horas**, **start date** y **due date** siguiendo la planificación del Trabajo 1; cuando era necesario repartir trabajo se crearon **sub-tasks**.

### Planificación de sprints
- Sprints creados y contenidos según la planificación inicial:  
  - **Sprint 1 (Infraestructura y seguridad):** HU8, HU3, HU4  
  - **Sprint 2 (Autenticación y reproducción):** HU1, HU7, HU9, HU10  
  - **Sprint 3 (Contenido y control de acceso):** HU2, HU5, HU6  
- **Duración:** 1 semana por sprint.  

### Gestión del progreso
- Se crearon etiquetas para filtrado rápido: `Sprint1`, `Sprint2`, `Sprint3`, `Epica1`, `Epica2`, `Epica3`.  
- Se documentaron y añadieron en JIRA los criterios **DoR (Definition of Ready)** y **DoD (Definition of Done)**.  
- **Time Tracking** se usa para comparar estimación vs tiempo real (estimated hours vs time logged).  
- Dependencias críticas se modelaron con enlaces (`blocks / is blocked by`) para respetar precedencias entre tareas (por ejemplo, infra → endpoints).

### Asignación de tareas al equipo (lógica seguida)
- **Principio de distribución equitativa:** cada miembro asumió aproximadamente **12,5 h por sprint** (≈ 37,5 h totales por persona), siguiendo la capacidad definida en la Práctica 1.  
- **Una sola persona por incidencia:** cada tarea queda asignada a un único responsable; si el trabajo debe repartirse, se divide en **sub-tareas** con responsables individuales.
- **Especialidad y roles:** se respetó la relación entre especialidad y responsabilidad (Product Owner para definición/priorización, Scrum Master para configuración y seguimiento, Developers para implementación técnica).  
- **Capacidad y comprobación:** antes de fijar cada sprint se verificó que la suma de horas asignadas no excediese la capacidad del equipo en esa semana.

### Datos resumen
- **Total estimado del proyecto:** 187,5 h.  
- **Horas por persona (total):** ≈ 37,5 h.  
- **Horas por persona (por sprint):** ≈ 12,5 h. 

Con este proceso garantizamos que la estructura y prioridades definidas en la Práctica 1 quedaron reproducidas fielmente en JIRA, proporcionando trazabilidad, control horario y una asignación equilibrada de las tareas entre los miembros del equipo.

## 3. Análisis de informe de Jira

### Diagrama de flujo acumulado:

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/2d55ed55-abb1-489a-9eb9-72b5fdae6452" />

Este diagrama muestra la evolución del total de actividades entre el **26 y el 28 de octubre**. Durante el intervalo inicial el número de actividades se mantiene estable en torno a **12–14**, y en la madrugada del **27 de octubre** se observa un **salto pronunciado** hasta aproximadamente **58–60 actividades** (entrada masiva de issues o volcado del backlog). A partir de ese pico el gráfico permanece relativamente estable con un leve crecimiento, si bien en la parte final del **28 de octubre** se aprecia un nuevo incremento que alcanza alrededor de **≈69–70 actividades**, lo que indica una entrada adicional de trabajo posterior al volcado inicial. Esta forma sugiere que la mayor parte del trabajo se formalizó en momentos concretos (grooming/volcado y una segunda carga posterior).

## 4. Conclusiones

JIRA ha permitido **organizar y visualizar el trabajo de forma ágil y estructurada**, facilitando la gestión del proyecto y el seguimiento de cada fase de desarrollo. La **estructura de épicas, historias y tareas** ha contribuido a mantener una trazabilidad clara entre los distintos niveles del proyecto y a distribuir el trabajo de manera ordenada.

La **carga horaria se mantuvo equilibrada** entre los cinco integrantes del grupo, permitiendo una colaboración fluida y un reparto justo de las responsabilidades.

Además, la aplicación de los criterios **DoR (Definition of Ready)** y **DoD (Definition of Done)** resultó clave para asegurar la **calidad del trabajo** y mantener el control antes de marcar las tareas como completadas. En conjunto, la práctica sirvió para consolidar el uso de JIRA como una herramienta eficaz en la **gestión ágil de proyectos software**, reforzando la organización, la comunicación y la coordinación del equipo.

## 5. Planificación y organización del grupo

A continuación se presentan las actas correspondientes a las reuniones realizadas durante la configuración y organización del proyecto en JIRA, en las cuales se documentan las decisiones, avances y tareas acordadas por el equipo GC05.

### Acta de reunión 15/10/2025

Esta reunión fue realizada el miércoles 15 de octubre de 2025, en horario de tarde (17:30 – 19:30). Se contó con la presencia de todos los miembros del grupo GC05:

* Hugo Ramos López

* Ismael Miguel Martín

* Ismael Rodríguez Rico

* Javier Marcos Tobar

* José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos discutidos durante la reunión:

En primer lugar, el grupo creó sus cuentas en la herramienta JIRA, con el objetivo de comenzar la gestión del proyecto dentro de un entorno ágil y profesional.
A continuación, se dedicó parte de la sesión a explorar las funcionalidades principales de la plataforma, tales como la creación de proyectos, tableros de trabajo, tareas (issues), sprints y la asignación de responsables.
Cada integrante practicó la creación y edición de tareas, con el fin de familiarizarse con el flujo de trabajo y entender cómo se aplican los principios de Scrum dentro de JIRA.
Finalmente, se dejó pendiente para la próxima sesión la importación de información desde ProjectLibre y la organización inicial del backlog del proyecto.

Duración aproximada: **1 hora y 30 minutos**.

### Acta de reunión 22/10/2025

Esta reunión se realizó el miércoles 22 de octubre de 2025, en el horario habitual de clase (17:30 – 19:30), con la presencia de todos los miembros del grupo GC05:

* Hugo Ramos López

* Ismael Miguel Martín

* Ismael Rodríguez Rico

* Javier Marcos Tobar

* José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos discutidos durante la sesión:

En primer lugar, el equipo definió la estrategia de organización interna en JIRA, acordando cómo se trasladaría la información contenida en los informes de ProjectLibre al nuevo entorno.
Se planteó una estructura clara del Product Backlog, clasificando las historias de usuario por épicas y relacionándolas con los sprints previamente definidos.
Durante la sesión, se procedió también a la asignación inicial de tareas a cada integrante del grupo, teniendo en cuenta las responsabilidades establecidas en la planificación anterior.
Sin embargo, debido al tiempo limitado, no fue posible completar toda la carga de información ni la revisión de los vínculos entre tareas, por lo que se decidió continuar el trabajo en la siguiente reunión.

Duración de la sesión: **2 horas**.

### Acta de reunión 27/10/2025

Esta reunión tuvo lugar el lunes 27 de octubre de 2025, en horario de tarde (17:30 – 19:30), con la asistencia de todos los miembros del grupo GC05:

* Hugo Ramos López

* Ismael Miguel Martín

* Ismael Rodríguez Rico

* Javier Marcos Tobar

* José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos discutidos durante la sesión:

El equipo continuó con la migración completa de la información de los informes de ProjectLibre hacia JIRA, incorporando las historias de usuario, tareas y subtareas en el backlog del proyecto.
Posteriormente, se revisaron las fechas y dependencias entre tareas, asegurando que la planificación en JIRA reflejara correctamente el orden y la coherencia del plan de desarrollo inicial.
Asimismo, se ajustaron las asignaciones de trabajo y las estimaciones de tiempo para que coincidieran con la carga de trabajo real de cada miembro.
Finalmente, se dejó para el día siguiente la verificación final del proyecto y los últimos ajustes visuales en la herramienta.

Duración de la sesión: **2 horas**.

### Acta de reunión 28/10/2025

Esta reunión se llevó a cabo el martes 28 de octubre de 2025, en horario de mañana (10:00 – 12:00). Todos los miembros del grupo GC05 estuvieron presentes:

* Hugo Ramos López

* Ismael Miguel Martín

* Ismael Rodríguez Rico

* Javier Marcos Tobar

* José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos tratados durante la reunión:

En esta sesión final, el grupo realizó una revisión completa del proyecto en JIRA, comprobando la coherencia entre las historias de usuario, los sprints, las fechas y los responsables asignados.
Posteriormente, se realizaron los últimos retoques visuales y organizativos, incluyendo la actualización de descripciones, etiquetas y prioridades de las tareas.
Asimismo, se verificó que todos los elementos estuvieran correctamente vinculados y que el flujo de trabajo del proyecto reflejara las fases planificadas en entregas anteriores.
Finalmente, el grupo dio por concluida la planificación del proyecto, quedando JIRA como herramienta oficial para el seguimiento y gestión del desarrollo.

Duración de la sesión: **2 horas**.