---
title: "Ejercicio 2 - Añade funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y tareas como ejecutar pruebas. El flujo habitual consiste en localizar todos los archivos necesarios, hacer cambios, ejecutar pruebas, depurar, averiguar qué archivo falta y volver a actualizarlo. El proceso puede alargarse.

Para eso sirve el modo agente de Copilot.

El modo agente está diseñado para trabajar de forma más autónoma en el IDE. Se comporta de manera parecida a un desarrollador: empieza explorando la estructura del proyecto, realiza los cambios necesarios, ejecuta tareas como pruebas y corrige automáticamente los problemas que encuentra. Veamos cómo usarlo para añadir funcionalidades al sitio.

> [!NOTE]
> Aunque sus nombres se parecen, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente trabaja en el IDE y permite ciclos rápidos de comentarios e interacción. El agente en la nube trabaja de forma asíncrona, como un miembro del equipo, y se comunica contigo mediante incidencias y pull requests.

En este ejercicio aprenderás a:

- usar el modo agente de Copilot para explorar el proyecto e identificar archivos relacionados;
- usar el modo agente de GitHub Copilot para implementar funciones en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generados por Copilot antes de fusionarlos en el código.

## Escenario

El catálogo de juegos crece y quieres que los usuarios puedan filtrar por categoría y editorial. En el ejercicio anterior añadiste un helper de editoriales; ahora completarás con el modo agente de Copilot el trabajo pendiente en la capa de datos, la interfaz y las pruebas.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, explora el sitio web de Tailspin Toys para entender sus funciones actuales.

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite mostrar listas de juegos y sus páginas de detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local desde su frontmatter mediante Drizzle ORM. No hay una API backend independiente ni un framework de interfaz en el cliente. Los helpers de acceso a datos reutilizables están en `src/lib/`, y la interactividad se añade con un pequeño elemento Astro `<script>` que usa las API estándar del DOM.

### Inicia el sitio web

Para facilitar la ejecución, hay una tarea `npm run dev` que inicia el servidor de desarrollo de Astro. Puedes ejecutarla en tu GitHub Codespace:

1. Vuelve a tu codespace. Deberías estar en `main` después del ejercicio anterior.
2. Abre un terminal nuevo en Codespaces pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio web con este comando:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, verás un mensaje con la URL, parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo que pregunta si quieres abrir `http://localhost:4321` en el navegador, ciérralo seleccionando **x**.

5. Abre el sitio web manteniendo pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> En un codespace, al seleccionar el enlace local en el terminal se redirige automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Es un túnel privado al codespace, que ahora aloja el servidor web.

### Explora el sitio web

Cuando el sitio esté en marcha, podrás explorar sus funciones principales:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con más información, como el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo pueden variar; cada paso indicará cuál debes usar.

La primera versión del sitio funciona, pero queremos añadir funciones. Empecemos por revisar el backlog. Al crear el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias. Pide a GitHub Copilot que te muestre esas tareas.

1. Selecciona **Agent** en el menú desplegable de agentes de la vista Chat. El agente planifica e implementa cambios en varios archivos, ejecuta comandos del terminal e invoca herramientas.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores de este taller no muestran preferencia por un modelo concreto. Usamos Claude Sonnet 4.5 al preparar el taller y lo indicamos para que las sugerencias de código sean relativamente coherentes y la experiencia sea fluida. Sin embargo, los resultados de los LLM son probabilísticos, por lo que pueden variar. Es normal.

> [!NOTE]
> Debido a la naturaleza probabilística de los LLM, Copilot puede usar un comando MCP diferente, pero debería poder completar la tarea.

