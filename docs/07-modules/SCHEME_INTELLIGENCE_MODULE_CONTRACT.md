# SCHEME INTELLIGENCE MODULE CONTRACT (Module 2)

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Module ID:** M2
> - **Module Name:** Scheme Intelligence, Eligibility & Preparation
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Output Path:** `docs/07-modules/SCHEME_INTELLIGENCE_MODULE_CONTRACT.md`
> - **Dependencies:** All previous contract documents

---

## 1. Module Identity

| Attribute | Value |
|---|---|
| **Module ID** | M2 |
| **Module Name** | Scheme Intelligence, Eligibility & Preparation |
| **Purpose** | Find relevant government services, evaluate available information against requirements, and guide document preparation |
| **Responsible Developer Role** | Developer 4 — Scheme & Process Intelligence Specialist |
| **Technologies** | JSON, Python, SQL, SQLAlchemy, official source research |

---

## 2. Module Purpose

This module is the knowledge and reasoning engine of the system. It maintains the verified scheme knowledge base, evaluates citizen eligibility against deterministic rules (not AI), and provides document preparation guidance. The module ensures all scheme information is traceable to official sources with verification metadata.

**Core Responsibility:** Bridge the gap between citizen's structured profile (from Module 1) and the formal government scheme requirements, providing transparent eligibility evaluation and actionable document guidance.

---

## 3. Module Responsibilities

### 3.1 Confirmed Responsibilities

| # | Responsibility | Description | Related FR | Related WF |
|---|---|---|---|---|
| R1 | Scheme Knowledge Base | Maintain verified scheme records with source metadata | FR-013 | WF-007 |
| R2 | Scheme Discovery | Identify potentially relevant schemes for citizen's jurisdiction/profile | FR-009 | WF-007 |
| R3 | Eligibility Evaluation | Deterministic rule engine evaluation against citizen profile | FR-010 | WF-007 |
| R4 | Eligibility Explanation | Generate human-readable "why this applies" explanations | FR-009 | WF-007 |
| R5 | Missing Information Identification | Identify exactly which fields are needed for complete evaluation | FR-011 | WF-007 |
| R6 | Document Requirements | Present required documents with citizen status (have/missing) | FR-012 | WF-008 |
| R7 | Preparation Guidance | Provide actionable guidance for obtaining missing documents | FR-012 | WF-008 |
| R8 | Scheme Verification | Enforce source_url, last_verified_at, effective dates on all schemes | FR-013 | WF-007 |

### 3.2 Explicit Non-Responsibilities

| # | Non-Responsibility | Reason |
|---|---|---|
| NR1 | Conversation with citizens | Owned by Module 1 |
| NR2 | Information extraction from natural language | Owned by Module 1 |
| NR3 | Session management | Owned by Module 1 |
| NR4 | Portal guidance | Owned by Module 3 |
| NR5 | Application record creation | Owned by Module 3 |
| NR6 | Grievance guidance | Owned by Module 3 |
| NR7 | Voice input/output | Owned by Module 1 |
| NR8 | AI-based eligibility decisions | Rules must be deterministic, not AI-generated |

---

## 4. Module Scope

### 4.1 In Scope (MVP)

- Verified scheme knowledge base (JSON + database)
- One crop insurance scheme (PMFBY Maharashtra 2024)
- Deterministic rule engine with operators: >=, <=, >, <, ==, !=, in_list, not_in_list, date_range
- Per-criterion eligibility results (PASS/FAIL/UNKNOWN)
- Overall status: potentially_eligible, not_meeting_criterion, insufficient_information
- Document checklist with status inference (have/missing/verify)
- Source citation on all scheme data
- Expired scheme filtering (effective_until)
- Scheme data verification workflow

### 4.2 Out of Scope (MVP)

