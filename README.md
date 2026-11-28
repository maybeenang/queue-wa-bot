# queue-wa-bot

**Bot WhatsApp sistem antrian (queue)** — mengelola antrian percakapan antara user dan admin CS melalui WhatsApp, dengan allocasi admin, timeout, dan warning otomatis. Dibangun dengan TypeScript, `whatsapp-web.js`, Prisma + SQLite.

## Fitur

- Antrian otomatis: user masuk queue, dialokasikan ke admin yang tersedia
- Timeout respons user (default 300 detik, configurable) + warning sebelum timeout
- Status layanan online/offline (`AdminState`)
- Background service untuk pengecekan periodik
- Graceful shutdown (SIGINT) — cleanup background task & koneksi DB
- Logging terstruktur dengan level configurable
- Process management via PM2 (`ecosystem.config.cjs`)

## Teknologi

| Komponen | Teknologi |
|---|---|
| Bahasa | TypeScript |
| WhatsApp | whatsapp-web.js |
| Database | SQLite via Prisma |
| Logging | winstone/pino-class logger (lihat `src/core/logger.ts`) |
| Process | PM2 |

## Prasyarat

- Node.js 18+
- Google Chrome/Chromium (dependensi puppeteer)

## Instalasi

```bash
pnpm install       # atau npm install
cp .env.example .env
```

Konfigurasi `.env`:

```env
LOG_LEVEL=debug
NODE_ENV=development
DATABASE_URL="file:./prisma/dev.db"
USER_RESPONSE_TIMEOUT_SECONDS=300
```

Migrasi database:

```bash
npx prisma migrate dev
```

## Menjalankan

```bash
npm run dev        # development
npm start          # production (dari src/index.ts / dist)
# atau via PM2:
pm2 start ecosystem.config.cjs
```

Scan QR code di terminal untuk login WhatsApp.

## Skema Database (ringkas)

- `Admin` — daftar admin CS (nama unik)
- `QueueItem` — user dalam antrian (userId, admin yang ditugaskan, status timeout)
- `AdminState` — status layanan (online/offline)

## Catatan

- **Bukan official WhatsApp API** — risiko banned nomor ada pada penggunaan automation ini

## Lisensi

Tidak ada lisensi yang dideklarasikan.
