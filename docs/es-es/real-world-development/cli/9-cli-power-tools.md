---
title: "Lección 9 - Comandos de barra de GitHub Copilot CLI"
description: "Explora comandos con barra inclinada para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar trabajo opcional en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de CLI, GitHub Copilot CLI incluye muchos comandos con barra inclinada para interactuar con ella. Estos comandos dan acceso a funciones avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás otros útiles.

En esta lección:

- usarás `/context` y `/compact` para explorar cómo gestiona Copilot el contexto de la conversación;
- usarás `/model` para consultar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás comandos opcionales para trabajar en paralelo, usar árboles de trabajo y delegar tareas al agente en la nube.

## Escenario

Ya has completado el flujo principal de CLI. Ahora explorarás otras funciones: gestión del contexto, selección de modelos, uso compartido de sesiones y delegación opcional al [agente en la nube de Copilot][about-cloud-agent].

## Explora el contexto de Copilot CLI

En tareas grandes o complejas, puedes acercarte al límite de la ventana de contexto del modelo. Copilot CLI compacta la conversación automáticamente cuando es necesario, pero también puedes consultar el contexto o compactarlo manualmente con comandos con barra inclinada.

1. Vuelve al Codespace e inicia Copilot CLI desde la raíz del repositorio, si aún no está abierto.
2. Escribe:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y la división del contexto entre las instrucciones del sistema, las herramientas, los mensajes y el espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Vuelve a escribir `/context` y compara el resultado. Si la conversación ya es pequeña, quizá el cambio no sea muy grande.

> [!NOTE]
> Copilot CLI compacta el contexto automáticamente cuando se llena la ventana. Usa `/compact` para elegir el momento. Usa `/clear` o `/new` si vas a cambiar a una tarea distinta y quieres iniciar una conversación nueva.

## Elige un modelo

Cada modelo tiene distintos puntos fuertes y cada desarrollador tiene sus preferencias. Copilot CLI te permite mostrar la lista y seleccionar el modelo que quieres usar.

1. Escribe:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

Compartir el trabajo y lo aprendido en equipo ayuda a que todo el mundo mejore. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace para compartirla o publicar un GitHub gist.

1. Escribe `/help` y revisa las opciones de `/share` disponibles en tu versión.
2. Si quieres compartir la sesión, elige el destino adecuado, por ejemplo, `/share file` para exportarla a un archivo Markdown local.
3. Revisa el contenido exportado antes de enviarlo o publicarlo. Las exportaciones pueden incluir prompts, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que el equipo no quiera compartir.

## Opcional: amplía o delega el trabajo

Ya has terminado el taller principal. Copilot CLI también incluye comandos para tareas más amplias:

- `/fleet` puede dividir subtareas independientes entre agentes secundarios y ejecutarlas en paralelo;
- `/worktree` puede crear un árbol de trabajo de Git aislado para otra tarea;
- `/delegate` puede enviar una tarea al agente en la nube de Copilot, que trabaja de forma asíncrona y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear árboles de trabajo adicionales o iniciar tareas remotas. Empieza una tarea nueva y bien delimitada antes de probarlos, y revisa los resultados con el flujo habitual. Para profundizar en el trabajo asíncrono con agentes, continúa con el [taller sobre el agente en la nube][cloud-workshop].

## Resumen y siguientes pasos

Los comandos con barra inclinada te permiten configurar Copilot CLI, compartir sesiones y consultar lo que ocurre entre bastidores. En esta lección:

- has usado `/context` y `/compact` para explorar la gestión del contexto;
- has usado `/model` para explorar los modelos disponibles;
- has aprendido cómo `/share` exporta o comparte una sesión;
- has explorado comandos opcionales para el trabajo en paralelo, los árboles de trabajo y la delegación en el agente en la nube.

Hay muchos más comandos y funciones de barra que puedes explorar. Para terminar el recorrido, [repasarás lo aprendido][next-lesson] y verás cómo seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente en la nube de Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