- Multiple scheme comparison UI
- Complex multi-scheme eligibility
- AI-generated explanations (template-based only)
- Live government API integration
- Scheme recommendation ML model
- Multi-jurisdiction support (Maharashtra only for MVP)

---

## 5. User Stories

| ID | User Story | Acceptance Criteria |
|---|---|---|
| US-010 | As a citizen, I want to see which schemes match my profile so that I know my options | Ranked list with eligibility status shown after review |
| US-011 | As a citizen, I want to understand why a scheme applies to me so that I trust the recommendation | "Why this applies" shows matched criteria with source references |
| US-012 | As a citizen, I want to know if I'm potentially eligible so that I can decide to proceed | Clear badge: Potentially Eligible / Not Eligible / Insufficient Info |
| US-013 | As a citizen, I want to know what information is missing so that I can provide it | Missing criteria listed with guidance on how to obtain |
| US-014 | As a citizen, I want to see required documents and which I have so that I can prepare | Checklist with ✅ Have, ❌ Missing, ⚠️ Verify status |
| US-015 | As a citizen, I want guidance on getting missing documents so that I can complete my application | Each missing doc has "How to obtain" with official source |
| US-016 | As a scheme admin, I want all scheme data verified so that citizens get accurate info | Every scheme has source_url, last_verified_at, effective dates |

---

## 6. Functional Requirements

| FR ID | Title | Description | Priority |
|---|---|---|---|
| FR-009 | Scheme Recommendation | Match citizen profile to schemes; rank by relevance | P0 |
| FR-010 | Eligibility Rule Evaluation | Deterministic evaluation against verified rules | P0 |
| FR-011 | Missing Information Identification | Identify and request missing fields for evaluation | P0 |
| FR-012 | Document Requirement Presentation | Show documents with status and preparation guidance | P0 |
| FR-013 | Scheme Data Verification | Enforce source metadata on all scheme records | P0 |

---

## 7. Related Business Rules

| BR ID | Rule | Enforcement |
|---|---|---|
| BR-007 | Verified rules only | SchemeService validates source_url, last_verified_at |
| BR-008 | Guidance not approval | UI always shows "Potentially eligible" never "Approved" |
| BR-009 | Source citation required | All scheme info displays source_url and last_verified_at |
| BR-010 | Expired schemes hidden | Query filter excludes past effective_until |
| BR-011 | Missing info = ask | Return to conversation for specific missing fields |
| BR-012 | Document status inference | Infer likely_have from profile (e.g., Aadhaar for Indian citizens) |

---

## 8. Complete Workflow

### 8.1 Scheme Recommendation & Eligibility Evaluation (WF-007)
```
1. M1 triggers: POST /eligibility/evaluate {citizen_profile, scheme_id}
2. SchemeService.get_active_schemes(jurisdiction) → List[Scheme]
3. For each scheme: RuleEngine.evaluate(citizen_profile, scheme.eligibility_rules)
4. RuleEngine processes each criterion:
   - Extract field value from citizen_profile
   - Apply operator (>=, <=, in_list, etc.)
   - Result: PASS / FAIL / UNKNOWN
5. Compute overall_status:
   - ALL mandatory PASS → potentially_eligible
   - ANY mandatory FAIL → not_meeting_criterion
   - ANY mandatory UNKNOWN → insufficient_information
6. Rank schemes: potentially_eligible first, then by relevance
7. Generate explanation for top scheme using template
8. Return {schemes, recommended_scheme, eligibility_result, explanation}
9. M1 writes recommended_scheme_id, eligibility_result to session
```

### 8.2 Document Preparation Guidance (WF-008)
```
1. Citizen navigates to /documents/{schemeId}
2. Frontend → GET /documents/{scheme_id}
3. DocumentService.get_requirements(scheme_id) → Scheme.required_documents
4. For each document: infer citizen_status from profile
   - aadhaar → "have" (assume Indian citizen)
   - land_record → "missing" (unless profile has land details)
   - bank_passbook → "missing"
5. Generate preparation_guidance text
6. Return {documents[], preparation_guidance}
7. Frontend displays DocumentChecklist with Toggle for citizen to mark "have"
8. Citizen clicks "Proceed to Apply" → writes documents_prepared to session
```

