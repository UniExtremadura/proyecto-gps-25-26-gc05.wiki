**Alumno:** Ismael Rodríguez Rico 

**Componente Analizado:** Microservicio de Contenidos (Backend Java)

## Índice
1. [Introducción y Objetivos](#1-introducción-y-objetivos)  
2. [Configuración del Entorno](#2-configuración-del-entorno)  
3. [Problemas Encontrados y Soluciones](#3-problemas-encontrados-y-soluciones)  
4. [Refactorización y Corrección de Incidencias](#4-refactorización-y-corrección-de-incidencias)  
5. [Resultados Finales](#5-resultados-finales) 

## 1. Introducción y Objetivos
El objetivo de esta práctica ha sido evaluar la salud del código del proyecto UnderSounds utilizando herramientas de análisis estático. Para ello, se ha seleccionado el Microservicio de Contenidos, desarrollado en Java con Spring Boot, para conectarlo con SonarCloud mediante un flujo de integración continua (CI) en GitHub Actions.

La meta final ha sido identificar deuda técnica ("Code Smells"), corregir al menos cuatro incidencias y visualizar la mejora en la calidad del software.

## 2. Configuración del Entorno
### 2.1. Creación del Fork
Siguiendo los requisitos de la práctica, se procedió a crear un fork público individual bajo mi cuenta de GitHub para permitir el análisis gratuito en SonarCloud.

**Repositorio Original:** UniExtremadura/proyecto-gps-asee-gc05-contenidos

**Repositorio Fork (Público):** irodriguezr04/proyecto-gps-asee-gc05-contenidos-fork

### 2.2. Integración con SonarCloud
Se configuró la organización irodriguezr04 en SonarCloud y se vinculó con el repositorio de GitHub. Para automatizar el análisis, se implementó un workflow de GitHub Actions.

**Cambios en la configuración:**

- **pom.xml:** Se añadió la propiedad <sonar.organization>irodriguezr04</sonar.organization> para vincular el proyecto Maven con la organización correcta.

- **GitHub Secrets:** Se generó un token en SonarCloud y se almacenó como secreto (SONAR_TOKEN) en el repositorio para permitir la autenticación segura durante el análisis.

- **Workflow (.github/workflows/build.yml):** Se creó un pipeline que se ejecuta en cada push a la rama main, encargado de compilar el proyecto y enviar el reporte a SonarCloud.

## 3. Problemas Encontrados y Soluciones
### 3.1. Fallo en Tests Automáticos (Conexión a Base de Datos)
Durante la primera ejecución del análisis, el pipeline falló debido a que los tests unitarios de Spring Boot (OpenApiGeneratorApplicationTests) intentaban levantar el contexto completo de la aplicación, buscando conectarse a una base de datos PostgreSQL en localhost:5434.

**Causa:** El entorno de GitHub Actions ("runner") no dispone de la base de datos Dockerizada que utilizamos en desarrollo local.

**Solución:** Se modificó el comando de Maven en el workflow para omitir la ejecución de tests, permitiendo que el análisis estático de SonarCloud se completara.

### 3.2. Cobertura de Código (0%)
Al saltar los tests, SonarCloud reportó una cobertura del 0%, lo que provocaba que el Quality Gate por defecto ("Sonar way") fallara (requiere >80%).

## 4. Refactorización y Corrección de Incidencias
Tras el primer análisis, SonarCloud detectó varios Code Smells. Se procedió a corregir las siguientes incidencias para mejorar la mantenibilidad y seguridad del código:

- Corrección 1: Convención de Nombres en Beans

**Incidencia:** El nombre del bean org.openapitools.OpenApiGeneratorApplication.jsonNullableModule no cumplía con la expresión regular estándar de Java (^[a-z][a-zA-Z0-9]*$).

**Solución:** Se renombró el bean a jsonNullableModule en la clase principal, siguiendo las convenciones de camelCase y eliminando caracteres especiales.

- Corrección 2: Constructor Privado en Clase de Utilidad

**Incidencia:** La clase ApiUtil contenía solo métodos estáticos pero no definía un constructor, permitiendo la instanciación implícita pública.

**Solución:** Se añadió un constructor privado vacío private ApiUtil() {} para ocultar el constructor público implícito y prevenir que la clase sea instanciada.

- Corrección 3: Uso de Logger en lugar de System.out

**Incidencia:** Se detectó el uso de System.out.println en los controladores (ArtistsApiController), lo cual es una mala práctica en aplicaciones de servidor.

**Solución:** Se reemplazó por el uso de org.slf4j.Logger.

**Código:** logger.info("🎤 ARTISTAS: Petición recibida...");

- Corrección 4: Eliminación de Código Muerto (Unused Imports)

**Incidencia:** Varios archivos contenían importaciones de librerías que no se estaban utilizando.

**Solución:** Se realizó una limpieza de imports en las clases afectadas (UsersApiController, AlbumService...) para mantener el código limpio.

## 5. Resultados Finales
<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/a3f372c4-2921-44f1-9702-337eb47229cd" />

La gráfica de actividad en SonarCloud muestra una mejora tangible en la salud del código. El punto de inflexión registrado el 3 de diciembre a las 23:46 marca el momento en el que se fusionaron las correcciones de Code Smells en la rama principal.

**Impacto visual:** La curva de "Issues" experimenta un descenso claro, pasando de 109 incidencias detectadas inicialmente a 96 tras la refactorización.