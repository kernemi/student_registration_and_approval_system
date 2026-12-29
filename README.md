# UniFlow — Student Registration and Approval System

Repository organized into three main folders:

| Folder      | Purpose                                                                                                                                                                                                                                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `backend/`  | All 6 backend microservices (`auth`, `applications`, `documents`, `payments`, `reports`, and standalone `notification/`), shared `auth-middleware`, Nginx `gateway`, `db/` (PostgreSQL schemas, seed, smoke tests), `contracts/` (OpenAPI + AsyncAPI), `scripts/`, `tests/` (contract + integration), and backend `.env` / `.env.example`. |
| `frontend/` | React 18 + Vite + Tailwind CSS 4 web portal (roles: `student`, `registrar`, `admin`, `it`) with integrated `src/design-system/`, `tests/`, `vercel.json`, `Dockerfile`, and `.env.example`.                                                                                                                                                |
| `docs/`     | Project documentation and academic deliverables, including the final project report, presentation slides, and supporting documentation.                                                                                                                                                                                                    |

## Project Documentation

The repository also includes the following project resources:

- [`../README.md`](../README.md) — Full project overview, setup instructions, demo accounts, architecture, QA report, and deployment guides.
- [`../docs/README.md`](../docs/README.md) — Documentation index and guidance for accessing project reports and presentation materials.

## Project Deliverables

The `docs/` directory contains the academic deliverables:

- **Final Project Report** — Complete documentation of the UniFlow system, including its analysis, design, implementation, and testing.
- **Presentation Slides** — Slides prepared for the final project presentation and demonstration.