---

## 9. Frontend Specification

### 9.1 Screen and Route Inventory

| Screen | Route | Component | Purpose |
|---|---|---|---|
| Scheme Recommendation | `/scheme/:schemeId` | `SchemeRecommendationPage` | Show matched scheme with eligibility |
| Document Preparation | `/documents/:schemeId` | `DocumentPreparationPage` | Document checklist with guidance |

### 9.2 Component Inventory

| Component | Path | Responsibility | Props |
|---|---|---|---|
| `SchemeRecommendationPage` | `pages/SchemeRecommendationPage.jsx` | Main scheme recommendation screen | `schemeId` from route |
| `SchemeCard` | `components/scheme/SchemeCard.jsx` | Scheme name, category, description | `scheme` object |
| `EligibilityBadge` | `components/scheme/EligibilityBadge.jsx` | Status badge with text+color | `status` (potentially_eligible/not_eligible/insufficient) |
| `EligibilityExplanation` | `components/scheme/EligibilityExplanation.jsx` | "Why this applies" narrative | `explanation`, `criteria_results` |
| `CriteriaList` | `components/scheme/CriteriaList.jsx` | Matched/missing criteria lists | `criteria`, `type` (matched/missing) |
| `DocumentPreparationPage` | `pages/DocumentPreparationPage.jsx` | Document checklist screen | `schemeId` from route |
| `DocumentChecklist` | `components/scheme/DocumentChecklist.jsx` | List of DocumentCard components | `documents[]`, `onToggle(docId)` |
| `DocumentCard` | `components/scheme/DocumentCard.jsx` | Single document with status, guidance | `document`, `onToggle` |
| `StatusIcon` | `components/scheme/StatusIcon.jsx` | ✅/❌/⚠️ icons | `status` (have/missing/verify) |
| `GuidancePanel` | `components/scheme/GuidancePanel.jsx` | Expandable preparation guidance | `guidance`, `source_reference` |
| `MissingInfoBanner` | `components/scheme/MissingInfoBanner.jsx` | Banner for insufficient information | `missing_criteria[]` |

### 9.3 State Management

**Hooks:**
- `useScheme(schemeId)` — Fetch scheme details, eligibility result
- `useDocuments(schemeId)` — Fetch document requirements
- `useEligibility()` — Trigger evaluation, manage result state

---

## 10. Backend Specification

### 10.1 Service Responsibilities

| Service | Path | Responsibility |
|---|---|---|
| `SchemeService` | `services/eligibility/scheme_service.py` | Scheme CRUD, retrieval, verification, seeding |
| `RuleEngine` | `services/eligibility/rule_engine.py` | Deterministic eligibility evaluation |
| `DocumentService` | `services/documents/document_service.py` | Document checklist, status inference, guidance |

### 10.2 API Endpoints (Owned)

| Endpoint | Method | Path | Description |
|---|---|---|---|
| API-006 | GET | `/schemes` | List schemes with filters |
| API-007 | GET | `/schemes/{id}` | Get scheme details (rules, documents) |
| API-008 | POST | `/eligibility/evaluate` | Evaluate citizen profile |
| API-009 | GET | `/documents/{scheme_id}` | Get document requirements with citizen status |

### 10.3 Database Entities (Owned)

| Table | Model | Path |
|---|---|---|
| `schemes` | `Scheme` | `models/scheme.py` |
| `source_records` | `SourceRecord` | `models/source.py` |

### 10.4 Key Data Structures

