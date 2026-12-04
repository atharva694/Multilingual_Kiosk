# CHATBOT MODULE CONTRACT (Module 1)

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Module ID:** M1
> - **Module Name:** AI Chatbot & Conversational Intelligence
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Output Path:** `docs/07-modules/CHATBOT_MODULE_CONTRACT.md`
> - **Dependencies:** All previous contract documents

---

## 1. Module Identity

| Attribute | Value |
|---|---|
| **Module ID** | M1 |
| **Module Name** | AI Chatbot & Conversational Intelligence |
| **Purpose** | Understand the citizen, ask relevant questions, and convert conversations into structured information |
| **Responsible Developer Role** | Developer 3 — Conversational AI Specialist |
| **Technologies** | Python, FastAPI, LLM integration (provider-agnostic), Pydantic, BHASHINI integration, SQLAlchemy |

---

## 2. Module Purpose

This module is the primary interface between the citizen and the system. It handles the complete conversational flow from language selection through guided questioning to information extraction and review. The module owns the session lifecycle and all conversation state.

**Core Responsibility:** Convert natural language citizen input into structured, validated data that downstream modules (Scheme Intelligence, Application Assistance) can use for eligibility evaluation and application guidance.

---

## 3. Module Responsibilities

### 3.1 Confirmed Responsibilities

| # | Responsibility | Description | Related FR | Related WF |
|---|---|---|---|---|
| R1 | Session Management | Create, retrieve, resume, expire anonymous sessions | FR-001, FR-005 | WF-001, WF-002 |
| R2 | Language Selection | Present language options, lock language for session | FR-001 | WF-003 |
| R3 | Intent Understanding | Identify service domain from citizen's initial problem statement | FR-002 | WF-004 |
| R4 | Guided Questioning | Ask one question at a time based on scheme requirements and context | FR-003 | WF-004 |
| R5 | Information Extraction | Convert natural language responses to structured data (land, crop, income, etc.) | FR-004 | WF-004 |
| R6 | Voice Input (STT) | Accept voice via BHASHINI ASR, fallback to text | FR-006 | WF-004 |
| R7 | Voice Output (TTS) | Speak responses via BHASHINI TTS | FR-007 | WF-004 |
| R8 | Answer Correction | Allow editing previous answers with cascade re-evaluation | FR-008 | WF-005 |
| R9 | Information Review | Present extracted data for citizen verification | FR-004, FR-005 | WF-006 |
| R10 | Conversation State Machine | Manage status transitions (welcome → conversation → review → etc.) | FR-005 | All WFs |

### 3.2 Explicit Non-Responsibilities

| # | Non-Responsibility | Reason |
|---|---|---|
| NR1 | Eligibility evaluation | Owned by Module 2 (Scheme Intelligence) |
| NR2 | Scheme data storage/retrieval | Owned by Module 2 |
| NR3 | Document requirements | Owned by Module 2 |
| NR4 | Portal guidance | Owned by Module 3 |
| NR5 | Application record creation | Owned by Module 3 |
| NR6 | Grievance guidance | Owned by Module 3 |
| NR7 | Scheme rule invention | AI must never create eligibility rules |
| NR8 | Official approval decisions | System provides guidance only |

---

## 4. Module Scope

### 4.1 In Scope (MVP)

- Anonymous session creation and management
- Marathi/English language selection (Hindi as stretch)
- Text-based conversation (voice as progressive enhancement)
- Crop insurance domain (Maharashtra pilot)
- Structured extraction: land_area, land_unit, crop, district, village, annual_income, crop_damage, existing_insurance
- One-question-at-a-time flow with dynamic question generation
- Answer correction with cascade updates
- Information review screen with edit capability
- Session persistence (30 min timeout, resumption via localStorage)
- BHASHINI integration for STT/TTS (with graceful fallback)

### 4.2 Out of Scope (MVP)

