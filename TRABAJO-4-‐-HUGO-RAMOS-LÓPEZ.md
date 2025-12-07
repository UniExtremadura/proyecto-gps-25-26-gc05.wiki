# **Práctica 4: Microservicio de Usuarios**

### Autor: Hugo Ramos López

### Descripción

En esta práctica, me he centrado en el Microservicio de Usuarios, con el objetivo de mejorar la calidad del código, la seguridad y la mantenibilidad usando SonarCloud. Los cambios realizados han abordado issues de seguridad, maintainability y reliability siguiendo las recomendaciones de SonarCloud.


***


### Commits y cambios realizados

* **Commit 84ad5dd**: Creación del archivo de build para SonarCloud.

* **Commit 5a950fc**: Eliminación del método clone() en RFC3339DateFormat para evitar código innecesario.

* **Commit c815425**: Eliminación de la clave reCAPTCHA hardcoded y externalización.

* **Commit 0a35759**: Reemplazo del literal duplicado admin por la constante ROLE_ADMIN.

* **Commit 213976f**: Externalización de la clave JWT y eliminación de la hardcoded.

* **Commit 0b59cb0**: Refactor de JwtUtil para convertirlo en un bean no estático.

* **Commit b960cb8**: Refactor de JwtAuthenticationFilter para reemplazar System.out por logger SLF4J.

* **Commit 5bab20b**: Cambio de variable logger a log para evitar shadowing.

* **Commit 61ee270**: Se añadió constructor privado en ApiUtil para evitar instanciación innecesaria.

* **Commit 6650042**: Sobrescritura del método equals() en RFC3339DateFormat.

* **Commit a796425**: Renombrado de SECRET_KEY a secretKey para cumplir naming convention.

* **Commit 7a98550**: Cast de multiplicación a long para evitar overflow.

* **Commit 4fbc23d**: Añadido hashCode() en RFC3339DateFormat para mantener consistencia con equals().

* **Commit b5f2e00**: Prevención de SQL Injection en ProfileRepository usando whitelist de columnas permitidas.

* **Commit c76db56**: Reimplementación de la prevención de SQL Injection en ProfileRepository.

* **Commit f6b6a2f**: Eliminación de la inyección de dependencias con @Autowired y uso de constructor en AuthorizationService.

* **Commit c7f8d26**: Definición de constantes (DISPLAY_NAME, AVATAR_URL, BIO) para evitar literales duplicados.


***


### Principales Problemas de SonarCloud Arreglados

* Override the "equals" method in this class → RFC3339DateFormat

* Remove this "clone" implementation → RFC3339DateFormat

* This class overrides "equals()" and should therefore also override "hashCode()" → RFC3339DateFormat

* Add a private constructor to hide the implicit public one → ApiUtil

* Make sure this reCaptcha key gets revoked → UsersApiController

* Define a constant instead of duplicating this literal "display_name" → ProfileRepository

* Define a constant instead of duplicating this literal "avatar_url" → ProfileRepository

* Change this code to not construct SQL queries directly from user-controlled data → ProfileRepository

* "logger" is the name of a field in "GenericFilterBean" → JwtAuthenticationFilter

* Replace System.out by a logger → JwtAuthenticationFilter

* Change this instance-reference to a static reference → JwtUtil

* Remove this field injection and use constructor injection instead → AuthorizationService

* Use already-defined constant 'ROLE_ADMIN' instead of duplicating its value here → AuthorizationService

* Rename this field "SECRET_KEY" to match naming convention → JwtUtil

* Cast one of the operands of this multiplication operation to a "long" → JwtUtil

* Revoke and change this password, as it is compromised → application.properties y UsersApiController


***


### Resumen de los Cambios

* Mejora de la seguridad: SQL Injection mitigado, claves sensibles externalizadas.

* Mejora de la mantenibilidad: literales duplicados reemplazados por constantes, refactors de logger y constructor privado.

* Mejora de la fiabilidad: métodos equals() y hashCode() consistentes, casting seguro.

* Eliminación de dependencias problemáticas y estandarización de inyección por constructor.


***

### Resultados Obtenidos
**Antes**

<img width="939" height="481" alt="Screenshot 2025-12-07 at 20 23 50" src="https://github.com/user-attachments/assets/d9816007-91bb-4d89-933b-70f87ca7239a" />

<img width="1116" height="756" alt="Screenshot 2025-12-07 at 20 20 30" src="https://github.com/user-attachments/assets/e1501d92-fc7f-4760-97fa-46e90b1b3501" />

**Después**

<img width="1124" height="566" alt="Screenshot 2025-12-07 at 20 24 22" src="https://github.com/user-attachments/assets/6da3cb43-2ed2-4d15-9b01-bcbab2398dcd" />

<img width="1115" height="752" alt="Screenshot 2025-12-07 at 20 20 55" src="https://github.com/user-attachments/assets/d6bb8249-474d-4f92-b642-7efbd700b826" />



***


### Enlaces útiles

**Repositorio de Github original**: [https://github.com/UniExtremadura/proyecto-gps-asee-gc05-usuarios.git](https://github.com/UniExtremadura/proyecto-gps-asee-gc05-usuarios.git)

**SonarCloud (inicio)**: [https://sonarcloud.io/project/overview?id=hramosl_proyecto-gps-asee-gc05-usuarios](https://sonarcloud.io/project/overview?id=hramosl_proyecto-gps-asee-gc05-usuarios)

**SonarCloud (Activity)**: [https://sonarcloud.io/project/activity?id=hramosl_proyecto-gps-asee-gc05-usuarios](https://sonarcloud.io/project/activity?id=hramosl_proyecto-gps-asee-gc05-usuarios)

**SonarCloud (Fixed Issues)**: [https://sonarcloud.io/project/issues?id=hramosl_proyecto-gps-asee-gc05-usuarios](https://sonarcloud.io/project/issues?id=hramosl_proyecto-gps-asee-gc05-usuarios)