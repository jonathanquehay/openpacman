# SPEC 01 — Cuatro fantasmas con personalidades distintas

> **Estado:** Aprobado
> **Depende de:** —
> **Fecha:** 2026-07-31
> **Objetivo:** Añadir 4 fantasmas con personalidades de movimiento distintas, uno de ellos persiguiendo agresivamente a Pac-Man.

## Scope

**In:**

- Sustituir los 2 fantasmas actuales (`hunter`/`random`) por 4: `blinky`, `pinky`, `inky`, `clyde`.
- Personalidades:
  - **Blinky** (rojo): caza directa — persigue greedily la celda de Pac-Man.
  - **Pinky** (rosa): emboscada — apunta a la celda 4 por delante de Pac-Man según su dirección.
  - **Inky** (cian): impredecible — apunta a una celda calculada con la posición de Blinky y una celda 2 delante de Pac-Man.
  - **Clyde** (naranja): tímido — persigue si está a >8 celdas (Manhattan); si se acerca, huye hacia la esquina inferior-izquierda.
- Persecución **greedy local** (elegir en cada cruce la dirección válida que más reduce la distancia Manhattan al target), sin pathfinding.
- Los 4 dentro de la pen, salida inmediata, misma velocidad (0.1).
- Colores clásicos (rojo/rosa/cian/naranja) reordenando `GHOST_COLORS`.

**Fuera de scope (futuras specs):**

- Bolitas de poder / fantasmas comibles (modo frightened).
- Salida escalonada de la pen con retrasos.
- Velocidades distintas por fantasma o ciclos scatter/chase con temporizadores.
- Pathfinding real (BFS).

## Data model

```js
// maze.js
const GHOST_STARTS = [
  { x: 13, y: 14, kind: 'blinky' }, // rojo — caza directa
  { x: 14, y: 14, kind: 'pinky'  }, // rosa — emboscada (4 celdas delante)
  { x: 13, y: 15, kind: 'inky'   }, // cian — impredecible (vía blinky)
  { x: 14, y: 15, kind: 'clyde'  }, // naranja — tímido
];

// render.js — reordenar a los clásicos
const GHOST_COLORS = [ '#ff0000', '#ffb8ff', '#00ffff', '#ffb852' ];

// game.js — constantes de comportamiento
const PINKY_LOOKAHEAD = 4;                     // celdas por delante de pacman
const INKY_LOOKAHEAD = 2;                      // celda 2 por delante (fórmula de inky)
const CLYDE_SCATTER_DIST = 8;                  // umbral Manhattan de clyde
const CLYDE_SCATTER_TARGET = { x: 1, y: 29 };  // esquina inferior-izquierda
```

- `ghostTarget(game, g)` → celda objetivo según kind; `decideGhost` elige la dirección válida que minimiza la Manhattan hacia ese target (callejón → giro 180).
- Fórmulas: `blinky` = celda redondeada de pacman · `pinky` = pacman + 4·dir, clamp a [0,27]×[0,30] · `inky` = A+(A−B) con A = pacman+2·dir y B = celda de blinky, clamp · `clyde` = pacman si dist>8, si no `CLYDE_SCATTER_TARGET`.
- Los campos del ghost existentes (`x,y,dir,speed,kind`) no cambian.

## Implementation plan

1. `maze.js`: sustituir `GHOST_STARTS` por los 4 kinds. *(Queda jugable: decideGhost los trata por el `else` → aleatorio.)*
2. `game.js`: añadir constantes, `ghostTarget` y reescribir `decideGhost` para los 4 kinds (busca el `blinky` para `inky`); eliminar ramas `hunter`/`random`. *(Personalidades activas.)*
3. `render.js`: reordenar `GHOST_COLORS` a rojo/rosa/cian/naranja. *(Colores clásicos.)*

## Acceptance criteria

- [ ] Al iniciar se ven 4 fantasmas en la pen: rojo, rosa, cian y naranja, todos a la misma velocidad.
- [ ] Los 4 salen de la pen al empezar la partida.
- [ ] Blinky persigue agresivamente (reduce continuamente su distancia Manhattan a Pac-Man).
- [ ] Con Pac-Man avanzando en línea recta, Pinky tiende a situarse ~4 celdas por delante.
- [ ] La trayectoria de Inky no coincide con la de Blinky ni con una línea recta hacia Pac-Man.
- [ ] Clyde persigue estando lejos y se retira hacia la esquina inferior-izquierda cuando Pac-Man se acerca.
- [ ] Consola sin errores y partida jugable (sanity de AGENTS.md).

## Decisions

- **Sí:** 4 personalidades clásicas (blinky/pinky/inky/clyde). Cumple "uno persigue agresivamente" con comportamientos distinguibles.
- **Sí:** greedy local sin BFS. Suficiente, consistente con el repo (sin dependencias), el hunter actual ya lo demuestra.
- **No:** retrasos de salida ni velocidades distintas. Fuera de scope: el contraste lo aporta el comportamiento.
- **No:** bolitas de poder/modo frightened. Merece spec propia (toca colisión, render y estados).
- **Sí:** modelo unificado "target + greedy" reutilizando `decideGhost`, en vez de un motor nuevo.

## Risks

| Riesgo | Mitigación |
| ------ | ---------- |
| Inky con greedy local puede parecer casi aleatorio o quedar lejos | Es su personalidad; targets clamped al grid. |
| Los 4 agolpados en la puerta al salir juntos | Transitorio (unos frames), no rompe jugabilidad. |
| Pinky puede apuntar a una celda-pared | Greedy sigue acercándose a esa celda; efecto "emboscada" se conserva. |

## What is **not** in this spec

- Bolitas de poder / fantasmas comibles.
- Retrasos de salida de la pen.
- Velocidades distintas por fantasma y ciclos scatter/chase temporizados.
- Pathfinding real (BFS).
- Sonidos o efectos.

Cada uno, si llega, va en su propia spec.
