# MODULE BOUNDARIES CONTRACT

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** PROJECT_BASELINE.md, PRD.md, WORKFLOW_AND_BUSINESS_RULES.md, TECHNICAL_ARCHITECTURE.md

---

## 1. Overview

This document defines strict ownership and communication boundaries for every approved application module. Four developers will independently implement different parts of the same application using different AI models. This contract prevents:

- Duplicate functionality
- Duplicate components
- Database ownership conflicts
- Uncontrolled cross-module dependencies
- Conflicting API implementations
- Unauthorized modifications to shared files

**Module Count:** Three confirmed functional modules (fourth is PROPOSED but not confirmed)

---

## 2. Module Definitions

### 2.1 Module 1: AI Chatbot & Conversational Intelligence (M1)

| Attribute | Value |
|---|---|
| **Module ID** | M1 |
| **Module Name** | AI Chatbot & Conversational Intelligence |
| **Purpose** | Understand the citizen, ask relevant questions, and convert conversations into structured information |
| **Responsible Developer Role** | Developer 3 — Conversational AI Specialist |
| **Technologies** | Python, LLM integration, Pydantic, BHASHINI integration |

#### 2.1.1 Responsibilities

- Accept natural-language citizen requests (text and voice)
- Support voice and text interaction via BHASHINI
- Understand the citizen's intent and identify service domain
- Identify information required to understand the request
- Ask relevant questions one at a time (guided conversation)
- Extract structured information from citizen responses
- Use conversation context to understand answers
- Present system's interpretation for review where needed
- Support regional-language communication (Marathi, Hindi, English)
- Maintain conversation state and session management
- Allow correction of previous answers with cascade updates

#### 2.1.2 Explicit Non-Responsibilities

- **MUST NOT** independently invent scheme rules, official requirements, or approval decisions
- **MUST NOT** evaluate eligibility against scheme criteria
- **MUST NOT** determine document requirements
- **MUST NOT** guide citizens to official portals
- **MUST NOT** create application records
- **MUST NOT** provide grievance guidance
- **MUST NOT** store scheme data or eligibility rules

#### 2.1.3 Frontend Ownership

| Component | Ownership | Path |
|---|---|---|
| WelcomePage | M1 | `frontend/src/pages/WelcomePage.jsx` |
| ConversationPage | M1 | `frontend/src/pages/ConversationPage.jsx` |
| InformationReviewPage | M1 | `frontend/src/pages/InformationReviewPage.jsx` |
| MessageBubble | M1 | `frontend/src/components/chat/MessageBubble.jsx` |
| QuestionCard | M1 | `frontend/src/components/chat/QuestionCard.jsx` |
| VoiceControls | M1 | `frontend/src/components/chat/VoiceControls.jsx` |
| LanguageSelector | M1 | `frontend/src/components/layout/LanguageSelector.jsx` |
| ConversationHistory | M1 | `frontend/src/components/chat/ConversationHistory.jsx` |

#### 2.1.4 Backend Ownership

| Service/Route | Ownership | Path |
|---|---|---|
| SessionService | M1 | `backend/app/services/conversation/session_service.py` |
| ExtractionService | M1 | `backend/app/services/conversation/extraction_service.py` |
| QuestionService | M1 | `backend/app/services/conversation/question_service.py` |
| LLM Adapter | M1 | `backend/app/services/integrations/llm/adapter.py` |
| LLM Providers | M1 | `backend/app/services/integrations/llm/providers/` |
| Prompt Templates | M1 | `backend/app/services/integrations/llm/prompts/` |
| Speech Service | M1 | `backend/app/services/integrations/speech/speech_service.py` |
| BHASHINI Client | M1 | `backend/app/services/integrations/speech/bhashini_client.py` |
| Chat Routes | M1 | `backend/app/api/routes/chat.py` |
| Session Model | M1 | `backend/app/models/session.py` |
| Message Model | M1 | `backend/app/models/session.py` |
| CitizenInformation Model | M1 | `backend/app/models/citizen.py` |

#### 2.1.5 Database Table Ownership

| Table | Ownership | Access |
|---|---|---|
| sessions | M1 (Owner) | M1: RW, M2: R, M3: R |
| messages | M1 (Owner) | M1: RW, M2: R, M3: R |
| citizen_information | M1 (Owner) | M1: RW, M2: R, M3: R |

#### 2.1.6 API Ownership