**Scheme.eligibility_rules (JSONB):**
```json
{
  "rules": [
    {
      "criterion_id": "land_ownership",
      "field": "land_area",
      "operator": ">=",
      "value": 0.5,
      "unit": "acres",
      "mandatory": true,
      "description": "Must own at least 0.5 acres of cultivable land"
    },
    {
      "criterion_id": "crop_type",
      "field": "crop",
      "operator": "in_list",
      "value": ["soybean", "cotton", "wheat", "rice", "maize"],
      "mandatory": true,
      "description": "Crop must be covered under the scheme"
    }
  ]
}
```

**Scheme.required_documents (JSONB):**
```json
{
  "documents": [
    {
      "document_id": "aadhaar",
      "name": "Aadhaar Card",
      "description": "Identity proof",
      "mandatory": true,
      "obtaining_guidance": "Download from uidai.gov.in or visit nearest Aadhaar centre",
      "source_reference": "UIDAI"
    }
  ]
}
```

**EligibilityResult (API Response):**
```json
{
  "scheme_id": "uuid",
  "overall_status": "potentially_eligible",
  "criteria_results": [
    {"criterion_id": "land_ownership", "field": "land_area", "operator": ">=", "expected": 0.5, "actual": 2.0, "result": "PASS", "mandatory": true}
  ],
  "missing_criteria": [],
  "explanation": "आपण २ एकर सोयाबीन पीक घेतले आहे...",
  "evaluated_at": "2026-12-04T14:05:00Z"
}
```

---

## 11. Shared Component Dependencies

| Component | Source | Usage |
|---|---|---|
| Design Tokens | `frontend/src/styles/tokens.css` | All styling |
| `Button` | `components/common/Button.jsx` | Actions |
| `Card` | `components/common/Card.jsx` | Scheme card, document card |
| `Badge` | `components/common/Badge.jsx` | Category, mandatory, eligibility badge |
| `Toggle` | `components/common/Toggle.jsx` | "I have this" document marking |
| `Icon` | `components/common/Icon.jsx` | Status icons, Lucide icons |
| `Tooltip` | `components/common/Tooltip.jsx` | Guidance hints |
| `api.js` | `services/api.js` | HTTP client |
| `language.js` | `utils/language.js` | Translations |
| `format.js` | `utils/format.js` | Number formatting |

---

## 12. Inter-Module Dependencies

### 12.1 M1 → M2 (Eligibility Trigger)
- **M1 calls:** `POST /api/v1/eligibility/evaluate` with `citizen_profile`
- **M2 returns:** `EligibilityResult` with `recommended_scheme_id`
- **M2 writes to session:** `recommended_scheme_id`, `eligibility_result`, `documents_prepared`

### 12.2 M2 → M3 (Scheme Data for Application)
- **M3 reads:** `GET /api/v1/schemes/{id}` for portal URL, instructions
- **M3 reads:** `GET /api/v1/documents/{scheme_id}` for document mapping
- **Session provides:** `recommended_scheme_id`, `documents_prepared`

### 12.3 M2 → M1 (Results for Navigation)
- **M1 reads session:** `GET /api/v1/chat/session/{id}` gets `recommended_scheme_id`, `eligibility_result`
- **Used for:** Navigation to `/scheme/{id}` and `/documents/{id}`

---

## 13. Inputs and Outputs

### 13.1 Inputs
| Input | Source | Format |
|---|---|---|
| Citizen profile | M1 (via API) | Structured JSON (land_area, crop, district, income, etc.) |
| Scheme ID | M1 (via API) | UUID |
| Scheme data updates | Admin/Manual | JSON files + verification metadata |
| Jurisdiction filter | Frontend | String (default: Maharashtra) |

### 13.2 Outputs
| Output | Consumer | Format |
|---|---|---|
| Ranked scheme list | M1, Frontend | Array of SchemeSummary |
| Eligibility result | M1, Frontend | EligibilityResult with per-criterion details |
| Recommended scheme ID | M1 (session), M3 | UUID written to session |
| Document checklist | Frontend, M3 | Array of DocumentStatus with citizen_status |
| Preparation guidance | Frontend | Text with actionable steps |
| Missing criteria list | M1 (for conversation) | Array of field names |

