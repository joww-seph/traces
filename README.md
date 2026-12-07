# TRACES

**T**agged **R**ecords of **AC**countable **E**quipment and **S**upplies: the property inventory and QR sticker system of the Supply Unit, DOST Region 1.

## What it does

- **Issuance.** One form produces the Inventory Custodian Slip (ICS, semi-expendable) and the Property Acknowledgment Receipt (PAR, property, plant and equipment). TRACES generates the PDF; a signed scan can be uploaded, which locks the entries.
- **Records.** Property cards (one per property), the Registry, and the physical count report (RPCSP / RPCPPE) per accountable officer, on screen and as Excel in the official layouts.
- **QR stickers.** Each property number gets a sticker that opens a public page for that item.
- **Physical count.** Staff start a count, scan stickers with a signed-in phone and mark each item serviceable or not. Unserviceable items are listed on the IIRUP / IIRUSP.
- **Administration.** Accounts, officers, property types, office units, settings and an audit log.

| Role | Can use |
|---|---|
| Supply admin | Records: issuance, ICS/PAR, cards, registry, reports, unserviceable list, stickers, counts |
| Superadmin (IT) | Accounts, settings, audit log, officers, property types, office units. No access to records |
| Public | Only the page behind a scanned QR sticker |

## Stack

TypeScript monorepo (npm workspaces): PostgreSQL, Express 5, React with Vite, Drizzle ORM, zod.

```
client/   React app
server/   API, database schema and migrations (server/drizzle), PDF and Excel generation, scripts
shared/   validation schemas and rules used by both
e2e/      browser tests
docker/   database initialisation for local development
```

## Requirements

- Node.js 22 or newer
- PostgreSQL 16 or newer (Docker Desktop is the easiest way for development)
- Google Chrome, only for the browser tests

## Set up for development

1. Install and start the database:

   ```bash
   npm install
   docker compose up -d db
   ```

2. Create the configuration file: copy `server/.env.example` to `server/.env` and set `SESSION_SECRET`.

3. Create the tables and the first accounts:

   ```bash
   npm run db:migrate
   npm run seed:superadmin -- --email it@example.gov.ph --password "<10 or more characters>"
   npm run seed:superadmin -- --email supply@example.gov.ph --password "<10 or more characters>" --role supply_admin --name "Supply Officer"
   ```

4. Start the app and open http://localhost:5173:

   ```bash
   npm run dev
   ```

The accountable officers can be added on the Officers page, or loaded from a CSV file with the columns `full_name, short_name, position, office, designations, note` (separate several designations with ` | `):

```bash
npm run seed:officers -- path/to/officers.csv
```

Sample records for trying the system: `npm run seed:dev -- --reset`.

> `seed:dev -- --reset` deletes all documents, properties, counts, officers, the audit log and the stored PDFs. Never run it on real data.

### Phones on the same Wi-Fi

`npm run lan` records this computer's network address (used inside the QR stickers); then restart `npm run dev`. On Windows, allow Node.js through the firewall when asked. Stickers printed against such an address stop working when the address changes.

## Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Database, API (port 3000) and web app (port 5173) |
| `npm test` | Unit and API tests (uses the `traces_test` database, which is erased) |
| `npm run test:e2e` | Browser and accessibility tests (ports 3100 and 5273) |
| `npm run build` | Type check and production build |
| `npm start` | Run the production build |
| `npm run db:migrate` | Apply database migrations |
| `npm run db:generate` | Create a migration after changing `server/src/db/schema.ts` |
| `npm run backup` | Database dump and archive of stored files |
| `npm run reset:password -- --email <email> --generate` | Recover an account |

## Configuration (`server/.env`)

| Variable | Meaning |
|---|---|
| `NODE_ENV` | `production` on the server |
| `PORT` | Port of the API (and of the whole app in production). Default 3000 |
| `DATABASE_URL` | PostgreSQL connection string |
| `TEST_DATABASE_URL` | Database used by the tests. Never point it at real data |
| `SESSION_SECRET` | 64 or more random characters, different on every installation |
| `APP_ORIGIN` | Address(es) typed in the browser, comma separated. Other origins are refused |
| `STORAGE_DIR` | Folder for the generated and signed PDFs |
| `PUBLIC_RATE_LIMIT_PER_MIN` | Limit for the public QR pages |
| `LOGIN_RATE_LIMIT` | Failed logins allowed per address and email in 15 minutes |
| `COOKIE_SECURE` | Set `false` only for a trial over plain HTTP on a local network |
| `BACKUP_DIR`, `PG_DUMP` | Optional: where backups go, and the `pg_dump` to use |

Generate a secret with:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

## Production

One Node.js process serves both the API and the web app.

1. **Database roles.** Do not use the development password from `docker-compose.yml`. Create an owner role for migrations and an application role that can only read and write data:

   ```sql
   CREATE ROLE traces_owner LOGIN PASSWORD '...';
   CREATE DATABASE traces OWNER traces_owner;
   CREATE ROLE traces_app LOGIN PASSWORD '...';
   \c traces
   GRANT USAGE ON SCHEMA public TO traces_app;
   GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO traces_app;
   GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO traces_app;
   ALTER DEFAULT PRIVILEGES FOR ROLE traces_owner IN SCHEMA public GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO traces_app;
   ALTER DEFAULT PRIVILEGES FOR ROLE traces_owner IN SCHEMA public GRANT USAGE, SELECT ON SEQUENCES TO traces_app;
   ```

2. **Configure** `server/.env`: `NODE_ENV=production`, `DATABASE_URL`, a new `SESSION_SECRET`, `APP_ORIGIN` (the public `https://` address) and `STORAGE_DIR` (outside the repository and any web folder).

3. **Install, migrate, build.** Run the migration with the owner role in `DATABASE_URL`, then switch it to the application role:

   ```bash
   npm ci
   npm run db:migrate
   npm run build
   ```

4. **Create the first accounts** (as in the development steps), adding `--base-url https://your-address` to the first one.

5. **Run** `npm start` under a process manager (pm2, systemd or a Windows service), behind a reverse proxy with HTTPS. HTTPS is required: the session cookie is only sent over it. Run one process only, because the login limit is kept in memory.

6. **Before printing stickers**, check on the Settings page that the public address is the final one.

### Backups and privacy

- Schedule `npm run backup` daily and copy the result off the server. It needs `tar` and `pg_dump` (or the Docker database).
- The PDFs and backups hold signatures and names (Data Privacy Act). Encrypt backups and limit who can read `STORAGE_DIR`.
- Replaced or removed signed copies are moved to `STORAGE_DIR/archive/`, not deleted.
- Anyone who has a sticker's QR address can open that item's form, by design.
