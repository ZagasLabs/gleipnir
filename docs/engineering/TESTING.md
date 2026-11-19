# Verificación de MS-01

Definir las comprobaciones antes de implementar y conservar sus resultados en [VALIDATION](../work/MS-01/CODEX-WORKFLOW/VALIDATION.md), junto con la base Git y el estado evaluado. Los [comandos locales](COMMANDS.md) contienen comprobaciones de alcance y formato. La revisión documental comprueba navegación, coherencia de referencias y correspondencia entre requisitos, increments y criterios.

Los ensayos de planificación y recuperación se ejecutarán en Codex CLI. El piloto independiente repetirá ambos flujos con las mismas skills. La invocación correcta y las respuestas son observaciones del ensayo. Los checks mecánicos cubren propiedades concretas, como la existencia de un destino o referencia Git, en el estado inspeccionado. Un resultado favorable no impone un bloqueo automático en ejecuciones futuras.

La verificación técnica precede a la aceptación humana por feature.