---

## 14. Validation Rules

| Field | Rule | Error Code |
|---|---|---|
| `scheme_id` (path) | Valid UUID, exists, is_active | NOT_FOUND |
| `citizen_profile.land_area` | Number > 0, max 2 decimals | VALIDATION_ERROR |
| `citizen_profile.land_unit` | Enum: acres, hectares, guntha | VALIDATION_ERROR |
| `citizen_profile.annual_income` | Integer > 0, max 999999999 | VALIDATION_ERROR |
| `scheme.eligibility_rules` | Valid JSON structure with required fields | VALIDATION_ERROR |
| `scheme.required_documents` | Valid JSON structure with required fields | VALIDATION_ERROR |
| `scheme.source_url` | Required, valid URI | VALIDATION_ERROR |
| `scheme.last_verified_at` | Required, valid timestamp | VALIDATION_ERROR |
| `scheme.effective_from` | Required, date | VALIDATION_ERROR |
| `scheme.effective_until` | Nullable, date >= effective_from | VALIDATION_ERROR |

---

## 15. Error Handling

| Error Scenario | Handling | User Message |
|---|---|---|
| No schemes match jurisdiction | Return empty list with guidance | "या विभागात कोणतेही योजना उपलब्ध नाही" |
| Scheme not found | 404 NOT_FOUND | "योजना सापडली नाही" |
| Scheme expired (past effective_until) | Excluded from results automatically | (Not shown) |
| Rule engine error | Log error, return 500 | "पात्रता तपासताना त्रुटी आली" |
| Missing mandatory citizen field | Return UNKNOWN for that criterion | "माहिती अपूर्ण: [field]" |
| Document data missing | Return document with "Data unavailable" | "दस्तऐवज माहिती उपलब्ध नाही" |
| Database error | Retry with backoff, 500 if persistent | "तांत्रिक त्रुटी, पुन्हा प्रयत्न करा" |

---

## 16. Security Requirements

| Requirement | Implementation |
|---|---|
| Scheme data integrity | Only M2 writes schemes; source_url, last_verified_at required |
| No citizen PII in scheme data | Schemes contain only rules, not personal data |
| Verification audit trail | source_records table tracks every verification |
| Expired scheme protection | effective_until enforced at query level |
| HTTPS for all API calls | Enforced by infrastructure |

---

## 17. Edge Cases

| Edge Case | Handling |
|---|---|
| Citizen profile missing mandatory field | Criterion result = UNKNOWN; overall = insufficient_information |
| Multiple schemes potentially eligible | Rank by: mandatory criteria passed count, relevance score |
| Scheme has no eligibility rules | Treat as potentially_eligible with warning |
| Document status inference wrong | Citizen can override via Toggle |
| Scheme superseded by new version | Old scheme effective_until set; new scheme effective_from set |
| Jurisdiction mismatch | Filter by session jurisdiction (Maharashtra for MVP) |
| Rule operator not supported | Validation error at scheme creation; log unsupported operator |

---

## 18. Testing Requirements

### 18.1 Unit Tests
- `RuleEngine.evaluate()` — All operators (>=, <=, in_list, etc.) with various inputs
- `SchemeService` — CRUD, filtering, verification workflow
- `DocumentService` — Status inference logic, guidance generation
- JSON schema validation for eligibility_rules, required_documents

### 18.2 Integration Tests
- Full eligibility evaluation flow with PMFBY scheme
- Document checklist generation with various citizen profiles
- Scheme listing with filters (jurisdiction, category, active)
- Expired scheme exclusion

