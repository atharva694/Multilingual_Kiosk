# AGENTS.md

This file provides guidance to agents when working with code in this repository.

---

## Project Overview

**Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot (SIH26088)
**Purpose:** Help citizens navigate government/cooperative services through guided, multilingual conversations
**Architecture:** Modular monolith with 3 functional modules
**Team:** 4 developers using AI coding assistants

---

## Approved Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Frontend | React + Vite | 18.x / 5.x |
| Backend | Python + FastAPI | 3.11+ / 0.109+ |
| Database (MVP) | SQLite | 3.45+ |
| Database (Prod) | PostgreSQL | 15+ |
| ORM | SQLAlchemy | 2.0+ |
| Migration | Alembic | Latest |
| Speech | BHASHINI API | — |
| LLM | Provider-agnostic adapter | — |
| Extension | Chrome Manifest V3 | — |
| Icons | Lucide React | Latest |
| Fonts | Noto Sans, Noto Sans Devanagari | — |

---

## Mandatory Documentation to Consult

Before making ANY changes, read these contracts in order:

1. `docs/00-foundation/PROJECT_BASELINE.md` — Project identity, scope, decisions
2. `docs/01-product/PRD.md` — Functional/non-functional requirements (FR-XXX, NFR-XXX)
3. `docs/02-workflows/WORKFLOW_AND_BUSINESS_RULES.md` — Workflows (WF-XXX), business rules (BR-XXX)
4. `docs/03-architecture/TECHNICAL_ARCHITECTURE.md` — System architecture, folder structure
5. `docs/03-architecture/MODULE_BOUNDARIES.md` — Module ownership, forbidden patterns
6. `docs/04-ux/UI_UX_CONTRACT.md` — Screens, components, design tokens, accessibility
7. `docs/05-database/DATABASE_CONTRACT.md` — Schema, tables, relationships, migrations
8. `docs/06-api/API_CONTRACT.md` — All 14 endpoints, schemas, auth
9. `docs/06-api/openapi.yaml` — Machine-readable API spec
10. Module contracts in `docs/07-modules/` — Your module's implementation contract

---

## Source-of-Truth Hierarchy

1. **Contract Documents** (above) — Frozen decisions, do not change without approval
2. **OpenAPI Spec** (`openapi.yaml`) — API contracts, auto-generated from FastAPI
3. **Database Migrations** (`backend/alembic/`) — Schema changes only via migrations
4. **Design Tokens** (`frontend/src/styles/tokens.css`) — All styling values
5. **Existing Code** — Follow established patterns

---

## Architecture Constraints

### Module Boundaries (STRICT)

| Module | Owner | Owns | Forbidden |
|---|---|---|---|
| **M1: Chatbot** | Dev 3 | `services/conversation/`, `services/integrations/llm/`, `services/integrations/speech/`, `api/routes/chat.py`, `models/session.py`, `models/citizen.py` | Importing M2/M3 services, querying schemes/applications tables |
| **M2: Scheme Intelligence** | Dev 4 | `services/eligibility/`, `services/documents/`, `api/routes/schemes.py`, `api/routes/eligibility.py`, `api/routes/documents.py`, `models/scheme.py`, `models/source.py` | Importing M1/M3 services, querying sessions/citizen_info/applications tables |
| **M3: Application Journey** | Dev 2 (BE) + Dev 1 (FE) | `services/applications/`, `api/routes/applications.py`, `api/routes/grievances.py`, `models/application.py`, `extension/` | Importing M1/M2 services, querying sessions/citizen_info/schemes tables |

**Communication:** ONLY via defined API endpoints with `X-Session-ID` or `X-API-Key` headers.

### Database Rules

- **Module owns its tables** — Only owning module writes; others read via API
- **Migrations only** — No direct schema changes; use `alembic revision --autogenerate`
- **JSONB for flexible data** — `extracted_information`, `eligibility_rules`, `documents_prepared`
- **UUID PKs** — All tables use `gen_random_uuid()`
- **Check constraints** — Enforce enums at database level

### API Rules

- **Versioned:** `/api/v1/` prefix
- **Auth:** `X-Session-ID` (frontend), `X-API-Key` (internal), `Origin` (extension)
- **Format:** JSON, snake_case fields, ISO8601 dates
- **Errors:** Standard envelope with `code`, `message`, `details`
- **No new endpoints** without updating `API_CONTRACT.md` and `openapi.yaml`

---

## Naming Conventions

