---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas, y después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad modificada, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Ahora toca revisarlos juntos y abrir una solicitud de incorporación de cambios. Combinaste tú mismo la solicitud de la valoración en estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la habilidad y el agente de QA en varias solicitudes. Para agilizar el taller, mantuviste todo el flujo de filtrado y calidad en una sola conversación y rama, y ahora lo incluirás en una sola PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- inspeccionarás todos los cambios de la función y las pruebas que los respaldan;
- crearás la PR del filtrado;
- habilitarás Agent Merge después de revisar los cambios y confirmarás que la PR se ha combinado.

## Escenario

Durante el flujo de filtrado, has usado Copilot para planificar, implementar y validar una función. Tailspin Toys quiere automatizar el trabajo restante de la PR sin que el desarrollador pierda el control de la autorización para combinarla.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para completar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot resuelve los bloqueos de la PR —corrige comprobaciones de integración continua (CI) fallidas, responde a comentarios de revisión y vuelve a aplicar los cambios sobre la rama base cuando hace falta— y después habilita la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora seleccionabas tú **Merge pull request**. Agent Merge puede encargarse de ese trabajo. Revisa los cambios y confirma que están listos antes de habilitarlo.

## Usa Agent Merge para gestionar la PR

Ya tienes el código. Revísalo, crea la PR y deja que Agent Merge gestione el resto del proceso.

1. Vuelve al Codespace.
2. Abre el cuadro de diálogo de agentes con `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR y la combinará cuando todo se haya completado correctamente.
7. Confirma que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones requeridas, la protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si el proceso se bloquea, lee el motivo indicado y completa manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generar código, probarlo y validarlo, y gestionar una solicitud de incorporación de cambios. En concreto:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- has inspeccionado todos los cambios de la función y las pruebas que los respaldan;
- has creado la PR de filtrado;
- has habilitado Agent Merge solo después de revisarla y has confirmado que se ha combinado.

A continuación, [explorarás otros comandos con barra inclinada útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, las sesiones compartidas y la delegación opcional en la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