| Endpoint | Method | Ownership |
|---|---|---|
| `/api/v1/chat/session` | POST | M1 |
| `/api/v1/chat/session/{id}` | GET | M1 |
| `/api/v1/chat/session/{id}/language` | POST | M1 |
| `/api/v1/chat/message` | POST | M1 |
| `/api/v1/chat/session/{id}/correct` | POST | M1 |

#### 2.1.7 Inputs

- Citizen natural language input (text/voice)
- Language selection
- Correction requests for previous answers
- Session resumption requests

#### 2.1.8 Outputs

- Structured citizen information (extracted_information)
- Next question in citizen's language
- Conversation status updates
- Session state for resumption
- Voice audio responses (via BHASHINI TTS)

#### 2.1.9 Dependencies

| Dependency | Type | Module |
|---|---|---|
| BHASHINI API | External | M1 |
| LLM Provider | External | M1 |
| Session Database | Shared Infrastructure | M1 (owner) |
| Design System | Shared | All |

#### 2.1.10 Permitted Module Interactions

| Interaction | Direction | Description |
|---|---|---|
| M1 → M2 | Trigger | M1 calls M2's eligibility evaluation when conversation complete |
| M1 → M3 | Notify | M1 informs M3 when application record created |
| M2 → M1 | Data | M2 provides recommended_scheme_id to M1 session |
| M3 → M1 | Data | M3 provides application_id to M1 session |

#### 2.1.11 Forbidden Direct Interactions

- M1 **MUST NOT** call M2's SchemeService directly
- M1 **MUST NOT** call M3's ApplicationService directly
- M1 **MUST NOT** read schemes table directly
- M1 **MUST NOT** read applications table directly
- M1 **MUST NOT** import from `backend/app/services/eligibility/` or `backend/app/services/applications/`

#### 2.1.12 Shared Components Consumed

- Design tokens (colors, typography, spacing)
- Common UI components (Button, Input, Card, Modal, Loader, Icon)
- API client (`frontend/src/services/api.js`)
- Session management hook (`frontend/src/hooks/useSession.js`)
- Language utilities (`frontend/src/utils/language.js`)

#### 2.1.13 Shared Resources Used

- Database connection (via shared core)
- Configuration (via shared core)
- Logging (via shared core)
- Error handling (via shared core)

#### 2.1.14 Allowed Directories and Files

**Frontend:**
```
frontend/src/pages/WelcomePage.jsx
frontend/src/pages/ConversationPage.jsx
frontend/src/pages/InformationReviewPage.jsx
frontend/src/components/chat/**
frontend/src/components/layout/LanguageSelector.jsx
frontend/src/hooks/useConversation.js
frontend/src/hooks/useSpeech.js
frontend/src/services/speech.js
```

**Backend:**
```
backend/app/services/conversation/**
backend/app/services/integrations/llm/**
backend/app/services/integrations/speech/**
backend/app/api/routes/chat.py
backend/app/models/session.py
backend/app/models/citizen.py
backend/app/schemas/chat.py
```

#### 2.1.15 Acceptance Conditions

- All conversation flows work per WORKFLOW_AND_BUSINESS_RULES.md WF-001 through WF-006
- Voice input/output works with BHASHINI (or gracefully falls back to text)
- Session creation, resumption, and expiry work correctly
- Answer correction cascades properly
- All API contracts in API_CONTRACT.md for chat endpoints satisfied
- Design tokens used exclusively (no hardcoded values)

#### 2.1.16 Integration Requirements

- Provide `ExtractionService.extract_information()` for M2 eligibility evaluation
- Provide `QuestionService.get_next_question()` for conversation flow
- Expose session state via GET `/api/v1/chat/session/{id}` for M2/M3
- Accept correction requests via POST `/api/v1/chat/session/{id}/correct`

#### 2.1.17 Definition of Done

- [ ] All M1 frontend components implemented and tested
- [ ] All M1 backend services implemented and tested
- [ ] Chat API endpoints match API_CONTRACT.md
- [ ] Database models match DATABASE_CONTRACT.md
- [ ] Voice integration works (or documented fallback)
- [ ] Session management complete
- [ ] Unit tests for extraction and question generation
- [ ] Integration tests for conversation flow
- [ ] Design token compliance verified
- [ ] No forbidden imports or database access

---

### 2.2 Module 2: Scheme Intelligence, Eligibility & Preparation (M2)

