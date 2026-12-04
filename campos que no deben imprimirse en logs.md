# Campos que no deben imprimirse en logs

En un repositorio público los logs de Actions los puede leer cualquier persona con sesión en GitHub.

| Campo | Motivo |
|---|---|
| `secrets.*` (cualquier valor) | Es información sensible. GitHub enmascara la coincidencia exacta con `***`, pero no una versión transformada (base64, troceada, invertida). |
| `github.token` y `secrets.GITHUB_TOKEN` | Credencial de la ejecución, con los permisos del bloque `permissions`. |
| `toJSON(secrets)`, `toJSON(github)` | Vuelcan el objeto entero; `github` contiene `token` y el evento completo. |
| `toJSON(env)`, `env`, `printenv`, `set` | Las variables de entorno pueden contener secretos asignados en pasos o jobs. |
| `github.event` completo | Incluye datos personales (nombres y correos de autores de commits) y texto escrito por terceros. |
| `github.actor`, `github.triggering_actor` | Identifican a una persona. No son secretos, pero en las salidas entregadas se evitan. |
| `github.event.pull_request.title` / `body`, `head_commit.message`, nombres de rama | No son secretos, pero **no son de confianza**: nunca interpolarlos con `${{ }}` dentro de `run:`. Pasarlos por `env:`. |
| `steps.*.outputs.*` y `needs.*.outputs.*` derivados de un secreto | Pueden arrastrar el valor sin enmascarar. |
| Claves privadas, ficheros de credenciales (`~/.ssh`, `~/.aws`) | No hacer `cat` ni `echo` de ellos. |

## Lo que sí imprime el diagnóstico (lista blanca)

`github.repository`, `github.event_name`, `github.ref_name`, `github.sha` (7 caracteres), `github.workflow`,
`github.run_number`, si el actor es un bot, `runner.os`, `runner.arch`, `job.status`,
`needs.preparar.outputs.entorno`, `env.PROYECTO`, `env.JOB_ENV`, `vars.SALUDO` y, del secreto
`TOKEN_DEMO`, solo si está configurado o no.

`vars.*` no se enmascara: no debe contener nada sensible.