### 18.3 Acceptance Tests
| Test ID | Scenario | Expected |
|---|---|---|
| AT-010 | Citizen with 2 acres soybean in Pune | PMFBY potentially_eligible, all criteria PASS |
| AT-011 | Citizen with 0.2 acres | not_meeting_criterion, land_ownership FAIL |
| AT-012 | Citizen missing land_area | insufficient_information, missing_criteria includes land_area |
| AT-013 | Document checklist for PMFBY | 3 docs: aadhaar (have), land_record (missing), bank_passbook (missing) |
| AT-014 | Expired scheme (effective_until passed) | Excluded from GET /schemes |
| AT-015 | Scheme without source_url | Creation rejected with VALIDATION_ERROR |

---

## 19. Allowed Files and Directories

### Frontend
```
frontend/src/pages/SchemeRecommendationPage.jsx
frontend/src/pages/DocumentPreparationPage.jsx
frontend/src/components/scheme/**
```

### Backend
```
backend/app/services/eligibility/**
backend/app/services/documents/**
backend/app/api/routes/schemes.py
backend/app/api/routes/eligibility.py
backend/app/api/routes/documents.py
backend/app/models/scheme.py
backend/app/models/source.py
backend/app/schemas/scheme.py
backend/app/schemas/eligibility.py
backend/app/data/schemes/ (JSON files)
backend/app/data/seed.py
```

---

## 20. Forbidden Modifications

| Forbidden | Reason |
|---|---|
| Import from `services/conversation/` | Module boundary violation |
| Import from `services/applications/` | Module boundary violation |
| Direct query `sessions` table | Use M1 API |
| Direct query `citizen_information` table | Use M1 API |
| Direct query `applications` table | Use M3 API |
| Modify `tokens.css` | Shared resource, requires approval |
| Create duplicate UI components | Use shared components |
| Hardcode colors/spacing | Use design tokens |
| AI-based eligibility logic | Must be deterministic rule engine |

---

## 21. Definition of Done

- [ ] Both screens implemented and responsive (mobile, desktop, kiosk)
- [ ] All 4 API endpoints match API_CONTRACT.md exactly
- [ ] Database models match DATABASE_CONTRACT.md
- [ ] Rule engine evaluates deterministically (no AI)
- [ ] PMFBY Maharashtra 2024 scheme seeded with verified data
- [ ] All scheme records have source_url and last_verified_at
- [ ] Expired schemes excluded from results
- [ ] Document checklist shows correct status inference
- [ ] Design token compliance: zero hardcoded values
- [ ] Unit tests: >80% coverage for rule engine, services
- [ ] Integration tests: All acceptance tests pass
- [ ] No forbidden imports or database access
- [ ] Code review completed
- [ ] Documentation updated

---

## 22. Integration Requirements

### 22.1 Provided to M1 (Chatbot)
- `POST /api/v1/eligibility/evaluate` accepts `citizen_profile`, returns `EligibilityResult`
- Session updated with `recommended_scheme_id`, `eligibility_result`, `documents_prepared`

### 22.2 Provided to M3 (Application Assistance)
- `GET /api/v1/schemes/{id}` returns full scheme with portal_url, instructions
- `GET /api/v1/documents/{scheme_id}` returns documents with citizen_status
- Session provides `recommended_scheme_id`, `documents_prepared`

### 22.3 Consumed from M1
- `citizen_profile` from `POST /eligibility/evaluate` request body
- Session `extracted_information` via `GET /chat/session/{id}`

---

## 23. Blocking Dependencies

| Dependency | Status | Impact if Missing |
|---|---|---|
| Verified PMFBY scheme data | NOT SPECIFIED | Cannot seed database; evaluation returns empty |
| Official source URLs | NOT SPECIFIED | Cannot meet BR-009 (source citation) |
| Rule operator specifications | CONFIRMED | Rule engine implementation defined |
| Document obtaining guidance | NOT SPECIFIED | Guidance panels empty |

---

*End of SCHEME_INTELLIGENCE_MODULE_CONTRACT.md*