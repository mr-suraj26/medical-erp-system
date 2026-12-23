# Medical ERP Software

A full-stack, multi-role healthcare ERP for managing patients, clinical workflows, staff, inventory, billing, payroll, attendance, notifications, and tenant/subscription operations.

The repository contains two applications:

- `medical_erp_back/` - NestJS REST API, Prisma data layer, PostgreSQL database, JWT authentication, BullMQ queues, and scheduled jobs
- `medical_erp_front/` - Next.js 16 dashboard and public landing pages built with React 19, Redux Toolkit, Tailwind CSS, Radix UI, Recharts, and TanStack Table

## Features

- Role-based dashboards for super admins, admins, doctors, nurses, receptionists, staff, medicine administrators, and patients
- Tenant and subscription-plan management
- Authentication and authorization with JWT, roles, and permissions
- Patient registration, profiles, appointments, prescriptions, medical records, and visits
- Department, doctor, nurse, user, and staff administration
- Attendance, leave requests, work logs, payroll, and salary management
- Medicine, inventory, billing, POS, and payment workflows
- Analytics, audit logs, notifications, SSE updates, email processing, imports, and CSV/Excel handling
- Cloudinary upload support
- Redis/BullMQ-backed email queues and cron jobs when Redis is enabled

## Technology Stack

### Backend

- NestJS 10
- TypeScript
- Prisma 7 with PostgreSQL
- JWT and Passport
- BullMQ and Redis
- Nodemailer
- Jest
- Winston

### Frontend

- Next.js 16
- React 19
- TypeScript
- Redux Toolkit
- Axios
- Tailwind CSS 4
- Radix UI
- Recharts
- TanStack Table
- React Hook Form and Zod

## Project Structure

```text
Medical ERP Software/
├── medical_erp_back/
│   ├── prisma/
│   │   ├── schema/          # Split Prisma schema files
│   │   ├── migrations/      # Prisma migration history
│   │   └── seed*.ts         # Database seed scripts
│   ├── src/
│   │   ├── common/          # Filters and interceptors
│   │   ├── modules/         # Feature modules and API controllers
│   │   ├── prisma/          # Prisma service and module
│   │   ├── app.module.ts
│   │   └── main.ts
│   └── test/                # End-to-end test configuration
└── medical_erp_front/
    ├── app/                 # Next.js App Router pages
    ├── components/          # Dashboard, landing, shared, and UI components
    ├── hooks/               # React hooks
    ├── lib/                 # API client, state, types, and utilities
    └── public/              # Static assets
```

## Prerequisites

- Node.js 20 or newer
- npm or pnpm
- PostgreSQL
- Redis 7+ (optional; required for BullMQ email queues)
- A Cloudinary account (optional; required for cloud uploads)
- An SMTP account (optional; required for email delivery)

The backend uses npm scripts. The frontend contains a `pnpm-lock.yaml`, so pnpm is recommended there.

## Environment Variables

### Backend: `medical_erp_back/.env`

Create the file if it does not exist:

```dotenv
DATABASE_URL="postgresql://postgres:password@localhost:5432/medical_erp?schema=public"
PORT=3001
CORS_ORIGIN=http://localhost:3000
JWT_SECRET=replace-with-a-long-random-secret

REDIS_ENABLED=false
REDIS_HOST=localhost
REDIS_PORT=6379

SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-smtp-user
SMTP_PASS=your-smtp-password
SMTP_FROM="Medical ERP" <noreply@example.com>

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Set `REDIS_ENABLED=true` only when Redis is running. When disabled, the application logs queue functionality as unavailable and email delivery falls back to synchronous sending.

### Frontend: `medical_erp_front/.env.local`

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_BACKEND_URL=http://localhost:3001
```

Do not commit real database passwords, JWT secrets, SMTP credentials, Cloudinary credentials, or API tokens. `.env` and `.env.local` should remain private.

## Installation

### 1. Install backend dependencies

```powershell
cd "medical_erp_back"
npm install
```

### 2. Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE medical_erp;
```

Then add its connection string to `medical_erp_back/.env` as `DATABASE_URL`.

### 3. Generate Prisma and apply migrations

```powershell
npm run prisma:generate
npm run prisma:migrate
```

### 4. Seed the database

```powershell
npm run seed
```

The repository also includes specialized seed scripts for subscriptions, attendance, clinical data, nurses, medicines, reception billing, and demo data.

### 5. Install frontend dependencies

From the repository root:

```powershell
cd "medical_erp_front"
pnpm install
```

If pnpm is unavailable:

```powershell
npm install
```

## Running the Application

Start the backend:

```powershell
cd "medical_erp_back"
npm run start:dev
```

The API will normally be available at `http://localhost:3001`.

Start the frontend in a second terminal:

```powershell
cd "medical_erp_front"
pnpm dev
```

The web application will normally be available at `http://localhost:3000`.

## Available Scripts

### Backend

| Command | Purpose |
| --- | --- |
| `npm run start:dev` | Start the API in watch mode |
| `npm run build` | Compile the application |
| `npm run start:prod` | Run the compiled application |
| `npm run prisma:generate` | Generate the Prisma client |
| `npm run prisma:migrate` | Create and apply a Prisma migration |
| `npm run prisma:studio` | Open Prisma Studio |
| `npm run seed` | Run the complete seed script |
| `npm run lint` | Run ESLint |
| `npm test` | Run Jest unit tests |
| `npm run test:e2e` | Run end-to-end tests |

### Frontend

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the Next.js development server |
| `pnpm build` | Type-check and create a production build |
| `pnpm start` | Run the production Next.js server |
| `pnpm lint` | Run ESLint |
| `pnpm type-check` | Run the TypeScript type checker |

## API and Frontend Integration

- The backend applies global validation and returns structured HTTP errors.
- CORS is controlled with `CORS_ORIGIN`; the backend defaults to `*` if unset.
- Protected frontend requests use the `access_token` cookie as a Bearer token.
- The frontend API client reads `NEXT_PUBLIC_API_URL` and defaults to `http://localhost:3001`.
- The backend exposes feature controllers under both versioned and non-versioned routes, for example `/v1/auth`, `/v1/users`, `/patient`, and `/analytics`.

## Testing

Run backend unit tests:

```powershell
cd "medical_erp_back"
npm test
```

Run backend e2e tests:

```powershell
npm run test:e2e
```

Run frontend type checks and production build:

```powershell
cd "medical_erp_front"
pnpm type-check
pnpm build
```

## Production Notes

- Replace development secrets and database credentials before deployment.
- Restrict `CORS_ORIGIN` to the deployed frontend origin.
- Configure Redis when queue or asynchronous email behavior is required.
- Configure SMTP for outbound email.
- Configure Cloudinary for production file uploads.
- Run Prisma migrations and verify seeds against the target environment.
- Use HTTPS and secure, HTTP-only cookie/session handling for authentication tokens.