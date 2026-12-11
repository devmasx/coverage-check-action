---
type: opportunity
status: proposed
tags: [coverage, pull-requests, ramas-protegidas, permisos]
summary: Usar el resultado de cobertura como requisito fiable del commit que se va a integrar.
---

# Control de cobertura antes del merge

La primera mejora propuesta es un modo de evaluación que pueda fallar el job cuando el informe incumple el mínimo. La publicación del check personalizado puede seguir disponible para quienes necesitan su presentación actual. Un job con nombre estable permite aplicar reglas de rama y evaluar PR de forks con permisos de lectura. El [estado de master y el historial](../History/Records/estado-e-historial.md) explican el contrato que debe preservarse durante la migración.

## Casos de uso

| Caso | Qué se prueba | Resultado esperado |
| --- | --- | --- |
| PR interno hacia una rama protegida | Combinar el código propuesto con la base y generar un informe a partir de ese checkout. | El job de cobertura queda asociado al commit probado y GitHub bloquea el merge si queda por debajo del umbral. |
| Promoción por entornos | Ejecutar el mismo workflow reutilizable en PR hacia `staging` y `production`, con mínimos elegidos por rama de destino. | Cada promoción obtiene cobertura de su propio commit probado. Un resultado verde en `staging` no sustituye al requerido en `production`. |
| Monorepo con frontend y backend | Generar LCOV y SimpleCov en jobs con nombres estables y umbrales independientes. | Una suite aprobada y la otra suspendida aparecen por separado y la rama exige ambas. |
| PR desde un fork | Probar en `pull_request` con los permisos de lectura de la política habitual de forks. | El job puede aplicar la regla de cobertura sin depender de un token capaz de crear check runs. |
| Merge queue y push | Evaluar el SHA del grupo en `merge_group` y el del push en las ramas configuradas. | La cola recibe el resultado requerido para su grupo y el push comprueba el commit que disparó el workflow. |

Fuentes de los escenarios en GitHub. [Eventos y significado del SHA](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [protección de ramas](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [colisión de frontend y backend](https://github.com/devmasx/coverage-check-action/issues/7).

## P0 · Separar evaluación y publicación

- Añadir un modo explícito de evaluación sin token. Emitir el porcentaje, el umbral y la conclusión como outputs y en el resumen del job. Usar código de salida distinto de cero al incumplir el mínimo o al recibir una entrada inválida. Mantener el comportamiento de quienes ya consumen `Coverage` durante una transición documentada. [Entrada y ejecución actuales](../../../lib/index.rb), [outputs de Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax#outputs-for-docker-container-and-javascript-actions).
- En modo de publicación, completar el cálculo y el resumen antes de crear un check terminal en una sola petición. Si falla la API, mostrar un fallo de publicación distinto de un incumplimiento del umbral. Reservar `checks: write` para el job que publica. Ejecutar el código de forks mediante `pull_request` con permisos de lectura y evitar el checkout y la ejecución del código del PR en un contexto privilegiado. [Servicio actual](../../../lib/github_check_run_service.rb), [Checks API](https://docs.github.com/en/rest/checks/runs#create-a-check-run), [permisos del workflow](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions), [uso seguro de pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target).

**Aceptación.** En un repositorio de prueba, con el job requerido y sin `continue-on-error`, un PR con 79,99 % frente a 80 % bloquea el merge y otro con 80 % puede pasar esa regla. Un PR de fork obtiene el mismo veredicto con token de lectura y sin llamadas al endpoint de creación. Un error de API al publicar aparece con diagnóstico distinto, sin exponer el token. Con entradas inválidas o una actualización interrumpida, el nuevo flujo no deja un check propio indefinidamente en progreso. Un workflow legado con las entradas originales conserva el check `Coverage` y el comportamiento acordado durante la transición.

## P0 · Asociar el resultado al código probado

- Documentar el contrato por evento. En `pull_request` con checkout predeterminado se evalúa el commit de merge del PR. Si el consumidor prueba el head por decisión explícita, el SHA de publicación debe corresponder al head probado. En `merge_group` y `push` se usa el SHA del evento. Si se permite un override de SHA, debe ser explícito y corresponder al mismo checkout que generó el informe. [Uso actual de GITHUB_SHA](../../../lib/index.rb), [eventos de GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [solicitud de soporte para PR](https://github.com/devmasx/coverage-check-action/issues/11).
- Dar al check personalizado un nombre configurable y estable, con `Coverage` como valor heredado. Para matrices, mostrar resultados por componente o usar un job final de nombre estable si toda la matriz debe pasar. Evitar que filtros de rutas omitan el workflow requerido. Si hay merge queue, ejecutar también en `merge_group`. [Nombre actual](../../../lib/github_check_run_service.rb), [PR de nombre configurable](https://github.com/devmasx/coverage-check-action/pull/8), [protección de ramas](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

**Aceptación.** Verificar mediante la API y las reglas de rama que la conclusión corresponde al SHA probado en `push`, actualización de PR y `merge_group`. En el escenario con checkout del head, verificar el SHA publicado y documentar cómo se comporta la protección cuando GitHub también tiene un resultado del commit de merge. Ejecutar frontend y backend en paralelo sobre el mismo SHA y repetir una suite. Ambos nombres permanecen diferenciados y un fallo bloquea la regla correspondiente. Con un cambio que no afecte a un componente, el job requerido termina con una conclusión explícita. Una actualización de la base y una nueva promoción vuelven a evaluar el código que se integrará.

## Validación pendiente

Comprobar el flujo en un repositorio de prueba con dos ramas protegidas, un fork y, donde esté disponible, merge queue. Registrar por evento el SHA del checkout y el SHA del resultado publicado, el permiso efectivo del token y la decisión de GitHub sobre el merge. Confirmar con mantenedores si los consumidores actuales requieren el check personalizado antes de fijar la transición.