| Type | Convention | Example |
|---|---|---|
| JavaScript variables | camelCase | `sessionId`, `extractedInfo` |
| Python variables | snake_case | `session_id`, `extracted_information` |
| Python classes | PascalCase | `SessionService`, `CitizenInformation` |
| React components | PascalCase | `QuestionCard`, `ApplicationList` |
| CSS classes | kebab-case | `.question-card`, `.btn-primary` |
| API routes | lowercase, versioned | `/api/v1/chat/message` |
| Database tables/columns | snake_case | `citizen_information`, `land_area` |
| File names | kebab-case | `question-card.jsx`, `rule_engine.py` |

---

## Approved Class and ID Conventions

### CSS Classes (from UI_UX_CONTRACT.md)

| Component | Classes |
|---|---|
| Buttons | `.btn-primary`, `.btn-secondary`, `.btn-primary-destructive`, `.btn-ghost`, `.btn-icon` |
| Inputs | `.input`, `.textarea`, `.input-with-icon` |
| Cards | `.card`, `.card-interactive`, `.card-elevated` |
| Badges | `.badge`, `.badge-status`, `.badge-dot` |
| Status Icons | `.icon-have`, `.icon-missing`, `.icon-verify` |
| Eligibility Badges | `.badge-potentially-eligible`, `.badge-not-eligible`, `.badge-insufficient` |

### Element IDs (from UI_UX_CONTRACT.md)

| Screen | Key IDs |
|---|---|
| Welcome | `#welcome-page`, `#lang-mar`, `#lang-en`, `#start-btn` |
| Conversation | `#question-card`, `#answer-input`, `#voice-btn`, `#send-btn`, `#history-list` |
| Review | `#review-page`, `#field-{name}`, `#edit-{name}`, `#confirm-btn` |
| Scheme | `#scheme-card`, `#eligibility-badge`, `#matched-criteria`, `#docs-btn` |
| Documents | `#checklist`, `#doc-{id}`, `#toggle-{id}`, `#apply-btn` |
| Final Review | `#summary`, `#confirm-checkbox`, `#submit-btn` |

**Do not invent new IDs.** Use existing or mark as PROPOSED in change request.

---

## Component Reuse Rules

1. **Use shared components** from `frontend/src/components/common/` — Button, Input, Card, Badge, Modal, Toast, Icon, Tooltip
2. **Use design tokens** from `tokens.css` — Zero hardcoded colors, spacing, typography
3. **No duplicate components** — Check existing before creating
4. **Module-specific components** in `components/chat/`, `components/scheme/`, `components/application/`

---

## API Contract Compliance

- **Request/Response** must match `openapi.yaml` exactly
- **Validation** via Pydantic schemas (backend) and TypeScript types (frontend)
- **Contract tests** run in CI (Schemathesis)
- **Breaking changes** require 6-month deprecation + approval

---

## Database Modification Rules

1. **Create migration:** `alembic revision --autogenerate -m "description"`
2. **Review generated SQL** — No data loss, correct constraints
3. **Test:** `alembic upgrade head` + `alembic downgrade -1`
4. **Code review required** for all migrations
5. **No destructive changes** in production without 2-phase approach

---

## Security and Privacy Requirements

| Rule | Implementation |
|---|---|
| No secrets in frontend | API keys only in backend `.env` |
| HTTPS mandatory | All non-localhost environments |
| Minimal data collection | Only journey-relevant fields |
| Consent before collection | Notice before first personal question |
| No sensitive identifiers | `aadhaar_last4` only, never full Aadhaar |
| Session isolation | Sessions cannot access each other's data |
| Rate limiting | 60 req/min per session, 1000 req/min per API key |

---

## Input Validation Rules

- **Backend:** Pydantic schemas on ALL endpoints
- **Frontend:** Client-side validation + server-side enforcement
- **Sanitization:** React auto-escapes; SQLAlchemy ORM prevents SQL injection
- **File uploads:** Not in MVP

---

## Error-Handling Conventions

### Backend (FastAPI)
```python
# Custom exceptions in core/exceptions.py
class AppException(Exception):
    def __init__(self, code: str, message: str, status_code: int = 500, details: dict = None):
        self.code = code
        self.message = message
        self.status_code = status_code
        self.details = details

# Global handler returns standard ErrorResponse
```

### Frontend (React)
- **API interceptor** handles 401, 410, 503 globally
- **Toast notifications** for user-facing errors
- **Inline field errors** for validation
- **Error boundary** catches React render errors

### Standard Error Codes
| Code | HTTP | Use Case |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Bad request body/query |
| `SESSION_EXPIRED` | 410 | Session timeout |
| `SESSION_MISMATCH` | 403 | Wrong session ownership |
| `SERVICE_UNAVAILABLE` | 503 | BHASHINI/LLM down |
| `CONFLICT` | 409 | Duplicate application |

---

## Coding Standards

### Python (Backend)
- **Formatter:** `ruff format` (line length 100)
- **Linter:** `ruff check` + `mypy --strict`
- **Type hints:** Required on all functions
- **Docstrings:** Google style for public APIs
- **Imports:** `isort` (stdlib → third-party → local)

