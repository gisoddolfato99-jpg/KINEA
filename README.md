# KINEA

KINEA is a low-cost digital telerehabilitation platform designed to support post-stroke movement assessment and functional monitoring using a standard phone, tablet, or computer camera.

## Architecture Overview

- **KINEA CORE**: Biomechanical analysis and computer vision engine, including CAFRM for identifying potential compensatory movement patterns.
- **KINEA ACCESS**: Accessible interfaces for patients (`KINEA Paciente`) and physiotherapists (`KINEA Profesional`) connected to a central platform.
- **KINEA NEURO**: Brain pathway and neuron simulator for physicians and researchers (out of scope for the initial MVP).

## Clinical Boundaries

- KINEA does not provide automated diagnoses or autonomous clinical instructions.
- The physiotherapist always makes the final clinical decision.
- Only fictional or test data may be stored in this repository.

## Team

- **Harold**: Backend (`backend/`)
- **Amanda**: Frontend (`frontend/`)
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
