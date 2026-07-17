# CV_EVIDENCE — LuikiKart-WebApp

This project mostly **reinforces** skills already evidenced by Match-3 (TypeScript full-stack, Socket.IO real-time, React). Use Match-3 as the primary multiplayer evidence; cite this repo only for the items below.

## Unique evidence

| Item | Evidence |
|---|---|
| Server-side game loop (tick-based state updates, item cooldowns, lap tracking, auto-expiring rooms) | `server/src/models/Game.ts` |
| File-driven level design (JSON track → matrix rendering) | `server/src/models/Map.ts`, `server/maps/track1.json`, `client/src/components/Grid.tsx` |
| Client-side i18n with React context | `client/src/contexts/LanguageContext.tsx`, `locales/translations.ts` |

## Optional resume bullet

- Developed a real-time multiplayer kart-racing web game (React + Express + Socket.IO, TypeScript) with a server-authoritative tick-based game loop, JSON-defined tracks rendered as a grid, lap/item mechanics, and auto-expiring game rooms.

## ATS keywords (incremental)

Game loop, tick-based simulation, level design data formats, React context, i18n. (Core stack keywords already covered by Match-3.)
