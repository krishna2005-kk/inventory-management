# Inventory Management — Main Web Application

React-based main web application for the Inventory Management System.

## Requirements

- Node.js and npm
- The Inventory Management API running and configured

## Setup

From this directory:

```bash
npm ci
npm start
```

The Create React App development server normally starts at `http://localhost:3000`.

## Production build

```bash
npm run build
```

The optimized static build is written to the `build/` directory.

## Application capabilities

The existing application documentation describes workflows for inventory/products, purchases, sales, customers, expenses, reporting, notifications, and the assistant interface. Actual feature availability depends on the backend configuration and connected services.

## Development notes

- Configure API endpoints using the application's existing configuration conventions.
- Keep local environment files and credentials out of Git.
- Run the available tests with `npm test`.
- Validate API connectivity and authentication against a configured backend before deployment.

See the repository-root [README](../README.md) for the complete monorepo setup and security guidance.