### JavaScript/React (Frontend)
- **Formatter:** `prettier` (single quotes, trailing commas)
- **Linter:** `eslint` (React, TypeScript recommended)
- **Components:** Functional + hooks only
- **State:** Context + useReducer for global, useState for local
- **Props:** TypeScript interfaces (`.tsx` files)

### Git Commits
```
<type>(<scope>): <subject>

<body>

<footer>
```
Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`
Scopes: `m1`, `m2`, `m3`, `shared`, `infra`, `extension`

---

## Testing Requirements

| Level | Tool | Coverage Target |
|---|---|---|
| Unit | Vitest (FE), pytest (BE) | >80% services/hooks |
| Component | Vitest + RTL | All shared components |
| API Contract | Schemathesis | All 14 endpoints |
| Integration | pytest + TestClient | Cross-module workflows |
| E2E | Playwright | 8 critical journeys |
| Accessibility | axe-core | WCAG 2.1 AA |
| Performance | k6 | p95 < 500ms API |

**Run before commit:** `npm test` (frontend), `pytest` (backend)

---

## Git Workflow

### Branches
```
main                    # Protected, deployable
feature/m1-frontend     # Dev 1
feature/m1-backend      # Dev 3
feature/m2-fullstack    # Dev 4
feature/m3-backend      # Dev 2
feature/m3-frontend     # Dev 1
feature/extension       # Dev 1+2
feature/shared-infra    # Dev 2
```

### Pull Request Rules
1. All CI checks pass (lint, type, test, contract, coverage)
2. Coverage >80% on changed files
3. No new accessibility violations
4. Code review approved by 1 other developer
5. No contract violations (validated by schemathesis)
6. Squash merge to main

### Integration Branches
- `integration/phase-2` — M1 complete
- `integration/phase-3` — M2 complete
- `integration/phase-4` — M3 complete
- `integration/phase-5` — Extension complete

---

## Forbidden Actions

| Action | Why | Alternative |
|---|---|---|
| Modify `tokens.css` without approval | Breaks design consistency | Create change request |
| Import across module boundaries | Violates architecture | Use API endpoints |
| Direct database queries on other modules' tables | Ownership violation | Use owning module's API |
| Create duplicate UI components | Maintenance burden | Use shared components |
| Hardcode colors/spacing | Design token violation | Use `var(--token-name)` |
| Auto-submit forms in extension | BR-013 violation | Citizen must click submit |
| Skip confirmation checkbox | BR-014 violation | Required by contract |
| Store full Aadhaar/biometrics | Privacy violation | Only last 4 digits |
| Commit without tests | Quality gate | Write tests first |
| Change API without updating contracts | Breaks consumers | Update API_CONTRACT.md + openapi.yaml |

---

## Final Reporting Requirements

When completing a task, report:

1. **Files changed** — List with paths
2. **Tests added/updated** — Coverage impact
3. **Contract compliance** — Verified against which documents
4. **Breaking changes** — None expected; if any, detail migration
5. **Known limitations** — Any deviations from contracts
6. **Follow-up needed** — Blockers, dependencies, review items

---

## Quick Reference: Module Ownership

| Area | Owner | Key Files |
|---|---|---|
| **M1 Frontend** | Dev 1 | `pages/WelcomePage.jsx`, `pages/ConversationPage.jsx`, `pages/InformationReviewPage.jsx`, `components/chat/**` |
| **M1 Backend** | Dev 3 | `services/conversation/**`, `services/integrations/llm/**`, `services/integrations/speech/**`, `api/routes/chat.py` |
| **M2 Full-stack** | Dev 4 | `services/eligibility/**`, `services/documents/**`, `api/routes/schemes.py`, `api/routes/eligibility.py`, `api/routes/documents.py`, `pages/SchemeRecommendationPage.jsx`, `pages/DocumentPreparationPage.jsx`, `components/scheme/**` |
| **M3 Backend** | Dev 2 | `services/applications/**`, `api/routes/applications.py`, `api/routes/grievances.py` |
| **M3 Frontend** | Dev 1 | `pages/ApplicationAssistancePage.jsx`, `pages/FinalReviewPage.jsx`, `pages/MyApplicationsPage.jsx`, `pages/ApplicationDetailPage.jsx`, `components/application/**` |
| **Extension** | Dev 1+2 | `extension/**` |
| **Shared Frontend** | Dev 1 | `components/common/**`, `styles/tokens.css`, `services/api.js`, `hooks/useSession.js` |
| **Shared Backend** | Dev 2 | `core/**`, `alembic/`, `main.py` |

---

*End of AGENTS.md*