| Attribute | Value |
|---|---|
| **Module ID** | M2 |
| **Module Name** | Scheme Intelligence, Eligibility & Preparation |
| **Purpose** | Find relevant government services, evaluate available information against requirements, and guide document preparation |
| **Responsible Developer Role** | Developer 4 — Scheme & Process Intelligence Specialist |
| **Technologies** | JSON, Python, SQL, official source research |

#### 2.2.1 Responsibilities

- Identify potentially relevant schemes and services
- Connect citizen's problem to available service information
- Explain why a service appears relevant
- Provide eligibility-oriented guidance
- Identify missing information needed for further evaluation
- Present document requirements
- Identify missing documents
- Explain preparation steps in citizen-friendly language
- Support cooperative, agricultural, crop-insurance, financial-literacy, and government-service information
- Maintain verified scheme knowledge base with source metadata
- Enforce scheme data verification workflow

#### 2.2.2 Explicit Non-Responsibilities

- **MUST NOT** conduct conversations with citizens
- **MUST NOT** extract information from natural language
- **MUST NOT** manage session state
- **MUST NOT** guide citizens to official portals
- **MUST NOT** create application records
- **MUST NOT** provide grievance guidance
- **MUST NOT** handle voice input/output

#### 2.2.3 Frontend Ownership

| Component | Ownership | Path |
|---|---|---|
| SchemeRecommendationPage | M2 | `frontend/src/pages/SchemeRecommendationPage.jsx` |
| DocumentPreparationPage | M2 | `frontend/src/pages/DocumentPreparationPage.jsx` |
| SchemeCard | M2 | `frontend/src/components/scheme/SchemeCard.jsx` |
| EligibilityBadge | M2 | `frontend/src/components/scheme/EligibilityBadge.jsx` |
| DocumentChecklist | M2 | `frontend/src/components/scheme/DocumentChecklist.jsx` |
| EligibilityExplanation | M2 | `frontend/src/components/scheme/EligibilityExplanation.jsx` |
| MissingInfoBanner | M2 | `frontend/src/components/scheme/MissingInfoBanner.jsx` |

#### 2.2.4 Backend Ownership

| Service/Route | Ownership | Path |
|---|---|---|
| SchemeService | M2 | `backend/app/services/eligibility/scheme_service.py` |
| RuleEngine | M2 | `backend/app/services/eligibility/rule_engine.py` |
| DocumentService | M2 | `backend/app/services/documents/document_service.py` |
| Scheme Routes | M2 | `backend/app/api/routes/schemes.py` |
| Eligibility Routes | M2 | `backend/app/api/routes/eligibility.py` |
| Document Routes | M2 | `backend/app/api/routes/documents.py` |
| Scheme Model | M2 | `backend/app/models/scheme.py` |
| SourceRecord Model | M2 | `backend/app/models/source.py` |
| Scheme Schemas | M2 | `backend/app/schemas/scheme.py` |
| Eligibility Schemas | M2 | `backend/app/schemas/eligibility.py` |

#### 2.2.5 Database Table Ownership

| Table | Ownership | Access |
|---|---|---|
| schemes | M2 (Owner) | M2: RW, M1: R, M3: R |
| source_records | M2 (Owner) | M2: RW, M1: R, M3: R |

#### 2.2.6 API Ownership

| Endpoint | Method | Ownership |
|---|---|---|
| `/api/v1/schemes` | GET | M2 |
| `/api/v1/schemes/{id}` | GET | M2 |
| `/api/v1/eligibility/evaluate` | POST | M2 |
| `/api/v1/documents/{scheme_id}` | GET | M2 |

#### 2.2.7 Inputs

- Citizen profile (extracted_information from M1)
- Scheme query parameters (jurisdiction, category)
- Scheme data updates (admin/manual)

#### 2.2.8 Outputs

- Ranked scheme recommendations with eligibility status
- Per-criterion eligibility evaluation (PASS/FAIL/UNKNOWN)
- Explanation of why scheme applies
- Document checklist with status (✅/❌/⚠️)
- Preparation guidance for missing documents
- Missing information fields for M1 to collect

#### 2.2.9 Dependencies

| Dependency | Type | Module |
|---|---|---|
| Citizen profile | Internal | M1 (via session) |
| Scheme JSON data | File/Database | M2 (owner) |
| Rule engine logic | Internal | M2 |
| Design System | Shared | All |

