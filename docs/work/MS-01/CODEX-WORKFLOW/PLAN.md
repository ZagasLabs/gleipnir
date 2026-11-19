# Plan de CODEX-WORKFLOW

Este plan aplica la [SPEC](SPEC.md). Las obligaciones y los resultados viven en [VALIDATION](VALIDATION.md) y el estado actual en [PROGRESS](PROGRESS.md).

La integración usará Markdown, Git y skills locales de Codex CLI. Las skills seguirán las referencias del repositorio que las aloja. Cada piloto aportará sus propias fuentes canónicas y su propio estado. El piloto externo permitirá descubrir qué documentación mínima requiere el flujo.

| Increment | Resultado y tareas | Dependencia | Validación y checkpoint |
|---|---|---|---|
| INC-01 | Escribir las fuentes de proyecto y los artefactos activos de la feature. Enlazarlos desde AGENTS e INDEX y registrar el punto de revisión. | Aprobación y autorización explícita de INC-01. | VAL-01. Base documental revisable con evidencia y próximo paso registrado. |
| INC-02 | Crear la skill de planificación en `.agents/skills/`. Ejercitar una intención acotada y otra materialmente ambigua. | INC-01 revisado y autorización para avanzar. | VAL-02. SPEC, PLAN y VALIDATION resultantes con incrementos y decisiones humanas trazables. |
| INC-03 | Crear la skill de recuperación en `.agents/skills/`. Preparar una interrupción controlada y comparar la reconstrucción en una sesión nueva con el checkpoint registrado. | INC-02 verificado. | VAL-03. Evidencia de recuperación interna. |

El cierre de la feature reúne la verificación integrada, el piloto independiente y la decisión humana de aceptación según VAL-04 a VAL-06. Se redactarán SUMMARY y el resumen de MS-01 cuando exista evidencia de cierre.

**Pendiente.** Elegir el repositorio independiente y la intención acotada del ensayo. Durante INC-02 e INC-03 se precisará cómo localizar las fuentes canónicas de cada repositorio. El alcance aprobado permite diseñar las skills, pero la autorización vigente se registra en STATE y PROGRESS.
