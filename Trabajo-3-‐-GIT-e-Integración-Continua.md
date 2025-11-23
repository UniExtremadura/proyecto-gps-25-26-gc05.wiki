## Índice
1. [Introducción](#1-introducción)  
2. [Problemas Encontrados y Soluciones Técnicas](#2-problemas-encontrados-y-soluciones-técnicas)
3. [Actas de Reunión](#3-actas-de-reunión)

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

## 3. Actas de Reunión