- User authentication/accounts
- Multi-language simultaneous conversation
- Complex multi-turn reasoning beyond extraction
- Scheme recommendation logic
- Document checklist generation
- Portal integration

---

## 5. User Stories

| ID | User Story | Acceptance Criteria |
|---|---|---|
| US-001 | As a citizen, I want to select my language so that I can use the system in Marathi/English | Language selector shown on welcome; selection persists for session |
| US-002 | As a citizen, I want to describe my problem naturally so that the system understands I need crop insurance | "Mala pik vima pahije" → identifies crop_insurance intent |
| US-003 | As a citizen, I want to answer one question at a time so that I'm not overwhelmed | Only one question visible; next appears after answer |
| US-004 | As a citizen, I want to answer in Marathi (Devanagari or Roman) so that I can use my natural language | "दोन एकर" and "don akar" both → {land_area: 2, land_unit: "acres"} |
| US-005 | As a citizen, I want to correct a previous answer so that my information is accurate | Click edit on history → re-answer → downstream questions update |
| US-006 | As a citizen, I want to review all my information before proceeding so that I can verify accuracy | Review screen shows all fields with source quotes; edit buttons work |
| US-007 | As a citizen, I want to use voice input so that I don't have to type | Mic button → records → BHASHINI ASR → transcript shown → confirm |
| US-008 | As a citizen, I want the system to speak to me so that I can listen instead of read | TTS plays response; text highlighted during speech |
| US-009 | As a kiosk user, I want my session to resume if interrupted so that I don't lose progress | Page refresh → session restored; 30 min timeout → new session offered |

---

## 6. Functional Requirements

| FR ID | Title | Description | Priority |
|---|---|---|---|
| FR-001 | Language Selection | Welcome screen with Marathi/English options; sets session language | P0 |
| FR-002 | Intent Understanding | Process initial problem statement; identify service domain | P0 |
| FR-003 | Guided Questioning | One-question-at-a-time flow; dynamic next question | P0 |
| FR-004 | Information Extraction | Convert responses to structured data with validation | P0 |
| FR-005 | Conversation State | Persist session, message history, extracted data, status | P0 |
| FR-006 | Voice Input | BHASHINI ASR integration; fallback to text | P1 |
| FR-007 | Voice Output | BHASHINI TTS integration; fallback to silent | P1 |
| FR-008 | Answer Correction | Edit any previous answer; cascade re-evaluation | P0 |

---

## 7. Related Business Rules

| BR ID | Rule | Enforcement |
|---|---|---|
| BR-001 | One question at a time | UI enforces; API returns single question |
| BR-002 | Language persistence | Session language immutable after set |
| BR-003 | Answer correction allowed | Edit endpoint allows any history index |
| BR-004 | Voice optional | Text path always functional |
| BR-005 | No AI-invented rules | Extraction only; rules from Module 2 |
| BR-006 | Session timeout | 30 min inactivity → 410 response |

---

## 8. Complete Workflow

### 8.1 Session Creation (WF-001)
```
1. Citizen arrives → GET / → WelcomePage
2. Frontend → POST /chat/session {kiosk_mode: false}
3. Backend → Create session record (status=welcome, language=null)
4. Backend → Return {session_id, expires_at}
5. Frontend → Store session_id in localStorage
```

### 8.2 Language Selection (WF-003)
```
1. Citizen clicks language card (Marathi/English)
2. Frontend → POST /chat/session/{id}/language {language: "mr"}
3. Backend → Update session language, status=conversation
4. Backend → Generate first question via QuestionService
5. Backend → Return {message, conversation_status, extracted_information, missing_information, next_action}
6. Frontend → Display question, start conversation
```

