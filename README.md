# Integrated Bimbel Management System

A management system for tutoring centres, built with Next.js (App Router), Prisma and shadcn/ui.
One place for admissions, classes, schedules, grading, staff attendance, tuition invoices and the
reports that management asks for.

## Modules

- **Kesiswaan** — new-student registration (PSB) and the student database.
- **Akademik** — classes, schedules and grading.
- **Kepegawaian** — staff records and attendance.
- **Keuangan** — tuition and invoice management.
- **Laporan** — centralised reporting with PDF export.

## Roles

`ADMIN`, `PIMPINAN`, `AKADEMIK`, `KESISWAAN`, `KEUANGAN`, `AKUNTANSI`, `HRD`, `GURU`, `SISWA`,
`ORANG_TUA` — defined in the Prisma schema as a string field for SQLite compatibility.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Database | PostgreSQL via Prisma (SQLite works for local development) |
| UI | shadcn/ui + Tailwind CSS 4 |
| Auth | NextAuth (credentials) with middleware-protected routes |

## Getting started

```bash
npm install
cp .env.example .env    # or create .env with the variables below
npx prisma db push      # create the tables
npx prisma generate
npm run dev             # http://localhost:3000
```

`.env`:

```env
DATABASE_URL="file:./dev.db"        # or a PostgreSQL URL
DIRECT_URL="postgresql://..."       # only needed for PostgreSQL
AUTH_SECRET="generate with: openssl rand -base64 32"
```

Optional seed: `npx ts-node prisma/seed.ts`.

## Data model

```
User        Account  Session  VerificationToken      (NextAuth)
Student     Class    Schedule  Grade  Attendance     (academic data)
```

## Project structure

```
app/
  actions/       server actions: akademik, attendance, dashboard, grading, student
  api/auth/      NextAuth route handler
  dashboard/     akademik, kesiswaan, kepegawaian, keuangan, laporan
components/      shadcn/ui components and app widgets
prisma/          schema.prisma and seed script
lib/             auth, prisma client, helpers
middleware.ts    route protection
```

## Deployment

Deploy on Vercel with a PostgreSQL database (Neon, Supabase or Railway). Set `DATABASE_URL`,
`DIRECT_URL` and `AUTH_SECRET` in the project environment, then run `npx prisma db push` against
the production database.
