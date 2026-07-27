# Roadmap

## Current scope: Phase 1

Phase 1 delivers a public landing page, about page, catalog listing and detail
views, contact form, dealer-application form, and a SQLite-backed public API.

Work is split into four approval gates:

1. Architecture and repository structure.
2. Flask application foundation.
3. React application foundation.
4. Public models, APIs, pages, and tests.

Each gate is implemented on a dedicated branch, validated, documented, and
submitted as a pull request. Work stops after each gate until review approval.

## Deferred phases

The following are explicitly out of scope until separately approved: JWT
authentication, dealer/admin login and dashboards, product CRUD, Cloudinary,
inventory, payments, orders, PostgreSQL, analytics, email delivery, and refresh
tokens.

## Branch and commit conventions

Use `frontend/*`, `backend/*`, `docs/*`, `feature/*`, `fix/*`, or `refactor/*`
branch names. Commit subjects use `feat:`, `fix:`, `refactor:`, `docs:`,
`test:`, `style:`, or `chore:` prefixes.