### 8.3 Conversation Cycle (WF-004)
```
1. Citizen types/speaks answer
2. Frontend → POST /chat/message {session_id, message, input_mode}
3. Backend → Append to message_history
4. If voice: BHASHINI ASR → transcript
5. ExtractionService.extract_information(history, current_question, language)
6. Merge extracted data into session.extracted_information
7. QuestionService.get_next_question(session, scheme_requirements)
8. If sufficient_info: status=information_review, return review summary
9. Else: Return next question
10. Frontend → Display response
```

### 8.4 Answer Correction (WF-005)
```
1. Citizen clicks edit on history item N
2. Frontend → POST /chat/session/{id}/correct {question_index: N, new_answer}
3. Backend → Replace message_history[N]
4. Backend → Re-run extraction on corrected answer
5. Backend → Cascade re-evaluate all subsequent extracted_information
6. Backend → Re-determine next question
7. Backend → Return updated state
8. Frontend → Re-render from question N onward
```

### 8.5 Information Review (WF-006)
```
1. Backend detects sufficient_info → status=information_review
2. Backend → Generate review summary with source quotes
3. Frontend → Display ReviewSection cards with ReviewField rows
4. Citizen clicks "Looks Correct" → Triggers Module 2 eligibility evaluation
5. Citizen clicks edit → Triggers WF-005
```

---

## 9. Frontend Specification

### 9.1 Screen and Route Inventory

| Screen | Route | Component | Purpose |
|---|---|---|---|
| Welcome | `/` | `WelcomePage` | Language selection |
| Conversation | `/chat` | `ConversationPage` | Guided Q&A |
| Information Review | `/review` | `InformationReviewPage` | Verify extracted data |

### 9.2 Component Inventory

| Component | Path | Responsibility | Props |
|---|---|---|---|
| `WelcomePage` | `pages/WelcomePage.jsx` | Language selection, session init | — |
| `LanguageSelector` | `components/layout/LanguageSelector.jsx` | Language cards with native labels | `onSelect(language)` |
| `ConversationPage` | `pages/ConversationPage.jsx` | Main conversation orchestrator | — |
| `ConversationHistory` | `components/chat/ConversationHistory.jsx` | Display message history with edit | `messages`, `onEdit(index)` |
| `QuestionCard` | `components/chat/QuestionCard.jsx` | Large question display (22-26px) | `question`, `loading` |
| `AnswerInput` | `components/chat/AnswerInput.jsx` | Text area + voice button | `value`, `onChange`, `onVoice`, `placeholder` |
| `VoiceControls` | `components/chat/VoiceControls.jsx` | Mic button, transcript, speaking indicator | `recording`, `transcript`, `onStart`, `onStop` |
| `ProgressIndicator` | `components/chat/ProgressIndicator.jsx` | Step X of Y | `current`, `estimated_total` |
| `InformationReviewPage` | `pages/InformationReviewPage.jsx` | Review all extracted data | — |
| `ReviewSection` | `components/chat/ReviewSection.jsx` | Grouped fields (Personal, Land, etc.) | `title`, `fields` |
| `ReviewField` | `components/chat/ReviewField.jsx` | Label, value, source quote, edit button | `label`, `value`, `source`, `onEdit` |

### 9.3 State Management

**Hooks:**
- `useSession()` — Session ID, language, status, expiry
- `useConversation()` — Messages, extracted_information, current_question, missing_information
- `useSpeech()` — Recording state, transcript, TTS playback

**Context:**
- `SessionContext` — Global session state
- `ConversationContext` — Conversation-specific state

---

## 10. Backend Specification

### 10.1 Service Responsibilities

| Service | Path | Responsibility |
|---|---|---|
| `SessionService` | `services/conversation/session_service.py` | Session CRUD, resumption, expiry cleanup |
| `ExtractionService` | `services/conversation/extraction_service.py` | LLM-based structured extraction from conversation |
| `QuestionService` | `services/conversation/question_service.py` | Next question determination based on scheme requirements |
| `LLMAdapter` | `services/integrations/llm/adapter.py` | Provider-agnostic LLM interface |
| `LLMProviders` | `services/integrations/llm/providers/` | OpenAI, Anthropic, Local implementations |
| `PromptTemplates` | `services/integrations/llm/prompts/` | Versioned prompt templates per language |
| `SpeechService` | `services/integrations/speech/speech_service.py` | BHASHINI STT/TTS orchestration |
| `BHASHINIClient` | `services/integrations/speech/bhashini_client.py` | BHASHINI API client with retry/circuit breaker |

