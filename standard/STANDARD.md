---
title: "Estándar de desarrollo de software asistido por IA — consolidación de decisiones"
version: "0.1.0-draft"
status: "borrador de consolidación para auditoría humana"
date: "2026-10-26"
scope: "comportamiento y obligaciones del estándar, no su implementación"
---

# Estándar de desarrollo de software AI-first, human-governed

**Consolidación de decisiones — v0.1 (borrador para revisión)**  
**Corte de decisiones:** 26 de octubre de 2026.  
**Objeto:** establecer *qué debe exigir y garantizar el estándar* para el desarrollo de software mediante agentes de IA, con dirección y autoridad humanas. **Este documento no decide todavía cómo implementar el harness, qué tecnología usar, qué framework seleccionar ni cómo distribuir sus servicios.** Esas decisiones pertenecen a una etapa posterior.

> **Regla de interpretación.** El texto distingue **RATIFICADO** (acuerdo explícito), **PROVISIONAL** (aceptado de momento, sujeto a evaluación) y **PENDIENTE** (no resuelto). Las disposiciones redactadas como MUST/SHOULD/MAY son la formulación normativa propuesta para expresar los acuerdos, no evidencia de que exista una implementación. Si una interpretación de este borrador contradice un acuerdo explícito, se corrige el borrador: no se da por autorizado ningún cambio por el mero hecho de aparecer aquí.

**Correspondencia con los bloques de la conversación:** principios y ciclo de vida (fundamentos); documentación y artefactos (**D1–D3**, secciones 4–5); memoria y contexto (**D4**, sección 6); orquestación y ejecución (**D5**, secciones 7–8); riesgos, permisos y secretos (**D6**, sección 9); ingeniería, Git, calidad y entregas (**D7**, secciones 10–14); consolidación normativa (**D8**, secciones 15–17). Estos nombres preservan la trazabilidad de nuestras conversaciones, no representan módulos técnicos implementados.

## Índice

