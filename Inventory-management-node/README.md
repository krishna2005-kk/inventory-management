# Inventory Management API

Express-based backend for the Inventory Management System. The API connects to MongoDB through the project's database configuration and mounts application routes under `/api`.

## Requirements

- Node.js and npm
- MongoDB database
- Local environment configuration (see `.env.example`)

## Setup

From this directory:

```bash
npm ci
```

Copy `.env.example` to `.env` and populate the values with your own development credentials. Keep `.env` private and never commit it.

| Variable | Description |
|---|---|
| `PORT` | HTTP server port (defaults to 5000 in the application) |
| `FRONTEND_URL` | Main frontend origin permitted by CORS |
| `MONGO_URL` | MongoDB connection URI |
| `JWT_SECRET` | Private signing secret for JWTs |
| `EMAIL_HOST` | SMTP server host |
| `EMAIL` | SMTP account |
| `EMAIL_PASS` | SMTP app password/provider credential |
| `RAZORPAY_KEY_ID` | Payment provider key ID |
| `RAZORPAY_SECRET` | Payment provider secret |

## Run

Development mode (auto-restarts with nodemon):

```bash
npm run dev
```

The package's `start` script currently also invokes nodemon. For a production deployment, use a process manager or update the start script to run `node app.js` after validating the deployment environment.

The application defaults to port `5000` and mounts routes at `/api`. Static paths are configured for `/uploads`, `/invoice`, and `/images`.

## Project layout

- `config/` — database configuration
- `controllers/` — request handlers
- `middleware/` — request/error middleware
- `models/` — data models
- `routers/` — API route definitions
- `services/` — application/service logic
- `helpers/` — shared helpers

## Security

- Do not commit `.env`, database dumps, uploaded files, private keys, or payment credentials.
- Use a unique JWT secret and least-privilege database credentials.
- Restrict CORS to the real frontend origins in each environment.
- Rotate any credential that has ever been committed or shared.
- Earlier Git history contains a tracked environment-file path. Treat credentials from that historical file as exposed even though the file is absent from the current checkout. Rotate them before any history-redaction operation.

## Testing status

The package currently has a placeholder `test` script; it is not an automated test suite. Syntax validation alone does not confirm database connectivity, authentication, email delivery, PDF generation, or payment integration. Those require configured services and dedicated integration tests.
