# Classic Academy

**School management and school profile platform by [Classic Technologies](https://classictechgroup.com/).**

Classic Academy brings school administration, academic records, financial operations and a school's public presence into one web application. The codebase is organized around platform, school and user-facing workflows.

## Product areas

- Admissions, student and guardian records, and school staff management
- Academic catalog, attendance, examinations, results and transcripts
- Fees, scholarships, expenses and payroll
- Library, hostel, transport, facilities and assets
- Messaging, announcements, helpdesk and events
- Public school profiles, student self-service and platform administration

The repository contains implementation, migration and verification scripts for these areas. Feature availability in an installation depends on configuration, permissions and release readiness.

## Technical architecture

| Layer | Technology / location |
| --- | --- |
| Application | Node.js, Express, JavaScript |
| Server-rendered UI | EJS, `views/` and `public/` |
| Data and domain logic | MongoDB, models, services and controllers in `src/` |
| Background tasks | `src/scheduler.js` |
| Verification | `tests/` and `scripts/` |

## Getting started

Follow the [production release candidate runbook](docs/PRODUCTION_RELEASE_CANDIDATE.md) for the supported Node version, installation, configuration and database setup. Use an isolated development or staging database; do not run seed or migration commands against a live database without authorization.

```sh
npm ci
npm run check
npm test
```

After completing the required environment configuration, start the development server with `npm run dev`. See `package.json` for the full list of migration and verification commands.

## Engineering and operations

- [Release candidate runbook](docs/PRODUCTION_RELEASE_CANDIDATE.md)
- [Performance, security and operations](docs/PERFORMANCE_SECURITY_OPERATIONS.md)
- [Google Calendar production integration](docs/GOOGLE_CALENDAR_PRODUCTION_SETUP.md)

**Release status:** source and operational documentation are available here. Production readiness requires the documented gates, staging verification, backups and an authorized deployment; repository visibility alone is not production sign-off.

For product and business information, visit [Classic Technologies](https://classictechgroup.com/).
