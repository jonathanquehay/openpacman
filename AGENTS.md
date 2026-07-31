# AGENTS.md

Pac-Man en vanilla JS (sin build, sin dependencias, sin tests). Proyecto de
aprendizaje de spec-driven development.

## Ejecutar / verificar
- No hay npm/lint/tests. Abre `src/index.html` en el navegador; verifica jugando con las flechas.
- Criterio de sanity: consola sin errores y partida jugable.

## Arquitectura
- Scripts clásicos (no ES modules) cargados por orden en `src/index.html` (crítico):
  `maze.js` → `game.js` → `render.js` → `main.js`.
- Los módulos se comunican vía globals (`window.MAZE`, `window.createGame`, `window.update`, `window.draw`).
  Al añadir un `<script>`, insértalo antes de quien lo consume.
- Grid (maze.js): `1`=pared, `2`=dot, `3`=puerta de la pen, `0`=vacío. 28x31 celdas, túnel en fila 14.
- `game.grid` es una copia por partida de `MAZE`; nunca mutar `MAZE` (pristino).
- Movimiento alineado a celdas: velocidades como fracción de celda/frame (pacman 0.125, ghost 0.1).

## Convenciones
- Comentarios y textos de UI en español; mantener el estilo de los archivos existentes.
- Cada cambio debe dejar el juego jugable (no hay tests).

## Workflow (spec-driven)
- Las features se especifican con `/spec` (guía en `.agents/skills/spec/`) e implementan con `/spec-impl`,
  que crea la rama `spec-NN-slug` por spec.
- Skills versionados en `skills-lock.json` (origen: `klerith/fernando-skills`).
- `specs/` aún no existe: `/spec` creará `specs/.spec-config.yml` (AutoCreateBranch: true por defecto).
- `/spec-impl` solo implementa specs en estado Aprobado/Approved.
