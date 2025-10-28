## Índice
1. [Introducción](#1-introduccion)
2. [Configuración inicial del entorno](#2-configuracion-inicial-del-entorno)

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

## 2. Configuracion inicial del entorno

La puesta en marcha del proyecto en JIRA comenzó con la creación de la organización y del proyecto: ambos se denominaron `GC05-GPS25`, y la clave del proyecto se definió como `GC05` para mantener coherencia y facilitar la identificación de las incidencias. La elección de la plantilla recayó en **Scrum (Jira Software)**, ya que la planificación previa del proyecto *BeatSphere* está estructurada en sprints de una semana y la plantilla Scrum proporciona las vistas e informes más adecuados para el seguimiento ágil del progreso.

Para garantizar trazabilidad y control desde el inicio, se definió una jerarquía de tipos de incidencia alineada con la documentación de la práctica: **Épicas** para las grandes áreas funcionales (por ejemplo, *Gestión de Usuarios y Autenticación*, *Gestión de Contenido y Reproducción*, *Infraestructura y Microservicios*), **Historias** para las HU (HU1..HU10) y **Tareas** para las tareas técnicas derivadas.

Respecto a la estimación, dado que la planificación de la Práctica 1 utiliza horas, se decidió mantener **horas** como unidad de estimación en JIRA para preservar la trazabilidad entre la estimación original y la carga real. Se estableció una convención de etiquetas (Épica1, Sprint1, etc.) que permiten segmentar el backlog.

La asignación de permisos siguió un esquema sencillo y apropiado para un equipo pequeño: Product Owner y Scrum Master actuaron como administradores del proyecto (capaces de configurar y modificar el proyecto) y los tres desarrolladores como miembros con permisos para crear, editar y mover incidencias dentro del proyecto. Se aplicó la regla práctica de que **cada incidencia sólo puede estar asignada a un único usuario**.

