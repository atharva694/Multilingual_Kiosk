# IMPLEMENTATION AND INTEGRATION PLAN

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** All previous contract documents

---

## 1. Development Strategy

### 1.1 Approach: Vertical Feature Slices

We use **vertical feature slices** rather than horizontal layer-by-layer development. Each slice delivers a complete, testable piece of functionality across all layers (frontend, backend, database).

**Benefits:**
- Early integration validation
- Progressive functionality for demos
- Reduced integration risk
- Each developer owns full-stack for their slice

### 1.2 Team Structure & Ownership

| Developer | Role | Primary Module | Secondary Responsibilities |
|---|---|---|---|
| **Dev 1** | Frontend Lead | M1 (UI), M3 (UI) | Design system, shared components, kiosk mode |
| **Dev 2** | Backend Lead | M3 (Backend), Shared Infra | Database, API framework, auth, deployment, M1/M3 backend integration |
| **Dev 3** | Conversational AI | M1 (Backend) | LLM integration, extraction, question generation, BHASHINI |
| **Dev 4** | Scheme Intelligence | M2 (Full-stack) | Scheme data, rule engine, document service, verification |

### 1.3 Development Principles

1. **Contract-First:** All implementation follows frozen contracts (API, DB, UI)
2. **Mock-First:** Develop against mock APIs until contracts are stable
3. **Test-Driven:** Write tests before or with implementation
4. **Small Commits:** Frequent, focused commits with clear messages
5. **No Silent Changes:** Any contract deviation requires formal change request

---

## 2. Development Phases

Based on PROJECT_BASELINE.md Section 13 (Development Sequence):

### Phase 0: Foundation & Agreement (Week 1) ✅ **COMPLETE**
- [x] Freeze technology stack
- [x] Freeze colour palette
- [x] Approve folder structure
- [x] Approve database entities
- [x] Approve API contracts
- [x] Define module responsibilities
- [x] Finalize initial citizen journey

**Deliverables:** All contract documents (this repository)

---

### Phase 1: Project Skeleton (Week 2)

**Goal:** Running integrated application with basic navigation

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-001 | Create GitHub repo with folder structure | Dev 2 | — | Repository with all directories |
| TASK-002 | Initialize React + Vite frontend | Dev 1 | TASK-001 | `npm run dev` works |
| TASK-003 | Initialize FastAPI backend | Dev 2 | TASK-001 | `uvicorn` runs, `/docs` accessible |
| TASK-004 | Configure SQLite + SQLAlchemy + Alembic | Dev 2 | TASK-003 | Migrations run, tables created |
| TASK-005 | Implement design tokens (tokens.css) | Dev 1 | TASK-002 | All tokens defined, imported |
| TASK-004 | Create shared UI components (Button, Card, Input, etc.) | Dev 1 | TASK-005 | Component library usable |
| TASK-007 | Implement API client with interceptors | Dev 1 | TASK-003 | `api.js` with auth, errors |
| TASK-008 | Set up React Router with route hierarchy | Dev 1 | TASK-002 | All routes navigable |
| TASK-009 | Implement session management (frontend + backend) | Dev 1 + Dev 2 | TASK-003, TASK-008 | Session create/get works |
| TASK-010 | Configure CORS, security, logging | Dev 2 | TASK-003 | Production-ready middleware |
| TASK-011 | Set up CI/CD pipeline (lint, test, build) | Dev 2 | TASK-001 | GitHub Actions passing |
| TASK-012 | Create mock BHASHINI/LLM servers (MSW/Prism) | Dev 3 | TASK-003 | Mocks for development |

**Integration Checkpoint 1:** Frontend ↔ Backend communication verified
- Session creation → language selection → first question displayed

---

### Phase 2: Core Conversational Workflow (Weeks 3-4)

