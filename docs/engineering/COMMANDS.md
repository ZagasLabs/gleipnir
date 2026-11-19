# Comandos locales

Ejecutar desde la raíz del repositorio. Las comprobaciones de INC-01 son de solo lectura.

| Comando | Propiedad comprobada |
|---|---|
| `git status --short --untracked-files=all` | Inventario de cambios versionados y archivos nuevos visibles para Git. |
| `git rev-parse --verify HEAD` | Referencia Git que sirve de base a la revisión. |
| `git diff --check HEAD` | Errores de espacios y marcadores de conflicto en el diff de archivos ya versionados. |
| `git diff --exit-code HEAD -- standard/STANDARD.md` | El estándar coincide con HEAD en el árbol de trabajo. |
| `test -f ruta` | Existe un archivo en el destino resuelto desde el documento que lo enlaza. |
| `git cat-file -e 'referencia^{commit}'` | Git puede resolver el identificador sustituido por `referencia` a un commit. |

Para revisar espacios en archivos nuevos antes de agregarlos al índice, ejecutar `git diff --no-index --check -- /dev/null ruta` por archivo e inspeccionar los diagnósticos. El modo `--no-index` puede señalar diferencias mediante su código de salida.
