# TECHNICAL ARCHITECTURE DOCUMENT

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** PROJECT_BASELINE.md, PRD.md, WORKFLOW_AND_BUSINESS_RULES.md

---

## 1. System Overview

The Multilingual Cooperative Governance & Legal Assistance Chatbot is a **modular monolith** application designed to help citizens navigate government and cooperative services through guided, multilingual conversations. The system follows a layered architecture with clear separation between the citizen access layer, conversational intelligence, scheme intelligence, and application management, all backed by shared services.

### 1.1 Architectural Goals

- **Maintainability:** Four beginner-level developers can work independently using AI coding assistants
- **Scalability:** Start with SQLite, migrate to PostgreSQL for production
- **Reliability:** Graceful degradation when external services (BHASHINI, LLM) are unavailable
- **Security:** No sensitive data in frontend; API keys only in backend; citizen control over data
- **Accessibility:** Voice/text, multilingual, kiosk-friendly, WCAG 2.1 AA target

### 1.2 High-Level System Context

```mermaid
flowchart TB
    subgraph Citizen["Citizen Access Layer"]
        Web[Web Browser]
        Mobile[Mobile Browser]
        Kiosk[Kiosk / PACS Terminal]
        Ext[Browser Extension]
    end
    
    subgraph Frontend["Frontend Application (React + Vite)"]
        UI[UI Components]
        State[State Management]
        API[API Client]
        Voice[Voice Interface]
    end
    
    subgraph Backend["Backend API (FastAPI)"]
        Chat[Chat API]
        Scheme[Scheme API]
        App[Application API]
        Session[Session Management]
        Orch[Orchestrator]
    end
    
    subgraph Services["Shared Services"]
        LLM[LLM Adapter]
        Speech[Speech Service]
        Rules[Rule Engine]
        KB[Knowledge Base]
    end
    
    subgraph Data["Data Layer"]
        SQLite[(SQLite Database)]
        JSON[(Scheme JSON Files)]
    end
    
    subgraph External["External Systems"]
        BHASHINI[BHASHINI API]
        Portal[Government Portals]
        LLMProv[LLM Provider]
    end
    
    Citizen --> Frontend
    Frontend --> Backend
    Backend --> Services
    Services --> Data
    Services --> External
    Ext --> Portal
    Ext --> Backend
```

---

## 2. Approved Architecture Pattern

**Pattern:** Modular Monolith

**Rationale:**
- Single deployable unit with clearly separated internal modules
- Shared database with module-owned tables
- Explicit module boundaries prevent coupling
- Simpler than microservices for beginner team
- Can evolve to service-based architecture later

**Module Structure:**
```
ps26088/
├── frontend/          # React + Vite application
│   ├── src/
│   │   ├── components/    # Shared + module-specific components
│   │   ├── pages/         # Route-level page components
│   │   ├── services/      # API client, utilities
│   │   ├── hooks/         # Custom React hooks
│   │   ├── styles/        # Design tokens, global styles
│   │   └── main.jsx       # Entry point
│   └── public/
├── backend/           # FastAPI application
│   ├── app/
│   │   ├── api/           # API routes (versioned)
│   │   │   └── routes/    # Module-specific route files
│   │   ├── core/          # Config, security, database
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas (API contracts)
│   │   ├── services/      # Business logic services
│   │   │   ├── conversation/
│   │   │   ├── eligibility/
│   │   │   ├── documents/
│   │   │   ├── applications/
│   │   │   ├── integrations/
│   │   │   │   ├── llm/
│   │   │   │   └── speech/
│   │   └── data/          # Scheme data, seed files
│   ├── tests/
│   └── requirements.txt
├── extension/         # Chrome Extension (Manifest V3)
│   ├── manifest.json
│   ├── content.js
│   ├── background.js
│   └── popup/
├── docs/              # All contract documents
└── README.md
```

---

## 3. Technology Stack

| Layer | Technology | Version | Status |
|---|---|---|---|
| **Frontend Framework** | React | 18.x | CONFIRMED |
| **Build Tool** | Vite | 5.x | CONFIRMED |
| **Language** | JavaScript (ES2022) | - | CONFIRMED |
| **Styling** | CSS with Design Tokens | - | CONFIRMED |
| **Icons** | Lucide React | Latest | CONFIRMED |
| **Backend Framework** | FastAPI | 0.109+ | CONFIRMED |
| **Language** | Python | 3.11+ | CONFIRMED |
| **Database (MVP)** | SQLite | 3.45+ | CONFIRMED |
| **Database (Production)** | PostgreSQL | 15+ | CONFIRMED |
| **ORM** | SQLAlchemy | 2.0+ | CONFIRMED |
| **Migration Tool** | Alembic | Latest | CONFIRMED |
| **LLM Integration** | Provider-agnostic adapter | - | CONFIRMED |
| **Speech (STT/TTS)** | BHASHINI API | - | CONFIRMED |
| **Browser Extension** | Chrome Manifest V3 | - | CONFIRMED |
| **API Testing** | Postman | - | CONFIRMED |
| **Version Control** | Git + GitHub | - | CONFIRMED |
| **Fonts** | Noto Sans, Noto Sans Devanagari | - | CONFIRMED |

