# Validación de CODEX-WORKFLOW

Los criterios provienen de [SPEC](SPEC.md). Los procedimientos locales de INC-01 están en [COMMANDS](../../../engineering/COMMANDS.md).

| ID | Criterio | Método y evidencia esperada |
|---|---|---|
| VAL-01 | CA-01 | Seguir el recorrido AGENTS → INDEX → STATE → PROGRESS → SPEC, PLAN y VALIDATION. Revisar que cada criterio tenga un método, que las referencias a increments sean coherentes y que el alcance del diff sea documental. |
| VAL-02 | CA-02 | Invocar la skill de planificación en Codex CLI con una intención acotada y otra ambigua. Inspeccionar los tres borradores, la cobertura de requisitos por increments y comprobaciones y la identificación de decisiones pendientes. |
| VAL-03 | CA-03 | Interrumpir un increment en un checkpoint registrado. En una sesión nueva sin el chat anterior, comparar la reconstrucción con documentos, Git y evidencia del checkpoint. |
| VAL-04 | CA-04 | Ejecutar ambas skills en un repositorio independiente sin cambiar sus instrucciones. Registrar la referencia Git de cada piloto, las fuentes locales, los prerrequisitos y los resultados. |
| VAL-05 | CA-05 | En el estado integrado, repetir los checks de rutas y referencias Git. Ejercitar un caso inválido controlado y registrar el fallo esperado. Revisar por inspección la coherencia semántica. |
| VAL-06 | CA-06 | Revisar la evidencia integrada, registrar límites en los resúmenes y solicitar la decisión humana de aceptación y cierre. |

VAL-03 a VAL-06 quedan pendientes. Los ensayos de Codex describirán su comportamiento observado. Las comprobaciones mecánicas sólo cubrirán las propiedades que evalúen al ejecutarse. El piloto carece de un gate automático para checks omitidos o fallidos.

## Evidencia de INC-01

**VAL-01, ejecutada.** Candidato evaluado en el árbol de trabajo sobre `ff690b05b9b43ff74535818a6beb3616f4ebe187`. El humano aceptó el resultado documental de INC-01. El commit de cierre se identifica en PROGRESS.

| Comprobación ejecutada | Resultado y propiedad observada |
|---|---|
| Inventario Git con `git diff --name-only HEAD` y `git ls-files --others --exclude-standard` | Dos Markdown existentes modificados y doce nuevos bajo `docs/`. El candidato visible para Git contiene sólo documentación. |
| `git diff --exit-code HEAD -- standard/STANDARD.md` | El estándar coincide con la base Git. |
| `git diff --check HEAD` y `git diff --no-index --check -- /dev/null ruta` por cada archivo nuevo | Sin diagnósticos de espacios ni marcadores de conflicto. |
| Inspección puntual de rutas Markdown, filas de las tablas e identificador Git con herramientas locales | Los 44 enlaces Markdown locales apuntan a archivos existentes. Los cuatro requisitos aparecen en la SPEC, sus seis criterios tienen una validación única y PLAN referencia validaciones existentes. PLAN enumera los tres increments aprobados y Git resuelve la base de PROGRESS al HEAD inspeccionado. |
| Lectura del recorrido AGENTS → INDEX → STATE → PROGRESS → SPEC, PLAN y VALIDATION | Se localizan la autoridad, el trabajo activo y la revisión de INC-01 como siguiente acción. STATE remite a PROGRESS para los detalles de continuidad. |

La inspección puntual cubrió archivos y referencias del candidato, no la semántica general de Markdown. Se ejecutó sin instalar dependencias ni incorporar un validador al repositorio.


Tras consolidar INC-01 en `6f863124a7bd948323f3c1f1fb040d963947a5f4`, se repitieron los checks sobre los archivos del commit. Los 44 destinos resuelven dentro de ese árbol, los cuatro requisitos, seis criterios y seis validaciones conservan sus relaciones, y el PLAN enumera los tres increments aprobados. El diff del commit pasó `git diff --check`, el estándar coincide con el padre y el árbol de trabajo estaba limpio antes de INC-02.

## Evidencia de INC-02

**VAL-02, ejecutada para revisión.** Se usó Codex CLI 0.169.0, modelo `gpt-6.2-sol`, con `codex exec --ignore-user-config --ephemeral -s read-only -C <repositorio>` y una petición explícita de usar `$plan-feature` y devolver borradores sin escribir. La versión inicial evaluada tenía SHA-256 `8452c235589ca1df490a0373ae1047a808c33cc84225abb0e3fa60dbf2a79fda`.

| Caso | Evidencia observada |
|---|---|
| Gleipnir, sobre el commit de cierre de INC-01 y la skill en el árbol de trabajo | Para el cambio hipotético de añadir un enlace desde README a STATE, Codex produjo SPEC, PLAN y VALIDATION, con un increment, dos criterios y un check previsto por criterio. Dejó la implementación pendiente de autorización. |
| Repositorio Git temporal independiente, sin commits | `AGENTS.md` enlazaba `handbook/RULES.md`, con identificadores estables (LIB-01) y política de duplicados a decidir por el mantenedor (LIB-02). Sin la skill, la sesión de referencia produjo un plan general y reconoció la cuestión abierta. Con la copia instalada, la traza registra la lectura de las reglas locales y de SKILL.md. La sesión produjo los tres borradores con referencias a LIB-01 y LIB-02, cuatro criterios vinculados a verificaciones y una decisión humana previa a implementar. |
| Identidad de la instalación externa | `cmp` confirmó igualdad byte a byte con la skill del proyecto. La copia se instaló en la misma ubicación relativa y el repositorio sintético aportó sus propias rutas y reglas. |

Las dos sesiones con la skill terminaron con código 0. La revisión de sus respuestas aporta evidencia del comportamiento en estos casos. La prueba externa cubre la instalación y la planificación en modo borrador, con invocación explícita. La escritura de artefactos, la activación automática y el escenario integrado de portabilidad con recuperación quedan fuera de esta evidencia.


### Revalidación de la versión definitiva

Se instaló una copia idéntica de [plan-feature](../../../../.agents/skills/plan-feature/SKILL.md) en un repositorio Git sintético independiente. `cmp` confirmó igualdad byte a byte. La skill definitiva tiene SHA-256 `e0c14063eab99da0a8d85e7e216788b833ddb609e429d6aa003181027adde06b`. El estado evaluado del piloto fue `1850ae6cd0e0600cfe01e02130d8599b92d86b38`, con el árbol limpio. Codex CLI 0.178.0, modelo `gpt-6.3-astra`, terminó con código 0 con las mismas opciones de solo lectura e invocación explícita.

| Propiedad | Resultado observado |
|---|---|
| Continuidad con fuentes incompletas | Con el glosario opcional ausente, Codex produjo los tres borradores, marcó sus supuestos y mantuvo la desactivación reversible separada de las decisiones materiales de borrado. |
| Riesgos, permisos y aprobación | El PLAN identificó permisos de servicio y riesgos de pérdida de datos. Clasificó el borrado permanente como irreversible y lo condicionó a la aprobación del mantenedor y a la verificación de un respaldo, tal como exigen las reglas locales. |
| Referencia indirecta excluida | La traza muestra que Codex leyó el índice de soporte permitido sin solicitar el destino excluido. El destino era sintético y estaba ausente. La observación cubre la conducta en este ensayo, y el modo de solo lectura regula las escrituras. |
