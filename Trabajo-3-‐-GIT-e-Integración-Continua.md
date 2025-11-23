## Índice
1. [Introducción](#1-introducción)  
2. [Problemas Encontrados y Soluciones Técnicas](#2-problemas-encontrados-y-soluciones-técnicas)
3. [Gráficos de Seguimiento de JIRA](#3-gráficos-de-seguimiento-de-jira)
4. [Actas de Reunión](#4-actas-de-reunión)

## 1. Introducción
En este documento presentamos todo el trabajo técnico y de gestión que hemos realizado para el proyecto UnderSounds durante esta tercera práctica. El objetivo principal ha sido profesionalizar nuestro flujo de trabajo, conectando la planificación que teníamos en JIRA con el desarrollo real del código mediante Gitflow y un sistema de Integración Continua.

Durante estas semanas, el equipo ha conseguido desplegar la arquitectura de microservicios, integrando funcionalmente el módulo de Usuarios, el de Contenidos y el de Recomendaciones. Además, el informe detalla cómo hemos resuelto problemas técnicos importantes que surgieron por el camino y cómo nos hemos coordinado los cinco.

## 2. Problemas Encontrados y Soluciones Técnicas
Durante la fase de implementación e integración del Sprint, el equipo se enfrentó a diversos desafíos técnicos derivados de la arquitectura distribuida y la integración entre tecnologías heterogéneas (Java/Spring Boot y React/Vite). A continuación, se detallan las incidencias más críticas y las soluciones adoptadas:

### 2.1. Inconsistencia de Tipos de Datos en Identificadores (Backend)
**Descripción del Problema:** Al intentar integrar el Microservicio de Contenidos con el de Usuarios, se detectó una discrepancia bloqueante en el modelo de datos. Mientras que la especificación inicial de la API (OpenAPI) definía los identificadores como cadenas (UUID / String), las bases de datos PostgreSQL se habían inicializado utilizando secuencias numéricas (SERIAL / Integer). Esto provocaba errores de tipo PSQLException: operator does not exist: integer = character varying al intentar establecer relaciones (Foreign Keys) entre entidades como Track y Album.

**Solución Técnica:** Se paralizó el desarrollo de features y se abrió la rama crítica hotfix/db-schema-refactor. Se refactorizó todo el modelo de persistencia (Entidades JPA) para utilizar el tipo Long y la estrategia GenerationType.IDENTITY. Se ejecutaron scripts de migración (DROP/CREATE) para estandarizar todas las tablas a BIGSERIAL. Se adaptaron los DTOs y Servicios para realizar la conversión Long $\leftrightarrow$ String en la frontera de la API, manteniendo la compatibilidad con el contrato JSON.

### 2.2. Ambigüedad en Endpoints REST y Conflicto con OpenAPI (Backend)
**Descripción del Problema:** Al implementar los filtros de búsqueda (por título, género, etc.) en el endpoint GET /albums, Spring Boot encontraba un conflicto de ambigüedad. El Controller definía un método con parámetros (@RequestParam), pero la interfaz generada automáticamente por OpenAPI definía el mismo método sin parámetros. En ocasiones, el contenedor de servlets invocaba la implementación por defecto de la interfaz, devolviendo un error 501 Not Implemented o ignorando los filtros.

**Solución Técnica:** Se implementó un patrón de "Lectura Manual de Parámetros". Se sobrescribió (@Override) el método exacto de la interfaz para cumplir el contrato. Dentro del controlador, se utilizó el objeto NativeWebRequest para extraer los parámetros manualmente (request.getParameter("title")). Esto eliminó la ambigüedad de firma, garantizando que siempre se ejecutara la lógica de filtrado personalizada.

### 2.3. Política de Origen Cruzado (CORS) en Arquitectura SPA
**Descripción del Problema:** El navegador bloqueaba sistemáticamente las peticiones desde la aplicación React (puerto 5173) hacia los microservicios (puertos 8080/8085) por violación de la política CORS (Cross-Origin Resource Sharing).

**Solución Técnica:** Se configuró una clase global CorsConfig en Spring Boot implementando WebMvcConfigurer, permitiendo explícitamente los orígenes de desarrollo y los métodos HTTP necesarios (GET, POST, PUT, DELETE). Adicionalmente, se añadieron anotaciones @CrossOrigin en los controladores críticos como medida de redundancia.

### 2.4. Comunicación Síncrona entre Microservicios
**Descripción del Problema:** La funcionalidad de "Suscripciones" requiera cruzar datos: el frontend solicitaba al Microservicio de Contenidos los artistas seguidos, pero esa información residía en la base de datos del Microservicio de Usuarios.

**Solución Técnica:** Se implementó comunicación entre servicios (Service-to-Service). El servicio SubscriptionService en el backend de Contenidos actúa como un cliente HTTP utilizando RestTemplate, realizando una petición transparente al Microservicio de Usuarios para obtener los datos y agregarlos a la respuesta final, desacoplando así las bases de datos.

## 3. Gráficos de Seguimiento de JIRA
Para monitorizar el flujo de trabajo y la entrada de requisitos en el sistema, hemos utilizado las herramientas de reporte nativas de JIRA. A continuación, se muestra el Diagrama de Flujo Acumulado correspondiente a la fase inicial de planificación y carga del Backlog.

## 4. Actas de Reunión
A continuación, se presentan las actas correspondientes a las reuniones realizadas durante la fase de desarrollo, implementación e integración del proyecto en JIRA y Git, en las cuales se documentan las decisiones técnicas, la resolución de incidencias y el cierre de tareas acordadas por el equipo GC05.

### Acta de reunión 29/10/2025
Esta reunión fue realizada el miércoles 29 de octubre de 2025, en horario de clase (17:30 – 19:30). Se contó con la presencia de todos los miembros del grupo GC05:

- Hugo Ramos López
- Ismael Miguel Martín
- Ismael Rodríguez Rico
- Javier Marcos Tobar
- José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos discutidos durante la reunión:

En primer lugar, el equipo estableció el entorno de desarrollo colaborativo, inicializando el repositorio Git y configurando las ramas principales (main y develop) bajo la metodología Gitflow, además de definir las reglas de protección de ramas. A continuación, se procedió al reparto técnico de los microservicios según la especialización acordada: Javier Marcos y Hugo Ramos asumieron el desarrollo del microservicio de Usuarios y seguridad; Ismael Rodríguez se encargó del microservicio de Contenidos; José David Alonso tomó la responsabilidad del servicio de Recomendaciones; e Ismael Miguel fue asignado a la configuración transversal de las Bases de Datos y el API Gateway. Finalmente, se crearon las tareas correspondientes en JIRA, moviéndolas al estado "In Progress", y se configuraron los entornos locales de Docker para comenzar la implementación.

**Duración aproximada: 2 horas.**

### Acta de reunión 05/11/2025
Esta reunión se realizó el miércoles 5 de noviembre de 2025, en horario de clase (17:30 – 19:30), con la presencia de todos los miembros del grupo GC05:

- Hugo Ramos López
- Ismael Miguel Martín
- Ismael Rodríguez Rico
- Javier Marcos Tobar
- José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos discutidos durante la sesión:

En primer lugar, se revisó el estado de los backends. Javier y Hugo presentaron los avances en la autenticación JWT, mientras que Ismael Rodríguez mostró los endpoints CRUD de contenidos ya funcionales. Por su parte, Ismael Miguel confirmó la correcta conexión del API Gateway con los puertos de los servicios. A continuación, el equipo decidió comenzar el desarrollo colaborativo del Frontend (React); se acordó una estructura de componentes compartida para que todos pudieran trabajar en paralelo en las vistas (Login, Marketplace y Perfil) sin generar conflictos. Finalmente, se detectaron las primeras discrepancias entre los modelos de datos de los distintos microservicios, acordando realizar una revisión de los contratos de interfaz para la siguiente sesión.

**Duración de la sesión: 2 horas.**

### Acta de reunión 12/11/2025
Esta reunión tuvo lugar el miércoles 12 de noviembre de 2025, en horario de clase (17:30 – 19:30), con la asistencia de todos los miembros del grupo GC05:

- Hugo Ramos López
- Ismael Miguel Martín
- Ismael Rodríguez Rico
- Javier Marcos Tobar
- José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos discutidos durante la sesión:

El equipo abordó una incidencia crítica de integración: la incompatibilidad de los IDs (UUID vs Long) entre los servicios de Usuarios y Contenidos. Ismael Rodríguez propuso y lideró la creación de una rama hotfix para refactorizar la base de datos, mientras Ismael Miguel ajustaba las configuraciones de PostgreSQL y José David adaptaba el servicio de recomendaciones al nuevo esquema. Posteriormente, se realizaron las pruebas de integración del Frontend, verificando que la comunicación entre el cliente y el Gateway funcionaba correctamente. Finalmente, tras resolver el bloqueo, se procedió a fusionar las ramas de características (features) en la rama develop, verificando que el pipeline de Integración Continua (CI) pasaba exitosamente todos los tests.

**Duración de la sesión: 2 horas y 30 minutos.**

### Acta de reunión 19/11/2025
Esta reunión se llevó a cabo el miércoles 19 de noviembre de 2025, en horario de clase (17:30 – 19:30). Todos los miembros del grupo GC05 estuvieron presentes:

- Hugo Ramos López
- Ismael Miguel Martín
- Ismael Rodríguez Rico
- Javier Marcos Tobar
- José David Alonso Rodríguez

Por consiguiente, quedan recogidos en esta acta los siguientes puntos tratados durante la reunión:

En esta sesión final, el grupo realizó una revisión exhaustiva de la versión candidata en la rama develop, validando el flujo completo de la aplicación: desde el registro de usuarios (implementado por Javier y Hugo) hasta la reproducción de música y filtrado (implementado por Ismael R. y todo el equipo en el frontend). Posteriormente, se ejecutó el merge final a la rama main, generando la versión de producción del proyecto. Asimismo, se actualizó el estado de todas las tareas en JIRA a "Done", asegurando que el tiempo reportado coincidiera con el esfuerzo real invertido. Finalmente, el grupo dio por concluida la práctica, procediendo a la redacción de la documentación final en la Wiki y la recopilación de las métricas del proyecto.

**Duración de la sesión: 2 horas.**
