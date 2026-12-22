# Rachelli Custom Gowns CRM

A web app that runs the day-to-day work of a custom gown studio in Israel: clients, fittings, measurements, orders and payments in one place. It is in daily use by the studio.

![Client list showing wedding dates, balances and next appointments](docs/screenshots/clients.png)

*All names and figures in the screenshots are demo data.*

## Features

**Clients**
- One file per family, with a separate gown order for each member (bride, mother, sister and so on)
- Cards show the wedding date, number of gowns, balance owed and next appointment
- A red stripe marks a client whose gown was picked up before it was fully paid
- Search by name or phone from any page

**Calendar**
- Month, week and day views, color-coded by appointment type
- Drag an appointment to move it, or resize it to change its length
- A separate Weddings calendar shows upcoming wedding dates

![Weekly calendar with color-coded appointments](docs/screenshots/calendar.png)

**Gowns and measurements**
- Rental and custom orders, each with its own price and extra expenses
- Measurements saved for each gown, with the date they were taken

**Finances**
- Revenue, expenses, profit and open balances by month, by year or for all time
- Breakdown by client behind each figure
- A priority list of families who still owe money after the wedding date

**Settings**
- Appointment types, with their default length and color
- User accounts, roles and passwords

## Guest mode

Click **Explore as Guest** on the login page to try the app with demo data. Guests never see real client information, most changes they make are only simulated, and Settings is locked.

<img src="docs/screenshots/login.png" alt="Login page with the Explore as Guest button" width="420">

## User roles

| | Owner | Secretary | Guest |
| --- | :---: | :---: | :---: |
| Clients, appointments and measurements | Yes | Yes | Demo data |
| Add and edit payments, expenses and gown prices | Yes | Yes | Simulated |
| Delete payments and expenses | Yes | No | Simulated |
| Finances page | Yes | No | Demo data |
| Edit appointment types | Yes | No | No |
| Manage users | Yes | No | No |

Each account sees only the clients and appointments that belong to it. Most role rules are in [`src/lib/permissions.ts`](src/lib/permissions.ts).

## Tech stack

- **App:** Next.js 16 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS 4, Radix UI, Lucide icons
- **Data:** PostgreSQL on Supabase, Prisma 5.22
- **Client state:** TanStack Query, Zustand
- **Calendar:** react-big-calendar, date-fns
- **Login and validation:** JWT in an HTTP-only cookie (jose), bcrypt, Zod
- **Hosting:** Vercel

## Run it locally

You need Node.js 20.9 or newer and an **empty PostgreSQL database for testing**.

> **Never point your local setup at the production database.** The migration and seed commands below change data.

1. Clone the project and install its packages:

   ```bash
   git clone https://github.com/MiriVolkB/Gown-WebApp.git
   cd Gown-WebApp
   npm install
   ```

2. Create a file named `.env` in the project folder. It is ignored by git and must never be committed.

   ```env
   DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
   DIRECT_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
   JWT_SECRET="a-long-random-string"
   ```

   | Variable | Purpose |
   | --- | --- |
   | `DATABASE_URL` | Connection the app uses |
   | `DIRECT_URL` | Direct connection for migrations. Can match `DATABASE_URL` on a local database |
   | `JWT_SECRET` | Signs login sessions |

3. Create the tables:

   ```bash
   npx prisma migrate deploy
   ```

4. Set your own owner username and password in `prisma/seed.ts` (do not commit them), then add the demo data:

   ```bash
   npx prisma db seed
   ```

5. Start the app and open [http://localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

### Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Generates the Prisma client and builds for production |
| `npm start` | Runs the production build |
| `npm run lint` | Runs ESLint |
| `npx tsc --noEmit` | Checks types |

## Project structure

```text
prisma/
  schema.prisma       Database models
  migrations/         Database changes over time
  seed.ts             Demo data
src/
  app/                Pages
  app/api/            API routes
  components/         Interface components
  hooks/              Shared modal state
  lib/                Login, permissions, calculations and validation
  proxy.ts            Sends signed-out visitors to the login page
.github/workflows/    Database backup and restore test
```

`src/proxy.ts` does not protect API routes. Every new route must call `getUser()` and limit data to the signed-in user.

## Deployment and backups

The app is hosted on Vercel, which needs the same three environment variables.

GitHub Actions makes an encrypted database backup every night and keeps it for 30 days. The **Backup restore test** workflow can be run by hand to confirm the latest backup restores correctly. Both use repository secrets: `BACKUP_PASSPHRASE` for each, and `PROD_DATABASE_URL` for the nightly backup.

## Contributing

1. Create a branch from an up-to-date `master`. Do not commit to `master` directly.
2. Keep the change small and test it in the browser.
3. Run `npx tsc --noEmit` and `npm run build`.
4. Open a pull request that says what changed and how it was tested.

Database changes need approval first. This repository is public, so never commit passwords, keys, database addresses or client data. See [`CLAUDE.md`](CLAUDE.md) for the full workflow.