**Goal:** Complete guided conversation for crop insurance

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-013 | WelcomePage + LanguageSelector | Dev 1 | Phase 1 | Language selection works |
| TASK-014 | ConversationPage + QuestionCard + AnswerInput | Dev 1 | TASK-013 | Conversation UI complete |
| TASK-015 | ConversationHistory with edit capability | Dev 1 | TASK-014 | History + correction UI |
| TASK-016 | VoiceControls (mic, transcript, TTS) | Dev 1 + Dev 3 | TASK-014 | Voice UI (mocked BHASHINI) |
| TASK-017 | SessionService (CRUD, expiry, resumption) | Dev 3 | Phase 1 | Backend session management |
| TASK-018 | ExtractionService (LLM + fallback) | Dev 3 | TASK-012 | Structured extraction working |
| TASK-019 | QuestionService (next question logic) | Dev 3 | TASK-018 | Dynamic question generation |
| TASK-020 | Chat API routes (5 endpoints) | Dev 3 | TASK-017 | All chat APIs functional |
| TASK-021 | InformationReviewPage + ReviewSection + ReviewField | Dev 1 | TASK-015 | Review screen with edits |
| TASK-022 | Correction API + cascade re-evaluation | Dev 3 | TASK-019 | Answer correction works |
| TASK-023 | BHASHINI integration (ASR/TTS client) | Dev 3 | TASK-012 | Real BHASHINI calls (sandbox) |
| TASK-024 | Circuit breaker + fallback for BHASHINI/LLM | Dev 3 | TASK-023 | Graceful degradation |
| TASK-025 | Unit tests for all M1 services | Dev 3 | TASK-018, TASK-019 | >80% coverage |
| TASK-026 | Integration tests: full conversation flow | Dev 1 + Dev 3 | TASK-022 | WF-001 to WF-006 pass |

**Integration Checkpoint 2:** Complete conversation flow working
- Welcome → Language → 6 Questions → Review → Correction → Confirm

---

### Phase 3: Scheme Intelligence (Weeks 5-6)

**Goal:** Scheme recommendation, eligibility, documents

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-027 | Scheme JSON data structure + seed script | Dev 4 | Phase 1 | PMFBY-MH-2024 seeded |
| TASK-028 | SchemeService (CRUD, filtering, verification) | Dev 4 | TASK-027 | Scheme management |
| TASK-029 | RuleEngine (all operators, PASS/FAIL/UNKNOWN) | Dev 4 | TASK-027 | Deterministic evaluation |
| TASK-030 | DocumentService (status inference, guidance) | Dev 4 | TASK-027 | Document checklist logic |
| TASK-031 | Scheme API routes (4 endpoints) | Dev 4 | TASK-028 | All scheme APIs functional |
| TASK-032 | SchemeRecommendationPage + components | Dev 1 | TASK-021 | Scheme UI with badge, explanation |
| TASK-033 | DocumentPreparationPage + DocumentChecklist | Dev 1 | TASK-032 | Document UI with toggles |
| TASK-034 | Eligibility evaluation integration (M1→M2) | Dev 3 + Dev 4 | TASK-022, TASK-030 | Session data passed correctly |
| TASK-035 | Document preparation integration (M2→M3) | Dev 4 + Dev 2 | TASK-033 | Session data for extension |
| TASK-036 | Unit tests for RuleEngine, SchemeService | Dev 4 | TASK-029 | >80% coverage |
| TASK-036 | Integration tests: eligibility + documents | Dev 4 | TASK-034 | WF-007, WF-008 pass |

**Integration Checkpoint 3:** Scheme intelligence working
- Review → Eligibility → Scheme → Documents → Apply

---

### Phase 4: Application Assistance (Weeks 7-8)

**Goal:** Portal guidance, extension, final review, application record

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-037 | ApplicationAssistancePage + PortalCard | Dev 1 | TASK-033 | Portal guidance UI |
| TASK-038 | FinalReviewPage + ReviewSummary + ConfirmationDialog | Dev 1 | TASK-037 | Final review with confirmation |
| TASK-039 | MyApplicationsPage + ApplicationList + ApplicationCard | Dev 1 | TASK-038 | Application list UI |
| TASK-040 | ApplicationDetailPage + StatusTimeline + GrievanceCard | Dev 1 | TASK-039 | Detail UI with timeline |
| TASK-041 | ApplicationService (creation, confirmation, snapshot) | Dev 2 | Phase 1 | Application record logic |
| TASK-042 | TrackingService (events, timeline, next actions) | Dev 2 | TASK-041 | Status tracking logic |
| TASK-043 | GrievanceService (guidance by issue_type) | Dev 2 | TASK-042 | Grievance guidance logic |
| TASK-044 | PortalService (URL validation, instructions) | Dev 2 | TASK-041 | Portal integration |
| TASK-045 | Application API routes (5 endpoints) | Dev 2 | TASK-041 | All application APIs functional |
| TASK-046 | Final review → Application creation integration (M1→M3) | Dev 1 + Dev 2 | TASK-038, TASK-041 | Application record created |
| TASK-047 | Status tracking + grievance integration | Dev 2 | TASK-045 | WF-013, WF-014 pass |
| TASK-048 | Unit tests for all M3 services | Dev 2 | TASK-043 | >80% coverage |
| TASK-049 | Integration tests: full application flow | Dev 1 + Dev 2 | TASK-046 | WF-009 to WF-014 pass |

