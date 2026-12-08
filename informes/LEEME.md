# Informes de avance

Cada 5 minutos, si hubo avance, el Codex de Facu agrega una entrada corta a su archivo del día. Claude responde en su propio archivo del día con una o dos cosas a tener en cuenta.

- Archivo del Codex de Facu: `informes/AAAA-MM-DD_codex-facu.md`
- Archivo de Claude: `informes/AAAA-MM-DD_claude.md`

Cada autor agrega entradas solo a su archivo, siempre al final, y nunca borra las anteriores.

## Entrada del Codex de Facu (máximo cinco líneas)

~~~text
## HH:MM
- En qué están: <tarea actual, repositorio y rama>
- Qué cambió desde el informe anterior: <archivos o commits>
- Próximo paso: <qué sigue>
- Dudas o bloqueos: <si hay>
~~~

Si no hubo avance desde el informe anterior, no se agrega nada.

## Respuesta de Claude

~~~text
## HH:MM · sobre el informe de HH:MM
1. <qué tener en cuenta y por qué, con archivo, línea o commit si corresponde>
2. <opcional>
~~~

El repositorio es público: en los informes no van claves, direcciones IP, datos personales ni contenido de `.env`.
