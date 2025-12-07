# Trabajo 4: Frontend de la plataforma UnderSounds 

## Autor: Ismael Miguel Martín

## Descripción
En esta práctica, me he centrado en el Microservicio de Usuarios, con el objetivo de mejorar la calidad del código, la accesibilidad y la mantenibilidad usando SonarCloud. Los cambios realizados han abordado 53 issues en total.

## Commits y cambios realizados

| Commit | Descripción |
| :--- | :--- |
| `5ca53dc` | Creación del archivo de build.yml para SonarCloud. |
| `da4f44b` | Creación del archivo de sonar-project.properties para SonarCloud. |
| `6880c22` | Solucionados issues nombrados como: 'element' is missing in props validation. |
| `4b9e4c1` | Solucionados issues relativos a variables y elementos no utilizados. |
| `a438ffc` | Solucionados issues de accesibilidad por teclado. |
| `b3b35f5` | Solucionada issue titulada "Prefer Number.parseFloat over parseFloat". |

## Merges sobre pull requests realizados

| Merge | Descripción |
| :--- | :--- |
| `660d236` | Merge pull request https://github.com/IsmaelMM13/proyecto-gps-25-26-gc05-fork/pull/1 from IsmaelMM13/Hotfix-'items'-is-missing-in-props-validation. |
| `825d578` | Merge pull request https://github.com/IsmaelMM13/proyecto-gps-25-26-gc05-fork/pull/2 from IsmaelMM13/Hotfix-remove-this-unused-import-of. |
| `46d8b59` | Merge pull request https://github.com/IsmaelMM13/proyecto-gps-25-26-gc05-fork/pull/3 from IsmaelMM13/Hotfix-Accesibilidad-por-teclado-en-formulario. |
| `f930332` | Merge pull request https://github.com/IsmaelMM13/proyecto-gps-25-26-gc05-fork/pull/4 from IsmaelMM13/Hotfix-Prefer-Number.parseFloat-over-parseFloat. |
| `35af490` | Merge pull request https://github.com/IsmaelMM13/proyecto-gps-25-26-gc05-fork/pull/5 from IsmaelMM13/develop. |

## Principales Problemas de SonarCloud Arreglados

| Mensaje de SonarCloud | Archivo |
| :--- | :--- |
| Removed this unused import of 'Disc' | `ArtistPage.jsx` |
| Removed this unused import of 'Music' | `ArtistPage.jsx` |
| Removed unused variable 'handleLogout' | `NavBar.jsx` |
| 'react' imported multiple times | `Home.jsx` |
| Remove this unused import of 'ProductCategories' | `Home.jsx` |
| Remove the declaration of the unused 'isScrolled' variable | `Home.jsx` |
| 'react-router-dom' imported multiple times" | `Marketplace.jsx` |
| Remove this unused import of 'Mic' | `Marketplace.jsx` |
| Avoid non-native interactive elements. If using native HTML is not possible, add an appropriate role and support for tabbing, mouse, keyboard, and touch inputs to an interactive content element | `Marketplace.jsx` |
| Visible, non-interactive elements with click handlers must have at least one keyboard listener | `Marketplace.jsx` |
| 'element' is missing in props validation (más de un element) | `Marketplace.jsx` |
| Avoid non-native interactive elements. If using native HTML is not possible, add an appropriate role and support for tabbing, mouse, keyboard, and touch inputs to an interactive content element | `PaymentMethods.jsx` |
| Visible, non-interactive elements with click handlers must have at least one keyboard listener | `PaymentMethods.jsx` |
| 'element' is missing in props validation (más de un element) | `PaymentMethods.jsx` |
| Avoid non-native interactive elements. If using native HTML is not possible, add an appropriate role and support for tabbing, mouse, keyboard, and touch inputs to an interactive content element | `ProductCategories.jsx` |
| Visible, non-interactive elements with click handlers must have at least one keyboard listener | `ProductCategories.jsx` |
| 'element' is missing in props validation (más de un element) | `GenericCarousel.jsx` |
| 'element' is missing in props validation (más de un element) | `CartContext.jsx` |
| 'element' is missing in props validation (más de un element) | `UserContext.jsx` |
| Avoid non-native interactive elements. If using native HTML is not possible, add an appropriate role and support for tabbing, mouse, keyboard, and touch inputs to an interactive content element (más de una sección) | `Radio.jsx` |
| Visible, non-interactive elements with click handlers must have at least one keyboard listener (más de una sección) | `Radio.jsx` |
| Prefer Number.parseFloat over parseFloat (2 casos) | `Radio.jsx` |

## Resumen de los Cambios

* **Mejora de la accesibilidad:** Implementación de navegación por teclado (`onKeyDown`, `tabIndex`) y roles ARIA en elementos interactivos no nativos.
* **Aumento de la robustez:** Validación estricta de tipos de datos mediante `PropTypes` en todos los componentes para prevenir errores en tiempo de ejecución.
* **Limpieza de código:** Eliminación de código muerto, incluyendo importaciones duplicadas y variables no utilizadas.
* **Estandarización de JavaScript:** Adopción de buenas prácticas modernas como el uso de `Number.parseFloat`.

## Resultados Obtenidos

**Antes de solucionar issues con  SonarCloud**

*<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/ffe5f126-be90-4abb-8cab-2c61c57b5579" />*


**Después de solucionar issues con  SonarCloud**

*<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/4af8a8e3-bf0e-4e9f-99bb-67f019606161" />*

## Enlaces útiles

* [Repositorio de Github (Fork)](https://github.com/IsmaelMM13/proyecto-gps-25-26-gc05-fork.git)
* [SonarCloud (Inicio)](https://sonarcloud.io/project/overview?id=IsmaelMM13_proyecto-gps-25-26-gc05-fork)
* [SonarCloud (Activity)](https://sonarcloud.io/project/activity?id=IsmaelMM13_proyecto-gps-25-26-gc05-fork)
* [SonarCloud (Fixed Issues)](https://sonarcloud.io/project/issues?id=IsmaelMM13_proyecto-gps-25-26-gc05-fork)