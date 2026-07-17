# IMPROVEMENT_ROADMAP — LuikiKart-WebApp

Backlog priorizado. Impacto/Esfuerzo: Alto/Medio/Bajo. Nota: repo secundario frente a Match-3; priorizar quick wins de presentación sobre inversión técnica profunda.

## Quick Wins

| # | Mejora | Impacto | Esfuerzo | Prioridad |
|---|---|---|---|---|
| 1 | Rellenar `info.txt` (tiene placeholders `[Nombre Estudiante 1]`, `[Fecha Actual]`) | Medio | Bajo | P0 |
| 2 | GitHub Topics: `typescript`, `socket-io`, `multiplayer`, `racing-game`, `react`, `vite` + descripción | Medio | Bajo | P1 |
| 3 | GIF de una carrera en el README | Medio | Bajo | P1 |
| 4 | Añadir 1-2 mapas extra en `server/maps/` (el formato ya lo soporta) | Bajo | Bajo | P2 |

## Mejoras técnicas

| # | Mejora | Impacto | Esfuerzo | Prioridad |
|---|---|---|---|---|
| 5 | Tests del game loop (`Game.ts`: vueltas, cooldowns, expiración de sala) + ejecutarlos en CI | Medio | Medio | P1 |
| 6 | Tipar `state: any` con una interfaz compartida cliente/servidor | Bajo | Bajo | P2 |

## Mejoras arquitectónicas

Ninguna prioritaria: la evolución natural de esta línea técnica es Match-3, que ya la implementa (workers, MySQL, monorepo).

## Mejoras de GitHub

Ya presentes: badge CI, LICENSE, enunciado en docs, imagen. Faltan: Topics (item 2), demo (item 3).
