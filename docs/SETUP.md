# Local setup

## Gate 1 status

This gate establishes the repository contract only. Neither the Flask API nor
the React application has been scaffolded, so there are no install, run, lint,
or test commands yet.

## Prerequisites for upcoming gates

- Python 3.12 or later for the backend.
- Node.js 20 LTS or later and npm for the frontend.
- Git and GitHub CLI for the contribution workflow.

## Repository conventions

Keep runtime configuration in local `.env` files. They are ignored by Git.
Copy `backend/.env.example` when Gate 2 introduces Flask settings; do not add
secrets to documentation, source files, commits, or pull requests.

## Planned local workflows

Gate 2 will document backend dependency installation, Flask commands, Alembic
migrations, and pytest. Gate 3 will document frontend dependency installation,
development server, linting, tests, and production build commands. Those
commands must not be inferred or run before their respective scaffolds exist.