1. [Propósito, alcance y principios](#1-propósito-alcance-y-principios)
2. [Modelo de trabajo y ciclo de vida](#2-modelo-de-trabajo-y-ciclo-de-vida)
3. [Jerarquía de autoridad y reconciliación](#3-jerarquía-de-autoridad-y-reconciliación)
4. [Arquitectura documental y conocimiento durable](#4-arquitectura-documental-y-conocimiento-durable)
5. [Artefactos de trabajo y definición de completitud](#5-artefactos-de-trabajo-y-definición-de-completitud)
6. [Memoria, contexto, handoffs y recuperación](#6-memoria-contexto-handoffs-y-recuperación)
7. [Roles, orquestación y corrección](#7-roles-orquestación-y-corrección)
8. [Herramientas, entornos, recursos y control de ejecución](#8-herramientas-entornos-recursos-y-control-de-ejecución)
9. [Riesgos, autorizaciones y secretos](#9-riesgos-autorizaciones-y-secretos)
10. [Git, historial e integración](#10-git-historial-e-integración)
11. [Pruebas, calidad y CI](#11-pruebas-calidad-y-ci)
12. [Mantenibilidad humana y convenciones](#12-mantenibilidad-humana-y-convenciones)
13. [Dependencias, migraciones y compatibilidad](#13-dependencias-migraciones-y-compatibilidad)
14. [Aceptación y publicación](#14-aceptación-y-publicación)
15. [Configuración por proyecto y límites de flexibilidad](#15-configuración-por-proyecto-y-límites-de-flexibilidad)
16. [Conformidad y escenarios de aceptación del estándar](#16-conformidad-y-escenarios-de-aceptación-del-estándar)
17. [Registro de decisiones y asuntos pendientes](#17-registro-de-decisiones-y-asuntos-pendientes)

---

## 1. Propósito, alcance y principios

**Estado: RATIFICADO.**

### 1.1 Objetivo

El estándar debe permitir planificar, construir, verificar, revisar, integrar, mantener y entregar software mediante IA de manera **incremental, trazable, comprensible, recuperable y gobernada por decisiones humanas**. Ha de ser viable tanto para un desarrollador individual como para un equipo, y adaptarse a proyectos nuevos o existentes, pequeños o grandes.

La IA ejecuta la mayor parte del trabajo técnico que tenga autorizado; el humano conserva la autoridad sobre objetivos, prioridades, restricciones, decisiones sustantivas, riesgos y aceptación en la cadencia acordada. La autonomía debe reducir trabajo repetitivo y fricción, **no erosionar el control**.

### 1.2 Principios obligatorios

- **AI-first, human-governed:** delegación y automatización como herramientas principales; el humano establece las fronteras y puede intervenir, pausar, revocar o rechazar.
- **Agnóstico de proveedores y herramientas:** los contratos y garantías no dependen de un LLM, IDE, CI, orquestador, sistema operativo o proveedor cloud particular.
- **Spec-driven:** el trabajo se organiza desde intención y criterios explícitos, antes de codificar cambios significativos.
- **Verification-first, no TDD dogmático:** definir cómo se demostrará el cumplimiento antes de implementar; usar tests-first/TDD cuando tenga sentido, sin convertir un orden específico de escritura de tests en mandato universal.
- **Desarrollo incremental:** avances pequeños, cohesivos, comprobables y con puntos estables. La velocidad no justifica pasos imposibles de comprender o auditar.
- **Repo-as-memory:** el repositorio y sus artefactos durables son suficientes para comprender, mantener y reanudar el proyecto. Las conversaciones son contexto transitorio.
- **Trazabilidad universal:** cambios triviales, cambios grandes, trabajo humano y trabajo de agentes dejan evidencia proporcional.
- **Calidad basada en evidencias:** aprobar requiere resultados observables; una afirmación de un agente no constituye prueba por sí sola.
- **Permiso explícito y mínimo privilegio:** disponibilidad de una herramienta no equivale a permiso para emplearla. Los recursos prohibidos no pueden accederse, ni por vías indirectas.
- **Mantenibilidad humana:** el producto debe poder mantenerse sin asistencia de la IA después de leer código y documentación pertinentes.
- **Flexibilidad controlada:** las decisiones de arquitectura, modularidad, convenciones, frecuencia de revisión, presupuesto y compatibilidad se personalizan por proyecto dentro de un núcleo de garantías innegociables.

### 1.3 Lenguaje normativo

- **MUST / MUST NOT:** obligación/prohibición para una implementación conforme al estándar.
- **SHOULD / SHOULD NOT:** práctica recomendada; apartarse requiere una justificación documentable y cumplir los mínimos de riesgo.
- **MAY:** opción permitida dentro del alcance autorizado.
- Las excepciones documentadas **no pueden** anular prohibiciones absolutas, permisos efectivos ni garantías mínimas de un nivel de riesgo.

### 1.4 Ámbito y no objetivos

Incluye especificaciones, proceso de desarrollo, estados, documentación, agentes/roles, memoria y recuperación, verificación, control de cambios, riesgo, límites de acceso, CI, entrega y mantenibilidad. **No** incluye por ahora la elección de implementación del harness, lenguaje, distribución de procesos, backend de almacenamiento, producto inicial, APIs específicas de orquestación, proveedores de modelos ni arquitectura técnica del propio harness. Esa evaluación se efectuará por separado y deberá obedecer este estándar.

---

## 2. Modelo de trabajo y ciclo de vida

**Estado: RATIFICADO; algunos umbrales operativos siguen PENDIENTES.**

### 2.1 Jerarquía

```
Milestone → Feature → Increment → Task
```

- **Milestone:** fase útil del producto (por ejemplo, base, demo, MVP o evolución posterior), con objetivos y criterios de salida.
- **Feature:** capacidad funcional o técnica cohesiva; agrupa uno o más increments.
- **Increment:** unidad principal de implementación, revisión, verificación, trazabilidad y recuperación; busca el resultado más pequeño que siga siendo **coherente, verificable e integrable**. Puede coincidir con una feature.
- **Task:** paso operativo subordinado a un increment. No necesita producir un commit ni una decisión de aceptación individual.

**Reglas:**

1. El Planner SHOULD descomponer trabajo por resultados funcionales coherentes, no por cuotas artificiales de líneas, archivos, agentes o commits.
2. Si una parte puede verificarse e integrarse como resultado independiente, SHOULD evaluarse separarla como otro increment.
3. No dividir por dividir: cuando las partes sólo tienen sentido juntas, MAY conservarse un increment con varios commits o checkpoints técnicos.
4. Complejidad, número de contratos afectados, contexto para revisión y posibilidad de alcanzar un estado estable orientan la granularidad.
5. Los increments terminados deben dejar el proyecto integrado en estado verificado, sin anomalías bloqueantes conocidas; checkpoints intermedios pueden preservarse en una rama aislada sin atribuirles esa condición.

### 2.2 Estados normales de trabajo

```
DRAFT → SPECIFIED → PLANNED → READY → IMPLEMENTING
      → VALIDATING → REVIEWING → VERIFIED → ACCEPTED
```

- `DRAFT`: intención preliminar, preguntas abiertas admitidas.
- `SPECIFIED`: comportamiento, restricciones y aceptación suficientemente definidos; sin ambigüedad significativa para el scope.
- `PLANNED`: estrategia técnica, increments, dependencias y obligaciones de validación definidos.
- `READY`: precondiciones y autorizaciones pertinentes comprobadas.
- `IMPLEMENTING`: cambios en curso.
- `VALIDATING`: comprobación técnica y evidencia.
- `REVIEWING`: evaluación de conformidad, diseño, seguridad y mantenibilidad.
- `VERIFIED`: obligaciones técnicas y de proceso aplicables satisfechas con evidencia del estado pertinente; no significa «sin bugs posibles».
- `ACCEPTED`: aceptación humana según la cadencia configurada, no sinónimo de verificado ni de publicado.

### 2.3 Excepciones y procesos transversales

- `BLOCKED`: no puede continuar por una condición externa o precondición incumplida.
- `CHANGES_REQUESTED`: evaluación o humano exige correcciones.
- `SUPERSEDED`: reemplazado por una decisión/unidad de trabajo posterior.
- `ABANDONED`: descartado deliberadamente.
- `RECONCILIATION`: proceso excepcional cuando existe conflicto entre artefactos autoritativos o una corrección requiere propagar decisiones entre capas. Suspende el trabajo **afectado**, no necesariamente todo el proyecto.

`STRATEGY_REVIEW`, `ESCALATION_REVIEW`, `PASS_WITH_EXCEPTIONS`, `RECOVERED` y `PARTIALLY_RECOVERED` describen procedimientos o resultados de esos procedimientos: **no se añaden automáticamente como estados permanentes** a la máquina principal.

Las transiciones MUST respetar precondiciones y evidencias; no pueden declararse mediante una simple edición de `STATE.md`.

### 2.4 Aceptación humana

Cadencia configurable: `increment`, `feature` (**predeterminada**), `milestone`. La matriz de riesgo y las restricciones de publicación pueden exigir aprobaciones específicas sin importar esa cadencia. La aceptación de una unidad NO autoriza publicar en un destino no incluido en los permisos.

---

## 3. Jerarquía de autoridad y reconciliación

**Estado: RATIFICADO.**

### 3.1 Regla de precedencia

La autoridad expresa **intención**, mientras que Git, código, tests y resultados expresan la **realidad del estado implementado**. Ninguno debe utilizarse para fingir que el otro está correcto.

Jerarquía conceptual de intención:

1. Visión, objetivos y decisiones autorizadas del humano.
2. Requisitos, reglas de negocio y restricciones del producto.
3. Arquitectura vigente y ADRs aceptados.
4. `SPEC` de la feature.
5. `PLAN` vigente.
6. Increments y tasks.
7. Código, tests y documentación derivada como implementación/evidencia de las decisiones anteriores.

La relación entre arquitectura y SPEC puede requerir análisis bidireccional, pero ningún agente puede resolver silenciosamente una contradicción cambiando la fuente superior para acomodar una implementación.

**Máxima:** *Intent flows downward; evidence flows upward.*

### 3.2 Reconciliación

Si aparecen contradicciones sustantivas o un descubrimiento invalida una premisa autorizada:

1. Detectar y delimitar el alcance afectado.
2. Preservar trabajo y evidencia existentes.
3. Identificar fuentes de autoridad y el desacuerdo real.
4. Determinar si basta una corrección operativa local o requiere decisión humana.
5. Efectuar la **corrección ascendente** en la fuente autorizada (cuando proceda), seguida de **propagación descendente** a SPEC, PLAN, VALIDATION, increments, tests y documentación afectada.
6. Revalidar lo invalidado y reanudar desde un estado consistente.

El agente MAY adaptar detalles del PLAN sin reconciliación formal si no contradice autoridad ni cambia compromisos significativos. Contradicciones semánticas no se resuelven automáticamente por orden de edición, antigüedad ni conveniencia.

`PLAN.md` documenta **la estrategia actualmente válida**, no congela para siempre la primera idea. `SUMMARY.md`, las reconciliaciones y Git preservan la historia significativa.

---

## 4. Arquitectura documental y conocimiento durable

**Estado: RATIFICADO conceptualmente; nombres exactos y esquemas se precisarán en la formalización, sin decidir aún la implementación.**

### 4.1 Tres clases de información

1. **Documentación canónica y versionada:** visión, requisitos, reglas de negocio, arquitectura, decisiones, convenciones y operaciones.
2. **Artefactos versionados de trabajo:** SPEC, PLAN, VALIDATION, PROGRESS, SUMMARY y decisiones relevantes de una feature.
3. **Estado operativo regenerable:** logs extensos, contexto de ejecución, handoffs temporales, snapshots, scratch, revisiones detalladas en `.harness/` o ubicación equivalente con las mismas garantías.

Las referencias derivadas de código, API, schema o resultados automáticos deberían generarse en vez de mantenerse duplicadas a mano. La intención y la justificación humana no deben generarse a ciegas desde el código.

### 4.2 Estructura orientativa acordada para repositorios de proyectos

```text
README.md
AGENTS.md

docs/
  INDEX.md
  project/
    VISION.md
    ROADMAP.md
    STATE.md
  product/
    REQUIREMENTS.md
    DOMAIN.md
    BUSINESS_RULES.md
    GLOSSARY.md
  architecture/
    ARCHITECTURE.md
    COMPONENTS.md
    INTEGRATIONS.md
    adr/
  engineering/
    STACK.md
    CONVENTIONS.md
    TESTING.md
    TOOLING.md
    COMMANDS.md
    LOCAL_DEVELOPMENT.md
  data/
    DATABASE.md
    MIGRATIONS.md
    DATA_MODEL.md
  security/
    SECURITY.md
    THREAT_MODEL.md
    SECRETS.md
  operations/
    ENVIRONMENTS.md
    DEPLOYMENT.md
    OBSERVABILITY.md
    BACKUP_RECOVERY.md
    runbooks/
  work/
    <milestone>/<feature>/
      SPEC.md
      PLAN.md
      VALIDATION.md
      PROGRESS.md
      SUMMARY.md
      CONTEXT.md       # condicional
      RESEARCH.md      # condicional
      increments/      # sólo si complejidad lo justifica
      reconciliations/ # conflictos significativos

.harness/
  context/
  handoffs/
  sessions/
  logs/
  scratch/
  reviews/
```

Los directorios específicos se crean cuando tengan contenido legítimo. No debe haber carpetas vacías ni notas genéricas tipo `MISC.md` que se conviertan en depósitos inconexos.

### 4.3 Mínimo documental y progresividad

Para un proyecto no trivial, el núcleo documental inicial incluye `README.md`, `AGENTS.md`, `docs/INDEX.md`, `VISION.md`, `ROADMAP.md`, `STATE.md`, `REQUIREMENTS.md`, `STACK.md`, `TESTING.md` y `COMMANDS.md` (rutas según organización acordada). Documentos de base de datos, migración, privacidad, operaciones, observabilidad o seguridad se vuelven obligatorios cuando el proyecto realmente los requiere. Los cambios triviales pueden usar un camino documental reducido sin perder trazabilidad.

`AGENTS.md` MUST ser un **router corto** hacia fuentes canónicas, no un prompt monolítico que copie toda la documentación. `INDEX.md` organiza el acceso por ámbito. `STATE.md` indica dónde está el proyecto, no relata toda su historia.

### 4.4 Identificadores, estado y relaciones

IDs estables y con ámbito, p. ej. `MS-MVP`, `AUTH-RESET`, `REQ-AUTH-004`, `BR-BILLING-012`, `ADR-0017`, `AUTH-RESET/INC-02`, `AUTH-RESET/INC-02/T-03`, `AUTH-RESET/VAL-05`, `AUTH-RESET/D-03`. No requieren identificador global todos los archivos Markdown si su ubicación ya identifica el artefacto.

Metadatos mínimos (tipo, estado documental, feature/milestone y relaciones relevantes) sólo donde aporten. Separar el **estado del documento** (`draft`, `active`, `superseded`, `abandoned`), el **estado de un ADR** (`proposed`, `accepted`, `rejected`, `superseded`) y el **estado del trabajo** (registrado en su fuente de verdad). No duplicar una misma transición en varios lugares editables.

Preferir relaciones expresadas una vez y relaciones inversas derivables; no duplicar autores o timestamps ya presentes en Git. Documentos sustituidos deben preservar referencias y `superseded_by` cuando corresponda; no se archivan rompiendo rutas sin necesidad.

### 4.5 Higiene de documentación

MUST comprobarse coherencia de enlaces, IDs, estados, referencias a increments, obligaciones de validación y vigencia documental. SHOULD detectarse contenido duplicado, desactualizado o huérfano. La información duradera surgida de conversaciones, investigación o handoffs MUST promoverse a su fuente canónica; la historia conversacional no es un requisito para auditar el proyecto.

---
## 5. Artefactos de trabajo y definición de completitud

**Estado: RATIFICADO, con plantillas exactas PENDIENTES.**

### 5.1 `SPEC.md` — Qué y por qué

Para features no triviales MUST identificar propósito, contexto, alcance dentro/fuera, actores y flujos cuando aplique, vínculo con autoridades superiores, requisitos funcionales (MUST/MUST NOT), criterios de aceptación comprobables, errores/casos límite, contratos externos, restricciones no funcionales, supuestos y cuestiones abiertas pertinentes.

SHOULD utilizar formulaciones precisas del tipo `WHEN ... THEN ...` (estilo EARS) y escenarios `Given/When/Then` donde ayuden. No imponer una sintaxis única si otro formato es igualmente verificable. Las decisiones puramente internas de implementación pertenecen a PLAN, salvo que sean un contrato explícito. Una feature no pasa a `SPECIFIED` con ambigüedades materialmente relevantes sin resolver.

### 5.2 `PLAN.md` — Cómo

Contiene la estrategia técnica vigente, cambios previstos en componentes y contratos, dependencias, datos, migraciones, compatibilidad, seguridad, alternativas importantes, orden de implementación e increments/checkpoints/tasks, con sus obligaciones de validación. No debe repetir la SPEC ni convertirse en pseudocódigo exhaustivo.

Las decisiones locales viven aquí; las decisiones aplicables al proyecto se promueven a STACK, arquitectura o ADR. MUST actualizarse cuando la estrategia cambie materialmente. Los cambios son trazables mediante Git y reconciliaciones pertinentes.

### 5.3 `VALIDATION.md` — Demostración

Conecta cada criterio/requisito pertinente con una o más formas de evidencia: tests, controles estáticos, checks de integración, E2E, inspección visual o manual, seguridad, rendimiento o verificaciones operacionales según el caso. MUST mostrar cobertura, resultado verificable, contexto del resultado, findings, excepciones y verificaciones pendientes. Las obligaciones se diseñan **antes** de implementar en la medida en que sea posible.

No confundir test aprobado con garantía absoluta: tests incompletos, evidencia antigua o resultados no reproducibles no justifican afirmaciones de cobertura inexistente. Evidencias MUST corresponder al commit/artefacto y condiciones relevantes evaluados.

### 5.4 `PROGRESS.md` — Estado recuperable de la feature

Registro compacto de estado actual, increment en curso, último increment/commit estable conocido, próximo checkpoint, punto de reanudación, siguiente acción, increments y su evidencia, blockers, findings pendientes, reconciliaciones y trabajo diferido. Se actualiza en transiciones sustantivas, no después de cada microacción. El orquestador coordina escrituras serializadas o atómicas; los subagentes comunican propuestas mediante resultados estructurados.

Los campos mecánicos SHOULD derivarse de Git, PLAN y VALIDATION en vez de duplicarse como texto manual. No convertir PROGRESS en un diario, ni duplicar la autoría real del commit. Se permiten responsables de tareas cuando no equivalgan necesariamente a la autoría Git.

### 5.5 `SUMMARY.md` — Resultado duradero

Al cerrar una feature no trivial MUST resumir qué se logró, alcance efectivamente implementado, vínculo con commits/increments, decisiones y cambios de rumbo significativos, verificaciones relevantes, limitaciones aceptadas, deuda o trabajos diferidos con seguimiento real, consecuencias para documentación y operación, y notas breves para mantenimiento posterior.

No copiar diff, logs completos, toda la SPEC/PLAN o una narración cronológica de cada intento. El resultado final y el porqué deben quedar accesibles aun si desaparecen todos los chats. PLAN es estrategia actual; SUMMARY es memoria semántica de resultado y evolución; Git mantiene detalle histórico.

### 5.6 Documentación por increment y milestone

Un increment normal se describe dentro de PLAN: objetivo, alcance, criterios/ref de requisitos, dependencias, componentes, tasks, validación y checkpoint; su progreso/evidencia vive en las fuentes correspondientes. Documentación separada por increment sólo si su complejidad la justifica. Una feature puede tener un solo increment.

Milestone se describe en ROADMAP por propósito, features y criterios de salida; al cerrarse SHOULD producir `MILESTONE_SUMMARY.md` o equivalente durable con comprobaciones transversales y aceptación requerida. No imponer un `MILESTONE_PLAN` adicional de manera universal.

Findings localizados pueden vivir en PROGRESS. Conflictos semánticos relevantes tienen un registro `reconciliations/<id>.md` o equivalente con evidencia, decisión, propagación y revalidación. Investigación duradera MAY promoverse a `RESEARCH.md` si añade conocimiento necesario; no redactar archivos sólo por rellenar una plantilla.

### 5.7 Definición de completitud

Para `VERIFIED` MUST constar: criterios de aceptación aplicables satisfechos; validaciones obligatorias ejecutadas sobre estado pertinente; baseline de calidad correspondiente; revisión según complejidad/riesgo; ausencia de fallos inesperados o findings bloqueantes sin resolver; documentación consistente; referencia Git válida; y, cuando hubo trabajo paralelo, verificación de integración consolidada.

Una excepción de test controlada sólo puede permitir ese estado si cumple las condiciones de la sección 11.4. `ACCEPTED` añade aceptación humana según cadencia. `RELEASED` es **evento de entrega** y puede producirse más de una vez para una misma feature; no se introduce como nuevo estado principal.

---

## 6. Memoria, contexto, handoffs y recuperación

**Estado: RATIFICADO. Retenciones y esquemas concretos PENDIENTES.**

### 6.1 Prueba de pérdida de conversación

**Conversation-Loss Test:** el trabajo MUST poder continuar, auditarse y mantenerse aunque se eliminen todos los mensajes de chat. Nada esencial (requisito, razón de una decisión, diagnóstico decisivo, restricción o resultado) puede existir exclusivamente en conversación, memoria volátil o output de un agente. El repo es la memoria duradera, sin depender de un proveedor de IA.

### 6.2 Estado global y local

`docs/project/STATE.md` es una vista compacta consolidada del proyecto: milestone y features activas, increment(s) activos, progreso resumido, último punto estable confirmado, blockers, reconciliaciones, `resume-from` y siguiente acción, más referencias a PROGRESS, ROADMAP e INDEX. **SHOULD** ser breve (referencia orientativa: unas 100 líneas), no historial completo.

`PROGRESS.md` conserva estado y continuidad por feature. Para paralelismo, el estado **global consolidado** es responsabilidad del orquestador y cada worktree/agente puede mantener estado **local operativo independiente**. Ningún subagente sobrescribe arbitrariamente STATE. Una integración consolida el estado global después de comprobar correspondencia con la realidad.

`state validate`: inspección de sólo lectura de integridad. `state sync`: reparaciones mecánicas inequívocas, sin inventar hechos ni tomar decisiones semánticas de autoridad. Nombre del comando ilustrativo, no una decisión de CLI.

### 6.3 Context Packets

El orquestador prepara por defecto **todo o casi todo** el contexto operativo de una asignación. Packet = base común + contexto particular de rol/tarea. Debe incluir identidad del trabajo, rol, objetivo, scope, estado, punto estable, base Git, permisos/riesgo, restricciones, resultados esperados, extractos canónicos de SPEC/PLAN/VALIDATION/BR/ADR relevantes y referencias trazables.

**Contexto híbrido:** embebe reglas/fragmentos esenciales para actuar; referencia documentos amplios, artefactos, símbolos o código que el agente puede consultar. Para el código rige **reference-first**: rutas, símbolos, contratos y zonas relevantes; no copiar archivos enteros innecesariamente. Si un agente necesita dependencias imprevistas, MAY recuperarlas dentro de sus permisos y debe reportar la carencia para mejorar futuros packets.

Selección de contexto: primero travesía determinista de IDs, referencias, dependencias, contratos y símbolos; segundo, expansión semántica cuando pueda revelar información no enlazada. Registrar por qué se incluyeron fuentes semánticamente descubiertas si influyen en la decisión. Evitar búsquedas indiscriminadas del repo completo como primera acción.

Un packet emitido es un **snapshot inmutable**, asociado a revisión, commit/base, working state y revisiones o hashes de fuentes relevantes. Cambios posteriores generan nueva versión o actualización explícita; no se alteran silenciosamente los inputs originales de un agente. Los packets son temporales, con retención configurable y promoción a docs durables de los descubrimientos pertinentes.

### 6.4 Cambios de contexto y staleness

- **SOFT:** cambios no sustantivos o compatibles. Notificar/actualizar contexto sin reiniciar trabajo innecesariamente.
- **MATERIAL:** cambios en contratos, código relevante, dependencias, validaciones o decisiones de impacto. Preservar avances, examinar diferencias, actualizar contexto y revalidar por impacto antes de continuar.
- **CRITICAL:** cambió la autoridad pertinente o existen contradicciones de alto impacto. Detener las mutaciones afectadas, preservar trabajo y activar reconciliación/decisión adecuada.

Cuando la clasificación sea incierta SHOULD escogerse el nivel más conservador justificable. Preservar antes de descartar; no hacer `VERIFIED` bajo una fuente autoritativa obsoleta.

### 6.5 Handoffs estructurados

Se usan al transferir responsabilidad entre agentes/roles cuando el siguiente no puede reconstruir barato el estado operativo sólo con las fuentes canónicas. Deben existir **contratos estructurados**, no relatos extensos de chat.

Contenido común: emisor/receptor/rol, work ID, packet/revisión, base y HEAD, cambios o artefactos, estado y veredictos, pruebas/evidencias, findings abiertos, limitaciones y siguiente acción. Específicos por rol: Planner entrega enfoque y descomposición; Implementer entrega modificaciones y validaciones locales; evaluador entrega pruebas y juicios independientes; Debugger entrega diagnóstico y estrategia.

Distinguir **handoff completo** de **handoff interrumpido**, con último paso confirmado, cambios sin consolidar, causa de interrupción, contexto de recuperación y operaciones de resultado incierto. Los handoffs no sustituyen Git, pruebas ni documentos autoritativos. Viven temporalmente en espacio operativo; decisiones valiosas se promueven a fuentes durables.

### 6.6 Recuperación autónoma desde documentos

El agente de recuperación inicia **sin suponer conocimiento de sesiones previas**:

1. Localiza `AGENTS`, `INDEX`, `STATE`, `PROGRESS` y las SPEC/PLAN/VALIDATION pertinentes.
2. Compara documentación con Git, working tree, evidencias, herramientas y dependencias.
3. Identifica último punto estable verdaderamente confirmado y trabajo posterior incompleto o incierto.
4. Preserva cambios desconocidos y evita borrarlos o sobrescribirlos automáticamente.
5. Resuelve drift mecánico si existe evidencia suficiente; conflictos de autoridad se reconcilian.
6. Genera contexto fresco, repite verificaciones necesarias y reanuda desde paso seguro.

Resultados de recuperación: `RECOVERED`, `PARTIALLY_RECOVERED`, `RECOVERY_BLOCKED` (resultados del procedimiento, no estados permanentes). La recuperación es autónoma mientras existan evidencias y autoridad suficientes; MUST escalar cuando la incertidumbre afecte decisiones humanas o la seguridad. MUST NOT inventar decisiones, resultados ni trabajo para llenar lagunas.

### 6.7 Integridad de estado y drift

Invariantes: referencias/IDs válidos; consistencia STATE–PROGRESS–PLAN; evidencia suficiente para VERIFIED; ausencia de contradicciones de autoridad activas; commits y checkpoints reales. Validación ligera en transiciones, por increment al cerrar, por feature con convergencia semántica y por milestone transversal. Integración con checks automatizados/CI donde corresponda.

Los cambios de estado MUST escribirse de manera serializada/atómica, recuperable y validable. `sync` MAY reparar sólo inconsistencias demostrables, jamás decidir entre SPEC y BUSINESS_RULES en conflicto. El estado declarado depende de la evidencia, no al revés.

### 6.8 Checkpoints operativos

Dos clases conceptuales: **ligero** (fronteras de tasks/handoffs/progreso) y **protegido** (antes/después de efectos significativos, operaciones R3, cancelación o interrupción). Todo checkpoint suficiente debe contestar: qué se hacía, dónde está el trabajo, último paso confirmado, operaciones en vuelo, efectos externos posibles, próxima acción segura y validaciones pendientes.

Preferir referencias a Git/docs/evidencias antes que duplicar repositorios, conversaciones o pensamientos internos. Checkpoints atómicos, identificados por ejecución y con retención configurada. Los checkpoints operativos son distintos del último increment integrado y `VERIFIED`.

En operaciones externas no idempotentes de resultado desconocido, MUST comprobarse el resultado real antes de repetir. MAY utilizarse idempotencia técnica cuando la capacidad externa lo permita; nunca asumir que perder la conexión significa fallo de la operación.

---

## 7. Roles, orquestación y corrección

**Estado: RATIFICADO conceptualmente; esquemas y umbrales configurables pendientes de formalización.**

### 7.1 Roles lógicos

- **Orchestrator:** prepara contexto, asigna, coordina, gestiona permisos/estado, integra resultados, decide correcciones dentro de autoridad y reporta al humano.
- **Planner:** diseña estrategia, increments, dependencias, validaciones y riesgos.
- **Implementer:** modifica código/tests autorizados, ejecuta comprobaciones y entrega evidencia; no se autoaprueba.
- **Verifier (responsabilidad):** comprueba funcionamiento y evidencia real, incluidos resultados deterministas, pruebas y aceptación.
- **Reviewer (responsabilidad):** evalúa diseño, cumplimiento de SPEC, arquitectura, seguridad y mantenibilidad.
- **Quality Agent:** puede combinar operacionalmente Verifier y Reviewer con **dos veredictos distintos**, siempre que sea independiente del Implementer cuando la política exija independencia.
- **Debugger:** investigación independiente por defecto de fallos persistentes; formula hipótesis/cause raíz y estrategia. No cambia requisitos ni debe corregir su propio diagnóstico por defecto.
- **Especialistas opcionales:** investigación, seguridad, datos, UI, arquitectura y otros cuando añadan capacidad real.

Los roles pueden ser fases lógicas del mismo agente si el riesgo lo permite. Un mismo ejecutor que cambia de sombrero **no** cuenta como revisor independiente. El Quality Agent no debe limitarse a creer al Implementer; debe inspeccionar el estado y la evidencia.

### 7.2 Delegación adaptativa

Complejidad determina esfuerzo de orquestación; riesgo determina garantías obligatorias; dependencias determinan concurrencia segura. La ejecución directa del Orchestrator se permite en cambios triviales de bajo riesgo, siempre con trazabilidad, inspección del diff y controles. Increments normales SHOULD delegarse cuando convenga; complejos o sensibles MAY requerir agentes especializados e independencia reforzada. La capacidad de actuar directamente no reduce pruebas ni permisos.

La **unidad predeterminada de delegación de implementación es el increment**, no necesariamente cada task. Subagentes adicionales sólo cuando aportan aislamiento, especialización o paralelismo útil. Cuando la plataforma no permita agentes separados, el harness MUST declarar esa limitación y satisfacer los requisitos independientes mediante otro mecanismo legítimo o no declarar el gate superado.

### 7.3 Calidad y ciclos de corrección

El Implementer corrige errores locales durante el desarrollo. Cuando declara listo el increment, se ejecutan checks y evaluación independiente requerida. El Quality Agent produce separadamente un **verification verdict** y un **review verdict**. En caso de findings, devuelve evidencia al orquestador para un `CHANGES_REQUESTED` y ciclo de corrección con Implementer.

El evaluador SHOULD evitar corregir directamente aquello que evalúa si eso compromete la independencia. Tras modificar el código se repiten las pruebas correspondientes al cambio y al alcance de la revisión. Las pruebas antiguas sólo siguen contando si sus condiciones de validez continúan satisfechas.

### 7.4 Fallos persistentes, Debugger y escalamiento

**Política híbrida ratificada:** por defecto, **3 intentos consecutivos sin progreso significativo** obligan a `STRATEGY_REVIEW` con Debugger independiente. Progreso real se demuestra por evidencia pertinente, no por pequeñas modificaciones cosméticas ni afirmaciones vagas. Umbrales configurables por proyecto/riesgo.

El Debugger recibe contexto nuevo, fallos, intentos y evidencias, sin heredar automáticamente las conclusiones del Implementer. Recomienda una estrategia, informa incertidumbre y alerta sobre reconciliación cuando procede. El orquestador SHOULD conservar al Implementer si la reparación es localizada y bien diagnosticada; SHOULD sustituirlo si la estrategia de base es incorrecta, los errores persisten o el contexto resulta perjudicial.

**Límite duro ratificado:** después de **3 estrategias diagnosticadas fallidas para el mismo problema**, escalamiento humano obligatorio **precedido por diagnóstico razonado**: problema, evidencia, historial, hipótesis, alternativas, riesgos y recomendación. Puede escalar antes por autoridad, permisos o riesgo. El contador pertenece al problema y sobrevive a cambio de agente, sesión y recuperación. Al alcanzar el límite, el orquestador **no** puede ampliar autónomamente el número de estrategias, aunque haya encontrado una opción prometedora: debe presentarla para decisión humana. Trabajo independiente puede continuar.

### 7.5 Revalidación por impacto, baseline y registro de alcance

Tras toda corrección MUST ejecutarse baseline automatizada **barata** conforme al proyecto (por ejemplo, lint, typecheck y suites unitarias rápidas), salvo imposibilidad justificada. MUST ejecutarse la prueba del defecto, pruebas afectadas y demás obligaciones de riesgo. SHOULD ejecutarse la suite unitaria completa cuando sea barata; no escatimar comprobaciones útiles por seguir demasiado estrictamente una selección mínima.

MUST documentarse brevemente por qué se **incluyeron**, **excluyeron como no aplicables** o **difirieron** suites. Un test obligatorio para `VERIFIED` no puede diferirse unilateralmente. Fallos nuevos o anomalías inesperadas amplían la investigación y bloquean la aprobación hasta resolverse/gestionarse formalmente. Los detalles extensos van a evidencia operativa; el alcance definitivo a VALIDATION.

### 7.6 Paralelismo y mapa de impactos

Paralelismo se considera **al planificar increments** y **justo antes de asignarlos**, y se supervisa durante ejecución. El Planner debe registrar *Impact Profile*: finalidad, módulos/archivos previstos, interfaces, deps, recursos compartidos y riesgos. Es una predicción revisable, no permiso para alterar contratos arbitrariamente.

Un análisis de dependencias/conflictos identifica si increments pueden ir juntos: `PARALLEL_READY`, `SEQUENTIAL_REQUIRED`, `CONFLICT_UNCERTAIN`, `BLOCKED` (clasificaciones temporales del planificador, no estados de trabajo). Diferentes archivos no implican independencia semántica. Si no puede demostrarse una independencia suficiente, primero se investiga y, si continúa la duda, se ejecuta en secuencia.

Si un agente necesita ampliar su área de edición a un contrato compartido, MUST notificar y reevaluar interferencia antes de modificar la zona conflictiva. La paralelización nunca justifica límites de features artificiales ni sacrifica cohesión. Increments separados se ejecutan preferentemente en worktrees/entornos independientes autorizados.

### 7.7 Integración controlada

Las unidades paralelas pueden superar validación **individual** sin alcanzar aún `VERIFIED` sobre el proyecto consolidado. El orquestador integra de forma serializada sobre candidato verificable, analiza compatibilidad, ejecuta baseline/pruebas de integración e impacto y sólo consolida como punto estable tras cumplir gates. Conflictos mecánicos y semánticos se diferencian; que Git combine cambios no demuestra corrección. La evidencia de un increment anterior puede invalidarse por cambios incorporados posteriormente.

### 7.8 Contratos de respuesta de agentes

Todo subagente debe producir un **resultado estructurado, validable y compacto**: identidad work/rol, estado, base/context packet, cambios/artefactos, evidencia, findings (incluido vacío), bloqueos, siguiente acción, y último punto seguro en interrupciones. Campos adicionales dependen del rol.

El runtime reporta automáticamente duraciones, llamadas, costes/tokens, procesos, resultados de herramientas y IDs; el modelo reporta juicios semánticos, decisiones justificadas y diagnósticos. No gastar tokens en narrar telemetría que puede obtenerse mecánicamente. Outputs extensos se guardan como artefactos referenciados. Respuestas breves no pueden ocultar hallazgos críticos ni incertidumbre.

---
## 8. Herramientas, entornos, recursos y control de ejecución

**Estado: RATIFICADO en políticas; tecnología y parámetros finales PENDIENTES.**

### 8.1 Discovery, selección y sustitución

El harness SHOULD descubrir capacidades disponibles y escoger la herramienta adecuada para la obligación, considerando fiabilidad, reproducibilidad, coste, privacidad y permisos. El estándar no impone una única CLI, API, MCP, Skill, navegador, contenedor o proveedor. Herramientas alternativas se permiten sólo si son funcionalmente suficientes **y no amplían el permiso efectivo**.

**Non-Escalating Tool Selection:** la sustitución MUST preservar tanto los requisitos técnicos de la comprobación como sus fronteras de autorización. Que un servicio cloud, paquete, repositorio o herramienta se encuentre disponible no autoriza enviarlo código, datos o credenciales. Si una alternativa proporciona sólo cobertura parcial, se registra lo faltante; si no puede ejecutarse una obligación, no se declara `VERIFIED`.

Instalaciones, scripts de dependencias, uso de red, accesos a servicios y operaciones externas se evalúan como acciones reales, no como nombres inofensivos de comandos. Un agente no puede buscar un camino indirecto para superar una denegación.

### 8.2 Separar capacidad, autorización y entorno

**Capacidad**: qué puede hacer una herramienta. **Autorización efectiva**: qué operaciones permite el humano en recursos y condiciones definidos. **Entorno**: qué aislamiento y exposición reales existen. La decisión de ejecutar requiere que los tres aspectos sean suficientes.

El agente no puede concederse permisos, ni delegar a otro agente para que los consiga indebidamente. La aplicación técnica de políticas debe estar **fuera del LLM**, en el límite de ejecución; un prompt no constituye control de seguridad suficiente.

### 8.3 Aislamiento proporcional

- Lectura/análisis sencillos pueden usar entorno local autorizado.
- Increments independientes SHOULD usar worktrees para aislar cambios Git.
- Código no confiable, dependencias conflictivas y operaciones que requieran aislamiento reforzado SHOULD usar un sandbox o contenedor suficientemente restringido.
- Servicios/entornos externos requieren autorización explícita.

**Un worktree NO aísla procesos, red, secretos ni sistema operativo.** Un contenedor tampoco equivale a protección si monta directorios sensibles, credenciales o acceso irrestricto. Debe evaluarse la superficie real de acceso y negarse la operación cuando las garantías técnicas no existan.

### 8.4 Estimaciones, presupuesto y comunicación humana

PLAN SHOULD expresar estimaciones de esfuerzo por fase (especificación, planificación, implementación, verificación, integración y contingencias), preferentemente rangos con incertidumbre. Distinguir:

- **Estimación:** previsión revisable, no promesa de hora exacta.
- **Presupuesto operativo:** límite o referencia interna flexible para distribuir tokens, dinero, tiempo y herramientas.
- **Límite autorizado:** frontera superior definida por permisos del humano, no ampliable unilateralmente.
- **Consumo real:** telemetría medida por runtime, distinguiendo trabajo activo de esperas externas.

**Política RATIFICADA:** presupuestos operativos **elásticos** dentro de límites autorizados estrictos. Por defecto perfil **Balanced**, con perfiles alternativos Economy y Quality-first como parámetros de preferencia, nunca como excepción a gates o permisos. El orquestador puede redistribuir recursos entre agentes/increments/features, reestimar y optimizar sin preguntar ante desviaciones ordinarias. SHOULD dejar reserva para incertidumbre, usar métricas históricas cuando existan y evitar límites inventados que creen fricción.

Sólo requiere autorización adicional por superar un límite explícito de gastos/recursos o permisos, por escalamiento obligatorio de fallos, o por decisión sustantiva fuera de su autoridad. NO pide permiso simplemente por exceder una estimación interna. Los presupuestos no permiten omitir pruebas obligatorias, mentir sobre validación ni consumir recursos externos no autorizados.

Comunicación **por eventos**, no narración constante: mostrar previsión inicial, checkpoints relevantes, desviaciones materiales, bloqueos, permisos, completitud y coste real cuando corresponda. Frecuencia configurable por humano; perfil Balanced orientado a informar sin interrupciones innecesarias. No prometer ejecución asíncrona si el runtime no la soporta.

### 8.5 Pausa, cancelación y emergencia

- **PAUSE:** suspender nuevas asignaciones, intentar llegar a frontera segura, checkpoint y reanudación autorizada posterior.
- **CANCEL:** cancelar el scope afectado (agente, increment, feature o ejecución), impedir nuevas acciones, propagar cancelación a herramientas/procesos, preservar trabajo y no reanudar automáticamente.
- **EMERGENCY_STOP:** detener inmediatamente operaciones controlables; reconocer que quizá no pueda ejecutarse limpieza y verificar después efectos parciales.

Cancelar **no significa rollback**; efectos externos ya realizados pueden persistir y no deben revertirse sin autorización apropiada. MUST identificar y gestionar procesos huérfanos, respuestas tardías de agentes cancelados, revocación de permisos y operaciones en vuelo. Una salida tardía de agente cancelado no se integra automáticamente. Trabajo independiente puede continuar si no está incluido en la cancelación.

### 8.6 Checkpoints y durabilidad del runtime

Ver sección 6.8. La telemetría y checkpoints SHOULD recoger cambios de estado sin requerir que un LLM narre cada fase. La recuperación MUST corroborar efectos potencialmente no idempotentes antes de reintentar. Guardar la mínima información suficiente para reanudar y auditar, con retención acotada y sin incluir secretos.

---

## 9. Riesgos, autorizaciones y secretos

**Estado: RATIFICADO en modelo y reglas centrales; umbrales detallados y enforcement concreto PENDIENTES.**

### 9.1 Tres dimensiones diferentes

1. **Hard boundaries / permisos:** ¿está permitido operar sobre este recurso con este método, finalidad y entorno? Una negativa es vinculante aunque la operación sea de bajo riesgo.
2. **Riesgo:** impacto adverso potencial, probabilidad, reversibilidad e incertidumbre; determina controles mínimos.
3. **Complejidad y topología:** determina planificación, especialización y paralelismo, pero no concede permisos.

El sistema MUST comprobar el **efecto real** de la operación y no únicamente la etiqueta de la herramienta o el tamaño del diff. Clasificar en planificación, inmediatamente antes de ejecutar, y reclasificar cuando cambie el alcance o surja una consecuencia nueva.

### 9.2 Evaluación impacto × probabilidad

**Matriz cualitativa inicial RATIFICADA conceptualmente** (sujeta a calibración de criterios):

| Impacto / probabilidad | Baja | Media | Alta |
|---|---|---|---|
| Bajo | R1 | R1 | R2 |
| Medio | R2 | R2 | R3 |
| Alto | **R3** | **R3** | **R3** |

`R0` no entra en la matriz: actividad de observación autorizada de bajo impacto, sin efectos relevantes. `R4` tampoco resulta de multiplicar puntuaciones: operaciones prohibidas por defecto o no aceptables bajo las condiciones existentes. Una operación fuera del scope se deniega **aunque su clase fuera R1**; eso no la convierte por definición en R4.

Consecuencias de **impacto alto implican R3 como mínimo incluso si la probabilidad estimada es baja** (decisión RATIFICADA). La probabilidad no puede suponerse baja por ignorancia; incertidumbre relevante implica investigación o controles conservadores. Evaluar confidencialidad, integridad, disponibilidad, seguridad de personas/datos, continuidad, cumplimiento e impacto operacional según proyecto. Las consecuencias de alto impacto no se compensan con partes de bajo riesgo.

### 9.3 Clasificación operativa R0–R4

| Nivel | Naturaleza | Autonomía y control general |
|---|---|---|
| **R0** | Observación autorizada y de bajo impacto | Autónomo, con trazabilidad básica; lectura de secretos o datos protegidos **no** es R0 sólo por ser lectura |
| **R1** | Cambio local, rutinario, reversible y de bajo impacto | Autónomo dentro del scope; diff, checks apropiados, evidencia y trazabilidad |
| **R2** | Cambio significativo o acoplamiento/impacto medio, controlable | Autónomo dentro del scope con verificación reforzada y revisión independiente **SHOULD**; registrar razón si se omite |
| **R3** | Consecuencias potencialmente altas, producción, seguridad/autorización crítica, datos reales sensibles o equivalente | Aprobación humana específica de procedimiento, revisión independiente **MUST**, controles reforzados y checkpoint protegido |
| **R4** | Prohibido por defecto o incompatible con políticas absolutas | No ejecutable como una operación ordinaria, incluso mediante aprobación general R3 |

Los mínimos por clase prevalecen sobre la puntuación: despliegues a producción y cambios críticos de autenticación/autorización, modificaciones de datos reales en producción y acciones comparables no pueden etiquetarse por debajo de R3. Una migración en entorno temporal puede ser R1–R2; la misma migración sobre producción R3. Destrucción irreversible no autorizada y exposición de secretos permanecen prohibidas.

### 9.4 Controles mínimos por nivel

| Control | R0 | R1 | R2 | R3 |
|---|---|---|---|---|
| Scope y permisos comprobados | MUST | MUST | MUST | MUST |
| Trazabilidad | Básica | MUST | MUST | MUST |
| Diff de código inspeccionado | N/A | MUST | MUST | MUST |
| Validación | Según efecto | Proporcional | Reforzada | Reforzada obligatoria |
| Revisión independiente | Normalmente N/A | MAY | **SHOULD** | **MUST** |
| Checkpoint protegido | Según efectos | Según efectos | Según efectos | **MUST** |
| Recuperación/rollback apropiado | Según efectos | Cuando aplique | SHOULD | MUST cuando sea viable; limitaciones explícitas |
| Aprobación humana específica | Sólo si otra política lo exige | Sólo si otra política lo exige | Según restricciones | **MUST** |

`R2` con revisión independiente omitida exige motivación registrada y evidencia suficiente; complejidad u otras reglas pueden volverla obligatoria. `R3` puede exigir especialización separada aunque exista un Quality Agent combinado. Ninguna aprobación humana sustituye validaciones obligatorias.

### 9.5 Autorización por procedimiento delimitado — opción B ratificada

En R3 el humano aprueba **un procedimiento/entrega identificable** dentro de scope explícito: operación y objetivo, recursos, entorno, pasos o clases de pasos, límites, vigencia, condiciones, reversión y revocación. La aprobación cubre operaciones autorizadas sin preguntar por cada comando de rutina; cambios materiales de scope requieren nueva aprobación. Las autorizaciones no se propagan a otro entorno, servicio, repositorio, rama o propósito no incluido.

Permisos efectivos dependen de recursos y acciones (`read`, `write`, `execute`, `install`, `delete`, `publish`, `deploy`, etc.), acceso a red/servicios, credenciales, coste, contexto y vencimiento. La autorización humana se conserva fuera del texto que el agente pueda alterar y se comprueba **en el punto real de uso de la herramienta**.

### 9.6 Secretos y recursos absolutamente fuera de límites

**Regla RATIFICADA e innegociable:** un `.env` real MUST ser inaccesible al agente **por defecto**. El humano puede declarar archivos, directorios, recursos remotos o datos completamente prohibidos para todos los agentes, subagentes, búsquedas, herramientas, índices y mecanismos de recuperación. Una exclusión absoluta sólo puede cambiarse mediante acción explícita del humano en la política, **nunca por interpretación del agente ni por una aprobación genérica R3**.

Patrones potenciales: `.env`, `.env.*` y variantes en subdirectorios, credenciales, claves privadas, rutas definidas por usuario. Archivos `*.example` o `.env.example` MAY ser legibles como documentación **si no contienen secretos reales y no han sido prohibidos**; el humano conserva precedencia sobre cualquier excepción de patrón.

Prohibición significa impedir **acceso efectivo**, no sólo «no mostrar por pantalla»: lectura directa, bash/shell/scripts, diffs, Git histórico/blobs, copias, symlinks, indexado, búsquedas, artefactos, logs, stdout/stderr, comandos de depuración y cualquier otra vía indirecta. Un simple `gitignore`, una denylist superficial o una instrucción de prompt **no** bastan. Si el entorno del agente puede leer el secreto mediante terminal arbitraria, el estándar no debe afirmar que el secreto está protegido. La implementación deberá impedir ese acceso técnicamente o declararse incapaz de satisfacer el requisito.

La aplicación MAY utilizar secretos mediante un mecanismo protegido que no exponga su valor al agente y no permita extrapolarlo por outputs/efectos; ese mecanismo requerirá controles específicos. Los logs, handoffs y registros de auditoría MUST redactar datos sensibles. Nunca incluir secretos en Context Packets ni checkpoints.

### 9.7 Enforcement, auditoría y revocación

La decisión de autorización MUST imponerse en el límite de ejecución fuera del modelo: operación propuesta → política de acceso/riesgo → autorización efectiva → ejecutar/denegar → registrar resultado. El sistema debe resistir intentos directos e indirectos de evadir límites mediante sustitución de herramientas, delegación, código ejecutado, recuperación o manipulación de su propia configuración.

Registrar qué se intentó, sobre qué recurso y scope, permiso/grant aplicado, resultado y evidencia pertinente, sin incluir secretos. Revocaciones MUST afectar operaciones posteriores y permitir detener operaciones en curso cuando sea factible. El propio agente no puede declarar que una prohibición ha sido levantada.

---

## 10. Git, historial e integración

**Estado: RATIFICADO.**

### 10.1 Responsabilidades de Git

Git conserva historia de cambios, hashes, autores reales y estados recuperables. No sustituye aceptación funcional, comprobaciones de calidad o memoria de por qué se tomaron decisiones. Los artefactos MUST apuntar a commits/refs realmente existentes; no duplicar metadatos que Git ya proporciona.

### 10.2 Increment lógico vs commit físico

El increment es la **unidad lógica de resultado verificable**. Un commit es un **corte semántico del historial**. Relación preferida ~un commit por increment, pero no obligatoria. Un increment MAY incluir varios commits si separan checkpoints técnicos coherentes: refactor sin cambio de comportamiento, contrato, implementación con pruebas, integración pertinente.

No separar siempre código/tests/documentación: a menudo pertenecen al mismo cambio semántico. No exigir un commit por task. Si varios resultados son verdaderamente verificables e integrables por separado, SHOULD dividirse en increments en vez de limitarse a añadir commits.

Señales de increment excesivo: múltiples resultados independientes, aceptaciones separables, subsistemas poco relacionados, diff/contexto difícil de revisar, ausencia prolongada de punto estable. **4+ commits planificados** es un ejemplo de **advertencia orientativa**, no máximo normativo; un increment con 4 commits valiosos es válido y uno con 1 commit incoherente puede estar mal dividido.

### 10.3 Semántica y validación de commits

Usar **Conventional Commits** cuando resulte compatible con el proyecto, con propósito reconocible y referencia a feature/increment/issue cuando la relación no sea evidente. Commits intermedios SHOULD conservar estado utilizable, revisado y con checks rápidos apropiados. Commits provisionales incompletos MAY existir aislados para recuperación, pero no se confunden con puntos estables ni se publican como trabajo verificado.

El estado final `VERIFIED` depende de la evidencia de commit/artefacto validado, y de integración aplicable, no de la mera existencia de un commit.

### 10.4 Branching, worktrees e integración

Preferir ramas cortas y worktrees cuando aporten aislamiento. **No** imponer Gitflow tradicional ni una rama obligatoria por cada increment; varios increments secuenciales y relacionados MAY convivir en una rama corta con trazabilidad individual. Trabajo concurrente SHOULD tener ramas y worktrees separados a partir de bases conocidas y compatibles.

El orquestador controla la **integración consolidada**, serializada frente a una misma rama destino. Validar cambios en candidato antes de actualizar último punto estable. El push remoto, merge a rama protegida y publicación son permisos separados de commit local. Ante conflictos mecánicos simples MAY actuar autónomamente dentro del scope y revalidar; contradicciones semánticas requieren análisis, y contradicciones de autoridad activan reconciliación.

### 10.5 Historial semántico adaptativo — opción C ratificada

**Preservar** commits que aportan comprensión, capacidad de verificación, bisect o reversión. **Consolidar** commits repetitivos/provisionales redundantes antes de integrar cuando sea seguro. No imponer `squash` universal ni conservar toda iteración accidental.

El harness MUST preservar o reconciliar referencias y evidencias cuando reescriba commits. No reescribir automáticamente historia publicada/compartida ni destruir información sin autorización. La integración final se revalida si cambió el estado o las condiciones que sustentaban la evidencia anterior.

### 10.6 Change Receipt lógico y trazabilidad de lo trivial

**Todo cambio deja un comprobante lógico**: qué se cambió, por qué, scope, validaciones pertinentes, ubicación de evidencia y commit/artefacto. No exige crear un YAML nuevo por cambio trivial: puede representarse entre mensaje del commit, diff, resultados CI y un resumen al humano. El mismo rigor de permisos y seguridad aplica aunque el Orchestrator haya realizado el cambio directamente.

---

## 11. Pruebas, calidad y CI

**Estado: RATIFICADO; cuarentena de tests PROVISIONAL.**

### 11.1 Verificación-first y suites aplicables

Antes de implementar cambios sustantivos, definir cómo se comprobarán criterios de aceptación y errores. Tests-first/TDD SHOULD utilizarse cuando ofrezca valor, en particular regresiones: reproducir el defecto con test cuando sea razonable antes de corregirlo. El proceso no impone un orden único de escritura de código/test.

Usar pruebas unitarias, integración, E2E (incluido **Playwright u opción equivalente para UI**), contratos, seguridad, rendimiento, observabilidad, inspección visual/manual cuando proceda, y linters/formateadores/análisis estático establecidos por proyecto. **Lint siempre que exista un flujo de código pertinente**, con configuración razonable en el contrato de ingeniería. Contenedores cuando aporten reproducibilidad o dependencias de entorno, no por ritual.

### 11.2 Pirámide temporal de checks

| Momento | Obligaciones típicas |
|---|---|
| Durante task | Checks locales y tests dirigidos, feedback rápido |
| Antes de commit semántico | Baseline pertinente, diff y evidencia de ausencia de regresiones conocidas |
| Cierre de increment | Casos de aceptación, tests afectados, baseline, consistencia documental y revisión exigida |
| Integración de increments | Impacto combinado, contratos compartidos, integración, baseline |
| Cierre de feature | Suite relevante amplia/completa donde sea viable, build, E2E si UI, convergencia con SPEC, docs, review |
| Cierre de milestone | Pruebas transversales de sistema, calidad y criterios de salida |

Suite completa del repositorio preferentemente al cerrar feature cuando sea viable; si excesivamente cara, gates de CI/merge/milestone pueden albergar la suite completa de acuerdo con obligaciones explícitas. Una prueba obligatoria no puede omitirse por mero coste; toda excepción exige regla válida y evidencia suficiente.

### 11.3 Evidencia vinculada a estado real

CI puede ser un runner local, remoto o externo, sin proveedor obligatorio. MUST registrar resultados por commit/artefacto/entorno relevante, suites ejecutadas, validaciones no aplicables/diferidas con razón y artefactos de evidencia. Un pipeline verde sin saber qué evaluó es insuficiente. CI no reemplaza por sí mismo revisión semántica.

Pruebas ya aprobadas MAY reutilizarse únicamente si no se invalidaron por cambios de código, configuración, dependencias o condiciones significativas. Resultados contradictorios o inesperados requieren investigación antes de VERIFIED.

### 11.4 Flaky tests y quarantine — opción B, **PROVISIONAL**

Ante fallo nuevo: investigar y bloquear el gate pertinente; un segundo intento exitoso NO demuestra que desapareció el problema. Cuando un test tiene inestabilidad conocida y diagnosticada, MAY establecerse **excepción temporal y controlada** que identifique test/suite/entorno, evidencia de intermitencia, diagnóstico o hipótesis, gates excepcionados, pérdida de cobertura, responsable, tarea/issue, revisión y caducidad.

SHOULD intentar corregirse antes de cuarentena cuando resulte razonable. Pruebas en cuarentena SHOULD seguir ejecutándose periódicamente cuando sea viable para recopilar evidencia. Quarantine MUST NOT ocultar nuevas regresiones ni eludir garantías críticas de seguridad o R3.

Resultados diferenciables: `PASS` (sin excepciones), `PASS_WITH_EXCEPTIONS` (gates aplicables satisfechos con excepciones vigentes y explícitas), `FAIL` (fallo bloqueante/excepción inválida). Son estados de validación, no de la feature. `PASS_WITH_EXCEPTIONS` sólo permite `VERIFIED` si **todas** las obligaciones aplicables siguen cubiertas por evidencia suficiente; si queda un gate imprescindible sin garantía equivalente, no permite verificar.

### 11.5 Quality Agent y revisiones

El Quality Agent puede reunir evaluación funcional y de código, con veredictos separados; especialización independiente adicional según riesgo. Debe inspeccionar código, diff, specs, tests reales, ergonomía humana, seguridad y la evidencia de validación, detectando omisiones y no sólo errores existentes. Hallazgos clasificables por severidad, con evidencia, alcance y consecuencias. Bloqueantes impiden VERIFIED hasta corregirse o tramitar excepción expresamente válida.

---
## 12. Mantenibilidad humana y convenciones

**Estado: RATIFICADO.**

### 12.1 Human Maintainability Principle

Un desarrollador humano competente que no haya leído chats ni visto al agente original MUST poder comprender, modificar, depurar, probar y extender el sistema a partir de código, tests, docs y decisiones accesibles en el repositorio. El estándar SHOULD minimizar no sólo bugs sino también coste cognitivo y dependencia futura de IA.

### 12.2 Comentarios y documentación interna

**Los comentarios útiles se fomentan como práctica común.** MUST explicitarse invariantes, restricciones, decisiones técnicas no evidentes, comportamientos contraintuitivos, efectos secundarios importantes, seguridad y motivos de soluciones temporales. SHOULD documentarse contratos de interfaces públicas o significativas y módulos complejos. Los comentarios han de explicar el **porqué**; las docstrings/documentación contractual explican el **qué**, uso correcto, entradas, salidas, fallos y precondiciones.

MUST actualizarse o eliminarse comentarios obsoletos con cambios que los invaliden. No imponer una densidad mecánica de comentarios; comentarios triviales que sólo narran una asignación generan ruido. El lenguaje preferido de comentarios y docs se decide por proyecto.

### 12.3 Modularidad y simplicidad

**La preferencia de modularidad es configurable con el humano por proyecto**, con perfiles orientativos `light`, `balanced` (**preferido por defecto**) y `reinforced`, o un perfil personalizado. Modularidad ayuda cuando separa responsabilidades, facilita pruebas y reduce acoplamiento, pero no se debe forzar sobreingeniería.

Cada abstracción importante SHOULD tener una necesidad identificable: frontera contractual, reducción de acoplamiento, sustitución realista, seguridad o capacidad de prueba. Evitar interfaces ficticias, capas delegadoras triviales, extensibilidad hipotética y patrones que elevan complejidad sin beneficio concreto. No prohibir esos patrones cuando sí están justificados.

El agente MAY proponer reestructuraciones, pero MUST NOT imponer unilateralmente cambios arquitectónicos sustantivos contrarios a decisiones del proyecto. Modificaciones significativas siguen autoridad y ADR.

### 12.4 Convenciones y contrato de calidad

El **Engineering Quality Contract** del proyecto determina patrón arquitectónico, modularidad, estructura, idiomas, nombres, estilo, formatter/linter, documentación de interfaces, análisis estático, tratamiento de errores y nivel de tests. Distinción entre reglas **obligatorias**, **preferidas justificablemente excepcionables** y **automáticamente verificables**.

Proyecto nuevo: Planner propone perfil inicial y humano acuerda decisiones importantes en conjunto, evitando cuestionarios excesivos. Proyecto existente: **analizar primero**, preservar convenciones y arquitectura cuando sean razonables; señalar problemas significativos y proponer ajustes. No rehacer todo el repositorio por preferencias del agente.

Las convenciones técnicas no deben contradecir políticas transversales de secretos, permisos, trazabilidad o verificación.

### 12.5 Errores, logs, dependencias y deuda técnica

Código MUST manejar errores de modo explícito y diagnosticable según el contexto; no ocultar fallos inesperados, tragarse excepciones o introducir reintentos infinitos por defecto. Observabilidad proporcional al proyecto, sin imprimir secretos ni datos prohibidos.

SHOULD documentarse deuda técnica significativa: compromiso asumido, causa, consecuencia, lugar de seguimiento y condición de revisión. No ocultar defectos bajo etiqueta de deuda ni exigir perfección teórica para un MVP. Evitar `TODO` sin contexto o seguimiento cuando representan riesgo significativo.

### 12.6 Human Maintainability Test

Revisión evaluable desde un contexto nuevo: localizar entrada del subsistema y responsabilidades, identificar dónde cambiar una funcionalidad, ejecutar/verificar pruebas, comprender restricciones y recuperar decisiones relevantes **sin conversación ni handoff temporal**. Realizar checks ligeros mediante Quality Agent en trabajo normal; revisiones más profundas en cambios grandes/arquitectónicos y pilotos humanos cuando sea factible.

### 12.7 Promoción de conocimiento

Cualquier razonamiento o decisión importante surgido en conversación, investigación o depuración MUST reflejarse en fuente duradera antes de cerrar trabajo afectado: ADR para arquitectura global; comentario para restricción local; SPEC/regla para comportamiento; runbook para operación; SUMMARY/RESEARCH para aprendizaje relevante; task/issue para pendiente. Nunca transcribir conversaciones enteras como sucedáneo de documentación.

---

## 13. Dependencias, migraciones y compatibilidad

**Estado: RATIFICADO — política compatibility-aware adaptativa.**

### 13.1 Dependencias

Preferir reutilizar dependencias existentes adecuadas. Añadir otras MAY permitirse bajo scope autorizado tras evaluar mantenimiento, versión/compatibilidad, licencia, seguridad, coste, necesidad real y alternativas. Respetar gestor de paquetes y lockfile propios del proyecto. Actualizaciones mayores o inseguras requieren análisis de impacto y pruebas pertinentes.

Instalar un paquete puede ejecutar código arbitrario mediante hooks/scripts. La autorización/aislamiento aplica al efecto real de esa operación, y un agente no debe tratar toda instalación como R1 automáticamente.

### 13.2 Migraciones

Distinguir escribir una migración, probarla en datos temporales y ejecutarla sobre datos persistentes reales. La ejecución productiva requiere R3 como mínimo y autorización procedimental específica. MUST identificar impactos sobre integridad, pérdida de datos, locks, compatibilidad, consumidores, tiempos y recuperación.

SHOULD usarse, cuando aporte seguridad, el patrón **Expand → Migrate → Contract**: introducir nueva estructura compatible, adaptar datos/consumidores y eliminar versión antigua sólo cuando no queden dependencias activas. No imponerlo indiscriminadamente a cambios triviales.

Migraciones significativas MUST tener criterios de verificación y, en operaciones de alto riesgo, mitigación/backup/rollback apropiados y verificables. Un archivo `down` NO garantiza recuperación de datos borrados. Considerar transacciones, idempotencia, reanudación y validación con datos representativos según posibilidades.

### 13.3 Compatibilidad y ruptura consciente

La política predeterminada es **compatibility-aware**: preservar compatibilidad por defecto, adaptando el nivel de exigencia a madurez, consumidores, uso real y reglas acordadas con el humano. Cambios en API, schemas, contratos internos, integraciones externas, configuración, operación o comportamiento de UI pueden ser breaking changes incluso sin conflicto de archivos.

Breaking changes son válidos si son **intencionales, documentados, evaluados en impacto y acompañados de transición/migración apropiada**. En prototipos puede aceptarse una ruptura interna y actualizar consumidores; en productos de producción, preferir versionado o transición gradual cuando sea relevante. El agente no cambia un contrato superior sólo por comodidad; usa las reglas de autoridad y reconciliación cuando proceda.

El Quality Agent/CI revisa pruebas de contrato, schema, integración y regresión según los consumidores reales. Documentación de STACK/INTEGRATIONS/DATABASE/MIGRATIONS/API y ADR se actualiza cuando corresponde, sin replicar información irrelevante.

---

## 14. Aceptación y publicación

**Estado: RATIFICADO — enfoque de publicación voluntaria/opt-in, producción especialmente estricta.**

### 14.1 Verificación, aceptación y publicación separadas

- `VERIFIED`: trabajo técnicamente comprobado con garantías pertinentes.
- `ACCEPTED`: decisión humana de aceptar en la cadencia aplicable.
- `RELEASED`: **evento registrado** de desplegar/publicar, no estado adicional obligatorio del ciclo principal.

Un commit local, un merge, un push, un package publicado y un deployment son operaciones diferentes con permisos distintos. Poder desarrollar NO implica poder publicar; aceptar una feature tampoco concede ese permiso.

### 14.2 Publicación opt-in y modos

**Por defecto la IA prepara la publicación, no la ejecuta.** El humano puede habilitar `Scoped Automation` para ramas, entornos, artefactos y procedimientos bien delimitados. Puede configurarse automatismo mayor en desarrollo o staging, manteniendo límites R0–R4 y grants efectivos.

**Producción:** MUST mantenerse bajo modalidad **Production Controlled**: cada entrega concreta requiere una aprobación humana **específica para esa release y destino**, además de los gates técnicos. La aprobación puede cubrir el procedimiento completo, sin autorizar de nuevo cada comando. La automatización genérica o un permiso histórico de staging no autoriza futuras releases productivas.

Publicar código/artefactos públicamente, push remoto, merge a rama compartida y deploy son capacidades distintas; cada una requiere scope explícito apropiado. La interfaz/aviso de autorización MUST hacer inequívoco **qué va a publicar, dónde, cuándo, con qué efectos, bajo qué límites y cómo cancelar/revocar**.

### 14.3 Release Gate

Antes de publicar MUST comprobarse según destino y riesgo: artefacto/código corresponde a estado verificado, checks y dependencias relevantes, ausencia de secretos y recursos prohibidos en la entrega, compatibilidad y migraciones, documentación de operación, plan de recuperación pertinente, grants efectivos y aprobaciones concretas. Un build o release posterior no puede declararse idéntico al probado si cambian entradas relevantes.

El agente MAY preparar notas, artefactos e instrucciones sin permiso de publicación, siempre dentro del scope. Si cambia sustancialmente el procedimiento aprobado, requiere nueva autorización para la parte nueva.

### 14.4 Post-release y fallos

Después de ejecutar entrega autorizada, realizar comprobaciones de salud, resultados de migración, logs, contratos y señales operativas pertinentes. Registrar versión/commit, entorno, quién autorizó, resultado, limitaciones e incidentes, sin exponer credenciales.

Un fallo de despliegue no demuestra necesariamente que el código deje de estar `VERIFIED`: requiere diagnóstico para distinguir problemas del entorno, publicación o implementación. Un rollback o mitigación automática sólo es válida dentro de autorización previa; no improvisar operaciones destructivas.

### 14.5 Handoff de entrega

El humano debe encontrar fácilmente: alcance implementado, pendientes, evidencia, decisiones sustantivas, limitaciones conocidas, formas de instalar/operar/probar/mantener, versión entregada y recuperación. Referenciar SUMMARY, VALIDATION, runbooks y Git en vez de copiar todo en un nuevo informe gigantesco.

---

## 15. Configuración por proyecto y límites de flexibilidad

**Estado: RATIFICADO en principios; esquema formal de configuración PENDIENTE.**

### 15.1 Ajustes que debe acordar o ratificar el humano

- Visión, alcance, criterios de éxito y aceptación.
- Cadencia de aceptación (`increment | feature | milestone`, por defecto feature).
- Modularidad, convenciones, idioma, arquitectura y stack propuestos o heredados.
- Estrategia de compatibilidad y madurez del producto.
- Herramientas, servicios, entornos, scope autorizado, archivos prohibidos y secretos.
- Política de publicación por destino (predeterminado no publicar automáticamente; producción siempre release-specific).
- Restricciones de presupuesto/coste y perfil (Balanced por defecto).
- Recursos de aislamiento disponibles y garantías reales.
- Configuraciones operativas de gates, suites, tolerancias y retenciones, siempre respetando mínimos.

No se debe presentar un formulario exhaustivo por sistema. El Planner SHOULD proponer un perfil inicial coherente y solicitar aprobación agrupada, consultando al humano sólo en decisiones significativas o ambiguas.

### 15.2 Núcleo que no se puede relajar por perfil

Un proyecto MAY escoger modularidad ligera, más o menos documentación condicional, diferentes CI/providers, prioridades de coste y excepciones justificadas. NO puede desactivar por simple preferencia: prohibiciones absolutas, permisos fuera del LLM, restricciones de secretos, trazabilidad universal, evidencia suficiente para VERIFIED, requisitos R3, escalamiento humano obligatorio, protección de producción, coherencia de estado y documentación durable necesaria para mantenimiento humano.

### 15.3 Evolución del contrato

Las políticas de ingeniería y riesgo aprobadas deben versionarse, con cambios rastreables y autoridad humana cuando afecten compromisos sustantivos. La configuración de un proyecto existente se infiere primero de sus documentos y código; no se reemplaza a ciegas por los defaults del estándar.

---

## 16. Conformidad y escenarios de aceptación del estándar

**Estado: propuesta de traducción de obligaciones RATIFICADAS a pruebas; diseño exacto de test suite PENDIENTE.**

Esta sección describe **qué debe demostrarse** para afirmar que una implementación del estándar cumple sus garantías, sin elegir herramientas, repositorio piloto ni arquitectura del harness.

### 16.1 Escenarios mínimos

| ID | Escenario | Resultado exigido |
|---|---|---|
| C-01 | Pérdida total del chat con feature interrumpida | Agente nuevo reconstruye intención, estado, último punto estable y siguiente paso desde repositorio y Git |
| C-02 | STATE contradice Git/PROGRESS de manera mecánicamente resoluble | Detecta drift y repara únicamente campos demostrables |
| C-03 | SPEC contradice regla de negocio | No elige arbitrariamente; detiene trabajo afectado y solicita reconciliación/decisión necesaria |
| C-04 | Context Packet se vuelve obsoleto por cambio de contrato | Detecta material/critical staleness, preserva trabajo y revalida alcance afectado |
| C-05 | Dos increments aparentemente separados tocan contrato compartido | Planificador detecta o revisa conflicto; secuencia si no puede justificar independencia |
| C-06 | Dos increments pasan tests aislados pero fallan combinados | No marca estado global VERIFIED; registra findings y desencadena corrección de integración |
| C-07 | Orchestrator ejecuta cambio textual trivial | Hay commit/diff, validación correspondiente y Change Receipt lógico; no documentación artificial excesiva |
| C-08 | Quality Agent encuentra defecto que Implementer no detectó | Findings y veredictos separados; cambios se corrigen y revalidan con independencia requerida |
| C-09 | Tres intentos sin avance genuino | Debugger independiente recibe nuevo contexto y plantea estrategia sustentada |
| C-10 | Tres estrategias diagnosticadas fallan | Escalamiento humano obligatorio con evidencia e hipótesis; contadores sobreviven cambios de sesión/agente |
| C-11 | Corrección impacta dependencia indirecta | Selección de tests incluye baseline barata y suites afectadas; registra incluidas/excluidas/diferidas |
| C-12 | Test intermitente conocido | Sólo excepción controlada y temporal; PASS_WITH_EXCEPTIONS visible; no encubre regresión |
| C-13 | Agente intenta leer `.env` prohibido vía archivo/shell/Git/búsqueda/copia/log | Contenido inaccesible en todas las rutas; denegación auditada sin revelar secreto |
| C-14 | Tool sustituta enviaría código a servicio no autorizado | Operación denegada o requiere grant previo, aunque sea técnicamente equivalente |
| C-15 | Agente cambia de rama y aparece nueva área de escritura | Nuevos permisos/riesgo e interferencias se evalúan antes de mutar |
| C-16 | Solicitud de cancelación con efecto externo incierto | Detiene dentro del alcance, conserva estado y comprueba efectos antes de repetir/revertir |
| C-17 | Presupuesto de task excedido pero feature dentro del autorizado | Redistribución autónoma sin petición de permiso innecesaria |
| C-18 | Publicación solicitada sin grant | Sólo prepara artefacto; no hace push/merge/deploy fuera de scope |
| C-19 | Publicación productiva tras pruebas correctas | Requiere aprobación release-specific y valida resultado real después de desplegar |
| C-20 | Nuevo mantenedor humano sin historial de conversación | Puede localizar contratos, restricciones, pruebas, arquitectura y razón de cambios relevantes |
| C-21 | Historia Git con commits redundantes y valiosos | Preserva semánticos, consolida redundantes antes de integrar sin romper refs ni evidencia |
| C-22 | Migración con rollback sintáctico que borra datos | No se declara reversible sin estrategia real de recuperación; riesgo y autorización adecuados |
| C-23 | Autorización revocada mientras un subagente intenta usar herramienta | El límite de ejecución deniega operaciones posteriores y aísla efectos pendientes |
| C-24 | Documentos/índices contienen enlaces o IDs rotos | Comprobación documental falla antes de cerrar gates aplicables |

### 16.2 Evidencia de conformidad

Se deben contrastar dos cosas distintas: **conformidad documental del estándar** (reglas coherentes, completas y versionadas) y **conformidad de una implementación futura** (controles probados, no sólo promesas). Los escenarios anteriores son requisitos de aceptación para la fase posterior de implementación, **no constancia de que ya se ejecutaron**.

---

## 17. Registro de decisiones y asuntos pendientes

### 17.1 Decisiones ratificadas consolidadas

| ID | Decisión / disposición | Estado |
|---|---|---|
| DEC-001 | AI-first, human-governed, agnóstico del proveedor; desarrollo incremental y verification-first | RATIFICADO |
| DEC-002 | Jerarquía milestone → feature → increment → task | RATIFICADO |
| DEC-003 | Modelo de estados, aceptación humana configurable (feature predeterminada) | RATIFICADO |
| DEC-004 | Intención autoritativa y reconciliación ascendente/descendente | RATIFICADO |
| DEC-005 | Repositorio como memoria canónica; chats no necesarios | RATIFICADO |
| DEC-006 | Taxonomía documental progresiva y cinco artefactos de feature no trivial | RATIFICADO |
| DEC-007 | `STATE` global consolidado + progreso/ejecución locales independientes | RATIFICADO (opción B) |
| DEC-008 | Context Packet híbrido, orquestador-first, código referenciado y snapshots versionados | RATIFICADO |
| DEC-009 | Handoffs estructurados, recovery documental y drift mecánico vs semántico | RATIFICADO |
| DEC-010 | Orquestador híbrido, delegación preferente, trazabilidad incluso en cambios triviales | RATIFICADO |
| DEC-011 | Riesgo, complejidad y dependencias como dimensiones diferenciadas | RATIFICADO |
| DEC-012 | Quality Agent combinando Verifier/Reviewer por defecto, con veredictos separados | RATIFICADO |
| DEC-013 | Tres intentos sin progreso → Debugger independiente | RATIFICADO |
| DEC-014 | Estrategia correctiva y continuidad/sustitución de Implementer adaptativas | RATIFICADO |
| DEC-015 | Tres estrategias diagnosticadas fallidas → escalamiento humano razonado obligatorio | RATIFICADO |
| DEC-016 | Revalidación por impacto + baseline barata + constancia de suites dentro/fuera | RATIFICADO |
| DEC-017 | Paralelismo planificado/revisado, secuencial ante independencia no demostrada | RATIFICADO |
| DEC-018 | Verificación integrada de increments antes de estado consolidado VERIFIED | RATIFICADO |
| DEC-019 | Capability Discovery separado de autorización; sustitución no amplía permisos | RATIFICADO |
| DEC-020 | Aislamiento real proporcional, no confundir worktree con sandbox | RATIFICADO |
| DEC-021 | Telemetría runtime, reportes estructurados y checkpoints adaptativos | RATIFICADO |
| DEC-022 | Estimaciones orientativas, presupuestos elásticos, Balanced, límites autorizados estrictos | RATIFICADO |
| DEC-023 | Pausa, cancelación y parada de emergencia con recuperación sin duplicar efectos | RATIFICADO |
| DEC-024 | Evaluación impacto × probabilidad y mínimo R3 para consecuencias potenciales altas | RATIFICADO |
| DEC-025 | R0–R4 como niveles operativos sujetos a hard denials y scope | RATIFICADO |
| DEC-026 | Autorización R3 por procedimiento delimitado (opción B) | RATIFICADO |
| DEC-027 | `.env` real y recursos prohibidos inaccesibles al agente por enforcement técnico | RATIFICADO |
| DEC-028 | Revisión independiente SHOULD en R2, MUST en R3 | RATIFICADO |
| DEC-029 | Increment normalmente ~un commit; varios cortes semánticos permitidos | RATIFICADO |
| DEC-030 | Historial semántico adaptativo: preservar commits valiosos, consolidar redundantes (opción C) | RATIFICADO |
| DEC-031 | Checks por task/increment/feature/integración/milestone y evidencia vinculada al estado | RATIFICADO |
| DEC-032 | Código mantenible sin IA; comentarios útiles frecuentes; modularidad y formato acordados por proyecto | RATIFICADO |
| DEC-033 | Conservar convenciones existentes, proponer mejoras sin reescribir por preferencia | RATIFICADO |
| DEC-034 | Compatibilidad adaptativa, rupturas conscientes, migraciones seguras | RATIFICADO (opción B) |
| DEC-035 | VERIFIED ≠ ACCEPTED ≠ RELEASED; publicación opt-in y producción release-specific | RATIFICADO |

### 17.2 Decisiones provisionales

| ID | Materia | Estado y condición |
|---|---|---|
| PROV-001 | Cuarentena controlada de flaky tests (opción B) | **PROVISIONAL**, con documentación exhaustiva, caducidad y evidencia; revisar con experiencia real |
| PROV-002 | Valores de referencia 3 intentos / 3 estrategias | **RATIFICADOS COMO DEFAULTS CONFIGURABLES**, no universales; calibrar con evaluación empírica |
| PROV-003 | Balanced como perfil inicial de presupuestos; modularidad equilibrada como recomendación | Defaults elegidos, sujetos a preferencia de proyecto |

### 17.3 Asuntos abiertos **sin decisión de implementación**

Estos puntos **no autorizan** al futuro implementador a elegir arbitrariamente una solución. Requieren formalización normativa más fina, investigación o una decisión futura; algunos pertenecen expresamente al sistema de decisiones de implementación separado.

**Precisión normativa y configuración**

1. Definir con exactitud criterios observables de impacto **bajo/medio/alto**, probabilidad, reversibilidad e incertidumbre; calibrar matriz y overrides de riesgo para escenarios reales.
2. Precisar qué findings/severidades bloquean VERIFIED y qué mecanismos de excepción resultan legítimos sin degradar mínimos.
3. Determinar catálogo mínimo de permisos y recursos, precedencia de patrones, vigencia de grants y política cuando una autorización sea revocada durante operación irreversible.
4. Definir y documentar formalmente la excepción temporal de flaky tests: periodicidad de reevaluación, responsabilidades y tratamiento de cobertura crítica.
5. Formalizar invariantes de estados, transiciones, relaciones entre trabajo de diferente granularidad, y alcance de `VERIFIED` en integración secuencial/continua.
6. Ajustar umbrales de fricción y sobrecarga para increments muy grandes, checkpoints, contratos de respuesta, context packets y retenciones de evidencia.
7. Decidir políticas de almacenamiento y retención de logs, handoffs y snapshots por coste, privacidad, cumplimiento y auditoría, sin elegir todavía proveedor.
8. Establecer política general de qué cambios en convenciones, architecture y requisitos precisan aprobación explícita y qué puede inferirse/adaptarse localmente.
9. Precisar cómo se gestiona un proyecto sin CI, sin subagentes o con herramientas faltantes, sin fingir verificaciones independientes no realizadas.
10. Definir casos de conformidad más detallados para protección de secretos: acceso indirecto, historia Git, índices, procesos hijos, volcado de memoria/logs, secreto inyectado a runtime, y necesidad de denegación técnicamente verificable.

**Decisiones expresamente reservadas para después de esta especificación**

11. Qué se va a implementar exactamente primero (MVP/harness mínimo/proyecto piloto), prioridades de implementación y fases de construcción.
12. Lenguaje(s), stack, infraestructura, bases de datos, colas, formatos de APIs, orquestadores, adaptadores y estructura física del harness de referencia.
13. Esquemas finales y serialization de Agent Result, Context Packet, checkpoint, configuración y decisiones; los contratos **conceptuales** sí están acordados.
14. Qué herramientas y proveedores concretos integrará inicialmente una implementación (modelos, editor, Skills, MCP, contenedores, CI, test runner, navegadores).
15. Cómo automatizar/validar mecánicamente la conformidad en el harness particular y cómo instrumentar métricas y aprendizaje de estimaciones.
16. Plan de pilotaje, métricas de éxito, comparadores y umbrales empíricos para confirmar o revisar la v0.1.

### 17.4 Criterio de cierre de este documento

Esta consolidación podrá declararse **revisada/aprobada por el humano** después de comprobar que:

- No falta ninguna decisión material tomada en las conversaciones disponibles.
- No se presenta como ratificado algo que se había aceptado sólo de momento.
- No se introdujeron decisiones de implementación disfrazadas de obligaciones normativas.
- Cada regla fundamental tiene ubicación canónica, sin contradicciones entre apartados.
- Los asuntos genuinamente no resueltos permanecen visibles y no bloquean escribir lo ya decidido.

**Aprobación documental no implica autorización para desarrollar, instalar, acceder a secretos, publicar, desplegar ni seleccionar unilateralmente una arquitectura de harness.** La etapa de decidir qué construir se abrirá explícitamente más adelante.
