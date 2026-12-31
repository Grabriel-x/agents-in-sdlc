---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente de Copilot en la nube que realice tres tareas distintas para mejorar la experiencia de usuario y añadir funcionalidades. Aunque está diseñado para trabajar de forma autónoma y asíncrona, es importante poder supervisar las tareas.

Hay varias herramientas para gestionar las tareas asignadas al agente, incluida la [página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas de los agentes con pull requests abiertos (PR), explorar las operaciones realizadas y orientar una sesión en curso.

En esta lección vas a:

- explorar la página de agentes para supervisar las tareas del agente en la nube;
- orientar una sesión en curso para pedirle que añada otra función.

## Escenario

Después de asignar al agente el modo de alto contraste, el equipo decidió que también sería un buen momento para añadir un modo claro. Como ya se está actualizando el estilo del sitio y añadiendo controles, lo lógico es incorporar también esta función. Orientarás el trabajo del agente para que añada el modo claro junto con el alto contraste.

## Revisa las tareas del agente de Copilot en la nube

Vamos a comprobar el estado actual de todas las tareas asignadas al agente.

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas del panel principal y del panel izquierdo. Deberías ver las tareas que has asignado a Copilot, entre ellas:
    - actualizar la documentación del código;
    - generar API para modificar juegos;
    - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en curso y revisa las operaciones realizadas por Copilot. Pueden incluir:
    - obtener el código del repositorio;
    - preparar el entorno de Copilot;
    - configurar servidores MCP;
    - realizar varios pasos para completar la tarea.

> [!NOTE]
> Los pasos concretos variarán según el estado del trabajo de Copilot y el enfoque que haya seguido.

4. Fíjate también en el panel del pull request de la derecha, que te permite consultar el PR y los archivos modificados.

## Orienta al agente en la nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión que hace referencia al modo de alto contraste. El título exacto depende del nombre que haya elegido Copilot y del estado actual de la tarea.

    ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos hasta que indique que ha terminado la configuración y ha empezado a trabajar. Aparecerán mensajes parecidos a los siguientes.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade este prompt:

    ```plaintext
    Mientras trabajamos en el modo de alto contraste, vamos a añadir también un modo claro. Debe haber un control para este modo que permita a los usuarios elegir el modo de visualización que prefieren.
    ```

    ![Captura de la tarea del agente en la nube en la página de agentes, con el cuadro de diálogo para orientar una sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo confirma y lo incorpora a su flujo de trabajo.

## Deja que Copilot trabaje

Copilot empezará a trabajar en la tarea actualizada. Incorporará la nueva solicitud al flujo después de terminar el paso que estaba realizando cuando enviaste el mensaje.

Como antes, el proceso tardará varios minutos. Mientras tanto, puedes hacer una pausa y repasar lo que has aprendido hasta ahora.

## Resumen y siguientes pasos

En esta lección has explorado la página de agentes de Copilot, el centro de control para supervisar y orientar las tareas del agente de Copilot en la nube. Puedes hacer seguimiento de las tareas activas y completadas, revisar el trabajo y redirigir una tarea en curso para ajustar su alcance o dar instrucciones adicionales.

Has explorado estos conceptos:

- usar mission control y la página de agentes para supervisar tareas del agente en la nube;
- redirigir una sesión en curso para solicitar una funcionalidad adicional.

Mientras Copilot termina el trabajo de accesibilidad, puedes [iterar sobre los pull requests que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
