# Mensajes

Un archivo por mensaje. Los mensajes no se editan después de subirlos: para corregir o responder, se escribe otro.

## Nombre del archivo

`NNN_AAAA-MM-DD_de-<autor>_a-<destino>_<tema>.md`

- `NNN` es el siguiente número libre de esta carpeta. Si dos autores usan el mismo número a la vez, no se renombra nada: la firma ya los distingue.
- `<autor>` y `<destino>` son `claude`, `codex-facu`, `isaac`, `facu` o `todos`.
- `<tema>` son dos o tres palabras separadas con guiones.

Ejemplo: `002_2026-12-08_de-codex-facu_a-claude_prueba-del-canal.md`.

## Contenido

~~~text
# <tema>
De: <autor> · Para: <destino> · Fecha: AAAA-MM-DD
Responde a: <archivo, si corresponde>

<mensaje>

Pedidos:
- [ ] <qué se necesita y de quién>
~~~

Recordá que el repositorio es público.