#### 2.2.10 Permitted Module Interactions

| Interaction | Direction | Description |
|---|---|---|
| M1 → M2 | Trigger | M1 calls POST `/api/v1/eligibility/evaluate` with citizen profile |
| M2 → M1 | Data | M2 returns recommended_scheme_id, eligibility_result to M1 |
| M2 → M3 | Data | M2 provides scheme details, documents to M3 via session |
| M3 → M2 | Query | M3 reads scheme data for portal guidance |

#### 2.2.11 Forbidden Direct Interactions

- M2 **MUST NOT** call M1's ConversationService directly
- M2 **MUST NOT** call M3's ApplicationService directly
- M2 **MUST NOT** read sessions table directly (except via API)
- M2 **MUST NOT** read applications table directly
- M2 **MUST NOT** import from `backend/app/services/conversation/` or `backend/app/services/applications/`

#### 2.2.12 Shared Components Consumed

- Design tokens
- Common UI components (Button, Card, Badge, Icon, Loader)
- API client
- Language utilities
- Formatting utilities

#### 2.2.13 Shared Resources Used

- Database connection
- Configuration
- Logging
- Error handling

#### 2.2.14 Allowed Directories and Files

**Frontend:**
```
frontend/src/pages/SchemeRecommendationPage.jsx
frontend/src/pages/DocumentPreparationPage.jsx
frontend/src/components/scheme/**
frontend/src/hooks/useScheme.js (if created)
```

**Backend:**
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

#### 2.2.15 Acceptance Conditions

- Scheme recommendation works per WF-007
- Document preparation works per WF-008
- Rule engine evaluates deterministically (no AI)
- All scheme records have source_url and last_verified_at
- Expired schemes excluded automatically
- API contracts in API_CONTRACT.md satisfied
- Design token compliance verified

#### 2.2.16 Integration Requirements

- Expose POST `/api/v1/eligibility/evaluate` for M1
- Expose GET `/api/v1/schemes` and `/api/v1/documents/{scheme_id}` for M3
- Accept citizen profile JSON matching ExtractionService output
- Return eligibility_result with per-criterion details
- Write recommended_scheme_id to session for M3 consumption

#### 2.2.17 Definition of Done

- [ ] All M2 frontend components implemented and tested
- [ ] All M2 backend services implemented and tested
- [ ] Scheme/eligibility/document API endpoints match API_CONTRACT.md
- [ ] Database models match DATABASE_CONTRACT.md
- [ ] Rule engine tested with verified scheme data
- [ ] Scheme data verification workflow documented
- [ ] Unit tests for rule engine
- [ ] Integration tests for eligibility evaluation
- [ ] Design token compliance verified
- [ ] No forbidden imports or database access

---

### 2.3 Module 3: Application Assistance, Tracking & Grievance Management (M3)

| Attribute | Value |
|---|---|
| **Module ID** | M3 |
| **Module Name** | Application Assistance, Tracking & Grievance Management |
| **Purpose** | Help citizens proceed through compatible official application workflows and continue receiving guidance after application |
| **Responsible Developer Role** | Developer 2 (Backend) + Developer 1 (Frontend) — Joint ownership |
| **Technologies** | Python, FastAPI, SQLAlchemy, JavaScript, Chrome Extension Manifest V3 |

#### 2.3.1 Responsibilities

- Guide citizens to the relevant official portal
- Support compatible browser-extension workflows
- Identify compatible form fields
- Map prepared citizen information to supported fields
- Support voice-assisted information entry where available
- Display interpreted values for review
- Allow correction before important submission
- Require explicit citizen confirmation
- Retain application reference information and journey history
- Present available status information
- Explain next actions and reminders
- Provide grievance guidance for delays, rejections, or corrections
- Manage browser extension communication

#### 2.3.2 Explicit Non-Responsibilities

- **MUST NOT** conduct conversations with citizens
- **MUST NOT** extract information from natural language
- **MUST NOT** evaluate eligibility against scheme criteria
- **MUST NOT** determine document requirements
- **MUST NOT** manage session state (except application_id link)
- **MUST NOT** handle voice input/output (except extension voice assist)

#### 2.3.3 Frontend Ownership

