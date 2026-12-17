# How API calls to FHNW are made

All Evento network traffic goes through `apiFetch()` in `src/api.ts`.

- Base URL: `https://eviapi.fhnw.ch/Evento/api2`
- Auth: the `clx-authorization` header, captured from the `raum.fhnw.ch` web app by `src/auth.ts` (CLI) or `browser-extension/background.js` (extension).
- A `401` response throws `AUTH_EXPIRED`. `withAuth()` in `src/index.ts` then logs in again and retries the operation once.
- In test mode (`--test`), `apiFetch()` uses `mockEventoFetch` instead of `fetch`, so nothing leaves the machine.

## Overview

```mermaid
flowchart LR
    UI["src/ui.ts<br/>prompts"] --> IDX["src/index.ts<br/>withAuth()"]
    IDX --> API["src/api.ts<br/>fetchAvailableRooms, createReservation, ..."]
    AUTH["src/auth.ts<br/>login, token cache"] -- "clx-authorization header" --> API
    API --> FETCH{"apiFetch()"}
    FETCH -- "normal" --> EVI[("eviapi.fhnw.ch<br/>/Evento/api2")]
    FETCH -- "test mode" --> MOCK["mockEventoFetch"]
    EVI -- "401" --> RETRY["AUTH_EXPIRED<br/>login again, retry once"]
    RETRY --> IDX
```

## Finding and booking a room

```mermaid
sequenceDiagram
    actor User
    participant CLI as index.ts / ui.ts
    participant Auth as auth.ts
    participant API as api.ts
    participant FHNW as eviapi.fhnw.ch

    User->>CLI: start the app
    CLI->>Auth: authenticate()
    Auth-->>CLI: cached token, or browser login to raum.fhnw.ch
    User->>CLI: campus, start time, duration
    CLI->>API: fetchAvailableRooms(siteId, fromUnix, toUnix)
    API->>FHNW: GET /RoomReservation/Rooms/Available/?availableFrom&availableTo&availableOnly=1&locations
    FHNW-->>API: AvailableRoom[]
    API-->>CLI: rooms with IsBookable && IsAvailable
    User->>CLI: pick room, title, persons, confirm
    CLI->>API: createReservation(roomId, fromISO, toISO, ...)
    API->>FHNW: POST /Reservations/
    FHNW-->>API: 201, empty body, Location header
    API->>FHNW: GET Location, or GET /Reservations/?PersonId&DateTimeFrom
    FHNW-->>API: Reservation
    API-->>CLI: Reservation
```

## Endpoints

| Function | Method and path | Notes |
| --- | --- | --- |
| `fetchBuildings` | `GET /Buildings/?hasRooms=true` | Not used by the main flow. |
| `fetchAvailableRooms` | `GET /RoomReservation/Rooms/Available/?availableFrom&availableTo&availableOnly=1&locations=<siteId>` | Times are Unix seconds. The client keeps only `IsBookable && IsAvailable`. |
| `fetchRoomSchedule` | Same path, plus `designations` and `timespan=300` | One request per local calendar day, because the endpoint returns 500 across midnight. Tries each campus in `SITES`. |
| `createReservation` | `POST /Reservations/` | JSON body with ISO timestamps. Returns `201` with an empty body. |
| `cancelReservation` | `DELETE /Reservations/<id>` | `200` or `204` counts as success. |
| `fetchMyReservations` | `GET /Reservations/?PersonId=<id>&DateTimeFrom=<unix>` | `PersonId` is read from the `id_person` claim in the JWT. |

Campus IDs live in `src/locations.ts`. Response shapes live in `src/types.ts`. Both are reverse-engineered and can change without notice.