3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Muéstrame el backlog de incidencias de mi repositorio de GitHub y ayúdame a priorizarlas según cuáles serían más útiles para los usuarios.
   ```

4. Selecciona **Continue** para ejecutar el comando que enumera las incidencias.
5. Revisa la lista generada.

Copilot incluso habrá priorizado las incidencias según cuáles cree que serán más útiles para los usuarios.

## Revisa los archivos de instrucciones

Antes de iniciar el agente para que genere código, revisa el archivo de instrucciones que proporcionará contexto para su trabajo. Usarás el archivo de instrucciones de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funcionalidad al sitio.

1. En el codespace, ve a `.github/instructions/ui.instructions.md`.
2. Revisa las directrices generales para añadir funcionalidad. Incluyen:
   - una descripción de la arquitectura;
   - principios de diseño de componentes, capacidad de prueba y accesibilidad;
   - enlaces a archivos de instrucciones específicos para Astro, Tailwind CSS, Drizzle y otros elementos.

> [!TIP]
> Los archivos de instrucciones pueden hacer referencia a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones. Así puedes reutilizar contenido, dividir instrucciones extensas en archivos más manejables y proporcionar ejemplos a Copilot.

## Implementa el filtrado

Para completar el filtrado hay que hacer al menos tres cambios en la aplicación:

- añadir o perfeccionar la lógica de filtrado en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del filtrado;
- actualizar la página del listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y superarse antes de fusionar los cambios. El modo agente puede encargarse de esas tareas.

1. Puedes seguir con la conversación actual de Copilot o seleccionar **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** para añadir el archivo de instrucciones.

   ![Captura de la selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado en el menú de agentes de la vista Chat.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que **Claude Sonnet 4.5** sigue seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad según la incidencia relacionada del backlog:

   ```plaintext
   Actualiza el sitio para incluir el filtrado por editorial y categoría según los requisitos de la incidencia relacionada del backlog de GitHub. Ya hay un helper de editoriales del ejercicio anterior; consérvalo y mejóralo si es necesario mientras completas el trabajo pendiente en la capa de datos, la interfaz y las pruebas. Confirma que se superan todas las pruebas antes de terminar. El servidor ya está en ejecución, así que no hace falta iniciarlo.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los archivos de la funcionalidad: helpers de la capa de datos, interfaz y pruebas. Después, empezará a modificar archivos y ejecutar pruebas.

   ![Captura de Copilot explorando archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. El proceso puede tardar unos minutos según la complejidad de la tarea y del código. Mientras trabaja, puede que aparezcan los botones **Keep** y **Undo** en el editor. Cuando termine, tendrás una opción **Keep** o **Undo** para cada cambio; no hace falta seleccionarlos mientras el agente sigue trabajando.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del cuadro de diálogo de Copilot Chat que pide confirmar la ejecución de las pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Es posible que haya pausas y que algunas pruebas fallen durante el proceso. No pasa nada: Copilot alterna entre generar código y ejecutar las pruebas hasta completar la tarea sin errores.

   ![Captura de una sesión completa de Copilot Chat en modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio web en ejecución y explora la nueva funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y siguientes pasos

¡Enhorabuena! En este ejercicio has aprendido a usar el modo agente de GitHub Copilot para añadir funciones al sitio web de Tailspin Toys. Has aprendido a:

- usar el modo agente para implementar funciones en la interfaz y la capa de datos;
- usar el modo agente para explorar el proyecto, identificar archivos relacionados y coordinar cambios;
- revisar los cambios y las pruebas generados por el modo agente antes de fusionarlos.

Ahora vamos a [probar la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrir un pull request.

### Ejercicio de exploración adicional: implementa la paginación

Al crecer la lista de juegos, será necesario habilitar la paginación. Usa lo aprendido para pedir a Copilot que la implemente. Ten en cuenta lo siguiente:

- sigue las buenas prácticas existentes, incluidos los archivos de instrucciones;
- decide cómo se implementará la paginación: si el usuario podrá elegir el tamaño de página o si será fijo;
- al redactar el prompt, proporciona a Copilot las indicaciones necesarias para obtener el resultado que buscas;
- es posible que tengas que iterar, pedir cambios y proporcionar contexto. Es lo normal al trabajar con Copilot.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
