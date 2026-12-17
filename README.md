# FHNW Room Reservator

> 🇩🇪 Deutsche Version: [weiter unten](#deutsch)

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

---

<a id="deutsch"></a>

# Deutsche Version

Eine interaktive Kommandozeilen-Anwendung für Studierende und Mitarbeitende der FHNW, um geeignete Raumreservationen zu finden, zu buchen, anzuzeigen und zu stornieren. Die Anmeldung erfolgt über die offizielle [Raumreservations-Website der FHNW](https://raum.fhnw.ch); danach wird die zugehörige Evento-API genutzt.

## Voraussetzungen (Deutsch)

- Node.js 18 oder neuer
- Ein FHNW-Konto, mit dem du dich unter `raum.fhnw.ch` anmelden kannst
- Eine Internetverbindung

## Schnellstart

Klone oder lade dieses Repository herunter und öffne ein Terminal im Projektordner.

> [!TIP]
> Du kannst nach der Anmeldung eine KI (zum Beispiel Claude oder ChatGPT) nutzen und sie bitten, für dich einen Raum an einem bestimmten Ort, zu einer bestimmten Zeit, an einem bestimmten Tag und für eine bestimmte Anzahl Personen zu buchen.

### Windows PowerShell

```powershell
npm.cmd install
npx.cmd playwright install chromium
npm.cmd start
```

Falls `npm` oder `npx` durch die PowerShell-Ausführungsrichtlinie blockiert wird, verwende `npm.cmd` und `npx.cmd`, wie oben gezeigt. Dafür musst du die Ausführungsrichtlinie nicht ändern.

### Bash (macOS, Linux, Git Bash oder WSL)

```bash
npm install
npx playwright install chromium
npm start
```

Beim ersten Start öffnet sich Chromium, damit du dich mit deinem FHNW-Konto anmelden kannst. Kehre nach der erfolgreichen Anmeldung zum Terminal zurück und nutze das interaktive Menü.

## Anwendung verwenden

Im Hauptmenü kannst du:

- **Raum reservieren:** Campus, Datum, Startzeit und Dauer wählen; danach einen verfügbaren Raum auswählen und die Reservation bestätigen.
- **Meine Reservationen:** laufende und kommende Reservationen anzeigen, eine verlängern, wenn der Raum frei ist, oder stornieren, wenn der FHNW-Dienst sie als stornierbar markiert.
- **Buchungen von heute & morgen teilen:** deine bestätigten Buchungen für heute und morgen erneut in den Teams-Chat senden, z. B. wenn die ursprüngliche Nachricht nicht mehr sichtbar ist.
- **Benachrichtigungs-Einstellungen:** einen Microsoft-Teams-Webhook und Kontakte festlegen, damit deine Gruppe über neue Buchungen informiert wird.
- **Beenden:** die Anwendung schliessen.

Verwende **Zurück** in Auswahllisten oder **Esc** in Textfeldern, um zum vorherigen Schritt zurückzukehren. Mit Enter übernimmst du den angezeigten Wert; wenn du einen neuen Wert eingibst, ersetzt er den alten.

Um eine Reservation zu verlängern, wähle sie unter **Meine Reservationen**, dann **Reservation verlängern** und anschliessend **Davor** oder **Danach**. Die Anwendung lädt den Belegungsplan des gewählten Raums und zeigt die längste verfügbare Zusatzdauer, maximal 16 Stunden. Bei Bedarf gibst du eine kürzere Dauer ein und bestätigst. Eine Verlängerung erstellt eine separate Reservation mit demselben Titel und derselben Personenzahl. Endet die ursprüngliche Buchung zwischen zwei Viertelstunden, beginnt eine Verlängerung danach zur nächsten Viertelstunde; die Bestätigung zeigt die daraus entstehende Lücke.

Das Erstellen, Verlängern und Stornieren von Reservationen ändert echte FHNW-Daten. Die Anwendung fragt vor jeder Aktion nach einer Bestätigung.

## Browser-Erweiterung (Chrome, Edge, Brave)

Der Ordner `browser-extension/` enthält eine Chrome-Erweiterung, mit der du die alltäglichen Aufgaben direkt aus der Symbolleiste erledigen kannst: freien Raum finden, buchen sowie deine kommenden Reservationen anzeigen oder stornieren. Sie benötigt weder Node.js noch ein Terminal.

1. Öffne `chrome://extensions` (oder `edge://extensions`) und aktiviere den **Entwicklermodus**.
2. Klicke auf **Entpackte Erweiterung laden** und wähle den Ordner `browser-extension` dieses Repositorys.
3. Klicke auf das Symbol der Erweiterung in der Symbolleiste. Sie meldet dich in einem Hintergrund-Tab über `raum.fhnw.ch` an. Falls du noch nicht bei der FHNW angemeldet bist, melde dich in diesem Tab an; er schliesst sich danach automatisch.

Die Erweiterung spricht mit derselben Evento-API wie die CLI und hält sich an dieselben Zeitregeln (Start in 15-Minuten-Schritten; Ende als `HH:mm` oder als Dauer wie `90m`). Der API-Token wird nur im Arbeitsspeicher gehalten und ist nach dem Schliessen des Browsers weg. Buchen und Stornieren ändern echte FHNW-Daten; beides verlangt vorher eine Bestätigung. Verlängerungen und Teams-Benachrichtigungen gibt es vorerst nur in der CLI.

## Buchungsbenachrichtigungen (Microsoft Teams)

Nach einer erfolgreichen Buchung kann die Anwendung Raum und Zeit in einen Teams-Gruppenchat senden:

1. Füge in Teams die App **Workflows** zu deinem Gruppenchat hinzu und erstelle daraus einen Flow mit der Vorlage zum Senden von Webhook-Benachrichtigungen in einen Chat. Kopiere die Webhook-URL, die dir angezeigt wird.
2. Öffne in der Anwendung **Benachrichtigungs-Einstellungen → Teams-Webhook festlegen**, füge die URL ein und verwende danach **Testnachricht senden**.

Jede spätere Buchung, einschliesslich der zusätzlichen Zeit aus einer Verlängerung, wird automatisch gesendet. Um deine bestätigten Buchungen für heute und morgen erneut zu senden, verwende im Menü **Buchungen von heute & morgen teilen** oder führe `npm run share` aus, um sie ohne weitere Abfragen zu senden. Ist kein Webhook gesetzt oder schlägt das Senden fehl, öffnet die Anwendung stattdessen einen Teams-Chat mit deinen gespeicherten Kontakten und einer vorausgefüllten Nachricht; du musst dann nur noch auf Senden drücken. Kontakte fügst du unter **Benachrichtigungs-Einstellungen → Kontakt hinzufügen** hinzu.

Die Einstellungen werden pro Benutzer in `notify.json` neben den Sitzungsdaten gespeichert (siehe unten). Jede Person, die die Webhook-URL kennt, kann in den Chat schreiben. Teile sie daher nur mit Personen aus diesem Chat.

## Befehle

Führe diese Befehle im Wurzelverzeichnis des Repositorys aus.

| Befehl | Zweck |
| --- | --- |
| `npm start` | Startet die interaktive Anwendung aus dem TypeScript-Code. |
| `npm run start:test` | Startet im Testmodus: Es gehen keine Anfragen an FHNW oder Teams (siehe unten). |
| `npm run login` | Öffnet den Browser-Anmeldevorgang und erneuert die gespeicherte Anmeldesitzung. |
| `npm run dev` | Startet die Anwendung im Watch-Modus für die Entwicklung. |
| `npm run build` | Prüft die Typen und kompiliert die Anwendung nach `dist/`. |
| `npm run share` | Sendet alle bestätigten Buchungen für heute und morgen erneut an Teams, ohne Menü. |
| `npm run sniff` | Entwicklerwerkzeug: Öffnet die FHNW-Raumwebsite und zeichnet den Evento-API-Verkehr für die Analyse der Endpunkte auf. |

In PowerShell-Umgebungen, in denen `npm` blockiert ist, ersetze `npm` durch `npm.cmd` (z. B. `npm.cmd run build`).

### Testmodus

Verwende den Testmodus, um die Anwendung oder eine Funktion, an der du arbeitest, auszuprobieren, ohne echte Daten zu verändern. Starte ihn mit `npm run start:test` oder füge `--test` (Alias `--dry-run`) zu einem beliebigen Befehl hinzu, z. B. `npx tsx src/index.ts --test --share`. Die Umgebungsvariable `ROOMRESERVE_TEST_MODE=1` hat dieselbe Wirkung.

Im Testmodus überspringt die Anwendung die Browser-Anmeldung und beantwortet jeden Evento-API-Aufruf mit Fake-Räumen und Fake-Reservationen, die im Speicher gehalten werden. Buchungen, Verlängerungen und Stornierungen verändern nur diese Fake-Daten. Teams-Nachrichten, geöffnete Chat-Links und Benachrichtigungs-Einstellungen werden weder gesendet noch gespeichert. Jede Anfrage, die etwas hätte verändern sollen, wird oben auf dem Bildschirm angezeigt und in `test-mode.log` im Datenordner angehängt.

`npm run sniff` kann Request-Header und persönliche Reservationsdaten erfassen. Behandle die Ausgabe als vertraulich und teile oder committe sie nicht.

## Den Befehl `roomreserve` lokal installieren

Das Projekt stellt für die lokale Entwicklung zusätzlich den Befehl `roomreserve` bereit. Baue das Projekt zuerst und verknüpfe es anschliessend mit npm.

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

Der Befehl führt die kompilierte Anwendung aus `dist/` aus. Nach Änderungen am Quellcode musst du erneut bauen. Um die lokale Verknüpfung später zu entfernen, führe `npm unlink --global roomreservator` aus.

## Sitzungsdaten und Datenschutz

Damit bei jedem Start keine erneute Browser-Anmeldung nötig ist, speichert die Anwendung ihre Anmeldesitzung ausserhalb dieses Repositorys:

- Windows: `%APPDATA%\\roomreservator`
- Andere Systeme: `$HOME/.config/roomreservator`

Diese Dateien können Authentifizierungs-Token, Browser-Cookies, die Teams-Webhook-URL und – bei Verwendung des Sniffers – API-Request- und Response-Daten enthalten. Halte sie privat und committe oder teile sie nie.

## Entwicklungshinweise

- `npm run sniff` ist für die Untersuchung der API gedacht; das veraltete Skript `discover` wurde entfernt, weil seine Option nicht implementiert war.
- Führe nach Codeänderungen `npm test` aus, um zu bauen und die automatisierten Tests laufen zu lassen.