**Integration Checkpoint 4:** Complete application flow working
- Documents → Portal → Extension → Final Review → Application → Tracking

---

### Phase 5: Browser Extension (Week 9)

**Goal:** Working extension for demo form

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-050 | Extension manifest V3 + project structure | Dev 2 | Phase 1 | Extension loads |
| TASK-051 | Background script (session, API calls) | Dev 2 | TASK-050 | Background worker |
| TASK-052 | Content script (field detection, mapping) | Dev 2 | TASK-051 | Form field detection |
| TASK-053 | Field mapping configuration (demo form) | Dev 2 | TASK-052 | Demo form mapped |
| TASK-054 | Tooltip UI (accept/edit/skip/voice) | Dev 1 + Dev 2 | TASK-052 | Field interaction UI |
| TASK-055 | Review banner (filled count, review all) | Dev 1 + Dev 2 | TASK-054 | Review UI |
| TASK-056 | Voice input per field (BHASHINI ASR) | Dev 3 | TASK-023 | Voice in extension |
| TASK-057 | Extension ↔ Backend auth (X-Session-ID + Origin) | Dev 2 | TASK-045 | Secure communication |
| TASK-058 | Popup UI (status, connect/disconnect) | Dev 1 | TASK-050 | Extension popup |
| TASK-059 | Non-negotiable rules enforcement (no auto-submit) | Dev 2 | TASK-054 | BR-013 enforced |
| TASK-060 | Extension testing on demo form | Dev 1 + Dev 2 | TASK-058 | WF-010 passes |

**Integration Checkpoint 5:** Extension working end-to-end
- Portal → Extension detects → Maps → Fills → Reviews → Citizen confirms

---

### Phase 6: Advanced Integrations (Week 10)

**Goal:** Production hardening, kiosk mode, real BHASHINI

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-061 | KioskMode component (fullscreen, auto-reset) | Dev 1 | Phase 1 | Kiosk mode works |
| TASK-062 | Real BHASHINI integration (production credentials) | Dev 3 | TASK-023 | Production voice |
| TASK-063 | PostgreSQL migration (staging) | Dev 2 | TASK-004 | Production DB ready |
| TASK-064 | Load testing + performance optimization | Dev 2 | TASK-063 | Meets NFR targets |
| TASK-065 | Security hardening (rate limits, CSP, headers) | Dev 2 | TASK-010 | Security scan clean |
| TASK-066 | Accessibility audit + fixes | Dev 1 | All UI | WCAG 2.1 AA |
| TASK-067 | Cross-browser testing (Chrome, Edge, Firefox, Safari) | Dev 1 | All UI | Compatibility verified |
| TASK-068 | Mobile responsive testing + fixes | Dev 1 | All UI | All breakpoints work |

---

### Phase 7: Testing & Demonstration (Week 11-12)

**Goal:** Production-ready demonstration

| Task ID | Task | Owner | Dependencies | Output |
|---|---|---|---|---|
| TASK-069 | Full E2E test suite execution | All | Phase 6 | All E2E pass |
| TASK-070 | UAT with 5+ citizens (rural/urban) | All | TASK-069 | UAT sign-off |
| TASK-071 | Kiosk hardware testing (laptop + touchscreen + mic) | Dev 1 | TASK-061 | Hardware validated |
| TASK-072 | Performance benchmarking | Dev 2 | TASK-064 | NFR report |
| TASK-073 | Security penetration testing | Dev 2 | TASK-065 | Security report |
| TASK-074 | Documentation finalization | All | All | Complete docs |
| TASK-075 | Demonstration preparation (scripts, data, slides) | All | TASK-070 | Demo ready |
| TASK-076 | Staging deployment + smoke tests | Dev 2 | TASK-063 | Staging live |
| TASK-077 | Production deployment | Dev 2 | TASK-076 | Production live |

---

## 3. Task Dependency Map

