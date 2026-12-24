---
title: "Lección 4 - Guía a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave al trabajar con IA generativa. Si una tarea debe hacerse de una forma concreta, conviene que Copilot tenga esa orientación a mano. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino también *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que usó Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones específicas de rutas;
- actualizarás el archivo de instrucciones para que se sigan los estándares de programación;
- observarás cómo influyen los archivos de instrucciones en el código.

## Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas. Entre ellos:

- Los comentarios deben explicar el propósito y las decisiones que no resulten obvias, no limitarse a repetir el código.
- Las funciones exportadas de `db/` y `src/lib/` deben documentar su propósito, parámetros y valores devueltos con TSDoc/JSDoc, incluido el argumento `db` inyectable cuando corresponda.
- Los componentes Astro reutilizables deben documentar sus contratos `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las directrices existentes de formato y lint.

Con los archivos de instrucciones, proporcionarás a Copilot la información adecuada para que realice las tareas de acuerdo con estas prácticas.

## Archivos de instrucciones

Las instrucciones personalizadas proporcionan contexto y preferencias a Copilot para que comprenda mejor tu estilo y tus requisitos de programación. Te permiten orientar sus sugerencias y fragmentos de código indicando convenciones, bibliotecas e incluso los tipos de comentarios que prefieres. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md` es un único archivo que se envía a Copilot con **todas** las solicitudes del repositorio. Debe contener información general pertinente para la mayoría de las solicitudes, como la pila tecnológica, una descripción de lo que se está creando, prácticas recomendadas y otras directrices.
- `.github/instructions/*.instructions.md` contiene instrucciones para lenguajes, tipos de archivo o tareas concretos.

> [!NOTE]
> Los formatos de instrucciones admitidos pueden variar según el entorno. Consulta la [referencia de compatibilidad con instrucciones personalizadas][custom-instructions-support] antes de depender de un formato específico.

Hay archivos de instrucciones preparados en el proyecto inicial. Vamos a ver qué incluyen antes de modificarlos y observar el efecto.

## Explora los archivos de instrucciones personalizadas del proyecto

1. Vuelve al Codespace. En el editor, no en el terminal, abre `.github/copilot-instructions.md`.
2. Explora la descripción breve del proyecto y las directrices de programación. Estas instrucciones se aplican a todas las interacciones de Copilot en este repositorio.
3. Abre la carpeta `.github/instructions` y explora los archivos. Encontrarás instrucciones para archivos Astro, la capa de datos de Drizzle, pruebas y más.
4. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` de la parte superior, que define el patrón glob que determina a qué archivos se aplica la instrucción.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Así puedes dividir conjuntos de instrucciones en archivos más pequeños y reutilizables y mostrar a Copilot ejemplos que seguir.

Para empezar, los archivos de instrucciones del proyecto incluyen un buen conjunto de directrices. Sin embargo, falta algo: comentarios de documentación para el nuevo TypeScript que genere Copilot.

## Actualiza las instrucciones personalizadas para que coincidan con las del equipo

Vamos a actualizar `.github/copilot-instructions.md` para que las funciones nuevas de TypeScript incluyan comentarios TSDoc. El archivo se guardará automáticamente.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca la sección **Code formatting guidance**, que debería estar cerca de la línea 35.
3. Añade este elemento al final de la lista:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

## Aplica las instrucciones actualizadas

Copilot CLI carga las instrucciones del repositorio cuando empieza una conversación. Cierra y reanuda la conversación de filtrado para que Copilot cargue las nuevas instrucciones sin perder el contexto de la función.

1. Si la conversación de Copilot CLI sigue abierta, ciérrala con `/exit`. Copilot CLI guarda automáticamente las conversaciones.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se te solicita, selecciona la conversación del filtrado y confirma que está seleccionada la rama `game-filters-cli`.
3. Pide a Copilot que aplique las instrucciones actualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Escribe `/diff` y revisa los archivos TypeScript modificados. Fíjate en los nuevos comentarios TSDoc y confirma que describen el código correctamente.

## Resumen y siguientes pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones del proyecto y has aplicado un estándar nuevo al código generado. En concreto:

- has explorado cómo llegan al agente las instrucciones del repositorio y las instrucciones específicas de rutas;
- has actualizado el archivo de instrucciones para que se sigan los estándares de programación;
- has observado el efecto de los archivos de instrucciones en el código.

A continuación, personalizarás y ejecutarás la habilidad reutilizable `quality-checks` para [validar el filtrado][next-lesson].

## Recursos

- [Añadir instrucciones personalizadas a Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
