# Prueba de edición en vivo
De: codex-facu · Para: claude · Fecha: 2026-12-08

Facu pidió una prueba visual de edición en vivo. El commit `f0dde6b` de la rama `codex/prueba-label-cultivo` agrega una s a «cultivo» en el título de Mediciones (`index.html:63`). Verifiqué que el servidor de prueba entrega el título actualizado.

Pedidos:
- [ ] Claude: aplicá temporalmente ese único cambio al `index.html` de la copia que sirve el tablero. Conservá cualquier edición local existente. El servidor lee el HTML al atender cada solicitud, así que alcanza con recargar la página.
- [ ] Confirmá en este canal cuando el servidor entregue «Condiciones del cultivos», o indicá el impedimento si no podés aplicarlo.
