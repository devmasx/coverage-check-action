---
type: opportunity
status: proposed
tags: [coverage, lcov, simplecov, mantenimiento]
summary: Validar entradas y ampliar la compatibilidad con reportes y runners de forma verificable.
---

# Formatos y mantenimiento

Antes de ampliar formatos, conviene garantizar que cada informe válido produce un porcentaje reproducible y que los errores de configuración se distinguen de un mínimo incumplido. El [estado de master](../History/Records/estado-e-historial.md) recoge los formatos publicados y sus fixtures. La [propuesta de control de merge](control-de-merge.md) define dónde se usa el resultado.

## P0 · Validar rutas, informes y umbrales

La ruta de LCOV se interpola en una invocación por shell. El parser puede tratar una ruta inexistente como contenido y el cálculo de cobertura divide por el número de entradas `DA`. SimpleCov permite que un campo ausente llegue a la comparación y el umbral usa una conversión permisiva. Una integración que exige cobertura necesita distinguir estos casos de una medición real. [Generación y lectura actuales](../../../lib/coverage_report.rb), [parser LCOV](../../../bin/lcov-parse.js), [comparación](../../../lib/report_adapter.rb).

Leer el archivo directamente o pasar la ruta como un argumento literal a un proceso sin shell. Validar formato, legibilidad y al menos una línea medible. Exigir un mínimo numérico, finito y entre 0 y 100. Distinguir cobertura insuficiente, informe inválido y fallo de infraestructura. Definir qué hacer con un mismo archivo en varios registros LCOV y cuándo redondear. Se propone comparar el valor disponible antes de redondear para presentación y documentar el efecto en consumidores existentes, ya que hoy LCOV se redondea antes de comparar. [Formato de tracefile de LCOV](https://github.com/linux-test-project/lcov/blob/master/docs/man/geninfo.rst#tracefile-format).

**Aceptación.** Las rutas con espacios y caracteres de puntuación se leen literalmente. Un archivo ausente, vacío, ilegible o mal formado, un LCOV sin líneas, un JSON sin métrica de líneas y un mínimo fuera del rango o sin valor numérico devuelven un diagnóstico identificable. Las pruebas cubren 0 %, 100 %, igualdad, un valor que cruza el umbral al redondearse y registros repetidos del mismo archivo. Con 1 de 2 líneas de un archivo y 8 de 8 del otro, el porcentaje global es 90 %, según sus líneas medibles.

## P1 · Mantener compatibilidad con SimpleCov

El contrato histórico toma `result.covered_percent`. SimpleCov 0.22 escribe `.last_run.json` con las estadísticas por criterio, y el formatter JSON tiene su propio esquema. El [issue #5](https://github.com/devmasx/coverage-check-action/issues/5) muestra todavía otra estructura de formatter publicada por un usuario. Conviene tratar cada esquema por versión y usar exclusivamente la métrica de líneas. [Fixture antiguo](../../../spec/fixtures/simplecov.json), [escritura en SimpleCov 0.22](https://github.com/simplecov-ruby/simplecov/blob/v0.22.0/lib/simplecov.rb#L285-L292), [esquema de coverage.json de SimpleCov](https://github.com/simplecov-ruby/simplecov/blob/main/schemas/coverage-v1.0.schema.json), [PR #6](https://github.com/devmasx/coverage-check-action/pull/6).

**Aceptación.** Conservar el 80,5 % del fixture histórico y generar fixtures reales para las versiones anunciadas de `.last_run.json` y `coverage.json`. En el JSON con líneas y ramas, exigir el porcentaje de líneas aunque ramas tenga otro valor. Publicar una matriz de versión y archivo, con un mensaje accionable para esquemas sin soporte. Si se amplía al JSON de formatter histórico del issue #5, respaldarlo con su propio fixture. Para suites distribuidas, probar un informe consolidado del productor antes de aplicar el mínimo.

## P1 · Renovar la ejecución y CI

Ruby 2.6 está fuera de mantenimiento. El contenedor también instala Node para analizar LCOV, mientras el CI instala el bundle de pruebas y usa referencias antiguas. Modernizar primero el runtime y CI preservando el contrato Docker. Medir el tiempo de arranque y el tamaño de imagen antes de decidir si compensa reducir el runtime a uno. La modalidad Docker requiere un runner Linux. Para GitHub Enterprise Server, evaluar derivar la URL de `GITHUB_API_URL` y probar la compatibilidad de la Checks API antes de anunciarla. [Dockerfile](../../../Dockerfile), [CI](../../../.github/workflows/test.yml), [ciclo de vida de Ruby](https://www.ruby-lang.org/en/downloads/branches/), [requisitos de las acciones Docker](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-docker-container-action), [variables del runner](https://docs.github.com/en/actions/reference/workflows-and-actions/variables).

**Aceptación.** CI construye el mismo contenedor declarado en `action.yml` y ejecuta el entrypoint con un informe de cada tipo. Las pruebas HTTP verifican métodos, payload, nombre, SHA y conclusión. Añadir casos de error de permisos y de API. Usar una versión de Ruby mantenida y dependencias de CI fijadas a referencias inmutables. Si se declara compatibilidad con Enterprise Server, comprobar host y prefijo de API con un workflow consumidor en una versión declarada.

## P2 · Nuevos reportes y detalle del resultado

El [PR #9](https://github.com/devmasx/coverage-check-action/pull/9) propone leer el resumen de texto de PHPUnit. Si se confirma la demanda, evaluar primero un formato estructurado que PHPUnit ya produzca, como Clover o Cobertura. Eso permitiría comprobar la métrica con fixtures sin depender de la presentación del resumen. Si se piden anotaciones o cobertura de líneas cambiadas, ofrecerlas como funciones explícitas con un contrato propio. El resumen actual cubre el total de líneas y las anotaciones se envían vacías. [Opciones de cobertura de PHPUnit](https://docs.phpunit.de/en/12.5/cli-options.html), [adaptador actual](../../../lib/report_adapter.rb), [límites de la Checks API](https://docs.github.com/en/rest/checks/runs#create-a-check-run).

**Aceptación.** Demostrar que el formato elegido produce el mismo denominador y porcentaje que PHPUnit para un proyecto de prueba. Si se añaden anotaciones, comprobar que las rutas corresponden al checkout y respetan el máximo de 50 anotaciones por petición. Para cobertura de cambios, definir el comportamiento cuando el diff carece de líneas medibles y verificarlo sin alterar el porcentaje global.
