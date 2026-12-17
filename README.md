# FHNW Room Reservator

An interactive command-line application for FHNW students and staff to find, reserve, view, and cancel eligible room reservations. It signs in through the official [FHNW room reservation website](https://raum.fhnw.ch) and uses the associated Evento API.

## Requirements

- Node.js 18 or newer
- An FHNW account that can sign in at `raum.fhnw.ch`
- An internet connection

## Quick start

Clone or download this repository, then open a terminal in its folder.

> [!TIP]
> You can use an AI agent (like Claude or ChatGPT) after completing authentication and ask them to do a booking for you at a given location, time, day, and for how many people.

### Windows PowerShell

```powershell
npm.cmd install
npx.cmd playwright install chromium
npm.cmd start
```

If `npm` or `npx` is blocked by your local PowerShell execution policy, use `npm.cmd` and `npx.cmd` as shown above. This does not require changing the execution policy.

### Bash (macOS, Linux, Git Bash, or WSL)

```bash
npm install
npx playwright install chromium
npm start
```

On the first start, Chromium opens so that you can sign in with your FHNW account. After successful sign-in, return to the terminal and use the interactive menu.

## Using the application

The main menu lets you:

- **Reserve a room:** choose a campus, date, start time, and duration; then select an available room and confirm the reservation.
- **My reservations:** view ongoing and upcoming reservations, extend one when the room is available, or cancel it when the FHNW service marks it as cancellable.
- **Share today's & tomorrow's bookings:** post your confirmed bookings for today and tomorrow into the Teams chat again, for example when the original message has scrolled out of sight.
- **Notification settings:** set a Microsoft Teams webhook and contacts so your group is told about new bookings.
- **Exit:** close the application.

You can reserve rooms at Campus Brugg-Windisch, Campus Muttenz, and Campus Olten. See [docs/locations.md](docs/locations.md) for the full list with Evento IDs and how to add a campus.

Use **Back** in selection lists or **Esc** in text fields to return to the previous step. Enter keeps the shown value; typing a new value replaces it.

To extend a reservation, select it under **My reservations**, choose **Extend reservation**, then choose **Before** or **After**. The application fetches the selected room's occupancy schedule and shows the longest available additional duration, up to 16 hours. Enter a shorter duration if wanted, then confirm. An extension creates a separate reservation with the same title and number of persons. If the original booking ends between quarter hours, an extension after it starts at the next quarter hour; the confirmation shows the resulting gap.

Creating, extending, and cancelling reservations changes real FHNW data. The application asks for confirmation before each action.

## Browser extension (Chrome, Edge, Brave)

The `browser-extension/` folder holds a Chrome extension that does the everyday tasks from the toolbar: find a free room, book it, and view or cancel your upcoming reservations. It needs no Node.js and no terminal.

1. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
2. Click **Load unpacked** and choose the `browser-extension` folder of this repository.
3. Click the extension's toolbar icon. It signs in through `raum.fhnw.ch` in a background tab. If you are not signed in to FHNW yet, log in in that tab; it closes by itself afterwards.

The extension talks to the same Evento API as the CLI and follows the same time rules (start in 15-minute steps; end as `HH:mm` or a duration such as `90m`). It keeps the API token in memory only, so it is gone when the browser closes. Booking and cancelling change real FHNW data; both ask for confirmation first. Extending reservations and Teams notifications are only in the CLI for now.

## Booking notifications (Microsoft Teams)

After a successful booking, the application can post the room and time into a Teams group chat:

1. In Teams, add the **Workflows** app to your group chat and create a flow from the template for posting webhook alerts to a chat. Copy the webhook URL it gives you.
2. In the application, open **Notification settings → Set Teams webhook**, paste the URL, then use **Send test message**.

Every later booking, including an extension's additional time, is posted automatically. To post your confirmed bookings for today and tomorrow again, use **Share today's & tomorrow's bookings** in the menu, or run `npm run share` to send them all without any prompts. If no webhook is set, or posting fails, the application instead opens a Teams chat with your saved contacts and a pre-filled message; you only press Send. Add contacts under **Notification settings → Add contact**.

Settings are stored per user in `notify.json` next to the session data (see below). Anyone who has the webhook URL can post into the chat, so share it only with people in that chat.

## Commands

Run these commands from the repository root.

| Command | Purpose |
| --- | --- |
| `npm start` | Start the interactive application from TypeScript. |
| `npm run start:test` | Start in test mode: no requests reach FHNW or Teams (see below). |
| `npm run login` | Open the browser login flow and refresh the saved sign-in session. |
| `npm run dev` | Start the application in watch mode for development. |
| `npm run build` | Type-check and compile the application to `dist/`. |
| `npm run share` | Post all confirmed bookings for today and tomorrow to Teams again, without the menu. |
| `npm run sniff` | Developer tool: open the FHNW room website and record Evento API traffic for endpoint investigation. |

In PowerShell environments where `npm` is blocked, replace `npm` with `npm.cmd` (for example, `npm.cmd run build`).

### Test mode

Use test mode to try the application, or a feature you are building, without changing real data. Start it with `npm run start:test`, or add `--test` (alias `--dry-run`) to any command, for example `npx tsx src/index.ts --test --share`. Setting the environment variable `ROOMRESERVE_TEST_MODE=1` has the same effect.

In test mode the application skips the browser login and answers every Evento API call from fake rooms and reservations kept in memory. Bookings, extensions and cancellations only change that fake data. Teams messages, opened chat links and notification settings are not sent or saved. Each request that would have changed something is shown at the top of the screen and appended to `test-mode.log` in the data folder.

`npm run sniff` can capture request headers and personal reservation data. Treat its output as sensitive and do not share or commit it.

## Install the `roomreserve` command locally

The project also provides a `roomreserve` command for local development. Build the project first, then link it with npm.

### Windows PowerShell

```powershell
npm.cmd run build
npm.cmd link
roomreserve
```

### Bash

```bash
npm run build
npm link
roomreserve
```

The command runs the compiled application in `dist/`. Run the build again after changing source files. To remove the local link later, run `npm unlink --global roomreservator`.

## Session data and privacy

To avoid requiring a browser login on every run, the application stores its sign-in session outside this repository:

- Windows: `%APPDATA%\\roomreservator`
- Other systems: `$HOME/.config/roomreservator`

These files can contain authentication tokens, browser cookies, the Teams webhook URL, and—when using the sniffer—API request and response data. Keep them private and never commit or share them.

## Development notes

- `npm run sniff` is intended for API investigation; the obsolete `discover` script was removed because its option was not implemented.
- After code changes, run `npm test` to build and run the automated tests.
