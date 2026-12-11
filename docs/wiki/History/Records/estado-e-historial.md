---
type: record
tags: [coverage, github-actions, historial]
summary: Comportamiento publicado de la Action e historial de versiones, incidencias y propuestas.
---

# Estado e historial de coverage-check-action

Corte del estudio: 11 de diciembre de 2026. La base analizada es `origin/master` en [`0bc53bb`](https://github.com/devmasx/coverage-check-action/commit/0bc53bbf5cfe2ee3afad24643a62225ef8a71951). La última release visible es [v1.2.0](https://github.com/devmasx/coverage-check-action/releases/tag/v1.2.0), publicada el 4 de octubre de 2020. Desde esa etiqueta hasta el commit analizado solo cambia el README. [Comparación en GitHub](https://github.com/devmasx/coverage-check-action/compare/v1.2.0...0bc53bbf5cfe2ee3afad24643a62225ef8a71951).

## Contrato en master

| Área | Comportamiento observado | Evidencia |
| --- | --- | --- |
| Entrada y entorno | Acción Docker sobre Ruby 2.6.5 Alpine con Node instalado para leer LCOV. El README muestra `lcov` y `simplecov`. El umbral por defecto es 80. La acción recibe el token como entrada y carece de outputs declarados. | [Metadatos](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/action.yml#L7-L23), [Dockerfile](../../../../Dockerfile), [ejemplos del README](../../../../README.md#usage). |
| SimpleCov | Lee exclusivamente `result.covered_percent`. El README usa `coverage/.last_run.json`. Un JSON válido con otra estructura puede producir un porcentaje ausente. | [Lector](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/coverage_report.rb#L15-L19), [fixture](../../../../spec/fixtures/simplecov.json). |
| LCOV | El lector obtiene registros con el parser JavaScript y calcula el porcentaje sobre las entradas `DA` con al menos un hit. El cálculo redondea a dos decimales antes de comparar. Las métricas de ramas y funciones quedan fuera del resultado. | [Agregación](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/coverage_report.rb#L22-L39), [parser](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/bin/lcov-parse.js#L35-L78). |
| Identidad y publicación | El SHA viene de `GITHUB_SHA`. Primero se crea un check `Coverage` en progreso y luego se actualiza con porcentaje, tabla, conclusión y una lista vacía de anotaciones. El cliente apunta a `api.github.com`. | [Entrada](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/index.rb#L15-L29), [servicio](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/github_check_run_service.rb#L13-L55), [adaptador](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/report_adapter.rb#L13-L19), [cliente](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/github_client.rb#L23-L38). |
| Umbral y job | El check falla si el porcentaje es menor que el mínimo. El código convierte el umbral con `to_f` y, si la API responde correctamente, termina tras publicar sin devolver un código de error por cobertura insuficiente. Eso permite que el check personalizado quede rojo y el job verde. | [Comparación](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/report_adapter.rb#L6-L10), [fin de la ejecución](https://github.com/devmasx/coverage-check-action/blob/0bc53bbf5cfe2ee3afad24643a62225ef8a71951/lib/index.rb#L23-L29). |
| Pruebas existentes | Hay fixtures para ambos formatos y stubs HTTP. El spec del servicio admite cualquier método HTTP y comprueba el tipo de la respuesta, por lo que aporta poca evidencia sobre el payload o la identidad del check. El CI ejecuta RSpec y RuboCop en Ruby 2.6.x. | [Lectores](../../../../spec/coverage_report_spec.rb), [servicio](../../../../spec/github_check_run_service_spec.rb), [RSpec](../../../../.github/workflows/test.yml), [RuboCop](../../../../.github/workflows/rubocop.yml). |

Dos comprobaciones locales con Ruby 3.3.6 y Node 22.23.4 sobre los fixtures del repositorio devolvieron LCOV con 85,61 % y conclusión `failure` al exigir 90 %, y SimpleCov con 80,5 % y conclusión `success` al exigir 80,5 %. Estas comprobaciones ejercitan el lector y el adaptador. La publicación y el bloqueo de merge quedan pendientes de validación en GitHub con workflows consumidores.

## Historial público relevante

| Fecha | Evidencia | Qué aporta |
| --- | --- | --- |
| 2019-11 | [PR #1](https://github.com/devmasx/coverage-check-action/pull/1), [v1.0.0](https://github.com/devmasx/coverage-check-action/releases/tag/v1.0.0), [PR #2](https://github.com/devmasx/coverage-check-action/pull/2), [v1.1.0](https://github.com/devmasx/coverage-check-action/releases/tag/v1.1.0) | La versión inicial incorporó el check de cobertura. LCOV amplió el soporte inicial para SimpleCov. |
| 2020 | [PR #4](https://github.com/devmasx/coverage-check-action/pull/4), [v1.2.0](https://github.com/devmasx/coverage-check-action/releases/tag/v1.2.0), [issue #3](https://github.com/devmasx/coverage-check-action/issues/3) | El porcentaje pasó al título del resultado. En diciembre se documentó el token del workflow y el permiso para crear checks. |
| 2021-02 / 2021-03 | [Issue #5](https://github.com/devmasx/coverage-check-action/issues/5), [PR #6](https://github.com/devmasx/coverage-check-action/pull/6) | Se reportó un JSON de formatter con estructura distinta. El PR abierto aborda `.last_run.json` con `result.line` y conserva el campo antiguo. Son dos variantes que requieren fixtures distintos. |
| 2021-04 | [Issue #7](https://github.com/devmasx/coverage-check-action/issues/7), [PR #8](https://github.com/devmasx/coverage-check-action/pull/8) | Un usuario reportó que frontend y backend compartían `Coverage` y no podía exigir ambos. Sigue abierta una propuesta de nombre configurable. |
| 2021-06 | [PR #9](https://github.com/devmasx/coverage-check-action/pull/9) | Propone consumir el resumen de texto de PHPUnit. Sigue abierto. |
| 2021-11 / 2022-04 | [Issue #11](https://github.com/devmasx/coverage-check-action/issues/11), [comentario de cierre](https://github.com/devmasx/coverage-check-action/issues/11#issuecomment-1110012040) | Se pidió validar `pull_request`. El autor comunicó que usó otra solución. El cierre deja pendiente verificar el comportamiento de esta Action con un workflow consumidor. |
| 2021-07 / 2022-10 | [PR #10](https://github.com/devmasx/coverage-check-action/pull/10), [PR #12](https://github.com/devmasx/coverage-check-action/pull/12), [Gemfile](../../../../Gemfile), [lockfile](../../../../Gemfile.lock) | La primera actualización de Addressable se cerró sin merge y la posterior sigue abierta. Addressable figura como dependencia transitiva de WebMock para pruebas. El Dockerfile ejecuta el código sin instalar el bundle. |

Consulta las propuestas y sus pruebas de aceptación en [control de merge](../../Opportunities/control-de-merge.md) y [formatos y mantenimiento](../../Opportunities/formatos-y-mantenimiento.md).
