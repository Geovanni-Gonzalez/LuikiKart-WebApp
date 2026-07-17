# TECHNICAL_REVIEW — LuikiKart-WebApp

Fecha de revisión: 2026-07-16
Método: análisis estático, enunciado (`docs/Proyecto Programado 4 luiKi Kart.md`, IC-4700), CI y git. Sin ejecución en esta pasada.

## 1. Comprensión del proyecto

Juego web de carreras multijugador en tiempo real (~1,130 LOC TypeScript): cliente React/Vite/Tailwind y servidor Express + Socket.IO. El servidor mantiene el game loop (`setInterval`), posiciones, vueltas, ítems con cooldown y ciclo de vida de salas; la pista se carga desde JSON (`server/maps/track1.json`) según exige el enunciado (plano desde archivo). Es el hermano menor de `Match-3` (mismo curso, misma familia técnica).

## 2. Cumplimiento del enunciado

| Requisito | Estado | Evidencia |
|---|---|---|
| Pista tomada de archivo (.txt/.csv/.xml/.json) y representada como matriz | ✅ | `models/Map.ts` → `loadFromFile('track1.json')`; render en `client/components/Grid.tsx` |
| Lobby / salas con jugadores | ✅ | `models/Lobby.ts`, `components/Lobby.tsx` |
| Reglas de partida (vueltas, máx. jugadores, cierre por inactividad de 3 min) | 🟦 | `models/Game.ts` (comentario cita el requisito y lo implementa con timeout) |
| Interfaz web funcional | 🟦 | 4 componentes React + estado por sockets |

## 3. Fortalezas

1. Modelado OO limpio del dominio (`Game`, `Player`, `Lobby`, `GameMap`) con tipos de estado discriminados (`'waiting' | 'starting' | 'active' | 'finished'`).
2. Trazabilidad requisito→código: comentarios citan el enunciado donde se implementa (buena señal para evaluadores).
3. i18n en cliente (`LanguageContext`, `locales/translations.ts`) — no exigido por el enunciado.

## 4. Debilidades y riesgos

| Hallazgo | Severidad | Nota |
|---|---|---|
| Sin tests (0 archivos) y CI solo build | Media | El proyecto hermano (Match-3) sí tiene suite |
| `info.txt` con placeholders sin rellenar (`[Nombre Estudiante 1]`) | Baja | Inconsistencia de entrega visible |
| `state: any` en el callback de actualización | Baja | Tipar con interfaz compartida |
| Un solo mapa (`track1.json`) | Baja | El enunciado sugiere múltiples pistas |

## 5. Evaluación profesional

- Nivel demostrado: **Junior+**. Proyecto correcto y legible pero pequeño, sin pruebas y con menor alcance que Match-3.
- Rol en el portafolio: **refuerza** (Socket.IO, TS full-stack, React) lo ya evidenciado por Match-3; su valor único es el game loop server-side con física de carrera simple y la carga de mapas desde archivo.

## 6. Recomendaciones

Ver `IMPROVEMENT_ROADMAP.md`. Si hay que priorizar tiempo entre este repo y Match-3, invertir en Match-3.
