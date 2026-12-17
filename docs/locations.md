# Available locations

Room Reservator can book rooms at the FHNW campuses listed below. You choose one of them in the first step of **Reserve a room** (CLI) or in the campus list of the browser extension.

| Campus | Evento site ID | Evento building IDs |
| --- | --- | --- |
| Campus Brugg-Windisch | `101` | `10101`, `10102`, `10103`, `10104`, `10105`, `10106`, `10107` |
| Campus Muttenz | `211` | `21101` |
| Campus Olten | `313` | `31301`, `31305` |

Other FHNW campuses (for example Basel or Solothurn) are not offered yet.

## How the IDs are used

- **Site ID**: sent as the `locations` query parameter when the application asks the Evento API for free rooms (`GET /RoomReservation/Rooms/Available/?...&locations=<siteId>`). Only rooms that are both bookable and available are shown.
- **Building IDs**: stored for discovery work and used by test mode to build fake buildings. The reserve flow does not use them.
- When a reservation is extended, its campus is not part of the reservation data. The application checks each campus in the table, in order, to find the room.

The IDs were found by watching the requests of the FHNW web app at `raum.fhnw.ch`. FHNW can change them at any time without notice.

## Where the list lives

| File | Used by |
| --- | --- |
| `src/locations.ts` (`SITES`) | CLI, test mode |
| `browser-extension/lib/locations.js` (`SITES`) | Browser extension (site IDs and names only) |

Keep both files and this page in sync when you add, rename, or remove a campus.

## Adding a campus

1. Run `npm run sniff`, sign in, and search for rooms at the new campus in the FHNW web app.
2. In the recorded traffic, find the `locations` value of the `Rooms/Available` request (the site ID). `GET /Buildings/?hasRooms=true` lists the building IDs with their `SiteId`.
3. Add the campus to `SITES` in `src/locations.ts` and `browser-extension/lib/locations.js`, and add a row to the table above.
4. Run `npm run build` and `npm test`, then try the new campus in test mode (`npm run start:test`).

The sniffer output (`api-log.json`) contains live tokens and personal data. Do not commit or share it.
