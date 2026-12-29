# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Application Overview

This is a real-time log viewer ("Bee Fountain Log") that:
- Listens for UDP messages on port 8889 in the form `<fountain number> <message>`
- Timestamps them on arrival and stores them in a MySQL/MariaDB database
- Broadcasts new entries to connected web clients via WebSocket
- Displays logs in a web interface with a line limit, fountain filter, and historical view

## Architecture

**Backend (`server.js`)**
- Express HTTP server serving static files from `public/` and the REST API
- Socket.io server for real-time updates
- UDP server (Node.js `dgram`) on port 8889
- `mysql2/promise` connection pool; creates the `logs` table at startup if missing, and exits if the database is unreachable
- `console.*` is wrapped so all console output is also appended to `fountainlogger.log`. This is a diagnostic log, not the message store.

**Frontend (`public/index.html`)**
- Single page with embedded CSS and JavaScript, no build step
- Live mode: appends `newLogEntry` events, auto-scrolls when at the bottom, trims the DOM to the line limit
- Historical mode: loads entries from a chosen time and ignores live events until "Return to Live View"
- The fountain filter applies only to fetched logs; live entries are not filtered

**Data Flow**
1. A UDP message arrives and `parseUdpMessage()` splits it at the first space
2. Invalid messages are logged and dropped; text over 1024 characters is truncated
3. The entry is inserted into `logs`
4. If the insert succeeds, the server emits `newLogEntry` with `{ id, timestamp, fountain, message }`
5. Clients in live mode append it

## REST API

- `GET /api/logs/:lines?fountain=N`: last `lines` entries (1-10000), oldest first. Returns `{ entries, count }`.
- `GET /api/logs/from?timestamp=ISO&fountain=N`: entries at or after `timestamp`. Returns `{ entries, count, requestedTimestamp, firstLogTimestamp }`.

## Database

Table `logs` (defined in both `server.js` and `setup-database.sql`; keep them in sync):
- `id` INT AUTO_INCREMENT primary key
- `timestamp` DATETIME(3), indexed
- `fountain` TINYINT(1) UNSIGNED
- `message` VARCHAR(1024)

`setup-database.sql` creates the `FountainLogs` database and the table. The server creates only the table.

## Known Issues

- `/api/logs/:lines` is registered before `/api/logs/from`, so it catches `/from` requests and returns the last 10 entries. The historical view therefore ignores the chosen time.
- `parseUdpMessage()` accepts fountain numbers from -32768 to 32767, but the column holds only 0-255.
- `test-api.js` and `test-timestamp-filter.js` use the old port 3000 and the old field name `integer_value`.

## Common Commands

```bash
npm install
npm start
```

There is no automated test suite; `npm test` is a placeholder.

## Configuration

Settings come from `.env` in the project root. Do not commit it.
- `HTTP_PORT`: web server port, currently 4000; no default in code
- `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_DATABASE`
- `DB_PORT`: default 3306
- `DB_CONNECTION_LIMIT`: optional, default 10

Constants in `server.js`: `UDP_PORT` (8889) and `LOG_FILE` (`fountainlogger.log`).

## Testing

Messages must start with a fountain number. To send one to a local server:
```javascript
const dgram = require('dgram');
const client = dgram.createSocket('udp4');
client.send(Buffer.from('100 Test message'), 8889, 'localhost', () => client.close());
```

`test-multiple-messages.js` also sends to localhost. `test-send.js` and `test-udp.ps1` send to the live host `fountain.bmuth.com`.

## Timestamp Format

The API and WebSocket events send ISO 8601 timestamps. The frontend displays them as `[MM/DD/YYYY, HH:mm:ss]` in the browser's local timezone (24-hour).
