---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
description: "Revisa las solicitudes del agente de Copilot en la nube, proporciona comentarios e itera sobre sus cambios."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario y añadir funcionalidades. Le has pedido que documente el código, cree una sección de juegos relacionados y añada funcionalidades de accesibilidad, incluidos controles para activar los modos de alto contraste y claro. Revisarás los cambios y, si es necesario, darás comentarios a Copilot para mejorarlos.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual de DevOps. Revisarás las sugerencias de Copilot para la documentación, los juegos relacionados y las funcionalidades de accesibilidad antes de activar la revisión del resto del equipo.

## Seguridad y agente de Copilot en la nube

Como el agente de Copilot en la nube trabaja de forma asíncrona y sin supervisión, se aplican algunas restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará para el código.
- El agente se ejecuta en GitHub Actions, donde crea un entorno independiente y efímero.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR) del agente: la documentación del código. La revisarás con la interfaz de PR habitual de GitHub.com.

> [!NOTE]
> Es posible que la PR muestre un aviso de que el cortafuegos bloqueó a GitHub Copilot. Es **normal**: el agente tiene acceso limitado a recursos externos, incluidas las llamadas a servidores MCP externos. Si quieres, puedes [personalizar o deshabilitar el cortafuegos del agente][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes.
3. Abre la PR titulada, por ejemplo, **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la marca **[WIP]**. Espera a que termine. Puede tardar unos minutos; mientras tanto, descansa o repasa lo que has aprendido.

4. Cuando la PR esté lista, abre la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que ahora incluye comentarios TSDoc y otra documentación. Los cambios exactos pueden variar. Comprueba los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentarios, que proceden de los archivos de instrucciones que revisaste en el ejercicio 2.
6. Cuando hayas terminado de revisar, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Busca el indicador de flujos de trabajo pendientes de aprobación.
8. Si hay flujos pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos deberían aparecer en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro terminarán correctamente. Puede tardar unos minutos.

## Pide cambios a GitHub Copilot

La colaboración con Copilot no es unidireccional. Puedes mencionarlo en comentarios de la PR, como harías con otra persona del equipo, o añadir comentarios en línea en el código. Copilot verá esos comentarios e iniciará otra sesión para resolverlos. Como los resultados no son deterministas, no hay un texto de ejemplo que sirva para todos los casos. Puedes pedirle, por ejemplo:

- que añada encabezados breves al principio de cada archivo de código.
- que añada comentarios TSDoc a los archivos TypeScript y Astro.
- que cree un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario para solicitar un cambio en la documentación generada y menciona a **@copilot**. Puedes elegir una de las ideas anteriores o proponer otra mejora.
2. Selecciona **View Session** para observar el trabajo. Copilot iniciará una sesión nueva para implementar los cambios.
3. Selecciona **Back to pull request** para volver a la solicitud.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, aparecerá una confirmación nueva en la PR.
5. Selecciona **Files changed** y revisa los cambios.

Puedes seguir iterando hasta que estés conforme. Después, marca la PR como lista para revisión y combínala en la rama principal.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Vuelve a la PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Abre el repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR titulada, por ejemplo, **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código generado.
5. Cuando hayas terminado de revisar, vuelve a **Conversation** y desplázate hacia abajo.
6. Busca el indicador de flujos de trabajo pendientes de aprobación.
7. Si hay flujos pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Comprueba que los flujos aparecen en la sección de comprobaciones de la PR y que todas las comprobaciones del proyecto terminan correctamente.
9. **Opcional:** cambia a esta rama en tu Codespace para probar manualmente la funcionalidad. Sustituye `<branch-name>` por la rama creada por Copilot, como `copilot/fix-8`:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la funcionalidad de juegos relacionados. Puedes seguir iterando y pedir cambios, por ejemplo, para limitar la cantidad de juegos relacionados o añadir encabezados de comentarios y comentarios TSDoc. Como la incidencia se asignó **antes** de actualizar las instrucciones personalizadas, puede que tengas que pedírselo expresamente. Añade el comentario en la pestaña **Conversation** para que Copilot lo vea e inicie otra sesión.

## Revisa las funcionalidades de accesibilidad

Por último, revisarás las funcionalidades implementadas con el agente personalizado de accesibilidad. La PR debería incluir el modo de alto contraste solicitado en el ejercicio 3 y el modo claro añadido desde Mission Control en el ejercicio 4.

1. Vuelve al repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR titulada, por ejemplo, **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR mostrará la marca **[WIP]**. Espera a que termine, lo que puede tardar unos minutos.

4. Selecciona **Files changed** para revisar el código generado.
5. Revisa la implementación y presta atención a:
   - los controles para cambiar de modo.
   - el uso del almacenamiento local para conservar las preferencias.
   - los cambios de CSS o estilo para los modos de alto contraste y claro.
   - los atributos de accesibilidad, como etiquetas ARIA y navegación con teclado.
   - el código JavaScript o TypeScript que gestiona los modos.

6. Cuando hayas terminado de revisar, vuelve a **Conversation** y desplázate hacia abajo.
7. Busca el indicador de flujos de trabajo pendientes de aprobación.
8. Si hay flujos pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Confirma que las comprobaciones del proyecto terminan correctamente.
10. **Opcional:** cambia a la rama de Copilot en tu Codespace y prueba manualmente las funciones de accesibilidad. Sustituye `<branch-name>` por la rama que creó Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Inicia la aplicación y prueba los controles de alto contraste y modo claro. Comprueba que funcionan y que la configuración se conserva al volver a cargar la página.

El agente personalizado de accesibilidad ayudó a Copilot a implementar estas funciones siguiendo prácticas de accesibilidad. Si detectas algún problema o mejora, menciona a **@copilot** en un comentario y solicita los cambios como hiciste con las PR anteriores.

## Ejercicio opcional: sigue delegando

El agente en la nube es más útil cuando puedes asignarle incidencias reales del backlog y ocuparte de otra cosa. Para practicarlo, crea algunas incidencias y asígnaselas a Copilot. Por ejemplo:

- crea un formulario de interés para patrocinadores en la página de detalles del juego.
- añade paginación a la lista de juegos.
- añade validación de entradas y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Inspeccionaste los archivos de instrucciones personalizados del repositorio** para ver su efecto en el trabajo del agente.
- **Asignaste incidencias al agente de Copilot en la nube** y observaste cómo preparaba el entorno, planificaba y trabajaba de forma asíncrona.
- **Creaste y utilizaste un agente personalizado** para implementar controles de alto contraste y modo claro.
- **Utilizaste la página de agentes de Copilot como Mission Control** para supervisar y dirigir la sesión de accesibilidad.
- **Revisaste e iteraste sobre las PR del agente**, mencionando a `@copilot` para solicitar cambios y aprobando los flujos de trabajo.

## Revisión y próximos pasos

Has terminado el recorrido del agente en la nube. Los otros recorridos complementan lo que has aprendido:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora Copilot Chat en modo agente y la integración MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan y Autopilot, habilidades de agente, un agente de QA, Playwright MCP, Agent Merge y el comando `/delegate` opcional para volver al agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asigna al agente una incidencia de refactorización o cobertura de pruebas.
- crea un agente personalizado para otro ámbito.
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