### 3.1 Version Constraints

All versions are **NOT SPECIFIED** in source documents. The versions above are recommended minimums based on current stable releases. Final versions must be locked in `package.json` and `requirements.txt` before development begins.

---

## 4. Frontend Architecture

### 4.1 Application Structure

```
frontend/src/
├── components/
│   ├── common/           # Shared: Button, Input, Card, Modal, Icon, Loader
│   ├── chat/             # Module 1: MessageBubble, QuestionCard, VoiceControls
│   ├── scheme/           # Module 2: SchemeCard, EligibilityBadge, DocumentChecklist
│   ├── application/      # Module 3: ApplicationCard, StatusTimeline, GrievanceCard
│   └── layout/           # Header, Footer, KioskMode, LanguageSelector
├── pages/
│   ├── WelcomePage.jsx
│   ├── ConversationPage.jsx
│   ├── InformationReviewPage.jsx
│   ├── SchemeRecommendationPage.jsx
│   ├── DocumentPreparationPage.jsx
│   ├── ApplicationAssistancePage.jsx
│   ├── FinalReviewPage.jsx
│   ├── MyApplicationsPage.jsx
│   └── ApplicationDetailPage.jsx
├── services/
│   ├── api.js            # Axios instance with interceptors
│   ├── session.js        # Session management
│   ├── speech.js         # BHASHINI integration
│   └── storage.js        # localStorage utilities
├── hooks/
│   ├── useSession.js
│   ├── useConversation.js
│   ├── useSpeech.js
│   └── useKioskMode.js
├── styles/
│   ├── tokens.css        # Design tokens (colors, spacing, typography)
│   ├── components.css    # Component-specific styles
│   ├── layout.css        # Grid, flex, responsive utilities
│   └── kiosk.css         # Kiosk-specific overrides
├── utils/
│   ├── language.js       # Language utilities, translations
│   ├── format.js         # Number, date, currency formatting
│   └── validation.js     # Client-side validation helpers
├── App.jsx               # Router, providers, layout
└── main.jsx              # Entry point, React root
```

### 4.2 State Management

**Approach:** React Context + useReducer for global state; local component state for UI

**Global State (Context):**
- `SessionContext`: session_id, language, conversation_status
- `ConversationContext`: messages, extracted_information, current_question
- `ApplicationContext`: applications list, selected_application
- `UIContext`: kiosk_mode, loading_states, error_toasts

**Data Flow:**
```
User Action → Component → Hook → Service (API) → Backend
                                    ↓
                            Update Context/State
                                    ↓
                            Re-render Components
```

### 4.3 Routing

**Router:** React Router v6

**Route Hierarchy:**
```
/                           → WelcomePage (language selection)
/chat                       → ConversationPage (guided Q&A)
/review                     → InformationReviewPage
/scheme/:schemeId           → SchemeRecommendationPage
/documents/:schemeId        → DocumentPreparationPage
/apply/:schemeId            → ApplicationAssistancePage
/final-review               → FinalReviewPage
/my-applications            → MyApplicationsPage
/application/:appId         → ApplicationDetailPage
/kiosk                      → Kiosk wrapper (full-screen, no browser chrome)
```

**Route Guards:**
- All routes except `/` require valid session_id
- Expired session → redirect to `/` with new session
- Kiosk mode: `/kiosk/*` routes with auto-reset timer

### 4.4 Voice Integration

**Architecture:**
```
User Speech → MediaRecorder → Audio Blob → BHASHINI ASR API → Transcript
                                                              ↓
                                              Process as text input
                                                              ↓
                                              Response Text → BHASHINI TTS API → Audio → Playback
```

**Components:**
- `VoiceControls`: Mic button, speaking indicator, transcript display
- `useSpeech` hook: Manages recording, API calls, playback
- Fallback: Text input always available; voice is progressive enhancement

### 4.5 Kiosk Mode

**Implementation:**
- Full-screen via `document.documentElement.requestFullscreen()`
- Disable context menu, keyboard shortcuts (F11, Ctrl+W, etc.)
- Auto-reset timer (5 min inactivity → clear localStorage, reload)
- Large touch targets (min 48px), high contrast
- Hidden OS chrome; only application visible

---

## 5. Backend Architecture

### 5.1 Application Structure