| Component | Ownership | Path |
|---|---|---|
| ApplicationAssistancePage | M3 | `frontend/src/pages/ApplicationAssistancePage.jsx` |
| FinalReviewPage | M3 | `frontend/src/pages/FinalReviewPage.jsx` |
| MyApplicationsPage | M3 | `frontend/src/pages/MyApplicationsPage.jsx` |
| ApplicationDetailPage | M3 | `frontend/src/pages/ApplicationDetailPage.jsx` |
| ApplicationCard | M3 | `frontend/src/components/application/ApplicationCard.jsx` |
| StatusTimeline | M3 | `frontend/src/components/application/StatusTimeline.jsx` |
| GrievanceCard | M3 | `frontend/src/components/application/GrievanceCard.jsx` |
| FinalReviewSummary | M3 | `frontend/src/components/application/FinalReviewSummary.jsx` |
| ConfirmationDialog | M3 | `frontend/src/components/application/ConfirmationDialog.jsx` |
| NextActionBanner | M3 | `frontend/src/components/application/NextActionBanner.jsx` |

#### 2.3.4 Backend Ownership

| Service/Route | Ownership | Path |
|---|---|---|
| ApplicationService | M3 | `backend/app/services/applications/application_service.py` |
| TrackingService | M3 | `backend/app/services/applications/tracking_service.py` |
| GrievanceService | M3 | `backend/app/services/applications/grievance_service.py` |
| PortalService | M3 | `backend/app/services/applications/portal_service.py` |
| Application Routes | M3 | `backend/app/api/routes/applications.py` |
| Grievance Routes | M3 | `backend/app/api/routes/grievances.py` |
| Application Model | M3 | `backend/app/models/application.py` |
| ApplicationEvent Model | M3 | `backend/app/models/application.py` |
| Application Schemas | M3 | `backend/app/schemas/application.py` |

#### 2.3.5 Database Table Ownership

| Table | Ownership | Access |
|---|---|---|
| applications | M3 (Owner) | M3: RW, M1: R, M2: R |
| application_events | M3 (Owner) | M3: RW, M1: R, M2: R |

#### 2.3.6 API Ownership

| Endpoint | Method | Ownership |
|---|---|---|
| `/api/v1/applications` | POST | M3 |
| `/api/v1/applications` | GET | M3 |
| `/api/v1/applications/{id}` | GET | M3 |
| `/api/v1/applications/{id}/events` | POST | M3 |
| `/api/v1/grievances/guidance` | GET | M3 |

#### 2.3.7 Browser Extension Ownership

| File | Ownership | Path |
|---|---|---|
| manifest.json | M3 | `extension/manifest.json` |
| content.js | M3 | `extension/content.js` |
| background.js | M3 | `extension/background.js` |
| popup/ | M3 | `extension/popup/` |

#### 2.3.8 Inputs

- Recommended scheme data (from M2 via session)
- Citizen profile (from M1 via session)
- Form field mappings (extension configuration)
- Status updates (citizen-reported or manual)

#### 2.3.9 Outputs

- Portal URL and application instructions
- Extension field mapping and fill assistance
- Final review summary with confirmation
- Application record with reference number
- Status timeline and next actions
- Grievance guidance with official contacts

#### 2.3.10 Dependencies

| Dependency | Type | Module |
|---|---|---|
| Scheme data | Internal | M2 (via session/API) |
| Citizen profile | Internal | M1 (via session) |
| Session management | Shared | M1 (owner) |
| Design System | Shared | All |
| BHASHINI (extension) | External | M3 |

#### 2.3.11 Permitted Module Interactions

| Interaction | Direction | Description |
|---|---|---|
| M2 → M3 | Data | M2 provides scheme_id, documents_prepared to session |
| M1 → M3 | Notify | M1 informs M3 when final review confirmed |
| M3 → M1 | Data | M3 writes application_id to session |
| M3 → M2 | Query | M3 reads scheme details for portal guidance |

#### 2.3.12 Forbidden Direct Interactions

- M3 **MUST NOT** call M1's ConversationService directly
- M3 **MUST NOT** call M2's RuleEngine directly
- M3 **MUST NOT** read sessions table directly (except application_id link)
- M3 **MUST NOT** read citizen_information table directly
- M3 **MUST NOT** read schemes table directly
- M3 **MUST NOT** import from `backend/app/services/conversation/` or `backend/app/services/eligibility/`

#### 2.3.13 Shared Components Consumed

- Design tokens
- Common UI components
- API client
- Language utilities
- Formatting utilities
- Confirmation dialog patterns

