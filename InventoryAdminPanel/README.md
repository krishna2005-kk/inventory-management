# Inventory Management — Admin Panel

React-based administrator dashboard included in the Inventory Management monorepo.

## Requirements

- Node.js and npm
- The Inventory Management API running and configured
- Access to an administrator account in the application

## Setup

From this directory:

```bash
npm ci
npm start
```

The development script configures port `4000` on Windows.

## Production build

```bash
npm run build
```

The optimized static build is written to the `build/` directory. Deploy it using a static hosting service configured for the application's client-side routes and API endpoint.

## Notes

- API connectivity and administrator authentication require a running backend and valid application configuration.
- Do not commit local environment files, credentials, build output, or dependencies.
- Automated tests can be run with `npm test`; test coverage should be added as the project evolves.

See the repository-root [README](../README.md) for the complete monorepo setup and security guidance.