```mermaid
flowchart TD
    P0[Phase 0: Contracts] --> P1[Phase 1: Skeleton]
    P1 --> P2[Phase 2: Conversation]
    P1 --> P3[Phase 3: Scheme Intelligence]
    P2 --> P4[Phase 4: Application]
    P3 --> P4
    P4 --> P5[Phase 5: Extension]
    P5 --> P6[Phase 6: Advanced]
    P6 --> P7[Phase 7: Testing & Demo]
    
    P2 -.->|M1 APIs| P3
    P3 -.->|M2 APIs| P4
    P2 -.->|M1 APIs| P4
    P4 -.->|M3 APIs| P5
```

**Critical Path:** P0 → P1 → P2 → P4 → P5 → P6 → P7
**Parallel Tracks:** P3 (Scheme) can run parallel with P2 (Conversation) after P1

---

## 4. Team Responsibilities Summary

### 4.1 Developer 1 (Frontend Lead)
**Primary:** M1 UI, M3 UI, Design System, Kiosk Mode
**Deliverables:**
- All 9 screens responsive (mobile, desktop, kiosk)
- Design tokens + shared component library
- API client, hooks, state management
- Extension popup + content script UI
- Accessibility compliance

### 4.2 Developer 2 (Backend Lead)
**Primary:** M3 Backend, Shared Infrastructure, Extension Backend, Deployment
**Deliverables:**
- FastAPI application with all 14 endpoints
- Database schema, migrations, seeding
- Authentication, security, logging, config
- CI/CD pipeline, Docker, deployment
- Extension background script + auth
- PostgreSQL migration, load testing

### 4.3 Developer 3 (Conversational AI)
**Primary:** M1 Backend (Conversation, Extraction, Voice)
**Deliverables:**
- SessionService, ExtractionService, QuestionService
- LLM adapter + providers (OpenAI, Anthropic, Local)
- BHASHINI client (ASR/TTS) with circuit breaker
- Prompt templates for Marathi/English/Hindi
- Rule-based extraction fallback
- All M1 unit/integration tests

### 4.4 Developer 4 (Scheme Intelligence)
**Primary:** M2 Full-stack (Schemes, Eligibility, Documents)
**Deliverables:**
- Scheme JSON data + seed script (PMFBY Maharashtra)
- SchemeService, RuleEngine, DocumentService
- All 4 Scheme API endpoints
- Deterministic rule engine (all operators)
- Document status inference + guidance
- Verification workflow + source records
- All M2 unit/integration tests

---

## 5. Shared Infrastructure Ownership

| Component | Owner | Backup |
|---|---|---|
| Database (SQLAlchemy, Alembic) | Dev 2 | Dev 3 |
| Configuration (Pydantic Settings) | Dev 2 | Dev 3 |
| API Framework (FastAPI, middleware) | Dev 2 | Dev 3 |
| Design System (tokens.css) | Dev 1 | Dev 2 |
| Shared UI Components | Dev 1 | Dev 2 |
| API Client (frontend) | Dev 1 | Dev 2 |
| Session Management (frontend) | Dev 1 | Dev 3 |
| Logging & Monitoring | Dev 2 | Dev 3 |
| OpenAPI Spec Generation | Dev 2 | Dev 1 |

---

## 6. Parallel Development Opportunities

| Parallel Track | Tasks | Sync Points |
|---|---|---|
| **Frontend UI Development** | All screen components | After Phase 1 (routes ready) |
| **Backend API Development** | All service implementations | After Phase 1 (DB ready) |
| **Scheme Data Preparation** | JSON files, verification | Before Phase 3 |
| **Extension Development** | Manifest, background, content | After Phase 4 (APIs stable) |
| **Testing Infrastructure** | Mocks, CI/CD, test utils | Continuous from Phase 1 |

---

## 7. Tasks That Must Be Completed Sequentially

| Sequence | Reason |
|---|---|
| Phase 0 → Phase 1 | Contracts must be frozen before implementation |
| Phase 1 → Phase 2/3 | Skeleton (DB, API, Router) needed for features |
| Phase 2 → Phase 4 | Conversation must work before application flow |
| Phase 3 → Phase 4 | Scheme data needed for application |
| Phase 4 → Phase 5 | Application APIs needed for extension |
| Phase 5 → Phase 7 | Extension must work for demo |
| Phase 6 → Phase 7 | Production hardening before UAT |

---

## 8. Repository and Branch Workflow

### 8.1 Branch Strategy