### 10.2 API Endpoints (Owned)

| Endpoint | Method | Path | Description |
|---|---|---|---|
| API-001 | POST | `/chat/session` | Create session |
| API-002 | GET | `/chat/session/{id}` | Get session state |
| API-003 | POST | `/chat/session/{id}/language` | Set language, get first question |
| API-004 | POST | `/chat/message` | Process message, return next question/review |
| API-005 | POST | `/chat/session/{id}/correct` | Correct previous answer |

### 10.3 Database Entities (Owned)

| Table | Model | Path |
|---|---|---|
| `sessions` | `Session` | `models/session.py` |
| `messages` | `Message` | `models/session.py` |
| `citizen_information` | `CitizenInformation` | `models/citizen.py` |

### 10.4 Key Data Structures

**Session.extracted_information (JSONB):**
```json
{
  "land_area": 2.0,
  "land_unit": "acres",
  "crop": "soybean",
  "district": "Pune",
  "village": "Sample Village",
  "annual_income": 120000,
  "crop_damage": true,
  "existing_insurance": false,
  "aadhaar_last4": "1234"
}
```

**Session.message_history (JSONB):**
```json
[
  {"role": "assistant", "content": "किती जमीन आहे?", "timestamp": "...", "extracted_data": null},
  {"role": "user", "content": "दोन एकर", "timestamp": "...", "extracted_data": {"land_area": 2.0, "land_unit": "acres"}}
]
```

---

## 11. Shared Component Dependencies

| Component | Source | Usage |
|---|---|---|
| Design Tokens | `frontend/src/styles/tokens.css` | All styling |
| `Button` | `components/common/Button.jsx` | All actions |
| `Input` / `TextArea` | `components/common/Input.jsx` | Answer input |
| `Card` | `components/common/Card.jsx` | Question card, review sections |
| `ToastContainer` | `components/common/ToastContainer.jsx` | Notifications |
| `Modal` | `components/common/Modal.jsx` | Confirmation dialogs |
| `Icon` | `components/common/Icon.jsx` | Lucide icons |
| `api.js` | `services/api.js` | HTTP client with interceptors |
| `useSession` | `hooks/useSession.js` | Session management |
| `language.js` | `utils/language.js` | Translation utilities |
| `format.js` | `utils/format.js` | Number/date formatting |

---

## 12. Inter-Module Dependencies

### 12.1 M1 → M2 (Eligibility Trigger)
- **Trigger:** Citizen confirms information review
- **Call:** `POST /api/v1/eligibility/evaluate` with `citizen_profile`
- **Response:** `EligibilityResult` with `recommended_scheme_id`
- **Session Update:** M2 writes `recommended_scheme_id`, `eligibility_result` to session

### 12.2 M1 → M3 (Application Creation)
- **Trigger:** Citizen confirms final review
- **Call:** `POST /api/v1/applications` with `confirmation: true`
- **Response:** `ApplicationData` with `application_id`
- **Session Update:** M3 writes `application_id` to session

### 12.3 M2 → M1 (Scheme Data)
- **Read:** `GET /api/v1/chat/session/{id}` returns `recommended_scheme_id`, `eligibility_result`
- **Used by:** Frontend to navigate to `/scheme/{id}`

### 12.4 M3 → M1 (Application Link)
- **Read:** `GET /api/v1/chat/session/{id}` returns `application_id`
- **Used by:** "My Applications" navigation

---

## 13. Inputs and Outputs

