---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
description: "Supervisa el trabajo del agente de accesibilidad y pídele que añada un modo claro junto al modo de alto contraste."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando GitHub Copilot está en modo agente, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada edición. Puedes revisar cada diff, aceptar o rechazar cambios y dirigir la conversación con prompts de seguimiento sin salir del editor.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás los cambios propuestos.
- pedirás al agente que añada un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un modo claro para las personas a quienes les resulta demasiado oscuro el tema predeterminado. En vez de iniciar otra conversación, ampliarás el trabajo de la sesión actual.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra cada paso del agente: archivos que explora, comandos que ejecuta y cambios que propone. Cada edición aparece en línea con un diff y los controles **Keep** y **Undo**.

1. Vuelve a la vista Copilot Chat del ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para observar las llamadas a herramientas, las lecturas y ediciones de archivos y los comandos del terminal.
3. Cuando el agente proponga una edición, aparecerá un diff en línea:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para deshacerlo y permitir que el agente vuelva a intentarlo.
4. Abre **Files changed**, en la parte superior del chat, para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta pide permiso —por ejemplo, para ejecutar un comando del terminal—, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que consideres adecuados.

5. Espera a que termine el modo de alto contraste. El agente mostrará un mensaje final con un resumen de sus cambios.

## Pide al agente que añada el modo claro

Ahora ampliarás la misma conversación para añadir un control del modo claro. Como continuarás en la misma sesión, el agente conserva el contexto de su trabajo anterior, incluidos los componentes modificados, el enfoque de estilo y el patrón de almacenamiento local.

1. Envía este prompt de seguimiento desde el campo de Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente continuará desde los cambios anteriores y propondrá los cambios para el modo claro.
3. Revisa cada cambio cuando aparezca y selecciona **Keep** o **Undo**.
4. Si el agente sigue un enfoque que no quieres —por ejemplo, intenta reorganizar los controles de una forma que no te gusta—, detenlo con el botón **Stop** junto al campo de chat y envía un mensaje para aclarar lo que necesitas.

> [!TIP]
> Dirigir una sesión activa es más rápido que empezar de nuevo. Usa mensajes de seguimiento para solicitar ajustes («simplifica el CSS y usa variables CSS en lugar de duplicar selectores»), corregir el enfoque («no añadas un tercer control; integra el modo claro en el panel existente») o ampliar el alcance («añade también atajos de teclado para ambos controles»).

## Revisa los cambios

Antes de confirmar el trabajo, revisa los archivos modificados:

1. Abre la vista **Source Control** en VS Code.
2. Revisa todos los archivos modificados. Deberías ver actualizaciones de componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos y revisa los diffs. Confirma que el trabajo sigue las pautas de accesibilidad: atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel **Source Control**. En la próxima lección los publicarás.

## Resumen y próximos pasos

Has supervisado y dirigido una sesión activa de Copilot Chat: has revisado cada edición, aceptado o rechazado los cambios y enviado prompts de seguimiento para ampliar el trabajo sin perder contexto.

En este ejercicio has aprendido:

- a supervisar el trabajo de un agente en tiempo real.
- a aceptar y rechazar ediciones concretas.
- a dirigir una sesión mientras está activa mediante prompts de seguimiento.

En la [próxima lección][next-lesson] publicarás el trabajo de accesibilidad en una solicitud de incorporación de cambios y revisarás los cambios del agente local personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Próxima lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