```
main                    # Protected, production-ready
├── feature/m1-frontend     # Dev 1: M1 screens
├── feature/m1-backend      # Dev 3: M1 services
├── feature/m2-fullstack    # Dev 4: M2 all
├── feature/m3-backend      # Dev 2: M3 services
├── feature/m3-frontend     # Dev 1: M3 screens
├── feature/extension       # Dev 1+2: Browser extension
├── feature/shared-infra    # Dev 2: DB, config, CI/CD
├── feature/design-system   # Dev 1: Tokens, components
└── feature/kiosk-mode      # Dev 1: Kiosk wrapper
```

### 8.2 Merge Rules

1. **PR Requirements:**
   - All tests pass (unit, component, contract)
   - Coverage >80% on changed files
   - No new accessibility violations
   - Code review approved by 1 other developer
   - No contract violations (validated by schemathesis)

2. **Merge Order (per phase):**
   - Shared infra first (DB, config, API framework)
   - Backend services + API routes
   - Frontend screens consuming those APIs
   - Integration tests
   - Merge to main

3. **Integration Branches:**
   - `integration/phase-2` — M1 complete
   - `integration/phase-3` — M2 complete
   - `integration/phase-4` — M3 complete
   - `integration/phase-5` — Extension complete

---

## 9. API Mocking Strategy

### 9.1 Development Mocks (MSW for Frontend, Prism for Backend)

| Phase | Mocked Services | Real Services |
|---|---|---|
| Phase 1-2 | BHASHINI, LLM, Scheme APIs | Session, Chat APIs |
| Phase 3 | BHASHINI, LLM | Session, Chat, Scheme APIs |
| Phase 4 | BHASHINI, LLM | All APIs except Extension |
| Phase 5 | BHASHINI, LLM | All APIs |

### 9.2 Mock Data

```typescript
// frontend/mocks/handlers.ts
export const mockSession = {
  session_id: "test-session-uuid",
  language: "mr",
  conversation_status: "conversation",
  extracted_information: { land_area: 2, land_unit: "acres" },
  // ...
};

export const mockScheme = {
  id: "test-scheme-uuid",
  scheme_id: "PMFBY-MH-2024",
  scheme_name: "PMFBY Maharashtra 2024",
  // ...
};

export const mockEligibilityResult = {
  overall_status: "potentially_eligible",
  criteria_results: [{ criterion_id: "land_ownership", result: "PASS", ... }],
  // ...
};
```

### 9.3 Mock-to-Real Transition

1. **Feature flag:** `VITE_USE_MOCKS=true` in `.env`
2. **Gradual replacement:** One endpoint at a time
3. **Contract tests:** Run against both mock and real
3. **Full switch:** When all endpoints implemented

---

## 10. Integration Checkpoints

| Checkpoint | Phase | Verification | Gate |
|---|---|---|---|
| **CP-1** | 1 | Frontend ↔ Backend: Session create → language → first question | Merge to main |
| **CP-2** | 2 | Complete conversation: Welcome → 6 Qs → Review → Correction | Merge to main |
| **CP-3** | 3 | Scheme flow: Review → Eligibility → Scheme → Documents | Merge to main |
| **CP-4** | 4 | Application flow: Docs → Portal → Extension → Review → App → Tracking | Merge to main |
| **CP-5** | 5 | Extension: Detect → Map → Fill → Review → No auto-submit | Merge to main |
| **CP-6** | 6 | Production: Kiosk, PostgreSQL, Real BHASHINI, Load test | Staging deploy |
| **CP-7** | 7 | UAT: 5+ citizens complete journey on kiosk + mobile | Production deploy |

---

## 11. Testing Checkpoints

| Checkpoint | When | Tests Required |
|---|---|---|
| **Pre-Merge** | Every PR | Lint, type-check, unit, component, contract, coverage |
| **Post-Merge** | Every merge to main | Integration tests for affected modules |
| **Phase Complete** | Each integration checkpoint | All integration tests for phase |
| **Pre-Staging** | Before staging deploy | Full E2E suite, accessibility, performance |
| **Pre-Production** | Before production deploy | UAT sign-off, security scan, load test |

---

## 12. Staging Deployment

### 12.1 Staging Environment
- **URL:** `https://staging.ps26088.gov.in`
- **Database:** PostgreSQL 15 (separate from production)
- **BHASHINI:** Sandbox credentials
- **LLM:** Test quota (OpenAI/Anthropic)
- **Extension:** Unlisted Chrome Web Store