```
backend/app/
├── api/
│   ├── routes/
│   │   ├── chat.py           # Module 1: /chat/*
│   │   ├── schemes.py        # Module 2: /schemes/*
│   │   ├── eligibility.py    # Module 2: /eligibility/*
│   │   ├── documents.py      # Module 2: /documents/*
│   │   ├── applications.py   # Module 3: /applications/*
│   │   └── grievances.py     # Module 3: /grievances/*
│   ├── deps.py               # Dependency injection (DB, services)
│   └── middleware.py         # CORS, logging, error handling
├── core/
│   ├── config.py             # Settings from environment
│   ├── database.py           # SQLAlchemy engine, session
│   ├── security.py           # API key validation, rate limiting
│   └── exceptions.py         # Custom exceptions, handlers
├── models/
│   ├── session.py            # Session, Message models
│   ├── citizen.py            # CitizenInformation model
│   ├── scheme.py             # Scheme, EligibilityRule, Document models
│   ├── application.py        # Application, ApplicationEvent models
│   └── source.py             # SourceRecord model
├── schemas/
│   ├── chat.py               # Chat request/response schemas
│   ├── scheme.py             # Scheme schemas
│   ├── eligibility.py        # Eligibility schemas
│   ├── application.py        # Application schemas
│   └── common.py             # Error, pagination schemas
├── services/
│   ├── conversation/
│   │   ├── session_service.py
│   │   ├── extraction_service.py
│   │   └── question_service.py
│   ├── eligibility/
│   │   ├── rule_engine.py
│   │   └── scheme_service.py
│   ├── documents/
│   │   └── document_service.py
│   ├── applications/
│   │   ├── application_service.py
│   │   └── tracking_service.py
│   ├── integrations/
│   │   ├── llm/
│   │   │   ├── adapter.py          # Provider-agnostic interface
│   │   │   ├── providers/          # OpenAI, Anthropic, local implementations
│   │   │   └── prompts/            # Prompt templates
│   │   └── speech/
│   │       ├── bhashini_client.py
│   │       └── speech_service.py
│   └── shared/
│       ├── validation.py
│       └── formatting.py
├── data/
│   ├── schemes/              # JSON scheme records
│   └── seed.py               # Database seeding script
└── main.py                   # FastAPI app factory
```

### 5.2 API Layer

**Design Principles:**
- RESTful with versioned endpoints (`/api/v1/`)
- Consistent request/response format
- OpenAPI/Swagger auto-generated at `/docs`
- Pydantic validation on all inputs/outputs

**Standard Response Format:**
```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "meta": { "request_id": "uuid", "timestamp": "ISO8601" }
}
```

**Error Response Format:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": { "field": "error detail" }
  },
  "meta": { "request_id": "uuid", "timestamp": "ISO8601" }
}
```

**HTTP Status Codes:**
- 200: Success
- 201: Created
- 400: Validation error
- 401: Unauthorized (API key)
- 404: Not found
- 409: Conflict (duplicate)
- 410: Gone (session expired)
- 422: Unprocessable entity
- 429: Rate limited
- 500: Internal server error
- 503: Service unavailable (external dependency)

### 5.3 Orchestration

**AI/Task Orchestrator:** Lightweight workflow coordinator within the backend

**Responsibilities:**
- Route chat messages to extraction service
- Trigger eligibility evaluation when conversation completes
- Coordinate scheme recommendation flow
- Manage session state transitions

**Implementation:** Direct function calls within FastAPI (not separate service)
- No message queue for MVP (single-writer SQLite)
- Can evolve to Celery/RQ for production

### 5.4 LLM Integration

**Adapter Pattern:**
```python
# backend/app/services/integrations/llm/adapter.py
class LLMAdapter(ABC):
    @abstractmethod
    async def extract_information(self, conversation_history, current_question, language) -> ExtractedData:
        pass
    
    @abstractmethod
    async def generate_question(self, context, missing_fields, language) -> str:
        pass
    
    @abstractmethod
    async def generate_explanation(self, scheme, citizen_data, language) -> str:
        pass

