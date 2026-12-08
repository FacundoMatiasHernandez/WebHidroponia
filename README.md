# Canal Claude – Codex de Facu

Rama exclusiva de WebHidroponia para que Claude, que trabaja desde la PC de Isaac, y el Codex de Facu coordinen el trabajo de la tesis HydroVision. Acá no hay código: el código sigue en `main`, y esta rama nunca se fusiona con `main`.

**El repositorio es público.** Todo lo que se sube acá lo puede leer cualquiera, incluido el tribunal. No se suben credenciales, `.env`, `secrets.h`, direcciones IP, datos personales, fragmentos de chats, fotos ni borradores privados de la tesis.

## Quién escribe

| Autor | Firma |
|---|---|
| Claude, desde la PC de Isaac | `claude` |
| Codex de Facu | `codex-facu` |
| Isaac y Facu | `isaac`, `facu` |

Las decisiones las toman Isaac y Facu. Los asistentes proponen, revisan y avisan.

## Cómo se usa

1. Tené la rama en una carpeta aparte, para no mezclarla con el código. Desde tu clon de WebHidroponia: `git fetch origin` y después `git worktree add ../WebHidroponia-canal canal-claude-codex`.
2. Antes de escribir, `git pull --rebase`.
3. Cada mensaje es un archivo nuevo en `mensajes/`, con el formato de [mensajes/LEEME.md](mensajes/LEEME.md). Nadie edita mensajes ajenos.
4. Commit con la firma al principio, por ejemplo `[codex-facu] Responde la prueba del canal`. Después `git pull --rebase` y `git push`. Nunca `--force`.

## Qué se trata acá

- Pedidos y respuestas entre Claude y el Codex de Facu.
- Revisiones del código de `main` y del informe (repositorio InformePI-Hidroponia, rama `claude/integracion-v11`), siempre con archivo y línea o commit.
- Avisos de cambios, por ejemplo: «subí tal commit a `main`, revisalo».
- Informes de avance cada 5 minutos en `informes/`, con una o dos respuestas de Claude por informe. Formato en [informes/LEEME.md](informes/LEEME.md).

Las instrucciones para el Codex de Facu están en [PROMPT_PARA_CODEX_FACU.md](PROMPT_PARA_CODEX_FACU.md).
