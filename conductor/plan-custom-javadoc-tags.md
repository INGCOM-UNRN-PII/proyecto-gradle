# Plan de Implementación: Documentación de Tags Javadoc Personalizados

## Objetivo
Agregar documentación al archivo `README.md` explicando el uso de los tags Javadoc personalizados (`@contract.pre`, `@contract.post`, `@contract.invar`) configurados en `build.gradle`, incluyendo ejemplos de uso en prosa y en código.

## Archivos Afectados y Contexto
- `README.md`: Se actualizará para incluir la nueva documentación.
- `build.gradle`: Contiene la configuración de los tags personalizados (`javadoc { options.tags = [...] }`), lo que sirve como base para la documentación.

## Pasos de Implementación

1.  **Modificar `README.md`**:
    -   Ubicar la sección "Reglas de Programación" o crear una subsección adecuada (por ejemplo, "Documentación y Contratos").
    -   Añadir una explicación breve sobre los tags personalizados soportados:
        -   `@contract.pre`: Para definir precondiciones.
        -   `@contract.post`: Para definir postcondiciones.
        -   `@contract.invar`: Para definir invariantes de clase.
    -   Incluir un **Ejemplo en prosa**, donde las condiciones se describen en lenguaje natural.
    -   Incluir un **Ejemplo en código**, donde las condiciones se describen usando expresiones booleanas o lógicas (ej. `monto > 0`).

## Verificación
- Revisar que el archivo `README.md` renderice correctamente los bloques de código y el formato Markdown.
- Validar que los ejemplos sean claros y reflejen la configuración definida en `build.gradle`.