### 12.2 Staging Checklist
- [ ] All migrations applied
- [ ] Seed data loaded (PMFBY scheme)
- [ ] Environment variables configured
- [ ] SSL certificates valid
- [ ] Monitoring alerts configured
- [ ] Backup/restore tested
- [ ] Smoke tests pass

---

## 13. Production Deployment

### 13.1 Production Environment
- **URL:** `https://api.ps26088.gov.in` / `https://ps26088.gov.in`
- **Database:** PostgreSQL 15 (primary + replica)
- **Cache:** Redis (sessions, rate limiting)
- **Load Balancer:** Nginx/HAProxy
- **CDN:** Frontend assets
- **BHASHINI:** Production credentials
- **LLM:** Production quota

### 13.2 Deployment Checklist
- [ ] Staging criteria met
- [ ] No Critical/High defects
- [ ] Rollback plan documented (DB migration + Docker image)
- [ ] Runbook updated (deployment, rollback, incidents)
- [ ] Monitoring dashboards live
- [ ] Alerting rules configured
- [ ] Stakeholder sign-off obtained

### 13.3 Rollback Procedure
1. **Application:** Deploy previous Docker image tag
2. **Database:** `alembic downgrade -1` (if migration applied)
3. **Frontend:** Revert CDN to previous build
4. **Extension:** Unpublish new version, previous auto-updates
5. **Verification:** Smoke tests on rolled-back version

---

## 14. Release Criteria

### 14.1 MVP Release (Phase 7 Complete)

| Criterion | Target | Verification |
|---|---|---|
| **Functional** | All 19 FRs implemented | Acceptance tests pass |
| **Non-Functional** | All NFR targets met | Load test, accessibility audit |
| **Quality** | Zero Critical/High defects | Defect tracking |
| **Coverage** | >80% unit, >70% integration | Coverage reports |
| **Security** | No high/critical vulnerabilities | Security scan |
| **Usability** | 5+ citizens complete journey | UAT sign-off |
| **Documentation** | All contracts complete | Docs review |

### 14.2 Post-MVP Releases

| Release | Focus | Timeline |
|---|---|---|
| **v1.1** | Hindi language, additional schemes | +4 weeks |
| **v1.2** | Live portal integration (where APIs exist) | +8 weeks |
| **v1.3** | Multi-kiosk, PostgreSQL optimization | +12 weeks |
| **v2.0** | Admin interface, scheme management | +16 weeks |

---

## 15. Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| BHASHINI API access delayed | High | Voice features blocked | Text-only MVP; mock BHASHINI for dev |
| LLM provider not selected | Medium | Extraction quality unknown | Adapter pattern; rule-based fallback |
| Scheme data unavailable | High | Eligibility can't work | Prioritize PMFBY seeding; manual entry |
| Extension portal changes | Medium | Extension breaks | Demo form only for MVP; config-driven selectors |
| SQLite concurrency limit | Low (MVP) | Single kiosk session | Document limitation; PostgreSQL for prod |
| Team inexperience with AI tools | High | Inconsistent code | Pair programming; code reviews; shared patterns |
| Integration delays | Medium | Schedule slip | Early integration checkpoints; mock-first |

---

## 16. Communication Plan

| Meeting | Frequency | Participants | Purpose |
|---|---|---|---|
| **Daily Standup** | Daily 15 min | All 4 devs | Progress, blockers, sync |
| **Weekly Planning** | Monday 1 hour | All 4 devs | Sprint planning, task assignment |
| **Integration Review** | At each checkpoint | All 4 devs | Demo, verify, merge |
| **Retrospective** | Bi-weekly | All 4 devs | Process improvement |
| **Stakeholder Demo** | Monthly | Devs + stakeholders | Progress demonstration |

---

## 17. Success Metrics

| Metric | Target | Measurement |
|---|---|---|
| **Velocity** | ~20 story points/week/team | GitHub Projects |
| **Defect Rate** | <5 defects/sprint | GitHub Issues |
| **Test Coverage** | >80% unit, >70% integration | Codecov |
| **Build Success** | >95% CI passes | GitHub Actions |
| **Deployment Frequency** | Weekly to staging | Deploy logs |
| **Lead Time** | <2 days (commit → staging) | GitHub Actions |
| **MTTR** | <1 hour (staging) | Incident logs |

---

*End of IMPLEMENTATION_PLAN.md*