---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario y añadir funcionalidad. Le has pedido que documente el código, cree una función de juegos relacionados para que el equipo de diseño pueda iterar e implemente mejoras de accesibilidad, como los modos de alto contraste y claro. Vamos a revisar los cambios y, si hace falta, dar indicaciones a Copilot para que los mejore.

### Escenario

Como hemos mencionado en varias ocasiones, los fundamentos del diseño de software y DevOps no cambian al usar IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual de DevOps. Revisaremos las propuestas de GitHub Copilot para crear la documentación, la función de juegos relacionados y las mejoras de accesibilidad antes de habilitar la revisión para el resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

Como el agente de Copilot en la nube trabaja de forma asíncrona y sin supervisión, se han establecido varias restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y de escritura **únicamente** en la rama que utilizará para el código.
- El agente en la nube se ejecuta en GitHub Actions, donde crea un entorno independiente y efímero para trabajar.
- Un usuario debe aprobar cualquier flujo de trabajo de GitHub Actions antes de que se ejecute.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empezaremos por el primer pull request (PR) que ha generado el agente de Copilot en la nube: añadir documentación al código. Usarás la interfaz de PR habitual de GitHub.com.

> [!NOTE]
> Al explorar el PR, puede que veas un aviso que indica que Copilot está bloqueado por un firewall. Es lo esperado: Copilot tiene acceso limitado de forma predeterminada a recursos externos, incluidas las llamadas a servidores MCP externos. Si quieres, puedes [personalizar o deshabilitar el firewall del agente de Copilot en la nube][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de pull requests.
3. Abre el PR cuyo título sea parecido a **Add missing documentation**.

> [!NOTE]
> Si Copilot todavía está trabajando, el pull request incluirá la etiqueta **[WIP]**. Espera a que termine. Puede tardar unos minutos; puedes hacer una pausa o repasar lo que has aprendido.

4. Cuando el pull request esté listo, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, incluidos los comentarios TSDoc y otros elementos de documentación que se han añadido. Los cambios concretos pueden variar.

    Al revisar los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados en los archivos. Se derivan de los archivos de instrucciones personalizadas que revisaste al principio del Ejercicio 2.

6. Cuando termines la revisión y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Verás que los flujos de trabajo aparecen en cola en la sección de comprobaciones del pull request. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro se superarán. Puede tardar unos minutos.

## Pide cambios a GitHub Copilot

La colaboración con Copilot en un pull request no tiene por qué ser unidireccional. Puedes etiquetar a Copilot en comentarios del PR, igual que a otros miembros del equipo, o añadir comentarios en línea al código. Copilot los verá e iniciará otra sesión para atenderlos. Como los resultados no son deterministas, no podemos especificar un texto concreto. Algunas ideas:

- pedir que añada encabezados de comentario al principio de cada archivo de código con una breve descripción;
- pedir que añada comentarios TSDoc a los archivos TypeScript y Astro;
- pedir que cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que pida un cambio en la documentación generada y etiqueta a **@copilot** como harías con cualquier otra persona. Usa una de las ideas anteriores o sugiere otro cambio de documentación.
2. Selecciona **View Session** para observar el trabajo de Copilot. Verás que inicia una sesión nueva para aplicar los cambios.
3. Puedes seleccionar **Back to pull request** para volver al pull request.

    ![Volver al pull request](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, verás un commit nuevo en el pull request.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés conforme. Cuando el PR esté listo, puedes marcarlo como listo para revisión y fusionarlo en la rama principal.

![Marcar el PR como listo para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la función de juegos relacionados

Volvamos al PR que Copilot creó para resolver la incidencia de mostrar juegos relacionados en la página de detalles.

1. Vuelve al repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona el PR cuyo título sea parecido a **Show related games on the game details page**.
4. Selecciona **Files changed** para revisar el código generado.
5. Cuando hayas revisado los cambios y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Verás los flujos de trabajo en cola en la sección de comprobaciones del pull request. Si todo va bien, se superarán las comprobaciones del proyecto para la aplicación Astro. Puede tardar unos minutos.
9. **Opcional:** puedes cambiar a esta rama en tu Codespace y probar manualmente la función de juegos relacionados. Ve a tu Codespace, abre el terminal y ejecuta estos comandos (sustituye `<branch-name>` por el nombre de la rama creada por Copilot, por ejemplo, **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la función de juegos relacionados. Como antes, puedes pedir al agente que realice cambios de forma iterativa; por ejemplo, cambiar el número de juegos relacionados o añadir encabezados de comentarios y documentación TSDoc (recuerda que esta incidencia se asignó **antes** de actualizar las instrucciones personalizadas). Añade un comentario en la pestaña **Conversation** para que Copilot inicie una nueva sesión.

## Revisa las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas por el agente personalizado. Este PR debe incluir tanto el modo de alto contraste que asignaste en el Ejercicio 3 como el modo claro solicitado desde mission control en el Ejercicio 4.

1. Vuelve al repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona el PR cuyo título sea parecido a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot aún está trabajando, el pull request incluirá la etiqueta **[WIP]**. Espera a que termine, lo que puede tardar unos minutos.

4. Selecciona **Files changed** para revisar el código generado.
5. Revisa la implementación y presta atención a:
   - los controles de interfaz para cambiar de modo;
   - el almacenamiento local que conserva las preferencias;
   - los cambios de CSS o estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación con teclado, etc.);
   - el código JavaScript/TypeScript que gestiona el cambio de modo.

6. Cuando hayas revisado los cambios y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Verás que los flujos de trabajo aparecen en cola en la sección de comprobaciones del pull request. Si todo va bien, se superarán las comprobaciones del proyecto para la aplicación Astro. Puede tardar unos minutos.
10. **Opcional:** cambia a esta rama en Codespace para probar manualmente las funciones de accesibilidad. Ve al Codespace, abre el terminal y ejecuta estos comandos (sustituye `<branch-name>` por el nombre de la rama creada por Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba los controles de alto contraste y modo claro en el navegador. Confirma que funcionan y conservan la configuración al volver a cargar la página.

El agente personalizado de accesibilidad ha ayudado a orientar a Copilot para que implemente estas funciones siguiendo buenas prácticas. Si encuentras algún problema de accesibilidad o ves posibles mejoras, puedes etiquetar a **@copilot** en un comentario para pedir cambios, igual que en los otros PR.

## Ejercicio opcional: sigue delegando

El agente en la nube es más útil cuando puedes asignarle tareas reales del backlog mientras te ocupas de otras cosas. Para practicar, registra algunas incidencias más en tu repositorio y asígnaselas a Copilot. Por ejemplo:

- crear un formulario para que los usuarios expresen su interés en un juego en la página de detalles;
- implementar la paginación en la lista de juegos;
- añadir validación de entradas y gestión de errores a los helpers de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizados del repositorio** para conocer su efecto en el trabajo del agente.
- **Has asignado incidencias al agente de Copilot en la nube** y observado cómo configura el entorno, planifica y trabaja de forma asíncrona.
- **Has creado y usado un agente personalizado** para añadir modos de alto contraste y claro.
- **Has usado la página de agentes de Copilot como centro de control** para supervisar y orientar la sesión de accesibilidad.
- **Has revisado e iterado sobre los pull requests del agente**, etiquetando a **@copilot** para pedir cambios y aprobando los flujos de trabajo.

## Revisión y próximos pasos

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los otros recorridos complementan lo que has practicado:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración con MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de control de calidad, Playwright MCP, Agent Merge y un puente opcional `/delegate` al agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asignar al agente en la nube una incidencia de refactorización o cobertura de pruebas;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente de Copilot en la nube][agent-firewall]

---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
