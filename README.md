# Africa HMS

A production-ready starter for a Hospital Management System built for clinics and hospitals in Ghana and wider Africa. The product prioritizes fast patient search, low-bandwidth usage, Mobile Money workflows, offline-first frontend behavior, and role-based daily operations for non-technical staff.

## Tech Stack

Frontend: Next.js, React, TypeScript, Tailwind CSS.

Backend: Node.js with Express, TypeScript, Prisma, PostgreSQL.

Notifications and real-time updates: Firebase Cloud Messaging can be attached at the notification service boundary in `apps/api/src/modules/notifications`.

Why Express over Django: this starter uses one TypeScript language across web, API, and shared contracts, which keeps small clinic IT teams moving faster. Express is lightweight, easy to deploy to common VPS/PaaS providers, and works well for REST APIs, background sync endpoints, SMS providers, and Mobile Money integrations.

## Architecture

```txt
apps/
  api/        Express API, auth, RBAC, audit logs, Prisma data access
  web/        Next.js app router frontend, offline queue, dashboards
packages/
  shared/     Shared roles, payment methods, and API DTO types
```

The frontend talks to the API through typed service functions. Mutations that fail while offline are stored in IndexedDB/localStorage by the offline queue and retried when connectivity returns. The backend owns RBAC, audit logging, encryption boundaries, patient ID generation, billing state, and inventory stock checks.

## Database Schema

The Prisma schema is in `apps/api/prisma/schema.prisma`.

Core relationships:

- `User` belongs to one `StaffProfile`.
- `StaffProfile` has one `Role` and can be a doctor, nurse, receptionist, pharmacist, or admin.
- `Patient` has many `Visit`, `Appointment`, `Invoice`, and `Prescription`.
- `Appointment` links one patient to one doctor staff profile.
- `Prescription` links visit, doctor, patient, and multiple prescription items.
- `Drug` has many inventory transactions and prescription items.
- `Invoice` has many payments and optional insurance provider/policy fields.
- `AuditLog` records user, action, entity, entity ID, IP, and metadata.

## API Structure

Base URL: `/api/v1`

Auth:

- `POST /auth/login`
- `POST /auth/refresh`
- `GET /auth/me`

Patients:

- `GET /patients?search=&gender=&page=1`
- `POST /patients`
- `GET /patients/:id`
- `GET /patients/:id/history`

Appointments:

- `GET /appointments?date=2026-05-26&doctorId=...`
- `POST /appointments`
- `PATCH /appointments/:id`
- `POST /appointments/:id/cancel`

Staff:

- `GET /staff`
- `POST /staff`
- `PATCH /staff/:id`

Prescriptions:

- `POST /prescriptions`
- `GET /pharmacy/prescriptions?status=Pending`
- `POST /pharmacy/prescriptions/:id/dispense`

Billing:

- `GET /invoices?status=Pending`
- `POST /invoices`
- `POST /invoices/:id/payments`

Pharmacy:

- `GET /pharmacy/drugs?lowStock=true`
- `POST /pharmacy/drugs`
- `POST /pharmacy/drugs/:id/stock-adjustments`
- `GET /pharmacy/prescriptions?status=Pending`
- `POST /pharmacy/prescriptions/:id/dispense`

Reports:

- `GET /reports/dashboard`
- `GET /reports/export.csv`

## UI Component Structure

```txt
apps/web/src/
  app/                  Next.js routes
  components/
    app-shell.tsx       Main responsive layout
    dashboard-card.tsx  Reusable stat cards
    data-table.tsx      Dense clinic-friendly tables
    patient-search.tsx  Fast search-first patient workflow
    status-pill.tsx     Billing/appointment/inventory status
  lib/
    api.ts              Fetch wrapper with JWT
    offline-queue.ts    Offline mutation queue
    sample-data.ts      Demo data for first screen
```

## Security

- JWT access tokens with refresh-token rotation.
- Role-based access control in `requireRole`.
- Password hashes via `bcryptjs`.
- Sensitive data encryption helper in `crypto.ts`.
- Audit logs are recorded for writes through `auditAction`.
- Production deployments should terminate TLS at the load balancer or reverse proxy.

## Setup

1. Install Node.js 20+ and PostgreSQL 15+.
2. Copy the environment examples:

```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
```

3. Update `DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, and `FIELD_ENCRYPTION_KEY`.
4. Install dependencies:

```bash
npm install
```

5. Run migrations and seed demo data:

```bash
npm run db:migrate
npm run db:seed
```

6. Start the API and web app in two terminals:

```bash
npm run dev:api
npm run dev:web
```

Web: `http://localhost:3000`

API: `http://localhost:4000/health`

## Mobile Money Workflow

Invoices default to Mobile Money methods: MTN MoMo, Telecel Cash, and AT Money. Payment records are intentionally separated from invoices so the system can support partial payments, pending external confirmations, and provider transaction IDs.

## Low-Internet Optimization

- Server-rendered shell with small client islands.
- Dense tables and search-first workflows to reduce navigation.
- Offline queue for patient, appointment, and payment mutations.
- CSV exports are generated server-side.
- Firebase/SMS adapters are isolated so clinics can use regional providers.
