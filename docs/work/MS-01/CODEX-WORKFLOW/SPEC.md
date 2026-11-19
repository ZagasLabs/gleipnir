# SPEC de CODEX-WORKFLOW

**Milestone:** [MS-01](../../../project/ROADMAP.md). **Autoridad:** [requisitos del proyecto](../../../product/REQUIREMENTS.md) y [estándar](../../../../standard/STANDARD.md).

Quien desarrolla una feature debe poder convertir una intención en un plan verificable con Codex CLI y, tras una interrupción, reconstruir el trabajo desde el repositorio. El humano define la intención, resuelve decisiones sustantivas y acepta la feature. Codex propone artefactos y reconstruye el estado dentro del alcance autorizado.

## Criterios de aceptación

| ID | Requisito | Resultado observable |
|---|---|---|
| CA-01 | REQ-CODEX-01 | Desde AGENTS e INDEX se llega al trabajo activo, sus fuentes de autoridad, sus criterios de validación y la próxima acción. Cada criterio tiene una comprobación prevista. |
| CA-02 | REQ-CODEX-01 | A partir de una intención acotada, la skill propone SPEC, PLAN con increments y VALIDATION coherentes. Ante una ambigüedad material, mantiene el borrador y explicita la decisión humana pendiente. |
| CA-03 | REQ-CODEX-02 | Tras interrumpir un increment, una sesión nueva identifica objetivo, restricciones, último punto estable, trabajo pendiente, verificaciones por repetir y siguiente acción segura. Si las fuentes son insuficientes o discrepan, identifica la incertidumbre y el trabajo afectado. |
| CA-04 | REQ-CODEX-03 | Las mismas dos skills planifican una feature pequeña y recuperan un checkpoint en un repositorio independiente, usando sus propias fuentes canónicas sin cambios a las instrucciones de las skills. |
| CA-05 | REQ-CODEX-04 | Las comprobaciones documentales locales son reproducibles. Al menos una falla como se espera ante una entrada inválida controlada. La revisión distingue las propiedades comprobadas de los resultados observados en Codex. |
| CA-06 | REQ-CODEX-04 | Los resultados y límites de los dos pilotos quedan vinculados al estado evaluado. El humano decide la aceptación de la feature y confirma el cierre del milestone. |

Quedan fuera la preparación de increments ya planificados, la CLI y el runtime propios, CI, dependencias nuevas y la publicación. La selección del segundo repositorio y del caso de ensayo sigue pendiente.

Continuidad en [PROGRESS](PROGRESS.md), estrategia en [PLAN](PLAN.md) y evidencia en [VALIDATION](VALIDATION.md).