### 13.1 Inputs
| Input | Source | Format |
|---|---|---|
| Language selection | Citizen (UI) | `mr` \| `en` \| `hi` |
| Citizen message | Citizen (UI) | Text string (1-5000 chars) |
| Voice audio | Citizen (Mic) | WebM/Opus blob → BHASHINI |
| Correction request | Citizen (UI) | `{question_index, new_answer}` |
| Session resumption | Frontend (localStorage) | `session_id` |

### 13.2 Outputs
| Output | Consumer | Format |
|---|---|---|
| Session ID | Frontend, M2, M3 | UUID |
| Next question | Frontend (Citizen) | Text in session language |
| Extracted information | M2 (Eligibility), M3 (Application) | Structured JSON |
| Conversation status | Frontend, M2, M3 | Enum |
| Voice audio | Frontend (Speaker) | MP3/WAV from BHASHINI TTS |
| Review summary | Frontend (Citizen) | Structured sections with source quotes |

---

## 14. Validation Rules

| Field | Rule | Error Code |
|---|---|---|
| `language` | Required, enum: mr, en, hi | VALIDATION_ERROR |
| `session_id` | Valid UUID, exists, not expired | SESSION_EXPIRED, NOT_FOUND |
| `message` | Required, 1-5000 chars | VALIDATION_ERROR |
| `input_mode` | Enum: text, voice | VALIDATION_ERROR |
| `question_index` | Integer >= 0, < history.length | VALIDATION_ERROR |
| `land_area` | Number > 0, max 2 decimals | VALIDATION_ERROR |
| `land_unit` | Enum: acres, hectares, guntha | VALIDATION_ERROR |
| `annual_income` | Integer > 0, max 999999999 | VALIDATION_ERROR |
| `aadhaar_last4` | Regex: ^\d{4}$ | VALIDATION_ERROR |

---

## 15. Error Handling

| Error Scenario | Handling | User Message |
|---|---|---|
| LLM extraction fails | Rule-based fallback extraction; log error | "माहिती समजताना त्रुटी / Error understanding" |
| BHASHINI ASR fails | Fallback to text input; show transcript error | "आवाज समजली नाही, कृपया टाइप करा" |
| BHASHINI TTS fails | Silent fallback; text still displayed | (No user message) |
| Session expired | Return 410; frontend creates new session | "सत्र संपले, नवीन सुरू करा" |
| Database error | Retry with backoff; 500 if persistent | "तांत्रिक त्रुटी, पुन्हा प्रयत्न करा" |
| Extraction confidence low | Ask clarification question | "कृपया स्पष्ट करा: [field]" |

---

## 16. Security Requirements

| Requirement | Implementation |
|---|---|
| No PII in logs | Structured logging excludes extracted_information |
| Session isolation | Sessions cannot access each other's data |
| Minimal data collection | Only journey-relevant fields extracted |
| Consent before collection | Consent notice before first personal question |
| No sensitive identifiers | Only aadhaar_last4 stored; never full Aadhaar |
| HTTPS enforced | All API calls over TLS |
| API key protection | Keys only in backend env vars |

---

## 17. Edge Cases

| Edge Case | Handling |
|---|---|
| Citizen says "I don't know" | Mark field `unknown`; continue; eligibility returns `insufficient_information` |
| Invalid data (negative land) | Re-ask with guidance; max 3 retries then mark `unknown` |
| Mixed language input | Process in session language; transliterate if needed |
| Very long response | Truncate at 5000 chars; extract key entities |
| Contradictory answers | Latest answer wins; cascade re-evaluation |
| Session resumed after expiry | New session created; previous data not restored |
| Kiosk auto-reset | 5 min inactivity → clear localStorage → reload |
| BHASHINI unavailable | Text-only mode; voice buttons disabled with tooltip |

---

## 18. Testing Requirements

