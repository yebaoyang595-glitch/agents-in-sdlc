---
title: "Ejercicio 2 - Añadir funcionalidades con el modo agente de Copilot"
description: "Usa el modo agente de Copilot en VS Code para implementar filtros de juegos en la interfaz, la capa de datos y las pruebas."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios sencillos suelen afectar a varios archivos y requieren ejecutar pruebas. El trabajo habitual de un desarrollador consiste en localizar los archivos adecuados, realizar los cambios, ejecutar pruebas, depurar, encontrar el archivo que falta y volver a modificarlo. El modo agente de Copilot puede coordinar estos pasos.

El modo agente trabaja de forma autónoma en el IDE. Explora la estructura del proyecto, realiza cambios en varios archivos, ejecuta tareas como las pruebas y corrige los errores que encuentra. En este ejercicio lo utilizarás para añadir una funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en tu IDE y permite ciclos de respuesta rápidos. El agente en la nube trabaja de forma asíncrona como otro miembro del equipo y se comunica contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás a:

- explorar el proyecto e identificar los archivos relevantes con el modo agente.
- implementar funcionalidades en la interfaz y la capa de datos.
- revisar los cambios y las pruebas generados por Copilot antes de incorporarlos al código.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editor. En el ejercicio anterior creaste una función auxiliar para los editores; ahora completarás con Copilot el resto del trabajo de datos, interfaz y pruebas.

## Ejecuta el sitio de Tailspin Toys

Antes de cambiar el código, explora el sitio y conoce su funcionamiento.

Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y consultar sus detalles. Es una única aplicación de Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM. No hay una API de backend independiente ni un framework de interfaz del lado del cliente. Las funciones de acceso a datos reutilizables están en `src/lib/`; la interactividad se implementa con scripts `<script>` pequeños y específicos de Astro que utilizan las API estándar del DOM.

### Inicia el sitio

La tarea `npm run dev` inicia el servidor de desarrollo de Astro.

1. Vuelve a tu Codespace. Después del ejercicio anterior deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando esté listo el servidor Astro, verás un mensaje parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321` en el navegador, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona `http://localhost:4321` en el terminal.

> [!NOTE]
> En Codespaces, al seleccionar el enlace localhost del terminal se redirige a `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor del Codespace.

### Explora el sitio

La página principal muestra una lista de juegos de mesa con títulos, imágenes y descripciones. Al seleccionar un juego, se abre una página de detalles con más información, como el título, la descripción, el editor y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar, vuelve a tu Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; las instrucciones de cada paso lo indican cuando es necesario.

El sitio ya funciona, pero quieres añadir nuevas capacidades. La plantilla creó automáticamente un backlog de incidencias. Pide a Copilot que te muestre esos elementos.

1. Selecciona **Agent** en el selector de agentes de la vista Chat. El agente puede planificar e implementar cambios en varios archivos, ejecutar comandos y utilizar herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores no recomiendan un modelo concreto. El taller se creó con Claude Sonnet 4.5 para que las sugerencias fueran relativamente coherentes, pero las respuestas pueden variar porque los modelos son probabilísticos. Es normal.

> [!NOTE]
> Copilot puede utilizar un comando MCP diferente, pero debería completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que Copilot enumere las incidencias.
5. Revisa la lista y la priorización.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones de interfaz que proporciona contexto para este trabajo: [`.github/instructions/ui.instructions.md`](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md).

1. Abre `.github/instructions/ui.instructions.md` en el Codespace.
2. Revisa las directrices de arquitectura, diseño de componentes, pruebas y accesibilidad, así como los enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas al archivo que contiene el enlace, lo que permite reutilizar contenido y señalar ejemplos.

## Implementa el filtrado

Para completar el filtrado tendrás que realizar al menos tres cambios:

- añadir o ajustar la lógica de filtrado de la capa de datos en `src/lib/`.
- añadir o actualizar las pruebas de comportamiento.
- actualizar la página de listado de juegos con la interfaz de filtrado.

Las pruebas deben terminar correctamente antes de combinar los cambios.

1. Continúa en la conversación actual o inicia otra con **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Ejemplo de selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que está seleccionado **Agent**.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que **Claude Sonnet 4.5** sigue seleccionado.
5. Envía este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, encuentra los archivos de la capa de datos, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas: explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar unos minutos. Mientras trabaja, es posible que aparezcan los controles **Keep** y **Undo** en el editor; espera a que termine antes de aceptarlos o rechazarlos.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.
8. Puede haber pausas y algunas pruebas pueden fallar mientras trabaja. Copilot alternará entre la generación de código y las pruebas hasta que termine y no detecte errores.

   ![Copilot ejecuta las pruebas](../../../_images/ex3-agent-mode-run-tests.png)

   ![Sesión completa de Copilot Agent Mode](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio y explora la nueva funcionalidad.
11. Cuando hayas comprobado el funcionamiento y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y próximos pasos

Has utilizado el modo agente de GitHub Copilot para añadir capacidades a Tailspin Toys. En este ejercicio has aprendido a:

- implementar funcionalidades en la interfaz y la capa de datos.
- explorar el proyecto e identificar archivos relacionados.
- revisar los cambios y las pruebas generados antes de combinarlos.

A continuación, [probarás la funcionalidad con el servidor Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio de exploración adicional: implementar paginación

A medida que crece la lista de juegos, puede que necesites paginación. Usa lo que has aprendido para pedir a Copilot que la implemente. Ten en cuenta lo siguiente:

- sigue las prácticas recomendadas y utiliza los archivos de instrucciones existentes.
- decide si el usuario podrá elegir el tamaño de página o si será fijo.
- proporciona a Copilot el contexto necesario para implementar el comportamiento que quieres.
- itera con Copilot, pidiendo cambios y aportando contexto; es normal hacerlo al trabajar con Copilot.

## Recursos

- [Modos ask, edit y agent de Copilot: cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
