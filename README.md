# Bank Transfer Success Rate & Settlement Time API

Measures how reliable Nigerian banks are for incoming transfers. The service sends small real test transfers (NGN 100) through the Flutterwave API, listens for Flutterwave's transfer webhooks, and works out, per bank, the **success rate** and the **average settlement time** (from initiation to confirmation).

## How it works

1. **Send test transfers.** `GET /app/transfer` initiates a NGN 100 transfer to a test account at each bank and stores the initiation time in MongoDB.
2. **Receive the outcome.** Flutterwave calls `POST /app/webhook` when each transfer completes. The handler records the status and confirmation time and computes that transfer's settlement time in minutes.
3. **Update bank stats.** For each bank, the latest transfers are aggregated into a success rate (%) and an average settlement time, stored once per run in a `bank` collection.
4. **Read the results.** `GET /app/` returns the current figures for every bank.
5. **Scheduling.** A Netlify scheduled function (`functions/run-job.js`, daily cron) triggers a new round of transfers, so the figures stay fresh without manual runs.

```
scheduler ──> /app/transfer ──> Flutterwave Transfer API
                                        │
MongoDB <── /app/webhook <──────────────┘   (status + confirmation time)
   │
   └──> /app/  (success rate + settlement time per bank)
```

## Stack

- Node.js, Express, `serverless-http`
- MongoDB with Mongoose (`transfer` and `bank` models)
- Flutterwave Node SDK (transfers) and webhooks
- Netlify Functions (scheduled job), Docker and Fly.io for the API

## Run locally

```bash
npm install
# .env
#   DB_USER=...  DB_PASSWORD=...  DB_NAME=...
#   FLUTTER_PUBLIC_KEY=...  FLUTTER_SECRET_KEY=...
npm run start          # node server.js on port 3000
```

Transfers move real money, so use a Flutterwave test key (or small amounts) while experimenting.

## Project layout

```
functions/
  app.js                  Express app and routes (/app/, /app/transfer, /app/webhook)
  run-job.js              scheduled function that triggers a transfer round
  controller/             transfer, bank and database logic
  model/                  Mongoose schemas
server.js                 local/Fly.io entry point
Dockerfile, fly.toml      container deployment
netlify.toml              Netlify functions and schedule
```
