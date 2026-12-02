# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según la política uniforme `<año-release.minor>` (`AAAA-L.M`).

## [2027-A.0] - 2026-12-02

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **pmd**: actualizar reglas y documentar nomenclatura en español (`444eeb1`)

### Documentación

- **config**: agregar documentación de herramientas adicionales y plan de tags Javadoc (`4504af8`)

### Mantenimiento

- **gitignore**: ignorar directorio examples (`a87fd15`)

### Otros

- Correcciones indicadas por PMD (`e78e702`)
- actualización de Gradle Wrapper a 9.4.0 y ajustes en los scripts de inicio (`479eb35`)
- agregadas clases base de excepciones (`UNRNException` y `UNRNRuntimeException`) y su documentación en el README (`7d751f3`)
- agregada documentación de las reglas de contratos (`ec3cf32`)
- agregadas pseudotags de documentación (`4240725`)
- removida verificacion del charset que solo mete ruido (`dcac5c2`)
- Bajada del nivel de NullAway a 'warning' para que no se meta tanto (`423b708`)
- removida regla que sugiere el uso de varargs (`4c588e3`)
- Parche a la advertencia de Java 24+ que refiere al uso de `java.System`. (`5621e8c`)
- Deprecaciones a Gradle 10 resueltas (`af9d7d2`)
- Ampliado el timeout para cubrir fallas forzadas en tests mas largos (`c168659`)
- Mejora en la descripción base del proyecto (`23ee136`)
- autoformato (`949826e`)
- Documentación general mejorada. (`9d55b74`)
- Reglas de verificación ampliadas (`e0fa92b`)
- README detallado (`064442e`)
- reviewdog al final, no se usó nunca (`34121c1`)
- Mejora en la salida de PMD por consola (`ead2954`)
- Corrección de problemas menores, los métodos vacios pueden tener algo para que no salten las herramientas de verificación. (`097d6e5`)
- Corrección de problemas menores (`278049e`)
- Solucion de algunos warnings de la configuración (`bf1a40e`)
- Actualizada la regla 0x0005 (`65394b9`)
- Aplicada la regla 0x0005 (`85f3a8f`)
- Usamos la interfaz en lugar de la implementación (`853ced8`)
- Aflojamos un poco el mínimo de cobertura (al 50%) (`747b0d0`)
- Integración de apuntes de corrección a las reglas. (`2380804`)
- Reglas version 2025 (`1bc6d37`)
- Documentación de mapeo de reglas a verificaciones. (`9993eb4`)
- Exclusiones generales a los métodos main, para simplificar las verificaciones. (`edd207d`)
- Excluir el `main` al verificar el uso de printstacktrace que es donde, en ultima instancia se tiene que usar. (`7ba6ff6`)
- Generación de reporte dredd integrada al build script (`fd57dfd`)
- Actualización del buildscript para java 25 y nuevo arsenal de herramientas de verificación (`089b273`)
- Actualización del wrapper a la versión compatible con Java 25 (`640893b`)
- Nuevas reglas integradas (`9ae3c36`)
- Update build.gradle (`35c4d00`)
- Agregada configuración al .gitignor para que no sugiera agregar la configuración del IDE al repo. (`dd1e065`)
- removida la configuración del IDE, que se pelea con las diferencias en las instalaciones de los alumnos (`7e6431d`)
- Actualización de configuración (`2c0ba84`)
- Agregado switch de IA (`5e8f5c1`)
- agregado spotbugs y mencion con jacoco en el readme (`86c3a17`)
- Agregado de analisis de cobertura (`c672476`)
- Agregado de timeout (`da458ba`)
- Update README.md (`b02509e`)
- Agregado timeout para resolver cuelgues en los tests (`1920260`)
- Refuerzo a Checkstyle para marcar el uso de operadores compuestos. (`8af980e`)
- Archivos Plantilla más como plantilla, sin código de ejemplo. (`e58a8ec`)
- Indicación de JVM en gradle relajada para que tome lo que sea que este por defecto. (`71a4b20`)
- Ajustes provenientes de una instalacion fresca. (`2224688`)
- Que PMD no haga explotar el CI, y que los errores pasen como advertencia. (`e347ee3`)
- Bajamos en el reviewdog la versión de java empleada en el proyecto. (`27ab706`)
- Agregamos SpotBugs, aunque duro y se superpone un poco con PMD; es una excelente adición (`b7276fc`)
- Anotación necesaria para el protocolo de Serialización. (`9ed3e83`)
- Reducción de supresión de advertencias a las que realmente no pueden ser tratadas. (`d2ac681`)
- Agregado protocolo de Serialización en Excepciones (`59bd0f8`)
- Puntuación (`7eb9e69`)
- Cambio al nuevo estilo de conversión a arreglo de una colección (`fd962da`)
- Cuestiones de espaciado (`5256aae`)
- Un solo return por método (`71088ca`)
- Agregado el nombre de la clase que lanzó la excepción. (`bcc325f`)
- Removidos constructores en desuso y comentarios de documentación. (`1375dfc`)
- Agregada excepción propia para no lanzar una genérica. (`5acde1d`)
- Convertido a forma implicita "diamante" (`69b6a78`)
- Corrección menor en el comentario de `suma` (`6580463`)
- Traducción de los comentarios de apoyo en la plantilla. (`eb80718`)
- Traducción de la plantilla (`b021166`)
- Cambio a calificador %n para el newline apropiado a la plataforma. (`22287fd`)
- Cambio a calificador %n para el newline apropiado a la plataforma. (`d4a4f1e`)
- La concatenación por separado no es necesaria. (`c2cd62c`)
- Bajamos a la version LTS anterior, la 21 es demasiado nueva para que PMD lo soporte. (`b349a49`)
- Bajamos a la version LTS anterior, la 21 es demasiado nueva para que PMD lo soporte. (`8f2aeac`)
- Correcciones de estilo (`698c09e`)
- Agregado LoaderApp para ejecutar todos los main que contenga. (mas su configuracion en gradle) (`0a941d8`)
- Indicada la versión del JDK explicitamente. (`8fc1233`)
- Agregados algunos archivos de proyecto para facilitar el primer arranque. (`8227609`)
- Update reviewdog.yml (`80cf33a`)
- Update reviewdog.yml (`017361a`)
- Update reviewdog.yml (`2cf269f`)
- Cambios de permisos y token (`ceaefa0`)
- Creada acción reviewdog.yml (`445762d`)
- Versión cero de la plantilla :rocket: (`62d999e`)
- Initial commit (`38fee93`)
