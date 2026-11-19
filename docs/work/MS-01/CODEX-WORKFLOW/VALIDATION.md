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

VAL-02 a VAL-06 quedan pendientes. Los ensayos de Codex describirán su comportamiento observado. Las comprobaciones mecánicas sólo cubrirán las propiedades que evalúen al ejecutarse. El piloto carece de un gate automático para checks omitidos o fallidos.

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