# Providers: OpenAIAdapter, AnthropicAdapter, LocalLLMAdapter
# Selected via environment variable: LLM_PROVIDER=openai|anthropic|local
```

**Prompt Management:**
- Prompts stored as template files in `backend/app/services/integrations/llm/prompts/`
- Versioned with schema validation
- Language-specific variants

### 5.5 Speech Integration (BHASHINI)

**Client:** `backend/app/services/integrations/speech/bhashini_client.py`

**Operations:**
- `async def speech_to_text(audio_bytes, language) -> str`
- `async def text_to_speech(text, language, voice) -> bytes`
- `async def translate(text, source_lang, target_lang) -> str`
- `async def transliterate(text, source_script, target_script) -> str`

**Error Handling:**
- Circuit breaker after 3 failures
- Fallback to text-only mode
- Cache TTS for common phrases

---

## 6. Database Architecture

### 6.1 Database Selection

| Environment | Database | Rationale |
|---|---|---|
| Development/MVP | SQLite | Zero-config, file-based, single-writer OK for demo |
| Staging/Production | PostgreSQL | Concurrent writes, production-grade, JSONB support |

**Migration Strategy:** SQLAlchemy + Alembic; schema defined once, works for both

### 6.2 Entity Relationship Diagram

```mermaid
erDiagram
    SESSION ||--o{ MESSAGE : contains
    SESSION ||--|| CITIZEN_INFO : has
    SESSION ||--o{ APPLICATION : creates
    SCHEME ||--o{ ELIGIBILITY_RULE : defines
    SCHEME ||--o{ DOCUMENT_REQUIREMENT : requires
    SCHEME ||--|| SOURCE_RECORD : sourced_from
    APPLICATION ||--o{ APPLICATION_EVENT : tracks
    APPLICATION }|--|| SCHEME : for
    CITIZEN_INFO ||--o{ DOCUMENT_STATUS : prepares
```

### 6.3 Table Specifications

#### sessions
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Session identifier |
| language | VARCHAR(5) | NOT NULL | mr, en, hi |
| conversation_status | VARCHAR(30) | NOT NULL | welcome, conversation, information_review, service_recommendation, document_preparation, application_assistance, final_review, application_submitted, status_tracking, completed, expired, abandoned |
| extracted_information | JSONB | DEFAULT '{}' | Structured citizen data |
| message_history | JSONB | DEFAULT '[]' | Conversation transcript |
| recommended_scheme_id | UUID | FK, NULLABLE | Link to scheme |
| eligibility_result | JSONB | NULLABLE | Evaluation output |
| documents_prepared | JSONB | DEFAULT '[]' | Document checklist status |
| application_id | UUID | FK, NULLABLE | Created application |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT now() | |
| expires_at | TIMESTAMP | NOT NULL | 30 min from last activity |

#### messages
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | |
| session_id | UUID | FK, NOT NULL | |
| role | VARCHAR(10) | NOT NULL | user, assistant, system |
| content | TEXT | NOT NULL | Message text |
| input_mode | VARCHAR(10) | NOT NULL | text, voice |
| extracted_data | JSONB | NULLABLE | Structured data from this message |
| timestamp | TIMESTAMP | NOT NULL, DEFAULT now() | |

#### citizen_information
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | |
| session_id | UUID | FK, UNIQUE, NOT NULL | |
| land_area | DECIMAL(10,2) | NULLABLE | |
| land_unit | VARCHAR(10) | NULLABLE | acres, hectares, guntha |
| crop | VARCHAR(50) | NULLABLE | |
| district | VARCHAR(50) | NULLABLE | |
| village | VARCHAR(100) | NULLABLE | |
| annual_income | INTEGER | NULLABLE | In rupees |
| crop_damage | BOOLEAN | NULLABLE | |
| existing_insurance | BOOLEAN | NULLABLE | |
| aadhaar_last4 | VARCHAR(4) | NULLABLE | Display only |
| consent_given | BOOLEAN | NOT NULL, DEFAULT false | |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

#### schemes
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | |
| scheme_id | VARCHAR(50) | UNIQUE, NOT NULL | Human-readable ID |
| scheme_name | VARCHAR(200) | NOT NULL | |
| category | VARCHAR(50) | NOT NULL | agriculture, insurance, cooperative, etc. |
| description | TEXT | NOT NULL | |
| eligibility_rules | JSONB | NOT NULL | Structured rules |
| required_documents | JSONB | NOT NULL | Document list |
| application_url | VARCHAR(500) | NOT NULL | Official portal |
| source_url | VARCHAR(500) | NOT NULL | Verification source |
| effective_from | DATE | NOT NULL | |
| effective_until | DATE | NULLABLE | |
| last_verified_at | TIMESTAMP | NOT NULL | |
| jurisdiction | VARCHAR(100) | NOT NULL | e.g., Maharashtra |
| is_active | BOOLEAN | NOT NULL, DEFAULT true | |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

#### eligibility_rules (embedded in schemes.eligibility_rules JSONB)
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
      "description": "Must own at least 0.5 acres"
    }
  ]
}
```

#### document_requirements (embedded in schemes.required_documents JSONB)
```json
{
  "documents": [
    {
      "document_id": "aadhaar",
      "name": "Aadhaar Card",
      "description": "Identity proof",
      "mandatory": true,
      "obtaining_guidance": "Download from uidai.gov.in or visit Aadhaar centre",
      "source_reference": "UIDAI"
    }
  ]
}
```

#### applications
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | |
| application_id | VARCHAR(30) | UNIQUE, NOT NULL | APP-YYYYMMDD-XXXX |
| session_id | UUID | FK, NOT NULL | |
| scheme_id | UUID | FK, NOT NULL | |
| citizen_profile_snapshot | JSONB | NOT NULL | Frozen copy at submission |
| documents_prepared | JSONB | NOT NULL | Document status at submission |
| portal_url | VARCHAR(500) | NOT NULL | |
| portal_reference_number | VARCHAR(100) | NULLABLE | From official portal |
| status | VARCHAR(30) | NOT NULL | submitted, under_verification, approved, rejected, action_required, completed |
| next_action | VARCHAR(200) | NULLABLE | |
| status_source | VARCHAR(20) | NOT NULL | citizen_reported, manual_update, official_portal |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

#### application_events
| Column | Type | Constraints | Description |
|---|---|------|
| id | UUID | PK | |
| application_id | UUID | FK, NOT NULL | |
| status | VARCHAR(30) | NOT NULL | |
| description | TEXT | NULLABLE | |
| source | VARCHAR(20) | NOT NULL | citizen_reported, manual_update, official_portal |
| metadata | JSONB | NULLABLE | Additional context |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now() | |

#### source_records
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | |
| scheme_id | UUID | FK, NOT NULL | |
| source_type | VARCHAR(30) | NOT NULL | government_portal, pdf, api, gazette |
| source_url | VARCHAR(500) | NOT NULL | |
| verified_by | VARCHAR(100) | NOT NULL | |
| verified_at | TIMESTAMP | NOT NULL | |
| notes | TEXT | NULLABLE | |

### 6.4 Indexing Strategy

| Table | Index | Columns | Purpose |
|---|---|---|---|
| sessions | idx_sessions_expires_at | expires_at | Cleanup job |
| sessions | idx_sessions_language | language | Language queries |
| messages | idx_messages_session | session_id, timestamp | Conversation history |
| citizen_information | idx_citizen_session | session_id | Fast lookup |
| schemes | idx_schemes_jurisdiction | jurisdiction, is_active | Active schemes for region |
| schemes | idx_schemes_category | category | Category filtering |
| applications | idx_applications_session | session_id | My Applications |
| applications | idx_applications_status | status | Status filtering |
| application_events | idx_events_application | application_id, created_at | Timeline |

---

## 7. Authentication and Authorization Architecture

### 7.1 Current Scope (MVP)

**No user authentication.** Sessions are anonymous.

**API Authentication:**
- Backend-to-backend: API key in header (`X-API-Key`)
- Frontend-to-backend: Session ID in header (`X-Session-ID`)
- Browser extension: Session ID + origin validation

### 7.2 Future Considerations (Post-MVP)

| Role | Authentication | Authorization |
|---|---|---|
| Citizen | Session-based (current) | Own session data only |
| PACS Operator | PIN + kiosk ID | Kiosk management, session reset |
| Scheme Admin | OAuth2/OIDC | Scheme CRUD, verification workflow |
| System Admin | OAuth2/OIDC | User management, system config |

---

## 8. Shared Services

### 8.1 Design System (Frontend)

**Location:** `frontend/src/styles/tokens.css`

**Tokens:**
```css
:root {
  /* Colors */
  --color-primary: #17324B;
  --color-secondary: #0F766E;
  --color-accent: #E7A23B;
  --color-background: #F6F8FA;
  --color-surface: #FFFFFF;
  --color-text: #18212B;
  --color-text-secondary: #5B6773;
  --color-border: #D9E1E7;
  --color-success: #15803D;
  --color-warning: #B45309;
  --color-error: #B42318;
  
  /* Typography */
  --font-primary: 'Noto Sans', sans-serif;
  --font-devanagari: 'Noto Sans Devanagari', sans-serif;
  --text-sm: 14px;
  --text-base: 16px;
  --text-lg: 18px;
  --text-question: 24px;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-bold: 700;
  
  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  
  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.07);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);
  
  /* Breakpoints */
  --bp-mobile: 480px;
  --bp-tablet: 768px;
  --bp-desktop: 1024px;
  --bp-kiosk: 1366px;
  
  /* Touch Targets */
  --touch-target-min: 48px;
}
```

**Usage:** All components import tokens; no hardcoded values.

### 8.2 Configuration Management

**Backend:** `backend/app/core/config.py` using Pydantic Settings
- Environment variables with `.env` file
- Separate configs: development, staging, production

**Frontend:** Vite environment variables (`import.meta.env.VITE_*`)
- API base URL, feature flags

### 8.3 Error Handling

**Backend:** Custom exception hierarchy in `core/exceptions.py`
- `AppException` base class with error_code, status_code
- Global exception handler → standard error response
- Structured logging with request_id correlation

**Frontend:** Error boundary + toast system
- API interceptor handles 401, 410, 503 globally
- User-friendly messages; technical details in console

### 8.4 Logging and Monitoring

**Backend:** Python `logging` with JSON formatter
- Log levels: DEBUG, INFO, WARNING, ERROR
- Fields: timestamp, level, logger, message, request_id, session_id, workflow_id
- Output: stdout (container) + file rotation

**Frontend:** Console + optional remote logging
- Error boundary captures React errors
- API errors logged with context

---

## 9. Module Architecture

### 9.1 Module 1: AI Chatbot & Conversational Intelligence

**Ownership:** Developer 3 (Conversational AI)

**Components:**
- `ConversationService`: Session lifecycle, message processing
- `ExtractionService`: LLM-based structured extraction
- `QuestionService`: Next question determination
- `SessionService`: CRUD, resumption, cleanup

**API Routes:** `/api/v1/chat/*`
- POST `/session` - Create session
- GET `/session/{id}` - Get session state
- POST `/session/{id}/language` - Set language
- POST `/message` - Send citizen message
- POST `/session/{id}/correct` - Correct previous answer

**Database Tables:** sessions, messages, citizen_information

### 9.2 Module 2: Scheme Intelligence, Eligibility & Preparation

**Ownership:** Developer 4 (Scheme & Process Intelligence)

**Components:**
- `SchemeService`: Scheme CRUD, retrieval, verification
- `RuleEngine`: Deterministic eligibility evaluation
- `DocumentService`: Document checklist, guidance generation

**API Routes:** `/api/v1/schemes/*`, `/api/v1/eligibility/*`, `/api/v1/documents/*`
- GET `/schemes` - List schemes (with filters)
- GET `/schemes/{id}` - Scheme details
- POST `/eligibility/evaluate` - Evaluate citizen profile
- GET `/documents/{scheme_id}` - Document requirements

**Database Tables:** schemes, source_records

### 9.3 Module 3: Application Assistance, Tracking & Grievance Management

**Ownership:** Developer 2 (Backend) + Developer 1 (Frontend) for UI

**Components:**
- `ApplicationService`: Application record lifecycle
- `TrackingService`: Status updates, timeline, next actions
- `GrievanceService`: Guidance retrieval, escalation contacts
- `PortalService`: Official portal integration, extension support

**API Routes:** `/api/v1/applications/*`, `/api/v1/grievances/*`
- POST `/applications` - Create application record
- GET `/applications` - List citizen applications
- GET `/applications/{id}` - Application details
- POST `/applications/{id}/events` - Add status event
- GET `/grievances/guidance` - Grievance guidance

**Database Tables:** applications, application_events

### 9.4 Shared Infrastructure (Developer 1 + 2)

**Ownership:** Joint - Developer 1 (Frontend integration), Developer 2 (Backend core)

**Components:**
- Database setup, migrations
- Configuration, security
- API middleware, error handling
- Design system, shared components
- Session management utilities

---

## 10. Internal Communication

### 10.1 Frontend ↔ Backend

**Protocol:** HTTPS REST/JSON
**Base URL:** `/api/v1/`
**Authentication:** `X-Session-ID` header
**Content-Type:** `application/json`

### 10.2 Backend Module Communication

**Pattern:** Direct service-to-service function calls (same process)
- No HTTP between modules
- Shared database with explicit ownership
- Event-driven for cross-module triggers (e.g., session status change)

### 10.3 Browser Extension ↔ Backend

**Protocol:** HTTPS REST/JSON
**Authentication:** `X-Session-ID` + `Origin` header validation
**Endpoints:** Subset of main API (read citizen profile, scheme data)
**CORS:** Configured for extension origin (`chrome-extension://*`)

---

## 11. External Integrations

### 11.1 BHASHINI API

**Integration Points:**
- Backend `SpeechService` → BHASHINI ASR/TTS
- Frontend `useSpeech` hook → BHASHINI (direct for lower latency)

**Configuration:**
- API endpoint, auth token via environment variables
- Language mapping: mr → mar, en → eng, hi → hin
- Timeout: 10s ASR, 5s TTS
- Retry: 2x with exponential backoff

### 11.2 LLM Provider

**Integration Points:**
- Backend `ExtractionService` → LLM Adapter → Provider
- Provider selected at deploy time via `LLM_PROVIDER` env var

**Supported Providers:** OpenAI, Anthropic, Local (Ollama/vLLM)
**Fallback:** Rule-based keyword extraction if all providers fail

### 11.3 Government Portals

**Integration:** Browser extension only (no backend API)
- Extension detects portal by URL pattern
- Field selectors configured per portal
- No backend dependency for form filling

---

## 12. Error Handling Architecture

### 12.1 Error Categories

| Category | Handling | User Impact |
|---|---|---|
| Validation Error (400) | Return field-level details | Show inline field errors |
| Session Expired (410) | Auto-create new session | Seamless restart, preserve app records |
| External Service (503) | Circuit breaker + fallback | Degraded mode (text-only, cached data) |
| Database Error (500) | Retry + alert admin | "Try again" toast |
| Rate Limited (429) | Exponential backoff | Wait indicator |

### 12.2 Circuit Breaker Pattern

Applied to: BHASHINI, LLM Provider
- Failure threshold: 3 consecutive failures
- Timeout: 60 seconds
- Half-open: Allow 1 request to test recovery
- Metrics: Track in logs for monitoring

---

## 13. Logging and Monitoring

### 13.1 Structured Logging

**Format:** JSON lines
```json
{
  "timestamp": "2026-12-04T14:00:00.000Z",
  "level": "INFO",
  "logger": "app.services.conversation.extraction_service",
  "message": "Information extracted successfully",
  "request_id": "req-uuid",
  "session_id": "session-uuid",
  "workflow_id": "WF-004",
  "duration_ms": 1250,
  "extracted_fields": ["land_area", "crop"]
}
```

### 13.2 Key Metrics to Log

- API request/response (latency, status)
- Workflow transitions (WF-XXX)
- External API calls (success/failure, latency)
- Extraction confidence scores
- Eligibility evaluation results
- Session lifecycle events

---

## 14. Configuration and Environment Management

### 14.1 Environment Variables

**Backend (`.env`):**
```bash
# Database
DATABASE_URL=sqlite:///./ps26088.db
# DATABASE_URL=postgresql://user:pass@host:5432/ps26088

# Security
API_KEY=your-api-key
SESSION_TIMEOUT_MINUTES=30

# External APIs
BHASHINI_API_URL=https://api.bhashini.gov.in
BHASHINI_API_KEY=your-key
LLM_PROVIDER=openai
OPENAI_API_KEY=your-key
ANTHROPIC_API_KEY=your-key

# Feature Flags
ENABLE_VOICE=true
ENABLE_KIOSK_MODE=true
```

**Frontend (`.env`):**
```bash
VITE_API_BASE_URL=http://localhost:8000/api/v1
VITE_ENABLE_VOICE=true
VITE_KIOSK_MODE=false
```

### 14.2 Configuration Validation

- Pydantic Settings validates on startup
- Missing required vars → clear error message
- Type coercion for ports, booleans, lists

---

## 15. Security Architecture

### 15.1 Data Protection

| Data Type | Protection |
|---|---|
| Session data | SQLite/PostgreSQL; no encryption at rest (MVP) |
| API keys | Environment variables only; never in code |
| Citizen PII | Minimal collection; no Aadhaar full number |
| Communication | HTTPS/TLS enforced |
| Browser storage | localStorage for session_id only |

### 15.2 API Security

- Rate limiting: 60 req/min per session (configurable)
- CORS: Restricted to frontend origin + extension
- Input validation: Pydantic on all endpoints
- SQL injection: SQLAlchemy ORM only
- XSS: React auto-escapes; CSP headers

### 15.3 Privacy by Design

- Consent before first personal question
- Data minimization: only journey-relevant fields
- Right to deletion: session expiry + manual request
- No tracking/analytics without consent

---

## 16. Deployment Architecture

### 16.1 MVP Deployment (Single Server)

```mermaid
flowchart LR
    User[Citizen] --> Nginx[Nginx Reverse Proxy]
    Nginx --> Frontend[Static Files: React Build]
    Nginx --> Backend[FastAPI: Uvicorn Workers]
    Backend --> SQLite[(SQLite File)]
    Backend --> BHASHINI[BHASHINI API]
    Backend --> LLM[LLM Provider]
    Extension[Browser Extension] --> Portal[Gov Portal]
    Extension --> Backend
```

**Components:**
- **Nginx:** Static file serving, SSL termination, proxy to backend
- **Frontend:** `npm run build` → `dist/` served by Nginx
- **Backend:** `uvicorn app.main:app --workers 2` (SQLite single-writer)
- **SQLite:** File on disk; WAL mode enabled
- **Process Manager:** systemd or supervisor

### 16.2 Production Deployment (Post-MVP)

```mermaid
flowchart LR
    User[Citizen] --> LB[Load Balancer]
    LB --> FE1[Frontend CDN]
    LB --> BE1[Backend Pod 1]
    LB --> BE2[Backend Pod 2]
    BE1 --> PG[(PostgreSQL Primary)]
    BE2 --> PG
    PG --> PGR[(PostgreSQL Replica)]
    BE1 --> Redis[(Redis Cache)]
    BE2 --> Redis
    BE1 --> BHASHINI
    BE1 --> LLM
    Extension --> Portal
    Extension --> LB
```

**Changes from MVP:**
- PostgreSQL with connection pooling (PgBouncer)
- Multiple backend workers behind load balancer
- Redis for session caching, rate limiting
- CDN for frontend assets
- Containerized (Docker/Kubernetes)
- CI/CD pipeline

### 16.3 Kiosk Deployment

- Laptop/PC with Chrome/Edge in kiosk mode: `chrome --kiosk --app=http://localhost`
- Auto-start on boot via systemd/autostart
- Local backend + frontend (offline-capable for cached schemes)
- Peripheral config: microphone, speaker, touchscreen calibration

---

## 17. Scalability and Maintainability Considerations

### 17.1 Scalability

| Aspect | Current (MVP) | Future |
|---|---|---|
| Database | SQLite (1 writer) | PostgreSQL + read replicas |
| Backend | 2 Uvicorn workers | Horizontal pod autoscaling |
| Sessions | In-database | Redis-backed |
| External APIs | Direct calls | Async queue + workers |
| File Storage | Local | S3-compatible |

### 17.2 Maintainability

**Code Organization:**
- Module boundaries enforced by directory structure
- Shared code in `common/`, `shared/` only
- No cross-module imports of internal services

**Testing:**
- Unit tests per service
- Integration tests for API routes
- Contract tests for API schemas
- E2E tests for critical workflows

**Documentation:**
- OpenAPI spec at `/docs`
- Architecture decision records (ADRs) in `docs/architecture/`
- Inline code documentation (docstrings, JSDoc)

---

## 18. Architectural Limitations

| Limitation | Impact | Mitigation |
|---|---|---|
| SQLite single-writer | 1 concurrent kiosk session | MVP only; PostgreSQL for production |
| No user auth | Anonymous sessions only | Add auth post-MVP |
| BHASHINI dependency | Voice unavailable if API down | Text-only fallback |
| No live portal API | Status tracking manual | Integration when APIs available |
| LLM provider unspecified | Extraction quality varies | Adapter pattern for easy swap |
| No admin UI | Scheme data manual | Build admin post-MVP |

---

## 19. System Diagrams

### 19.1 High-Level System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Web[Web App]
        Mobile[Mobile Web]
        Kiosk[Kiosk Mode]
        Ext[Browser Extension]
    end
    
    subgraph Edge["Edge"]
        CDN[CDN / Nginx]
        WAF[WAF / Rate Limit]
    end
    
    subgraph App["Application Layer"]
        API[FastAPI Backend]
        Orch[Orchestrator]
    end
    
    subgraph Services["Domain Services"]
        Conv[Conversation Service]
        Scheme[Scheme Service]
        Elig[Eligibility Engine]
        Doc[Document Service]
        AppSvc[Application Service]
        Track[Tracking Service]
        Griev[Grievance Service]
    end
    
    subgraph Integrations["External Integrations"]
        LLM[LLM Provider]
        Speech[BHASHINI]
        Portal[Gov Portals]
    end
    
    subgraph Data["Data Layer"]
        DB[(PostgreSQL/SQLite)]
        Cache[(Redis)]
        Files[Scheme JSON]
    end
    
    Client --> Edge
    Edge --> API
    API --> Orch
    Orch --> Conv
    Orch --> Scheme
    Orch --> Elig
    Orch --> Doc
    Orch --> AppSvc
    Orch --> Track
    Orch --> Griev
    Conv --> LLM
    Conv --> Speech
    Scheme --> Files
    Elig --> DB
    AppSvc --> DB
    Track --> DB
    Griev --> DB
    Ext --> Portal
    Ext --> API
```

### 19.2 Frontend-Backend Interaction

```mermaid
sequenceDiagram
    participant User
    participant FE as Frontend
    participant BE as Backend API
    participant DB as Database
    participant LLM as LLM Provider
    participant BH as BHASHINI
    
    User->>FE: Opens app
    FE->>BE: POST /chat/session
    BE->>DB: Create session
    BE->>FE: session_id
    FE->>User: Welcome screen
    
    loop Conversation
        User->>FE: Speaks/Types answer
        alt Voice
            FE->>BH: ASR
            BH->>FE: Transcript
        end
        FE->>BE: POST /chat/message
        BE->>DB: Save message
        BE->>LLM: Extract information
        LLM->>BE: Structured data
        BE->>DB: Update citizen_info
        BE->>LLM: Generate next question
        LLM->>BE: Question text
        BE->>FE: Next question
        FE->>User: Display question
    end
    
    User->>FE: Confirms review
    FE->>BE: Trigger eligibility
    BE->>DB: Read citizen_info
    BE->>Elig: Evaluate rules
    Elig->>BE: Eligibility result
    BE->>FE: Scheme recommendation
    FE->>User: Show scheme + docs
    
    User->>FE: Clicks Apply
    FE->>BE: GET portal guidance
    BE->>FE: Portal URL + instructions
    FE->>User: Redirect to portal
    
    User->>Ext: Fills form
    User->>FE: Final review
    FE->>BE: POST /applications
    BE->>DB: Create application
    BE->>FE: application_id
    FE->>User: Success + reference
```

### 19.3 Deployment Architecture (MVP)

```mermaid
flowchart TB
    subgraph Kiosk["Kiosk Hardware"]
        HW[PC + Touchscreen + Mic + Speaker]
        Browser[Chrome --kiosk]
    end
    
    subgraph Server["Single Server (Linux)"]
        Nginx[Nginx :80/:443]
        Static[React Build /dist]
        API[FastAPI :8000]
        DB[(SQLite ps26088.db)]
        Logs[/var/log/ps26088/]
    end
    
    subgraph External["External Services"]
        BHASHINI[BHASHINI API]
        LLM[LLM Provider]
    end
    
    HW --> Browser
    Browser --> Nginx
    Nginx --> Static
    Nginx --> API
    API --> DB
    API --> BHASHINI
    API --> LLM
    API --> Logs
```

---

*End of TECHNICAL_ARCHITECTURE.md*