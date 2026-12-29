# UniFlow — Student Registration and Approval System

Repository organized into three main folders:

| Folder      | Purpose                                                                                                                                                                                                                                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `backend/`  | All 6 backend microservices (`auth`, `applications`, `documents`, `payments`, `reports`, and standalone `notification/`), shared `auth-middleware`, Nginx `gateway`, `db/` (PostgreSQL schemas, seed, smoke tests), `contracts/` (OpenAPI + AsyncAPI), `scripts/`, `tests/` (contract + integration), and backend `.env` / `.env.example`. |
| `frontend/` | React 18 + Vite + Tailwind CSS 4 web portal with role-based interfaces for `student`, `registrar`, `admin`, and `it`. Includes the integrated `src/design-system/`, `tests/`, `vercel.json`, `Dockerfile`, and `.env.example`.                                                                                                             |
| `docs/`     | Project documentation and academic deliverables, including the final project report, presentation slides, and other supporting documents.                                                                                                                                                                                                  |

## Project Documentation

The full project overview, setup instructions, demo accounts, architecture, QA report, and deployment guides are available in the project documentation:

- [`../README.md`](../README.md) — Main project overview and setup guide.
- [`../docs/README.md`](../docs/README.md) — Documentation index and academic deliverables.

## Academic Deliverables

The `docs/` directory contains:

- **Final Project Report** — Complete documentation of the UniFlow system, including analysis, design, implementation, and testing.
- **Presentation Slides** — Slides prepared for the final project presentation and demonstration.
