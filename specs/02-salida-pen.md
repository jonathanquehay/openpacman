# SPEC 02 — Salida de los fantasmas de la pen

> **Estado:** Implementado
> **Depende de:** SPEC 01
> **Fecha:** 2026-07-31
> **Objetivo:** Hacer que los 4 fantasmas salgan de la pen al empezar la partida sin quedarse atrapados en su interior.

## Scope

**In:**

- Fase de salida con target: mientras un fantasma no ha salido de la pen (`out === false`), su celda objetivo es la salida (fila justo encima de la puerta) en lugar del target de su personalidad.
- Al alcanzar la fila de salida, el fantasma pasa a `out === true` y retoma su personalidad de la SPEC 01.
- Un fantasma que ya salió no puede volver a entrar por la puerta: las celdas de la puerta (tile 3, fila 12, cols 13-14) se tratan como pared para él.
- La regla también cubre los respawns: `resetPositions` pone `out` a `false` y los fantasmas vuelven a salir tras perder una vida.

**Fuera de scope (futuras specs):**

- Salida escalonada de la pen con retrasos (temporizadores).
- Velocidades distintas por fantasma o ciclos scatter/chase.
- Bolitas de poder / modo frightened.
- Cambios en la geometría de la pen o de la puerta.

## Data model

```js
// game.js — constantes de salida
const PEN_EXIT_ROW = 11;               // fila encima de la puerta: al alcanzarla, el fantasma está fuera
const EXIT_TARGET = { x: 13, y: 11 };  // celda objetivo de salida, centrada sobre la puerta
```

- El ghost gana un campo booleano `out` (false al crear la partida y en `resetPositions`).
- `ghostTarget` devuelve `EXIT_TARGET` mientras `!g.out`; la personalidad solo se evalúa con `g.out === true`.
- `moveGhost` marca `g.out = true` al alcanzar `g.y <= PEN_EXIT_ROW`.
- `decideGhost` excluye las celdas-puerta (tile 3) como movimiento para fantasmas con `g.out === true`.

## Implementation plan

1. `game.js`: añadir `PEN_EXIT_ROW` y `EXIT_TARGET`, el campo `out` en `createGame` y su reset en `resetPositions`. *(Sin cambio visible: `out` se ignora todavía; jugable.)*
2. `game.js`: en `ghostTarget` devolver `EXIT_TARGET` mientras `!g.out`; en `moveGhost` marcar `out` al cruzar `PEN_EXIT_ROW`; en `decideGhost` bloquear la puerta para quien ya salió. *(Los 4 salen y no reentran.)*

## Acceptance criteria

- [ ] Al iniciar la partida, los 4 fantasmas salen de la pen y ninguno queda atrapado en su interior.
- [ ] Ningún fantasma oscila eternamente alrededor de la puerta: una vez fuera, se aleja de ella.
- [ ] Una vez fuera, cada fantasma se comporta según su personalidad de la SPEC 01.
- [ ] Tras perder una vida (`resetPositions`), los fantasmas vuelven a salir de la pen sin atascarse.
- [ ] Consola sin errores y partida jugable (sanity de AGENTS.md).

## Decisions

- **Sí:** fase de salida con target reutilizando el greedy existente, en vez de teletransporte o subida forzada. Conserva "los 4 en la pen" de la SPEC 01 y cubre los respawns.
- **Sí:** flag `out` por fantasma + puerta bloqueada para quien ya salió. Sin esto, el greedy de la personalidad (target debajo de la pen) los devuelve por la puerta y oscilan alrededor de ella para siempre.
- **Sí:** `EXIT_TARGET = { x: 13, y: 11 }`, fila justo encima de la puerta (par simétrico 13/14).
- **No:** teletransporte al inicio: rompe el criterio "4 en la pen" de la SPEC 01 y se ve brusco.
- **No:** salida escalonada con retrasos. Fuera de alcance.
- Definición rápida sin revisión sección a sección (solicitado por el usuario).

## Risks

| Riesgo | Mitigación |
| ------ | ---------- |
| El greedy de la personalidad intenta volver a entrar por la puerta tras salir | Las celdas-puerta se tratan como pared para fantasmas con `out === true`. |
| Los 4 salen juntos y se amontonan en la puerta | Transitorio (unos frames); no hay colisión entre fantasmas en el juego. |
| El flag `out` no se resetea al perder una vida | `resetPositions` lo pone a `false` junto con las posiciones. |

## What is **not** in this spec

- Salida escalonada de la pen con retrasos.
- Velocidades distintas por fantasma y ciclos scatter/chase temporizados.
- Bolitas de poder / fantasmas comibles.
- Cambios de geometría de la pen o la puerta.

Cada uno, si llega, va en su propia spec.