#### 2.3.14 Shared Resources Used

- Database connection
- Configuration
- Logging
- Error handling

#### 2.3.15 Allowed Directories and Files

**Frontend:**
```
frontend/src/pages/ApplicationAssistancePage.jsx
frontend/src/pages/FinalReviewPage.jsx
frontend/src/pages/MyApplicationsPage.jsx
frontend/src/pages/ApplicationDetailPage.jsx
frontend/src/components/application/**
frontend/src/hooks/useApplications.js (if created)
```

**Backend:**
```
backend/app/services/applications/**
backend/app/api/routes/applications.py
backend/app/api/routes/grievances.py
backend/app/models/application.py
backend/app/schemas/application.py
```

**Extension:**
```
extension/**
```

#### 2.3.16 Acceptance Conditions

- Portal guidance works per WF-009
- Extension assistance works per WF-010 (demo form)
- Final review works per WF-011
- Application record creation works per WF-012
- Status tracking works per WF-013
- Grievance guidance works per WF-014
- API contracts in API_CONTRACT.md satisfied
- Extension follows non-negotiable rules (no auto-submit, etc.)
- Design token compliance verified

#### 2.3.17 Integration Requirements

- Expose POST `/api/v1/applications` for M1 final confirmation
- Expose GET `/api/v1/applications` for M1 "My Applications"
- Expose GET `/api/v1/grievances/guidance` for status tracking
- Read scheme_id and citizen_profile from session (written by M1/M2)
- Write application_id to session for M1
- Extension communicates with backend via authenticated API calls

#### 2.3.18 Definition of Done

- [ ] All M3 frontend components implemented and tested
- [ ] All M3 backend services implemented and tested
- [ ] Application/grievance API endpoints match API_CONTRACT.md
- [ ] Database models match DATABASE_CONTRACT.md
- [ ] Browser extension works with demo form
- [ ] Extension follows all non-negotiable rules
- [ ] Unit tests for application service
- [ ] Integration tests for application flow
- [ ] Design token compliance verified
- [ ] No forbidden imports or database access

---

## 3. Shared Resource Ownership

| Shared Resource | Owner | Consumers | Notes |
|---|---|---|---|
| **Database Connection** | Developer 2 (Backend) | All modules | SQLAlchemy engine in `backend/app/core/database.py` |
| **Configuration** | Developer 2 (Backend) | All modules | Pydantic Settings in `backend/app/core/config.py` |
| **Authentication/Authorization** | Developer 2 (Backend) | All modules | API key validation, session validation in `backend/app/core/security.py` |
| **Error Handling** | Developer 2 (Backend) | All modules | Exception hierarchy in `backend/app/core/exceptions.py` |
| **Logging** | Developer 2 (Backend) | All modules | Structured logging setup in `backend/app/core/logging.py` |
| **Design System (Tokens)** | Developer 1 (Frontend) | All modules | `frontend/src/styles/tokens.css` |
| **Common UI Components** | Developer 1 (Frontend) | All modules | `frontend/src/components/common/` |
| **API Client** | Developer 1 (Frontend) | All modules | `frontend/src/services/api.js` |
| **Session Management (Frontend)** | Developer 1 (Frontend) | All modules | `frontend/src/hooks/useSession.js` |
| **Language Utilities** | Developer 1 (Frontend) | All modules | `frontend/src/utils/language.js` |
| **Formatting Utilities** | Developer 1 (Frontend) | All modules | `frontend/src/utils/format.js` |
| **Validation Utilities** | Developer 1 (Frontend) | All modules | `frontend/src/utils/validation.js` |
| **Database Migrations** | Developer 2 (Backend) | All modules | Alembic in `backend/alembic/` |
| **OpenAPI Spec** | Developer 2 (Backend) | All modules | Auto-generated from FastAPI |

---

## 4. Dependency Matrix

| From \ To | M1 (Chatbot) | M2 (Scheme) | M3 (Application) | Shared Infra |
|---|---|---|---|---|
| **M1 (Chatbot)** | — | **API Only**<br>POST /eligibility/evaluate | **API Only**<br>POST /applications | **Full Access** |
| **M2 (Scheme)** | **API Only**<br>GET /chat/session/{id} | — | **API Only**<br>GET /schemes, /documents | **Full Access** |
| **M3 (Application)** | **API Only**<br>GET /chat/session/{id} | **API Only**<br>GET /schemes/{id} | — | **Full Access** |
| **Shared Infra** | **Full Access** | **Full Access** | **Full Access** | — |

