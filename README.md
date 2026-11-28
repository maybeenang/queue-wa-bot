# queue-wa-bot

A **WhatsApp queue system bot** that manages the conversation queue between users and admin/CS agents over WhatsApp, with admin allocation, timeouts, and automatic warnings. Built with TypeScript, `whatsapp-web.js`, Prisma, and SQLite.

## Features

- Automatic queueing: users join the queue and are allocated to an available admin
- User response timeout (default 300 seconds, configurable) with a warning before timeout
- Service online/offline status (`AdminState`)
- Background service for periodic checks
- Graceful shutdown (SIGINT): stops background tasks and disconnects the database
- Structured logging with a configurable level
- Process management via PM2 (`ecosystem.config.cjs`)

## Tech Stack

| Component | Technology |
|---|---|
| Language | TypeScript |
| WhatsApp | whatsapp-web.js |
| Database | SQLite via Prisma |
| Process | PM2 |

## Prerequisites

- Node.js 18+
- Google Chrome/Chromium (puppeteer dependency)

## Installation

```bash
pnpm install       # or npm install
cp .env.example .env
```

Configure `.env`:

```env
LOG_LEVEL=debug
NODE_ENV=development
DATABASE_URL="file:./prisma/dev.db"
USER_RESPONSE_TIMEOUT_SECONDS=300
```

Run migrations:

```bash
npx prisma migrate dev
```

## Running

```bash
npm run dev        # development
npm start          # production
# or via PM2:
pm2 start ecosystem.config.cjs
```

Scan the QR code shown in the terminal to log in to WhatsApp.

## Database Schema (summary)

- `Admin`: list of CS admins (unique name)
- `QueueItem`: users in the queue (userId, assigned admin, timeout state)
- `AdminState`: service status (online/offline)

## Notes

- **Not an official WhatsApp API**. Automation like this carries a risk of the number being banned.

## License

No license declared.
