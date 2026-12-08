# Nesteeq

Multi-tenant apartment management SaaS. A property manager subscribes, onboards an apartment community, and invites residents and staff, each of whom gets a dashboard for their role.

**Live:** https://nesteeq.vercel.app

## Features

| Role | What they can do |
| --- | --- |
| Platform Admin | Manage apartments, subscription plans, subscriptions, platform payments and revenue analytics |
| Property Manager | Set up blocks, flats and parking; invite users and staff (including bulk invite from Excel); oversee complaints, maintenance, visitors, deliveries and announcements |
| Treasurer | Billing and common bills, payments, expenses, wallet, audit trail, finance reports, CSV export |
| Facility Manager | Complaints, maintenance requests, technicians, schedules, reports, announcements |
| Maintenance Technician | View assigned jobs, log progress, upload evidence, submit costs, complete jobs |
| Security Staff | Visitors, deliveries and parcels, emergency/SOS alerts, resident directory |
| Resident (owner / tenant) | My flat, tenants, parking, complaints, maintenance, visitor passes, SOS alerts, bills and payment history |

Across the platform:

- Email OTP sign-in with database-backed, revocable sessions
- Role-based route protection
- Invitation-based onboarding for residents and staff
- Real-time notifications and alerts over Socket.IO
- Background announcement notifications with BullMQ
- Razorpay subscriptions for apartment plans
- File uploads to AWS S3

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, TanStack Query, Axios, React Hook Form, Zod, Recharts |
| Backend | Node.js, Express 5, TypeScript, Mongoose, Zod |
| Auth | Better Auth (email OTP, admin plugin, MongoDB adapter) |
| Data and jobs | MongoDB, Redis, BullMQ |
| Real-time | Socket.IO |
| Services | Razorpay, AWS S3, Brevo |

## Architecture

```mermaid
flowchart LR
  B[Browser] -->|pages and /api rewrites| W[Next.js web]
  W --> A[Express API]
  B <-->|Socket.IO| A
  A --> M[(MongoDB)]
  A --> R[(Redis / BullMQ)]
  A --> S[AWS S3]
  A --> P[Razorpay]
  A --> E[Brevo email]
```

Data is scoped per apartment using `apartmentId`.

## Project Structure

```
nesteeq/
├── api/                      # Express + TypeScript backend
│   └── src/
│       ├── config/           # env, database, Redis, S3, Razorpay
│       ├── infrastructure/   # queues and workers
│       ├── lib/              # Better Auth setup
│       ├── middlewares/      # auth, validation, uploads, errors
│       ├── modules/          # feature modules (routes, controllers, services, models)
│       ├── services/         # email
│       ├── socket/           # Socket.IO server
│       ├── app.ts
│       └── server.ts
└── web/                      # Next.js frontend
    ├── app/                  # routes: public, auth, onboarding, dashboards, admin
    ├── components/           # shared UI
    ├── features/             # feature-specific code
    ├── lib/                  # API, auth and socket clients
    └── proxy.ts              # role-based route protection
```

`api` and `web` are separate packages, each with its own dependencies.

## Getting Started

### Prerequisites

- Node.js 24+ and npm
- MongoDB running as a replica set (required for transactions), for example MongoDB Atlas
- Redis
- Razorpay test keys (the API needs them to start)
- Optional: AWS S3 bucket (file uploads) and Brevo account (emails)

### 1. Clone

```bash
git clone https://github.com/M32-Technologies/Nesteeq.git
cd Nesteeq
```

### 2. Backend

```bash
cd api
npm install
cp .env.example .env   # then fill in the values below
npm run dev            # http://localhost:6001
```

`api/.env`:

```env
PORT=6001
MONGO_URL=mongodb://localhost:27017/nesteeq?replicaSet=rs0
REDIS_URL=redis://localhost:6379

BETTER_AUTH_SECRET=       # generate with: openssl rand -base64 32
BETTER_AUTH_URL=http://localhost:6001
WEB_URL=http://localhost:3000   # comma-separated for multiple origins

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=

BREVO_API_KEY=
BREVO_SENDER_EMAIL=no-reply@example.com
BREVO_SENDER_NAME=Nesteeq

AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET_NAME=
```

### 3. Frontend

In a second terminal:

```bash
cd web
npm install
npm run dev            # http://localhost:3000
```

No env file is needed for local development: `/api` requests are forwarded to `http://localhost:6001`. For other setups:

| Variable | Purpose |
| --- | --- |
| `BACKEND_URL` | API URL used by Next.js rewrites and route protection |
| `NEXT_PUBLIC_SOCKET_URL` | Socket.IO server URL |
| `NEXT_PUBLIC_API_URL` | API URL for direct browser requests |

Production builds fall back to the hosted API, so set these when deploying your own copy.

### 4. Create the first admin

There is no seed script. With the API running, register an account:

```bash
curl -X POST http://localhost:6001/api/auth/sign-up/email \
  -H "Content-Type: application/json" \
  -H "Origin: http://localhost:3000" \
  -d '{"name":"Admin","email":"admin@example.com","password":"ChangeMe123!"}'
```

Then promote it in `mongosh`:

```js
use nesteeq
db.user.updateOne(
  { email: "admin@example.com" },
  { $set: { role: "admin", emailVerified: true } }
)
```

Sign in at `http://localhost:3000/admin/login`, then create a subscription plan linked to a Razorpay plan ID so that managers can subscribe.

In local development, OTP codes are also printed in the API console.

## Scripts

| Location | Command | Description |
| --- | --- | --- |
| `api` | `npm run dev` | Start the API with hot reload |
| `api` | `npm run build` | Compile TypeScript to `dist/` |
| `api` | `npm start` | Run the compiled API |
| `api` | `npm run typecheck` | Type-check without emitting |
| `web` | `npm run dev` | Start the Next.js dev server |
| `web` | `npm run build` | Production build |
| `web` | `npm start` | Serve the production build |
| `web` | `npm run lint` | Run ESLint |

## API Overview

- `/api/auth/*`: authentication (Better Auth)
- `/api/v1/*`: apartments, residents, staff, invitations, billing, finance, complaints, maintenance and more
- `/api/security/*`: security desk (alerts, deliveries, parking)
- `/api/maintenance-technician/*`: technician jobs
