---
type: taxonomy
tags: [wiki]
summary: Tipos de notas y prioridades para documentar coverage-check-action.
---

# Clasificación de la wiki

| Tipo | Destino | Contenido |
| --- | --- | --- |
| `index` | `index.md` | Punto de entrada y enlaces a notas canónicas. |
| `taxonomy` | `labels.md` | Reglas de clasificación. |
| `record` | `History/Records/` | Evidencia fechada del código, versiones e historial público. |
| `opportunity` | `Opportunities/` | Necesidad, propuesta, prioridad y criterios verificables. |

Usa `status: proposed` para oportunidades pendientes de decisión. Cita el commit o la fuente primaria de cada hallazgo y enlaza la nota canónica antes de agregar otra sobre el mismo tema.

- **P0**. Corrección o seguridad del resultado que condiciona su uso como requisito de merge.
- **P1**. Interoperabilidad, mantenimiento o adopción tras asegurar el resultado.
- **P2**. Ampliaciones que requieren demanda y un contrato propio.
