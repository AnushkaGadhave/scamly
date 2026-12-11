# Scamly

**Spot the Scam. Stop the Click.**

> **Project Status:** Scamly is currently in its **initial development stage** (repository scaffolding and architecture setup). No detection features, API endpoints, frontend components, or trained machine learning models are implemented yet.

---

## Project Overview

**Scamly** is an AI-powered phishing detection and email security analysis platform designed to help users and security teams identify malicious emails, deceptive URLs, and social-engineering indicators before interacting with potentially harmful content.

## Problem Statement

Phishing remains one of the most prevalent and damaging initial-access vectors for cyberattacks. Modern phishing campaigns increasingly rely on convincing language, lookalike domains, spoofed sender metadata, and obfuscated links that bypass basic rule-based filters. Users often lack accessible, transparent tools that both score risk and explain *why* an email or link appears suspicious.

## Project Objectives

- Build a modular, scalable platform combining machine learning and heuristic/header analysis for email and URL phishing risk assessment.
- Provide clear, interpretable risk indicators and explanations rather than opaque scores.
- Maintain a clean separation of concerns across the backend API, frontend web interface, machine learning pipeline, and database schema migrations.
- Establish reproducible ML experimentation, evaluation, and reporting workflows.

## Planned Features

- **Email & Content Analysis:** Evaluation of email body text, subject lines, and social-engineering cues.
- **URL & Domain Inspection:** Lexical and structural analysis of embedded links and suspicious domain patterns.
- **Header & Metadata Checks:** Inspection of sender and authentication indicators (such as SPF, DKIM, and DMARC signals where available).
- **Risk Scoring & Explainability:** Unified risk classification with human-readable reasons highlighting flagged indicators.
- **Analysis History & Dashboard:** Historical scan tracking, summary metrics, and interactive threat visualizations.

## Technology Stack

| Layer | Planned Technologies |
| --- | --- |
| **Backend** | Python, FastAPI, Pydantic |
| **Frontend** | React, TypeScript |
| **Machine Learning** | Python, scikit-learn / NLP & tabular feature pipelines |
| **Database & Auth / Storage** | Supabase (PostgreSQL, Migrations) |
| **Documentation & Reporting** | Markdown, evaluation reports, architecture diagrams |

## High-Level Architecture

Scamly is planned as a decoupled, multi-tier architecture:

1. **Frontend (`frontend/`)**: A React + TypeScript single-page application providing the email/URL scanner interface, analytics dashboard, and visualizations.
2. **Backend (`backend/`)**: A Python FastAPI service exposing versioned REST endpoints (`/api/v1`), handling request validation via Pydantic schemas, orchestrating detection services, and communicating with the database and ML inference artifacts.
3. **Machine Learning Pipeline (`ml/`)**: An offline and reproducible pipeline for dataset management, preprocessing, feature engineering, model training, evaluation, and storing serialized model artifacts.
4. **Database (`supabase/`)**: Managed PostgreSQL schema evolution tracked via SQL migrations.

## Repository Folder Structure

```text
scamly/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/          # Versioned API route handlers
│   │   ├── core/            # Application config, security, and settings
│   │   ├── schemas/         # Pydantic request/response models
│   │   ├── services/        # Business logic and analysis orchestration
│   │   ├── database/        # Database connection and query helpers
│   │   └── utils/           # Shared backend utilities
│   └── tests/               # Backend unit and integration tests
├── frontend/
│   ├── public/              # Static public assets
│   └── src/
│       ├── assets/          # Images, styles, and media assets
│       ├── components/      # Reusable UI components
│       │   ├── common/      # Shared UI primitives
│       │   ├── dashboard/   # Dashboard widgets and cards
│       │   ├── scanner/     # Email/URL scanning UI components
│       │   └── charts/      # Data visualization components
│       ├── layouts/         # Page layout wrappers
│       ├── pages/           # Top-level route views
│       ├── services/        # Frontend API client modules
│       ├── hooks/           # Custom React hooks
│       ├── types/           # TypeScript interfaces and types
│       └── utils/           # Frontend helper functions
├── ml/
│   ├── datasets/
│   │   ├── raw/             # Unmodified source datasets (gitignored)
│   │   └── processed/       # Cleaned/split datasets (gitignored)
│   ├── preprocessing/       # Data cleaning and normalization scripts
│   ├── features/            # Feature extraction pipelines
│   ├── training/            # Model training scripts
│   ├── evaluation/          # Model evaluation and metrics scripts
│   └── saved_models/        # Trained model artifacts (gitignored)
├── supabase/
│   └── migrations/          # SQL migration files for schema changes
├── docs/
│   ├── architecture/        # System and data-flow diagrams
│   ├── methodology/         # Detection methodology and design notes
│   └── screenshots/         # UI and demo screenshots
├── reports/                 # Model evaluation and project reports
├── .gitignore               # Git ignore rules for Python, Node, ML, and secrets
├── .env.example             # Environment variable template (no real secrets)
└── README.md                # Project documentation
```

## Planned Development Phases

1. **Phase 1 — Foundation & Architecture (Current):** Repository setup, folder structure, environment templates, and documentation baseline.
2. **Phase 2 — Data & ML Pipeline:** Dataset curation, preprocessing, feature extraction, baseline model training, and evaluation reporting.
3. **Phase 3 — Backend & Database:** Supabase schema migrations, FastAPI service scaffolding, validation schemas, and inference integration.
4. **Phase 4 — Frontend Dashboard & Scanner:** React + TypeScript UI for scanning emails/URLs, viewing risk breakdowns, and exploring analytics.
5. **Phase 5 — Testing, Hardening & Refinement:** End-to-end testing, security hardening, and documentation updates.

## Security and Ethical-Use Considerations

- **Defensive Purpose Only:** Scamly is intended strictly for defensive security analysis, phishing awareness, and educational/research use.
- **Privacy & Data Handling:** Email contents and headers submitted for analysis may contain sensitive personally identifiable information (PII). Production deployments should minimize data retention, sanitize logs, and enforce strict access controls.
- **Secret Management:** API keys, database URLs, and service-role secrets must be stored in `.env` (excluded via `.gitignore`) and never committed to version control.
- **Advisory Output:** Automated phishing detection supports human judgment and should not be treated as an infallible guarantee against emerging social-engineering attacks.

