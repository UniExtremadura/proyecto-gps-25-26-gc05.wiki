
1. Introducción y Objetivos
El objetivo de este trabajo ha sido establecer un entorno de desarrollo profesional que enlace la gestión de tareas (JIRA) con la implementación técnica. Para el desarrollo de la plataforma BeatSphere, hemos implementado el flujo de trabajo Gitflow, asegurando la integridad del código mediante herramientas de Integración Continua (CI) y manteniendo una trazabilidad total entre los requisitos planificados y el código entregado.

El alcance de esta entrega cubre la implementación e integración de la totalidad de los requisitos definidos en la planificación del Sprint 1 y 2.

2. Estrategia de Gestión de la Configuración (GITFLOW)
Siguiendo las directrices de la práctica, hemos estructurado el repositorio compartido utilizando el modelo de ramas Gitflow.

2.1. Estructura de Ramas
main: Rama de producción. Contiene únicamente código estable y desplegable. Se ha protegido para requerir Pull Requests aprobados antes de cualquier fusión.


develop: Rama principal de integración. Todo el desarrollo de los requisitos converge aquí antes de pasar a producción.

Ramas de Requisito (feature/): Cada Historia de Usuario (HU) se ha desarrollado en una rama aislada creada a partir de develop.

Ramas de Corrección (hotfix/): Utilizadas para resolver problemas críticos de arquitectura detectados durante la integración.

2.2. Política de Merges y Pull Requests (Opción +1 Punto)
Para garantizar la calidad del código y cumplir con el objetivo opcional:

Las ramas main y develop están protegidas contra pushes directos.

La integración de una HU se realiza mediante Pull Request (PR).

Se requiere la aprobación de al menos un compañero (Code Review) para fusionar el PR, verificando que el código cumple con los estándares y que los tests pasan.

3. Implementación de Requisitos (Distribución del Trabajo)
De acuerdo con la planificación Scrum, los requisitos se repartieron equitativamente entre los miembros. A continuación, se detalla la implementación técnica realizada por área:

3.1. Área de Contenidos y Frontend (Ismael Rodríguez)
Ramas: feature/HU05-crud-contenidos, feature/HU06-marketplace.

Desarrollo:

Implementación del Microservicio de Contenidos (Spring Boot) con arquitectura en capas (Controller-Service-Repository).

Desarrollo de la interfaz de usuario (React) para el Marketplace, incluyendo listados paginados, filtrado por género/título y reproductores de audio.

Integración de la comunicación entre microservicios mediante RestTemplate para obtener datos de suscripciones cruzadas.

3.2. Área de Usuarios y Autenticación (Ismael Miguel & José David)
Ramas: feature/HU01-auth-login, feature/HU03-perfil-usuario.

Desarrollo:

Implementación de seguridad con JWT y BCrypt en el Microservicio de Usuarios.

Creación de endpoints para registro, login y gestión de perfiles de usuario.

Configuración de bases de datos PostgreSQL (usuarios_db) con JdbcTemplate.

3.3. Área de Infraestructura y Métricas (Hugo Ramos & Javier Marcos)
Ramas: feature/HU08-api-gateway, feature/HU07-metricas.

Desarrollo:

Configuración del API Gateway para enrutar peticiones a los puertos 8080 (Usuarios) y 8081 (Contenidos).

Implementación del sistema de registro de "plays" y "likes" en base de datos.

4. Gestión de Incidencias Críticas (Hotfix)
Durante la fase de integración de la HU5 y HU6, se detectó un error arquitectónico grave: la incompatibilidad de tipos de ID entre los microservicios (unos usaban UUID/String y otros Integer/Serial) y la base de datos PostgreSQL.

Rama: hotfix/db-schema-refactor.

Resolución: Se detuvo el desarrollo de features y se creó esta rama desde develop. Se refactorizaron todas las entidades JPA y tablas SQL para usar BIGSERIAL (Long) de forma consistente en todo el sistema.


Integración: Siguiendo el flujo estricto, este hotfix se fusionó en develop y posteriormente en main para asegurar la estabilidad inmediata.

5. Integración Continua (CI)
Se ha configurado un pipeline de CI utilizando GitHub Actions que se dispara automáticamente con cada push o pull request a las ramas develop y main.


Fases del Pipeline (.github/workflows/maven.yml):

Setup: Configuración del entorno Java 17 y Node.js.

Backend Build & Test: Ejecución de mvn clean verify. Esto compila los microservicios y ejecuta los tests unitarios (JUnit) para asegurar que los contextos de Spring levantan correctamente.

Frontend Build: Ejecución de npm install y npm run build para verificar que la aplicación React no tiene errores de sintaxis o dependencias rotas.

Si alguna de estas fases falla, el Pull Request se bloquea automáticamente, impidiendo integrar código roto.

6. Trazabilidad con JIRA
Hemos cumplido estrictamente con la vinculación entre el gestor de tareas y el código:


Commit Messages: Todos los commits siguen el formato tipo(ambito): descripción (ID-JIRA).

Ejemplo: feat(content): Implementar paginación en álbumes (HU-06)

Flujo de Estados:

Inicio de rama -> Tarea movida a In Progress.

Pull Request abierto -> Tarea en Review.

Merge a develop -> Tarea movida a Done.


Worklogs: Se ha imputado el tiempo real de desarrollo en cada tarea de JIRA al finalizar la sesión de trabajo.