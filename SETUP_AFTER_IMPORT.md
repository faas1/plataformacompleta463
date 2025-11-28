# ExecutiveAI Pro - Setup After GitHub Import

This guide explains how to set up the project after importing from GitHub to Replit.

## Quick Setup (3 Steps)

### Step 1: Install Dependencies
```bash
npm install
```
Wait for all packages to install (this may take a few minutes).

### Step 2: Create Database
1. Open the "Tools" menu in the left sidebar
2. Click on "Database" (PostgreSQL)
3. Click "Create Database" to provision a new PostgreSQL instance
4. The `DATABASE_URL` environment variable will be automatically set

### Step 3: Run Database Migrations
```bash
npm run db:push
```
This creates all 60+ database tables required by the application.

**Note:** The startup script automatically runs migrations on first startup if no tables exist. If migrations fail, the server will exit with an error message instead of running with a broken database.

## Required Secrets

Before running the application, set up the following secret:

### JWT_SECRET (Required)
- Go to "Secrets" in the left sidebar (lock icon)
- Add: `JWT_SECRET` = any random 32+ character string
- Example: Generate with `openssl rand -base64 32`

## Optional Configuration

### For Email Features (Resend)
- Add `RESEND_API_KEY` from https://resend.com/api-keys

### For Redis Cache (Performance)
- Add `REDIS_URL` from https://upstash.com

### For External Storage (Supabase)
These can be configured via the Settings page after login:
- Supabase URL and Anon Key from https://app.supabase.com

## Running the Application

After setup, the application will start automatically with:
```bash
npm run dev
```

The server runs on port 5000 with both Express backend and Vite frontend.

## Default Login

After first startup, check the server logs for default admin credentials, or configure:
- `CLIENT_LOGIN_EMAIL` - Default admin email
- `CLIENT_LOGIN_PASSWORD_HASH` - Password hash (bcrypt)

## Troubleshooting

### "Error saving configuration" on Settings page
**Cause:** Database tables don't exist
**Solution:** Run `npm run db:push` to create all tables

### "Cannot connect to database"
**Cause:** PostgreSQL not created
**Solution:** Use the Database tool in Replit to create a PostgreSQL instance

### "JWT_SECRET is required"
**Cause:** Secret not configured
**Solution:** Add JWT_SECRET in Replit Secrets

### WhatsApp labels not appearing
**Cause:** Default data not seeded
**Solution:** The application auto-seeds default labels on first startup after migrations

## Architecture Overview

- **Frontend:** React + Vite (TypeScript)
- **Backend:** Express.js + TypeScript
- **Database:** PostgreSQL with Drizzle ORM
- **Multi-tenant:** Each organization has isolated data via `tenantId`

## Critical Files

| File | Purpose |
|------|---------|
| `server/index.ts` | Express server entry point |
| `shared/db-schema.ts` | All database table definitions |
| `drizzle.config.ts` | Database configuration |
| `vite.config.ts` | Frontend build configuration |
| `start.sh` | Startup script with validation |

## Multi-Tenant Notes

This is a multi-tenant SaaS platform. All data is isolated by `tenantId`:
- Database queries filter by tenant
- API endpoints extract tenant from JWT/session
- Integrations are configured per-tenant

## Need Help?

1. Check server logs for detailed error messages
2. Verify all environment variables are set
3. Ensure database migrations have run
4. Test database connection with the Database tool in Replit