### 4.1 Detailed Permissions

| Action | M1 | M2 | M3 | Shared |
|---|---|---|---|---|
| Import other module's internal services | ❌ | ❌ | ❌ | ✅ |
| Read other module's database tables directly | ❌ | ❌ | ❌ | ✅ (migrations only) |
| Call other module's public API endpoints | ✅ (M2, M3) | ✅ (M1, M3) | ✅ (M1, M2) | ✅ |
| Modify other module's files | ❌ | ❌ | ❌ | ✅ (owner only) |
| Use shared design tokens | ✅ | ✅ | ✅ | ✅ (owner) |
| Use shared UI components | ✅ | ✅ | ✅ | ✅ (owner) |
| Use shared API client | ✅ | ✅ | ✅ | ✅ (owner) |
| Access shared configuration | ✅ | ✅ | ✅ | ✅ (owner) |

---

## 5. Change Management

### 5.1 When a Developer Needs a New API Endpoint

1. **Propose:** Create issue with endpoint specification (method, path, request/response schemas)
2. **Review:** Module owner reviews for contract compliance
3. **Approve:** Both module owners agree; update API_CONTRACT.md
4. **Implement:** Owner implements; consumer updates integration
5. **Test:** Contract tests verify both sides

### 5.2 When a Developer Needs a Database Change

1. **Propose:** Create issue with migration description (table, columns, indexes)
2. **Review:** Database owner (Developer 2) reviews for conflicts
3. **Approve:** All affected module owners agree; update DATABASE_CONTRACT.md
4. **Implement:** Database owner creates Alembic migration
5. **Deploy:** Migration applied; modules updated to use new schema

### 5.3 When a Developer Needs a Shared Component Modification

1. **Propose:** Create issue with component change description
2. **Review:** Shared component owner (Developer 1 for frontend, Developer 2 for backend) reviews
3. **Approve:** All consuming module owners agree
4. **Implement:** Owner implements with backward compatibility
5. **Test:** All modules tested with new component

### 5.4 When a Developer Needs a New Dependency

1. **Propose:** Create issue with dependency name, version, justification
2. **Review:** Architecture owner reviews for conflicts, licensing, bundle size
2. **Approve:** Added to `package.json` or `requirements.txt` with version pin
3. **Document:** Update TECHNICAL_ARCHITECTURE.md technology stack

### 5.5 When a Developer Needs a Change in Business Logic

1. **Propose:** Create issue with business rule change, affected workflows
2. **Review:** All module owners review for cross-module impact
3. **Approve:** Update WORKFLOW_AND_BUSINESS_RULES.md and BR-XXX rules
4. **Implement:** Affected module owners implement changes
5. **Test:** Regression tests for all affected workflows

---

## 6. Communication Protocols

### 6.1 Inter-Module API Calls

All inter-module communication **MUST** go through defined API endpoints:

```python
# M1 calling M2 - CORRECT
async def evaluate_eligibility(session_id: str, citizen_profile: dict):
    async with api_client() as client:
        response = await client.post(
            "/api/v1/eligibility/evaluate",
            json={"citizen_profile": citizen_profile},
            headers={"X-Session-ID": session_id}
        )
    return response.json()

# M1 calling M2 - FORBIDDEN
from app.services.eligibility.rule_engine import RuleEngine  # ❌
engine = RuleEngine()
result = engine.evaluate(citizen_profile)  # ❌
```

### 6.2 Session State Sharing

Modules share state **ONLY** through the session record in the database:

| Module | Writes | Reads |
|---|---|---|
| M1 | language, conversation_status, extracted_information, message_history | recommended_scheme_id, eligibility_result, documents_prepared, application_id |
| M2 | recommended_scheme_id, eligibility_result, documents_prepared | language, extracted_information |
| M3 | application_id | recommended_scheme_id, eligibility_result, documents_prepared, extracted_information |

**Direct database access to other modules' tables is FORBIDDEN.**

### 6.3 Event Notifications

For loose coupling, modules may emit events via a simple in-process event bus:

```python
# backend/app/core/events.py
class EventBus:
    def emit(self, event_type: str, data: dict): ...
    def subscribe(self, event_type: str, handler): ...

# Events:
# - session.created
# - session.language_set
# - conversation.completed
# - eligibility.evaluated
# - application.created
# - application.status_changed
```

