# API contract

## Status

The API is not implemented in Gate 1. Gate 2 adds only the application
foundation and health endpoint. Gate 4 implements the public catalog and form
endpoints defined below.

## Conventions

- Base path: `/api/v1`.
- Request and response bodies: JSON with UTF-8 encoding.
- Identifiers: UUID strings.
- Timestamps: ISO 8601 UTC strings.
- Successful list responses include `data` and pagination `meta`.
- Errors use `error.code`, `error.message`, and a request correlation ID. Field
  validation errors additionally identify invalid fields.

No endpoint exposes configuration, local file paths, stack traces, or secrets.

## Phase 1 public endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Application and database health status. |
| `GET` | `/products` | List published products, optionally filtered by category. |
| `GET` | `/products/{slug}` | Fetch one published product. |
| `GET` | `/categories` | List public product categories. |
| `POST` | `/contact` | Submit a contact inquiry. |
| `POST` | `/dealer-application` | Submit a dealer application. |

## Public request contracts

`POST /contact` accepts `name`, `email`, `message`, and a consent indicator.
`phone` and `subject` are optional. The server returns `201 Created` after
validation and persistence.

`POST /dealer-application` accepts `applicant_name`, `business_name`, `email`,
`phone`, and a consent indicator. `city` and `message` are optional. The server
returns `201 Created` after validation and persistence.

The application does not accept product pricing, payment, inventory, or account
credentials in Phase 1.