### 18.1 Unit Tests
- `ExtractionService.extract_information()` — Various Marathi/English/Hindi inputs
- `QuestionService.get_next_question()` — All conversation states
- `SessionService` — CRUD, expiry, resumption
- `BHASHINIClient` — Mock responses, circuit breaker

### 18.2 Integration Tests
- Full conversation flow: welcome → language → 6 questions → review
- Answer correction at various points
- Session expiry and resumption
- Voice input/output (mocked BHASHINI)

### 18.3 Acceptance Tests
| Test ID | Scenario | Expected |
|---|---|---|
| AT-001 | Marathi conversation: "माझ्याकडे दोन एकर जमीन आहे" | Extracts land_area=2, land_unit=acres |
| AT-002 | Roman Marathi: "don akar" | Same extraction |
| AT-003 | Correction: Change land from 2 to 3 acres | Downstream questions re-evaluated |
| AT-004 | Voice input → transcript shown → confirm | Text processed identically |
| AT-005 | Session refresh after 5 min | State restored exactly |
| AT-006 | Session refresh after 35 min | New session created |

---

## 19. Allowed Files and Directories

### Frontend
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

### Backend
```
backend/app/services/conversation/**
backend/app/services/integrations/llm/**
backend/app/services/integrations/speech/**
backend/app/api/routes/chat.py
backend/app/models/session.py
backend/app/models/citizen.py
backend/app/schemas/chat.py
```

---

## 20. Forbidden Modifications

| Forbidden | Reason |
|---|---|
| Import from `services/eligibility/` | Module boundary violation |
| Import from `services/applications/` | Module boundary violation |
| Direct query `schemes` table | Use M2 API |
| Direct query `applications` table | Use M3 API |
| Modify `tokens.css` | Shared resource, requires approval |
| Create duplicate UI components | Use shared components |
| Hardcode colors/spacing | Use design tokens |
| Store full Aadhaar | Privacy violation |

---

## 21. Definition of Done

- [ ] All 3 screens implemented and responsive (mobile, desktop, kiosk)
- [ ] All 5 API endpoints match API_CONTRACT.md exactly
- [ ] Database models match DATABASE_CONTRACT.md
- [ ] Conversation flow works per WORKFLOW_AND_BUSINESS_RULES.md WF-001 to WF-006
- [ ] Voice integration works (or documented fallback)
- [ ] Answer correction cascades correctly
- [ ] Session management: create, resume, expire
- [ ] Design token compliance: zero hardcoded values
- [ ] Unit tests: >80% coverage for services
- [ ] Integration tests: All acceptance tests pass
- [ ] No forbidden imports or database access
- [ ] Code review completed
- [ ] Documentation updated

---

## 22. Integration Requirements

### 22.1 Provided to M2 (Scheme Intelligence)
- `POST /api/v1/eligibility/evaluate` called with `citizen_profile`
- Session updated with `recommended_scheme_id`, `eligibility_result`

### 22.2 Provided to M3 (Application Assistance)
- `POST /api/v1/applications` called on final confirmation
- Session updated with `application_id`

### 22.3 Consumed from M2
- `GET /api/v1/chat/session/{id}` reads `recommended_scheme_id`, `eligibility_result`
- Used for navigation to scheme recommendation screen

### 22.4 Consumed from M3
- `GET /api/v1/chat/session/{id}` reads `application_id`
- Used for "My Applications" navigation

---

## 23. Blocking Dependencies

| Dependency | Status | Impact if Missing |
|---|---|---|
| BHASHINI API access | PROPOSED | Voice features disabled; text-only works |
| LLM provider selection | NOT SPECIFIED | Extraction quality varies; adapter allows swap |
| Scheme requirements (M2) | NOT SPECIFIED | QuestionService needs scheme field definitions |
| Design tokens finalized | CONFIRMED | UI cannot be completed |

---

*End of CHATBOT_MODULE_CONTRACT.md*