# IssueAtlas – Public Issue Tracker

IssueAtlas is a map-based web app for reporting and tracking public infrastructure issues (potholes, drainage, streetlights, etc.). Built as part of the CS-3810 course.

I worked on the frontend build and notifications, API validation, Prisma configuration and Docker setup as part of the Runtime Terrors team.

## Deployment status

IssueAtlas was originally deployed on Microsoft Azure as part of a cloud computing course project. The hosted instance is no longer available because the free Azure allocation expired. The original deployment architecture and configuration remain in this repository for reference. A recorded walkthrough and screenshots are available below.

[Recorded walkthrough](tracker/docs/videos/Features%20overview%202.mov) · [Screenshots](tracker/docs/images/) · [Final report](tracker/docs/files/Final%20report_Runtime_Terrors.pdf) · [Infrastructure notes](tracker/docs/files/infra.md)

## Features 

- User accounts (JWT auth), user/admin roles  
- Report issues with title, description, type, map location, optional image  
- Map view with filters (status, type, text search)  
- Issue details: comments, upvotes, status history, admin/official responses  
- “My Issues” page and basic analytics  
- Notifications panel for updates to your issues

## Tech Stack

- **Frontend:** React, TypeScript, Vite, React Router, React-Leaflet, Tailwind CSS  
- **Backend:** Node.js, Express, Prisma, Zod, JWT  
- **Database:** Azure Database for PostgreSQL Flexible Server  
- **Storage:** Azure Blob Storage (images)  
- **Infra:** Azure VM (Ubuntu) + Docker Compose + Nginx reverse proxy  
- **CI:** [GitHub Actions](.github/workflows/ci-cd.yml) runs build and lint checks. Some test and audit steps are non-blocking. The staging and production jobs are placeholders. Workflow status does not indicate hosting availability.

## Local development

Use Node.js 20 with npm and a PostgreSQL database with PostGIS enabled. The Compose file in `tracker/` starts only the API. Run the web client separately.

```bash
git clone https://github.com/Yesy01/IssueAtlas-Public-Issue-Tracker--Cloud-deployment-SAAS.git issueatlas
cd issueatlas/tracker/api
npm ci
```

Set `DATABASE_URL` and `JWT_SECRET` in the API shell before starting the server. Use a local development database and a unique signing secret. See the [configuration example](tracker/.env.example) for the other settings. Image uploads require Azure Blob Storage access.

Use a database already initialised with the [Prisma schema](tracker/api/prisma/schema.prisma). **Fresh database setup has a known limitation.** The [PostGIS migration](tracker/api/prisma/migrations/20250204120000_add_postgis_location/migration.sql) alters the Issue table before the [initial migration](tracker/api/prisma/migrations/20251116182023_init/migration.sql) creates it. Replaying the migrations in timestamp order on an empty database will fail.

From `tracker/api`, generate the client and start the server.

```bash
npx prisma generate
npm run dev
```

Check [API health](http://localhost:8080/api/health) and [database connectivity](http://localhost:8080/api/health/db). In a second terminal, start from the repository root.

```bash
cd tracker/web
npm ci
VITE_API_BASE=http://localhost:8080/api npm run dev
```

Open the local URL printed by Vite.

## License

Coursework project. Not licensed for production use without review and hardening.
