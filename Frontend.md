# Frontend

## Overview
The frontend is a React single-page application that provides role-based interfaces for doctors, patients, pharmacy staff, managers, and admins. It communicates with the backend through the API gateway and uses JWT-based authentication.

## Tech Stack
- React 18
- Vite 5
- Redux Toolkit
- React Router v6
- Axios
- React Hook Form + Yup
- Recharts

## App Structure
```text
web-frontend/
  src/
    api/            # Axios client and auth token refresh logic
    app/            # Redux store setup
    components/     # Shared UI components
    features/       # Redux slices by domain
    hooks/          # Typed selector/dispatch and auth helpers
    pages/          # Route pages by role
    routes/         # Auth and RBAC route guards
    utils/          # Utility helpers
```

## Routing and Access Control
The app uses two route guards:
- `ProtectedRoute`: blocks unauthenticated access.
- `RoleRoute`: enforces role-based access.

Primary routes:
- `/login`
- `/patient` (PATIENT)
- `/doctor` (DOCTOR)
- `/pharmacy` (PHARMACIST, TECHNICIAN, MANAGER)
- `/manager` (MANAGER)
- `/admin` (ADMIN)

## State Management
Redux is configured with domain slices:
- `auth`
- `prescription`
- `pharmacy`
- `patient`
- `inventory`
- `billing`
- `analytics`

Authentication state is persisted in local storage and rehydrated on startup.

## API Integration
The Axios client is configured with:
- Base URL from `VITE_API_BASE_URL` (default: `http://localhost:8080`).
- Request interceptor to attach `Authorization: Bearer <accessToken>`.
- Response interceptor to auto-refresh on `401` by calling `/api/auth/refresh`.

If refresh fails, auth is cleared and the user is redirected to `/login`.

## Local Development
From `web-frontend/`:

```bash
npm install
npm run dev
```

Default dev host/port: `0.0.0.0:3000`.

## Build and Preview
```bash
npm run build
npm run preview
```

## Environment Variables
- `VITE_API_BASE_URL`: API gateway base URL used by Axios.

Recommended local value:
- `http://localhost:8080`

## Notes for Contributors
- Keep role restrictions aligned with backend RBAC rules.
- Add new backend domains as separate Redux slices.
- Prefer shared components for repeated UI patterns (loading states, error banners, nav, footer).
- Keep API calls centralized through `src/api/client.js` for consistent auth and retry behavior.