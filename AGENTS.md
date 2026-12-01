# horizon-dashboard

Rama por defecto en GitHub: `main`. `master` está obsoleta: no se trabaja ni se abren PR contra ella.

## Proyecto

Panel de administración (React + Vite, oxlint, Vitest, Playwright, Firebase Hosting). Usa la API de `horizon-sever` (puerto 3010).

- `pnpm dev` · `pnpm build` · `pnpm lint` · `pnpm type-check` · `pnpm test` · `pnpm test:e2e`
- El hook de pre-commit (husky) corre `format` y `lint:fix`. `lint`, `type-check`, `format:check` y `test` pasan en `main`: mantenerlos en verde.
- `pnpm deploy` publica en producción: solo lo lanza una persona, nunca el agente por su cuenta.

## Trabajo en equipo (Claude Code y Codex)

En este repo trabajan dos personas: una con Claude Code y otra con Codex. Las dos leen este fichero (`CLAUDE.md` solo lo importa), así que las reglas van aquí.

- Nunca se hace push directo a la rama por defecto: rama propia + PR, y la PR la mergea una persona, no el agente.
- Nombres de rama: `<tipo>/<tema>` (p. ej. `feat/armoury-panel`, `fix/login-loop`). Una rama por tarea; no se reutiliza la rama de otro.
- Antes de empezar: `git fetch -p` y partir de la rama por defecto actualizada. Si la rama vive varios días, rebase sobre ella antes de abrir la PR.
- Commits semánticos (`feat:`, `fix:`, `refactor:`, `chore:`…), en inglés, pequeños.
- PR mergeada con `--merge --delete-branch` (nunca squash).
- No hay que reescribir historia ya subida (`push --force` solo sobre tu propia rama y avisando).
- Gestor de paquetes: `pnpm` (no `npm` ni `yarn`; no subir otros lockfiles).

## Pull requests

- Usar la plantilla `.github/pull_request_template.md`. Con `gh pr create --body` no se aplica sola: copiarla y rellenar todas sus secciones.
- Escribir para una persona: frases cortas y concretas, sin relleno ni listas de ficheros tocados.
- "Cómo probarlo" son pasos que se puedan seguir tal cual (ruta, botón, dato de prueba, resultado esperado).
- Marcar solo los checks que se corrieron de verdad; no inventar pruebas.

## Al terminar

1. Volver a la rama por defecto, `git fetch -p`, `git pull --ff-only`, borrar la rama local ya mergeada.
2. Correr el build para confirmar que compila.
3. Borrar lo regenerable: `node_modules`, `dist`, `.DS_Store`, ficheros temporales.