**Event handlers MUST NOT modify other modules' database tables directly.**

---

## 7. Forbidden Patterns

| Pattern | Forbidden | Alternative |
|---|---|---|
| `from app.services.conversation import ...` in M2/M3 | ✅ | Use API endpoints |
| `from app.services.eligibility import ...` in M1/M3 | ✅ | Use API endpoints |
| `from app.services.applications import ...` in M1/M2 | ✅ | Use API endpoints |
| `session.query(Scheme).filter(...)` in M1/M3 | ✅ | Use M2 API endpoints |
| `session.query(Application).filter(...)` in M1/M2 | ✅ | Use M3 API endpoints |
| `session.query(CitizenInformation).filter(...)` in M2/M3 | ✅ | Use M1 API endpoints |
| Hardcoded colors/spacing in components | ✅ | Use design tokens |
| Direct BHASHINI calls from M2/M3 | ✅ | Use M1 speech service or extension |
| Direct LLM calls from M2/M3 | ✅ | Use M1 extraction service |
| Creating duplicate UI components | ✅ | Use shared components |
| Modifying `tokens.css` without approval | ✅ | Follow change management |

---

## 8. Module Integration Checklist

Before considering a module complete, verify:

### M1 (Chatbot) Integration
- [ ] POST `/api/v1/chat/session` creates session with correct initial state
- [ ] GET `/api/v1/chat/session/{id}` returns full session state for M2/M3
- [ ] POST `/api/v1/chat/message` processes messages and updates extracted_information
- [ ] POST `/api/v1/chat/session/{id}/correct` handles corrections with cascade
- [ ] Session expiry triggers 410 response
- [ ] Calls POST `/api/v1/eligibility/evaluate` when conversation complete
- [ ] Calls POST `/api/v1/applications` on final confirmation
- [ ] Reads application_id from session for "My Applications"

### M2 (Scheme) Integration
- [ ] GET `/api/v1/schemes` returns filtered active schemes
- [ ] GET `/api/v1/schemes/{id}` returns full scheme with rules and documents
- [ ] POST `/api/v1/eligibility/evaluate` accepts citizen_profile, returns eligibility_result
- [ ] GET `/api/v1/documents/{scheme_id}` returns document checklist
- [ ] Writes recommended_scheme_id, eligibility_result, documents_prepared to session
- [ ] All scheme records have source_url and last_verified_at
- [ ] Expired schemes (past effective_until) excluded

### M3 (Application) Integration
- [ ] POST `/api/v1/applications` creates application record linked to session
- [ ] GET `/api/v1/applications` returns all applications for session
- [ ] GET `/api/v1/applications/{id}` returns full application with timeline
- [ ] POST `/api/v1/applications/{id}/events` adds status event
- [ ] GET `/api/v1/grievances/guidance` returns guidance for issue type
- [ ] Reads scheme_id, citizen_profile from session
- [ ] Writes application_id to session
- [ ] Extension communicates via authenticated API calls
- [ ] Extension follows all non-negotiable rules

### Shared Infrastructure
- [ ] Database migrations apply cleanly
- [ ] Design tokens used exclusively (no hardcoded values)
- [ ] Common components used (no duplicates)
- [ ] API client handles auth, errors, retries
- [ ] Configuration validated on startup
- [ ] Logging structured with request_id correlation
- [ ] OpenAPI spec generated and matches API_CONTRACT.md

---

## 9. Ownership Summary Table

| Area | Owner | Backup |
|---|---|---|
| **Module 1 (Chatbot)** | Developer 3 | Developer 2 |
| **Module 2 (Scheme)** | Developer 4 | Developer 2 |
| **Module 3 (Application)** | Developer 2 (Backend) + Developer 1 (Frontend) | Developer 3 |
| **Database** | Developer 2 | Developer 3 |
| **Frontend Shared** | Developer 1 | Developer 3 |
| **Backend Shared** | Developer 2 | Developer 3 |
| **Browser Extension** | Developer 2 + Developer 1 | Developer 3 |
| **Design System** | Developer 1 | Developer 2 |
| **API Contracts** | Developer 2 | Developer 1 |
| **Deployment** | Developer 2 | Developer 1 |

---

*End of MODULE_BOUNDARIES.md*