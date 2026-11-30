# Inventory Management System

A full-stack inventory management application organized as a single repository (monorepo) containing the API, main web application, and administrator dashboard.

**Repository:** https://github.com/krishna2005-kk/inventory-management

## Project structure

```text
inventory-management/
├── Inventory-management-node/       # Express API and MongoDB integration
├── InventoryManagementFrontEnd/    # Main React application
├── InventoryAdminPanel/             # React administrator dashboard
├── .gitignore
└── README.md
```

## Technology overview

| Component | Technologies |
|---|---|
| API | Node.js, Express, MongoDB/Mongoose, JWT |
| Main application | React, React Router, Bootstrap, Material UI |
| Admin dashboard | React, React Router, Recharts |
| Integrations present in the API dependencies | Nodemailer, Razorpay, Puppeteer |

## Prerequisites

- Git
- Node.js (use a currently supported LTS release compatible with the installed dependencies)
- npm
- A MongoDB database (local or hosted)

Check your installations:

```bash
node --version
npm --version
git --version
```

## Local setup

Open three terminals from the repository root.

### 1. Configure and start the API

```bash
cd Inventory-management-node
npm ci
```

Create a local environment file by copying the example:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Fill in the values in `.env` using your own development credentials. Do not commit this file.

| Variable | Purpose |
|---|---|
| `PORT` | API port; the application defaults to `5000` |
| `FRONTEND_URL` | Main frontend origin allowed by CORS |
| `MONGO_URL` | MongoDB connection string |
| `JWT_SECRET` | Strong, unique JWT signing secret |
| `EMAIL_HOST` | SMTP host |
| `EMAIL` | SMTP account |
| `EMAIL_PASS` | SMTP app password or provider credential |
| `RAZORPAY_KEY_ID` | Razorpay key ID, when using payment features |
| `RAZORPAY_SECRET` | Razorpay secret, when using payment features |

Start the development API:

```bash
npm run dev
```

The API defaults to `http://localhost:5000`. The API routes are mounted under `/api`.

### 2. Start the main React application

```bash
cd InventoryManagementFrontEnd
npm ci
npm start
```

The Create React App development server normally uses `http://localhost:3000`.

### 3. Start the administrator dashboard

```bash
cd InventoryAdminPanel
npm ci
npm start
```

The dashboard's package script configures port `4000` on Windows.

## Build checks

Run these commands separately in each React application:

```bash
npm run build
```

The backend currently provides `dev` and `start` scripts. Its `test` script is a placeholder and does not represent an automated test suite yet.

## Security and configuration

- Keep all real credentials in local `.env` files or a deployment secret manager.
- Never commit `.env`, private keys, access tokens, database exports, or production credentials.
- `.env.example` is a template only; it must contain placeholder values, never real secrets.
- Rotate credentials immediately if they may have appeared in a commit, log, screenshot, or shared file.
- Use separate credentials for development and production.
- Restrict database network access and use least-privilege database accounts.
- Review CORS origins before deployment; do not use a wildcard origin with credentialed requests.
- Do not publish uploaded customer documents or generated invoices as public repository assets.

**Historical secret notice:** Earlier repository history was found to contain an environment file. Removing a file from the latest commit does not remove it from older Git commits. Treat any credentials that were ever stored there as exposed and rotate them. A history rewrite/redaction is a separate operation and should only be considered after rotation and a fresh verified backup. This repository's historical commit attribution is retained rather than being reassigned to a different author.

## Git workflow

Use feature branches for new work:

```bash
git switch -c feature/short-description
git add .
git commit -m "Describe the change"
git push -u origin feature/short-description
```

Open a pull request to merge changes into `main`. Avoid force-pushing to the shared `main` branch.

## Current verification notes

- The two React applications have successfully completed production builds in the maintained local checkout.
- Backend JavaScript syntax checks passed.
- A full backend runtime/database/payment/email integration test still requires valid local environment configuration and service credentials.
- Automated test coverage has not yet been established.

## License

No explicit repository-wide license has been added yet. Contact the repository owner before reusing or redistributing this project.
