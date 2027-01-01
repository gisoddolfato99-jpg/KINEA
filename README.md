# KINEA

KINEA is a low cost digital telerehabilitation platform designed to support post stroke movement assessment and functional monitoring using a standard phone, tablet, or computer camera.

## Architecture Overview

- **KINEA CORE**: Biomechanical analysis and computer vision engine, including CAFRM for identifying potential compensatory movement patterns.
- **KINEA ACCESS**: Accessible interfaces for patients (`KINEA Paciente`) and physiotherapists (`KINEA Profesional`) connected to a central platform.
- **KINEA NEURO**: Brain pathway and neuron simulator for physicians and researchers.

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
├── ai-data/         
├── backend/         
├── docs/            
├── frontend/        
├── infra/           
├── .env.example    
├── .gitignore      
├── CONTRIBUTING.md  
└── README.md
```
