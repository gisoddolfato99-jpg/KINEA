# Contributing to KINEA

## Branching Strategy

- `main`: Protected production-ready branch.
- `develop`: Integration branch for completed features.
- `feature/*`: Short-lived branches created from `develop` for individual tasks (e.g., `feature/patient-session-upload`).

## Workflow

1. Create a `feature/*` branch from `develop`.
2. Keep changes focused on your assigned module (`backend/`, `frontend/`, `ai-data/`, `infra/`, or `docs/`).
3. Open a pull request targeting `develop` (or `main` for release promotion).
4. Direct pushes to `main` are not allowed; all changes must go through a pull request and review.

## Data and Security Rules

- Never commit real patient data, patient videos, passwords, API keys, or `.env` files.
- Use only fictional or synthetic test data.
```
