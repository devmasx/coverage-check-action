---
type: index
tags: [wiki, coverage, github-actions]
summary: Estudio de oportunidades de mejora para coverage-check-action.
---

# Wiki de coverage-check-action

Para convertir la cobertura en un requisito de merge fiable, la prioridad propuesta es aplicar el umbral al commit que realmente se probó. Un job con nombre estable puede fallar también en PR de forks y permite exigir coberturas independientes en un monorepo. La publicación del check personalizado puede mantenerse para los consumidores que la necesitan.

- [Estado e historial público](History/Records/estado-e-historial.md). Contrato en `master`, evidencia en el código, pruebas locales y registro de releases, issues y PR.
- [Control de cobertura antes del merge](Opportunities/control-de-merge.md). PR internos y de forks, promociones entre ramas de entorno, monorepos y merge queue.
- [Formatos y mantenimiento](Opportunities/formatos-y-mantenimiento.md). Validación de informes, compatibilidad LCOV y SimpleCov, runtime, CI y nuevos formatos.
- [Clasificación y prioridades](labels.md). Tipos de notas y criterios para asignar P0, P1 y P2.

El orden propuesto es validar el informe, consolidar la identidad del resultado y hacer exigible el umbral (P0). Después, ampliar la compatibilidad publicada y renovar el entorno de ejecución (P1). Los adaptadores nuevos y la cobertura de líneas cambiadas quedan sujetos a un caso de uso verificable (P2).
