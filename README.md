# Campus Canteen

## Project overview

Campus Canteen is a small Node.js HTTP service that provides health, menu, and
order endpoints.

## Setup

Install Node.js and npm, then run:

```sh
npm install
cp .env.example .env
```

Edit `.env` if you need to change the defaults or configure database/payment
settings. Keep this local file out of Git.

## Environment variables

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Port used by the HTTP server | `3000` |
| `DB_HOST` | Database host configuration | `localhost` |
| `DB_USER` | Database user configuration | None |
| `DB_PASSWORD` | Database password configuration | None |
| `RAZORPAY_KEY_SECRET` | Payment service configuration | None |

The current `npm start` script does not load `.env` automatically. On macOS or
Linux, export its values in the shell before starting the app:

```sh
set -a
. ./.env
set +a
```

## How to run

After setup and exporting the environment variables, start the server:

```sh
npm start
```

The server listens on `http://localhost:3000` by default. It provides
`/health`, `/menu`, and `/orders` endpoints.

## How to test

Run the configured test script:

```sh
npm test
```

Currently, this script is a placeholder that prints “no tests yet” and exits
successfully. To manually check the running server, use:

```sh
curl http://localhost:3000/health
```

The expected response is `{"status":"ok"}`.
