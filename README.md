# KINEA

KINEA is a low-cost digital telerehabilitation platform designed to support post-stroke movement assessment and functional monitoring using a standard phone, tablet, or computer camera.

## Architecture Overview


## Clinical Boundaries

- **Diego**: AI & Data (`ai-data/`)
- **Yuming**: DevOps (`infra/`)

## Repository Structure

```text
.
├── ai-data/         # KINEA CORE / CAFRM and test datasets (Diego)
├── backend/         # Central API, data models, and core services (Harold)
├── docs/            # Project reference documents and planning
├── frontend/        # KINEA Paciente and KINEA Profesional interfaces (Amanda)
├── infra/           # Reproducible environments, CI/CD, and operations (Yuming)
├── .env.example     # Environment variable template (no real secrets)
├── .gitignore       # Ignored secrets, media, datasets, and temp files
├── CONTRIBUTING.md  # Branching strategy and pull request workflow
└── README.md
```
