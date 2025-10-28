## Índice
1. [Introducción](#1-introduccion)

## 1. Introduccion

El presente informe corresponde al **Segundo Trabajo Práctico** de la asignatura *Gestión de Proyectos Software (GPS)*, cuyo objetivo principal es **gestionar el progreso del desarrollo de un proyecto software mediante la herramienta JIRA**.

Este trabajo da continuidad a la **Primera Práctica (Planificación del Proyecto)**, en la que se definió la empresa simulada, el equipo de trabajo, la metodología de desarrollo (*Scrum*), la planificación inicial y la estimación de esfuerzo y costes del proyecto **BeatSphere**, una plataforma web orientada a la gestión, exploración y distribución de música digital.

En esta segunda práctica, el propósito no es desarrollar el producto, sino **trasladar la planificación elaborada previamente al entorno de JIRA**, configurando de forma estructurada los elementos necesarios para la gestión ágil del proyecto:

- Creación de la organización `GC05-GPS25` en JIRA.  
- Creación y configuración del proyecto `GC05-GPS25`.  
- Definición de épicas, historias de usuario y tareas.  
- Asignación de responsabilidades a cada miembro del equipo.  
- Creación y configuración de los sprints definidos en la planificación inicial.

Este informe documenta el **proceso seguido para la configuración del proyecto en JIRA**, la **introducción y detalle de las tareas**, la **asignación de requisitos** entre los miembros del equipo y el **análisis del progreso** a partir de los informes que proporciona JIRA. Finalmente, se extraen las **conclusiones** sobre la utilidad de JIRA para la gestión ágil de proyectos.

## 2. Configuración inicial del entorno

La puesta en marcha del proyecto en JIRA comenzó con la creación de la organización y del proyecto siguiendo la convención solicitada: ambos se denominaron `GXXX-GPS25`, y la clave del proyecto se definió como `GXXXGPS25` para mantener coherencia y facilitar la identificación de las incidencias. La elección de la plantilla recayó en **Scrum (Jira Software)**, ya que la planificación previa del proyecto *BeatSphere* está estructurada en sprints de una semana y la plantilla Scrum proporciona las vistas e informes (backlog, sprints, burndown, sprint report) más adecuados para el seguimiento ágil del progreso.

Para garantizar trazabilidad y control desde el inicio, se definió una jerarquía de tipos de incidencia alineada con la documentación de la práctica: **Epics** para las grandes áreas funcionales (por ejemplo, *Gestión de Usuarios y Autenticación*, *Gestión de Contenido y Reproducción*, *Infraestructura y Microservicios*), **Stories** para las HU (HU1..HU10), **Tasks** para las tareas técnicas derivadas y **Sub-tasks** cuando era necesario repartir una tarea entre varios desarrolladores. También se habilitó el tipo **Bug** para registrar incidencias durante las revisiones. Esta estructura permite mapear de forma natural la planificación original al modelo de trabajo que ofrece JIRA y facilita la organización en varias iteraciones.

El tablero Scrum se configuró con un flujo de trabajo sencillo y efectivo: backlog (gestión y priorización), **To Do** (listo para empezar), **In Progress** (trabajo en curso), **In Review** (revisión / QA / code review) y **Done** (completado). Se optó por swimlanes por épica para facilitar la visualización del avance por bloques funcionales, y el layout de las tarjetas muestra la estimación, el responsable, las etiquetas y el enlace a la épica para facilitar la lectura rápida del tablero. Las transiciones del workflow permiten regresar de `In Review` a `In Progress` en caso de incidencias y establecen la condición de que una incidencia sólo pueda marcarse como `Done` si se han cumplido los criterios de aceptación y existe aprobación de revisión.

Respecto a la estimación, dado que la planificación de la Práctica 1 utiliza horas, se decidió mantener **horas** como unidad de estimación en JIRA para preservar la trazabilidad entre la estimación original y la carga real. No obstante, se documentó la posibilidad de migrar a *story points* en iteraciones posteriores si el equipo decide adoptar una práctica de estimación más abstracta. Para facilitar el filtrado y los informes se crearon componentes (por ejemplo: `auth`, `ui`, `api`, `db`, `recommendations`) y se estableció una convención de etiquetas (`HU1`, `infra`, `critical`, etc.) que permiten segmentar el backlog y extraer métricas orientadas a responsabilidades y riesgos.

La asignación de permisos siguió un esquema sencillo y apropiado para un equipo pequeño: Product Owner y Scrum Master actuaron como administradores del proyecto (capaces de configurar y modificar el proyecto) y los tres desarrolladores como miembros con permisos para crear, editar y mover incidencias dentro del proyecto. Se aplicó la regla práctica de que **cada incidencia sólo puede estar asignada a un único usuario**; cuando una tarea requiere trabajo simultáneo de varias personas, se descompone en subtareas con responsables individuales, de modo que la trazabilidad del esfuerzo queda clara y las estimaciones de subtareas se agregan a la tarea padre.

Para preservar la uniformidad en la creación de issues y facilitar la revisión, se implementó una plantilla estándar para historias y tareas que recoge título, enlace a épica, descripción funcional, criterios de aceptación, subtareas, estimación, dependencias y etiquetas. Esta plantilla se utilizó de forma sistemática al volcar el backlog inicial (HU1..HU10) y las tareas derivadas. Se recomienda incluir enlaces a documentos de soporte (diseños, especificaciones de API, PRs) en el campo de notas para centralizar la información relevante.

Finalmente, la configuración inicial incluyó la toma de evidencias: capturas de pantalla de la creación de la organización y del proyecto, del tablero con las columnas definidas, y ejemplos de incidencias (épicas, stories y tasks) creadas siguiendo la plantilla. También se documentaron las acciones necesarias para generar informes de seguimiento (burndown chart, sprint report, workload) una vez que se comiencen a mover las incidencias entre columnas. La configuración queda registrada en esta Wiki y sirve como base para la introducción, asignación y seguimiento sistemático de las tareas del proyecto *BeatSphere* en JIRA.

