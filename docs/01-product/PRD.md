# PRODUCT REQUIREMENTS DOCUMENT (PRD)

> **Document Information**
> - **Project name:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Document version:** 1.0
> - **Status:** DRAFT
> - **Scope:** Initial MVP — Maharashtra-focused crop insurance journey
> - **Dependencies:** PROJECT_BASELINE.md (docs/00-foundation/PROJECT_BASELINE.md)

---

## 1. Document Information

| Attribute | Value |
|---|---|
| Project name | Multilingual Cooperative Governance & Legal Assistance Chatbot |
| Problem Statement ID | SIH26088 |
| Document version | 1.0 |
| Status | DRAFT |
| Scope | Initial MVP — Maharashtra-focused crop insurance journey |
| Dependencies | docs/00-foundation/PROJECT_BASELINE.md |
| Last updated | 04 December 2026 |
| Author | AI Engineering Contract Generation |

---

## 2. Product Overview

### 2.1 Product Vision

Build a multilingual, voice- and text-enabled AI assistance platform that helps citizens understand and navigate cooperative and government-service procedures by converting natural-language problem descriptions into structured, guided service journeys.

### 2.2 Problem Being Solved

Citizens, farmers, cooperative members, and rural stakeholders know what they need but cannot navigate the government or cooperative system that provides it. There is a gap between the citizen's natural-language description of a real-world problem and the formal service, eligibility, documentation, application, and follow-up procedures required to address that problem.

### 2.3 Target Audience

| User Group | Description |
|---|---|
| Cooperative members | Understand cooperative services, procedures, and relevant information |
| Farmers | Obtain guidance about agricultural services, crop insurance, and relevant requirements |
| Rural citizens | Navigate government and cooperative services |
| First-time digital users | Receive guided assistance instead of navigating complex portals independently |
| PACS/service-centre visitors | Access assistance through a physical service-centre or kiosk environment |
| Urban citizens needing guided access | Obtain help understanding and navigating relevant government services |

### 2.4 Expected Outcome

A multilingual assistance layer that converts a citizen's natural-language problem into a structured, understandable, and guided service journey covering discovery, preparation, application assistance, confirmation, and follow-up.

---

## 3. User Personas

### 3.1 Persona 1: Rural Farmer (Primary)

| Attribute | Detail |
|---|---|
| **User type** | Farmer seeking crop insurance |
| **Goals** | Get crop insurance for soybean crop on 2 acres of land; understand eligibility and required documents |
| **Pain points** | Doesn't know scheme names; finds government portals confusing; limited digital literacy; prefers Marathi/Hindi |
| **Technical literacy** | Low — comfortable with voice and touch, not typing complex forms |
| **Accessibility needs** | Voice input/output; large touch targets; simple language; Marathi/Hindi support |

### 3.2 Persona 2: Cooperative Member

| Attribute | Detail |
|---|---|
| **User type** | Cooperative society member seeking scheme information |
| **Goals** | Understand cooperative laws, by-laws, and available government schemes |
| **Pain points** | Legal terminology is difficult; doesn't know which department handles which service |
| **Technical literacy** | Medium — can use smartphone but struggles with complex government portals |
| **Accessibility needs** | Simple language explanations; guided step-by-step flow |

### 3.3 Persona 3: PACS Centre Visitor (Kiosk User)

| Attribute | Detail |
|---|---|
| **User type** | Citizen visiting PACS/service centre for assisted digital access |
| **Goals** | Complete application with assistance; get printed confirmation |
| **Pain points** | No personal device; not comfortable with technology; needs physical access point |
| **Technical literacy** | Very low — needs kiosk with touch/voice interface |
| **Accessibility needs** | Large display; microphone/speaker; touch-friendly; guided conversation |

### 3.4 Persona 4: Urban Citizen

| Attribute | Detail |
|---|---|
| **User type** | Urban resident needing help with government service |
| **Goals** | Quickly identify relevant scheme; prepare documents; apply online |
| **Pain points** | Government forms are complex; multiple portals; unclear requirements |
| **Technical literacy** | High — comfortable with web and mobile |
| **Accessibility needs** | Responsive web; browser extension for form filling; English/Hindi support |

---

## 4. User Roles and Permissions

### 4.1 Citizen / Service Seeker

**Role description:** Primary user who interacts with the system to get guidance on government/cooperative services.

**Capabilities:**
- Explain a problem through text or voice
- Select or use a preferred language
- Answer guided questions
- Review the information understood by the system
- Review potentially relevant services
- Understand document requirements
- Correct prepared application information
- Confirm important information before submission
- Access available application history and follow-up guidance

**Restrictions:**
- Cannot modify scheme data or eligibility rules
- Cannot approve applications
- Cannot access other citizens' data

### 4.2 PACS / Service-Centre Visitor

**Role description:** Citizen accessing the system through a physical kiosk or controlled-PC setup.

**Capabilities:** Same as Citizen / Service Seeker

**Restrictions:** Same as Citizen / Service Seeker; no separate account type established

### 4.3 Government / Cooperative Authority

**Role description:** The relevant official institution or authority responsible for official service decisions and application outcomes.

**Capabilities:** Not implemented in this system (boundary only)

**Restrictions:** The project does not become the approving authority

### 4.4 Roles Not Yet Defined (NOT SPECIFIED)

The following roles are NOT SPECIFIED and must not be implemented:
- System Administrator
- Scheme or service-data administrator
- Content verifier
- PACS operator
- Service-centre operator
- Government department officer
- Grievance officer

---

## 5. Product Scope

### 5.1 MVP Functionality (Initial Release)

**Scope:** One complete citizen journey — Crop insurance assistance for Maharashtra

| Feature | Description | Priority |
|---|---|---|
| Welcome & language selection | Citizen chooses language (Marathi/English initially) | P0 |
| Guided conversation | One-question-at-a-time flow for crop insurance | P0 |
| Information extraction | Convert natural language to structured data (land, crop, location, income, damage, existing insurance) | P0 |
| Service identification | Match citizen data to relevant crop insurance scheme | P0 |
| Eligibility guidance | Explain why scheme applies; identify missing information | P0 |
| Document checklist | Show required documents; mark what citizen has vs. missing | P0 |
| Official portal guidance | Direct to official portal with application instructions | P0 |
| Browser extension (demo) | Assist with controlled demonstration form | P0 |
| Review & confirmation | Show all collected info; allow correction; require explicit confirmation | P0 |
| Application record | Store reference number and journey history | P0 |
| Status tracking | Show available status; next actions; reminders | P0 |
| Grievance guidance | Explain delays, rejections, corrections, escalation routes | P0 |
| Kiosk mode | Full-screen web app for laptop-based kiosk demo | P0 |

### 5.2 Secondary Functionality (Post-MVP)

| Feature | Description | Priority |
|---|---|---|
| Additional languages | Hindi, other regional languages | P1 |
| Additional schemes | Cooperative services, PACS services, financial literacy, other insurance | P1 |
| Live BHASHINI integration | Production speech-to-text and text-to-speech | P1 |
| Multi-scheme comparison | Show multiple relevant schemes with comparison | P1 |
| Document upload/OCR | Citizen uploads documents; system extracts info | P2 |
| Multi-user sessions | Concurrent kiosk sessions | P2 |
| Admin interface | Scheme data management, verification workflow | P2 |
| Mobile app / PWA | Native mobile experience | P2 |
| PostgreSQL migration | Production database | P2 |

### 5.3 Explicitly Excluded Functionality

| Feature | Reason |
|---|---|
| Replacing government portals | System works alongside official portals |
| Acting as government authority | Government remains final decision-maker |
| Final eligibility decisions | System provides guidance only |
| Universal portal automation | Limited to compatible fields and supported integrations |
| Universal live tracking | Depends on official channel availability |
| Autonomous benefit approval | Outside system boundary |
| Legal advice/representation | Informational guidance only |
| Automated grievance filing | Guidance only, not filing |
| Guaranteed compatibility with all portals | Not established |

---

## 6. Functional Requirements

Each requirement has a unique ID (FR-XXX), title, description, responsible module, actor, preconditions, expected behaviour, postconditions, acceptance criteria, and priority (P0/P1/P2).

### 6.1 Module 1: AI Chatbot & Conversational Intelligence

#### FR-001: Language Selection
- **Requirement ID:** FR-001
- **Title:** Language Selection at Welcome
- **Description:** System presents language options (Marathi, English) on welcome screen; citizen selects preferred language for entire session.
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** Citizen
- **Preconditions:** Citizen arrives at welcome screen
- **Expected behaviour:** Display language options with native script labels; store selection in session; all subsequent interaction in selected language
- **Postconditions:** Session language set; citizen proceeds to conversation
- **Acceptance criteria:** 
  - Marathi and English options visible
  - Selection persists for session
  - All UI text switches to selected language
- **Priority:** P0

#### FR-002: Natural Language Intent Understanding
- **Requirement ID:** FR-002
- **Title:** Understand Citizen's Initial Problem Statement
- **Description:** System accepts citizen's natural language input (text or voice) and identifies the service domain (e.g., crop insurance, cooperative services).
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** Citizen
- **Preconditions:** Language selected; conversation started
- **Expected behaviour:** Process input through NLP/LLM; extract intent; identify target service domain; respond with acknowledgement and first question
- **Postconditions:** Intent identified; conversation state initialized; first question queued
- **Acceptance criteria:**
  - "Mala pik vima pahije" → identifies crop insurance intent
  - "माझ्याकडे दोन एकर जमीन आहे" → extracts land information
  - Response in citizen's language
- **Priority:** P0

#### FR-003: One-Question-at-a-Time Flow
- **Requirement ID:** FR-003
- **Title:** Guided Questioning Sequence
- **Description:** System asks exactly one question at a time, waits for response, processes it, then asks the next relevant question based on conversation context and scheme requirements.
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** Citizen
- **Preconditions:** Intent identified; conversation active
- **Expected behaviour:** Present single question; accept answer; validate/extract structured data; determine next question; repeat until sufficient information collected
- **Postconditions:** Structured citizen profile built; conversation status updated
- **Acceptance criteria:**
  - Only one question visible at a time
  - Questions adapt based on previous answers
  - Citizen can correct previous answers
  - Flow ends when sufficient info for eligibility check
- **Priority:** P0

#### FR-004: Structured Information Extraction
- **Requirement ID:** FR-004
- **Title:** Extract Structured Data from Conversational Responses
- **Description:** Convert citizen's natural language responses into structured fields (land_area, land_unit, crop, district, annual_income, crop_damage, existing_insurance, etc.).
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** System (automatic)
- **Preconditions:** Citizen provides response to question
- **Expected behaviour:** Parse response; extract entities; normalize units; store in session context; handle Marathi/Hindi/English mixed input
- **Postconditions:** Structured data available for eligibility evaluation
- **Acceptance criteria:**
  - "दोन एकर" → {land_area: 2, land_unit: "acres"}
  - "सोयाबीन" → {crop: "soybean"}
  - "एक लाख वीस हजार" → {annual_income: 120000}
  - Handles Marathi in Devanagari and Roman script
- **Priority:** P0

#### FR-005: Conversation State Management
- **Requirement ID:** FR-005
- **Title:** Maintain Conversation Context and History
- **Description:** System maintains session state including all questions asked, answers given, extracted information, and current conversation status.
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** System (automatic)
- **Preconditions:** Session created
- **Expected behaviour:** Persist session to database; allow resume after interruption; track conversation_status (collecting_information, information_review, service_recommendation, document_preparation, application_assistance, completed)
- **Postconditions:** Session recoverable; full history available
- **Acceptance criteria:**
  - Session persists across page refreshes
  - Can resume from interruption
  - All Q&A pairs stored
  - Status transitions tracked
- **Priority:** P0

#### FR-006: Voice Input Support
- **Requirement ID:** FR-006
- **Title:** Accept Voice Input via BHASHINI ASR
- **Description:** Citizen can speak responses; system converts speech to text using BHASHINI ASR; processes as text input.
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** Citizen
- **Preconditions:** Microphone available; BHASHINI API accessible
- **Expected behaviour:** Record audio; send to BHASHINI ASR; receive transcript; process as text input; display transcript for confirmation
- **Postconditions:** Voice input processed equivalently to text
- **Acceptance criteria:**
  - Microphone button visible
  - Marathi/Hindi speech recognized
  - Transcript shown before processing
  - Fallback to text if ASR fails
- **Priority:** P1 (MVP: text-only; voice as next milestone)

#### FR-007: Voice Output Support
- **Requirement ID:** FR-007
- **Title:** Speak Responses via BHASHINI TTS
- **Description:** System speaks questions and responses in citizen's language using BHASHINI TTS.
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** System (automatic)
- **Preconditions:** BHASHINI TTS API accessible; speaker available
- **Expected behaviour:** Generate response text; send to BHASHINI TTS; play audio; highlight speaking text
- **Postconditions:** Audio response delivered
- **Acceptance criteria:**
  - Speaker icon visible
  - Marathi/Hindi TTS natural
  - Text highlighted during speech
  - Can be disabled by user
- **Priority:** P1 (MVP: text-only; voice as next milestone)

#### FR-008: Answer Correction
- **Requirement ID:** FR-008
- **Title:** Allow Citizen to Correct Previous Answers
- **Description:** Citizen can navigate back to any previous question and provide a corrected answer; system updates extracted information and re-evaluates subsequent questions.
- **Responsible module:** AI Chatbot & Conversational Intelligence
- **Actor:** Citizen
- **Preconditions:** At least one question answered
- **Expected behaviour:** Show conversation history; allow selection of previous question; accept new answer; re-extract data; adjust subsequent questions if needed
- **Postconditions:** Updated structured profile; adjusted question queue
- **Acceptance criteria:**
  - History visible with edit option
  - Correction updates extracted data
  - Downstream questions adapt
  - No data loss
- **Priority:** P0

### 6.2 Module 2: Scheme Intelligence, Eligibility & Preparation

#### FR-009: Scheme Recommendation
- **Requirement ID:** FR-009
- **Title:** Identify Relevant Schemes Based on Citizen Profile
- **Description:** System evaluates structured citizen information against scheme eligibility rules and recommends the most relevant scheme(s).
- **Responsible module:** Scheme Intelligence, Eligibility & Preparation
- **Actor:** System (automatic)
- **Preconditions:** Sufficient citizen information collected; conversation_status = information_review
- **Expected behaviour:** Match citizen data to scheme criteria; rank by relevance; explain why each scheme applies; show eligibility status (potentially_eligible, not_meeting_criterion, insufficient_information)
- **Postconditions:** Recommended schemes displayed with explanations
- **Acceptance criteria:**
  - For crop insurance: matches crop, location, land size, farmer status
  - Shows "Why this applies" for each recommendation
  - Distinguishes potential eligibility from official approval
  - Cites official source and verification date
- **Priority:** P0

#### FR-010: Eligibility Rule Evaluation
- **Requirement ID:** FR-010
- **Title:** Deterministic Eligibility Evaluation Against Structured Rules
- **Description:** System evaluates citizen's structured data against verified eligibility rules (not AI-generated) and produces a clear result with missing criteria identified.
- **Responsible module:** Scheme Intelligence, Eligibility & Preparation
- **Actor:** System (automatic)
- **Preconditions:** Scheme selected; citizen profile complete enough for evaluation
- **Expected behaviour:** Apply rule engine to citizen data; check each criterion; return pass/fail/unknown per criterion; identify missing information needed for complete evaluation
- **Postconditions:** Eligibility result with criterion-level detail
- **Acceptance criteria:**
  - Rules sourced from verified government sources
  - Each criterion traced to source URL and verification date
  - Result: potentially_eligible / not_meeting_criterion / insufficient_information
  - Never claims official approval
- **Priority:** P0

#### FR-011: Missing Information Identification
- **Requirement ID:** FR-011
- **Title:** Identify and Request Missing Information for Eligibility
- **Description:** When citizen profile is incomplete for full eligibility evaluation, system identifies exactly which fields are missing and asks targeted questions.
- **Responsible module:** Scheme Intelligence, Eligibility & Preparation
- **Actor:** System (automatic)
- **Preconditions:** Eligibility evaluation returns insufficient_information
- **Expected behaviour:** List missing fields; prioritize by importance; generate natural language questions; resume guided conversation for missing fields
- **Postconditions:** Missing information collected; re-evaluation triggered
- **Acceptance criteria:**
  - Missing fields listed with reason
  - Questions specific to missing data
  - Re-evaluation after each new piece
- **Priority:** P0

#### FR-012: Document Requirement Presentation
- **Requirement ID:** FR-012
- **Title:** Present Required Documents with Status
- **Description:** System shows all documents required for the recommended scheme, indicates which the citizen likely has based on provided information, and which are missing.
- **Responsible module:** Scheme Intelligence, Eligibility & Preparation
- **Actor:** System (automatic)
- **Preconditions:** Scheme recommended; eligibility evaluated
- **Expected behaviour:** Display document checklist; mark each as ✅ (likely have), ❌ (missing), ⚠️ (needs verification); provide preparation guidance for missing documents
- **Postconditions:** Citizen sees complete document status
- **Acceptance criteria:**
  - Aadhaar, Income Certificate, Land Record, etc. shown
  - Status icons clear
  - Guidance for obtaining missing docs
  - Source references for each requirement
- **Priority:** P0

#### FR-013: Scheme Data Verification
- **Requirement ID:** FR-013
- **Title:** Scheme Records Contain Verified Source Metadata
- **Description:** Every scheme record in the knowledge base includes official source URL, jurisdiction, validity dates, and last verification date.
- **Responsible module:** Scheme Intelligence, Eligibility & Preparation
- **Actor:** Content administrator (manual process)
- **Preconditions:** Scheme data entered into system
- **Expected behaviour:** Enforce mandatory fields: scheme_id, scheme_name, category, description, eligibility_rules, required_documents, application_url, source_url, effective_from, effective_until, last_verified_at, jurisdiction
- **Postconditions:** Only verified schemes available for recommendation
- **Acceptance criteria:**
  - No scheme without source_url and last_verified_at
  - Expired schemes (past effective_until) flagged
  - Verification workflow documented
- **Priority:** P0

### 6.3 Module 3: Application Assistance, Tracking & Grievance Management

#### FR-014: Official Portal Guidance
- **Requirement ID:** FR-014
- **Title:** Guide Citizen to Official Application Portal
- **Description:** System provides the official portal URL, application instructions, and explains the process for the recommended scheme.
- **Responsible module:** Application Assistance, Tracking & Grievance Management
- **Actor:** System (automatic)
- **Preconditions:** Scheme recommended; citizen ready to apply
- **Expected behaviour:** Display official portal link; show step-by-step application instructions; explain what to expect; offer browser extension assistance
- **Postconditions:** Citizen navigates to official portal with guidance
- **Acceptance criteria:**
  - Official URL from scheme record
  - Instructions in citizen's language
  - Clear distinction: our system guides, portal decides
- **Priority:** P0

#### FR-015: Browser Extension Form Assistance
- **Requirement ID:** FR-015
- **Title:** Browser Extension Assists Compatible Form Fields
- **Description:** On supported official portals, browser extension identifies compatible fields, maps citizen information, fills fields, shows interpreted values for review, and requires confirmation before any action.
- **Responsible module:** Application Assistance, Tracking & Grievance Management
- **Actor:** Citizen (with extension installed)
- **Preconditions:** Extension installed; citizen on supported portal; citizen data available
- **Expected behaviour:** Detect form fields; match to citizen data; pre-fill compatible fields; show each filled value; allow correction; require explicit confirmation per field; no auto-submit
- **Postconditions:** Form partially/fully filled with citizen-verified data
- **Acceptance criteria:**
  - Only compatible fields filled
  - Each value shown for review
  - Correction allowed
  - No automatic submission
  - Works with voice input (speech → text → field)
- **Priority:** P0 (demo form only for MVP)

#### FR-016: Final Review and Confirmation
- **Requirement ID:** FR-016
- **Title:** Citizen Reviews All Information Before Submission
- **Description:** System presents a complete summary of all citizen-provided information, extracted data, selected scheme, documents, and portal guidance for final review and explicit confirmation.
- **Responsible module:** Application Assistance, Tracking & Grievance Management
- **Actor:** Citizen
- **Preconditions:** Form filled (via extension or manually); citizen ready to submit
- **Expected behaviour:** Show summary: personal info, land/crop details, income, scheme, documents, portal; allow edit any field; require explicit "Confirm & Submit" action
- **Postconditions:** Confirmed application record created
- **Acceptance criteria:**
  - All fields editable in review
  - Explicit confirmation button (not default)
  - Clear warning: "This submits to official portal"
  - Record created only after confirmation
- **Priority:** P0

#### FR-017: Application Record Creation
- **Requirement ID:** FR-017
- **Title:** Create and Store Application Journey Record
- **Description:** System creates a persistent application record with reference number, all citizen data, scheme details, submission timestamp, and initial status.
- **Responsible module:** Application Assistance, Tracking & Grievance Management
- **Actor:** System (automatic)
- **Preconditions:** Citizen confirms submission
- **Expected behaviour:** Generate unique application_id; store all journey data; set initial status (submitted); record reference number if provided by portal
- **Postconditions:** Application record accessible in "My Applications"
- **Acceptance criteria:**
  - Unique reference generated
  - All citizen data stored
  - Status = submitted
  - Timestamp recorded
- **Priority:** P0

#### FR-018: Application Status Tracking
- **Requirement ID:** FR-018
- **Title:** Display Application Status History and Next Actions
- **Description:** Citizen can view all their applications with current status, status history, next required actions, and reminders.
- **Responsible module:** Application Assistance, Tracking & Grievance Management
- **Actor:** Citizen
- **Preconditions:** At least one application record exists
- **Expected behaviour:** List applications; show status timeline; indicate next action (wait, provide document, visit office, etc.); show reminders for deadlines
- **Postconditions:** Citizen informed of current state and required actions
- **Acceptance criteria:**
  - Status: submitted, under_verification, approved, rejected, action_required
  - Timeline with dates
  - Next action clearly stated
  - Distinguishes official status from manual updates
- **Priority:** P0

#### FR-019: Grievance Guidance
- **Requirement ID:** FR-019
- **Title:** Provide Grievance Guidance for Delays, Rejections, Corrections
- **Description:** When application status indicates a problem, system explains what happened, what it means, what correction may be needed, what action citizen can take, and where to escalate.
- **Responsible module:** Application Assistance, Tracking & Grievance Management
- **Actor:** System (automatic)
- **Preconditions:** Application status = rejected, delayed, or action_required
- **Expected behaviour:** Explain status in simple language; list possible causes; suggest corrective actions; provide official grievance escalation contacts; link to relevant grievance portal
- **Postconditions:** Citizen has actionable guidance
- **Acceptance criteria:**
  - "Application rejected" → explains why, what to correct, where to appeal
  - "Verification pending" → explains timeline, what to expect
  - Contacts from verified sources
  - Never files grievance automatically
- **Priority:** P0

---

## 7. Non-Functional Requirements

Each requirement has a unique ID (NFR-XXX), title, description, and status. Numerical targets are marked OPEN where unspecified.

### 7.1 Performance

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-001 | Chat response latency (text) | < 3 seconds | OPEN |
| NFR-002 | Chat response latency (voice) | < 5 seconds (including ASR/TTS) | OPEN |
| NFR-003 | Eligibility evaluation time | < 2 seconds | OPEN |
| NFR-004 | Page load time (initial) | < 3 seconds | OPEN |
| NFR-005 | Concurrent kiosk sessions | 1 (SQLite limitation) | CONFIRMED |
| NFR-006 | API response time (p95) | < 500ms | OPEN |

### 7.2 Reliability

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-007 | System uptime (demo period) | 99% | OPEN |
| NFR-008 | Session persistence across refresh | 100% | CONFIRMED |
| NFR-009 | Graceful degradation when BHASHINI unavailable | Text-only mode works | CONFIRMED |
| NFR-010 | Data integrity (no loss on crash) | SQLite WAL mode | CONFIRMED |

### 7.3 Security

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-011 | HTTPS/TLS for all communication | Enforced | CONFIRMED |
| NFR-012 | No sensitive data in frontend code | Enforced | CONFIRMED |
| NFR-013 | API keys only in backend environment | Enforced | CONFIRMED |
| NFR-014 | Citizen data encrypted at rest | SQLite encryption / PostgreSQL | OPEN |
| NFR-015 | Session expiration | 30 minutes inactivity | OPEN |
| NFR-016 | No PII logged | Enforced | CONFIRMED |

### 7.4 Privacy

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-017 | Minimal data collection | Only what's necessary for journey | CONFIRMED |
| NFR-018 | Explicit consent for data storage | Before first question | CONFIRMED |
| NFR-019 | Data deletion on request | Within 30 days | OPEN |
| NFR-020 | No Aadhaar/biometric collection | Enforced | CONFIRMED |

### 7.5 Accessibility

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-021 | WCAG 2.1 AA compliance | Target | OPEN |
| NFR-022 | Screen reader compatible | Target | OPEN |
| NFR-023 | Keyboard navigation | Full support | OPEN |
| NFR-024 | Color not sole status indicator | Text + icon required | CONFIRMED |
| NFR-025 | Touch targets ≥ 48px | Enforced | CONFIRMED |
| NFR-026 | Text size ≥ 16px base | Enforced | CONFIRMED |

### 7.6 Usability

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-027 | One question at a time | Enforced | CONFIRMED |
| NFR-028 | Citizen language throughout | Enforced | CONFIRMED |
| NFR-029 | Correction always possible | Enforced | CONFIRMED |
| NFR-030 | Explicit confirmation for submission | Enforced | CONFIRMED |

### 7.7 Scalability

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-031 | Horizontal scaling (post-MVP) | PostgreSQL + load balancer | OPEN |
| NFR-032 | Multi-kiosk deployment | Shared backend, separate sessions | OPEN |

### 7.8 Maintainability

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-033 | Modular monolith architecture | Enforced | CONFIRMED |
| NFR-034 | Shared design tokens | Single source | CONFIRMED |
| NFR-035 | API contract versioning | /api/v1/ prefix | CONFIRMED |
| NFR-036 | Database migrations via SQLAlchemy | Enforced | CONFIRMED |

### 7.9 Availability

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-037 | Offline kiosk mode (cached schemes) | Basic functionality | OPEN |
| NFR-038 | Graceful BHASHINI fallback | Text-only mode | CONFIRMED |

### 7.10 Compatibility

| ID | Requirement | Target | Status |
|---|---|---|---|
| NFR-039 | Chrome/Edge/Firefox/Safari (latest 2) | Supported | OPEN |
| NFR-040 | Android Chrome (mobile) | Supported | OPEN |
| NFR-041 | Kiosk full-screen mode | Supported | CONFIRMED |

---

## 8. Business Constraints

| Constraint | Description |
|---|---|
| **Geographic scope (MVP)** | Maharashtra-focused pilot only |
| **Language scope (MVP)** | Marathi and English initially; Hindi as next validation |
| **Scheme scope (MVP)** | One verified crop insurance scheme |
| **Hardware** | Standard PC/laptop with touchscreen, microphone, speaker |
| **BHASHINI access** | Requires registration and API approval; not guaranteed for MVP |
| **Government portal access** | No official API; browser extension works with demo form only |
| **Team** | Four beginner developers using AI coding assistants |
| **Timeline** | Phased development per PROJECT_BASELINE.md Section 13 |
| **Budget** | Indicative kiosk cost ₹25,000–₹60,000; running ₹1,500–₹5,000/month |

---

## 9. External Dependencies

| Dependency | Purpose | Status | Risk |
|---|---|---|---|
| BHASHINI API | Speech-to-text, text-to-speech, translation | PROPOSED (access pending) | HIGH — approval timeline unknown |
| Official government portals | Application submission | NOT SPECIFIED (no API) | MEDIUM — extension limited to demo form |
| Scheme data sources | Verified eligibility rules, documents | NOT SPECIFIED | HIGH — manual curation required |
| LLM provider | Intent understanding, extraction | NOT SPECIFIED | MEDIUM — provider/model not selected |
| PostgreSQL | Production database | PLANNED | LOW — SQLite for MVP |
| Lucide icons | UI icons | CONFIRMED | LOW |
| Noto Sans fonts | Typography | CONFIRMED | LOW |

---

## 10. Assumptions and Limitations

### Assumptions
1. BHASHINI API access will be granted before voice milestone
2. At least one crop insurance scheme has published, verifiable eligibility criteria
3. Citizens have basic ability to speak/type in Marathi or English
4. PACS centres have internet connectivity
5. Demo form represents typical government portal field structure
6. SQLite handles single-writer MVP load adequately

### Limitations
1. **Eligibility guidance only** — not official determination
2. **Portal assistance limited** — compatible fields only; demo form for MVP
3. **Status tracking manual** — no live government API integration
4. **Voice not in MVP** — text-only for initial demonstration
5. **Single scheme MVP** — crop insurance only
6. **Maharashtra only** — geographic scope limited
7. **No admin interface** — scheme data managed manually
8. **No authentication** — session-based, no user accounts

---

## 11. MVP Acceptance Criteria

The MVP is accepted when all the following are demonstrated:

| # | Criterion | Verification Method |
|---|---|---|
| 1 | Citizen selects Marathi/English on welcome screen | Manual test |
| 2 | Citizen says "Mala pik vima pahije" → system starts crop insurance flow | Manual test |
| 3 | System asks questions one at a time (land, crop, location, income, damage, insurance) | Manual test |
| 4 | Citizen answers in Marathi (Devanagari/Roman) → structured data extracted | Manual test |
| 5 | Citizen can correct previous answer → downstream questions adapt | Manual test |
| 6 | System identifies relevant crop insurance scheme with explanation | Manual test |
| 7 | Eligibility evaluated against verified rules → result with missing criteria | Manual test |
| 8 | Document checklist shown with ✅/❌ status and guidance | Manual test |
| 9 | Official portal link displayed with instructions | Manual test |
| 10 | Browser extension fills demo form fields with citizen data | Manual test |
| 11 | Final review shows all data; citizen can edit; explicit confirmation required | Manual test |
| 12 | Application record created with reference number and status | Manual test |
| 13 | "My Applications" shows status history and next actions | Manual test |
| 14 | Grievance guidance shown for rejected/delayed status | Manual test |
| 15 | Kiosk mode works full-screen on laptop with touch | Manual test |
| 16 | All UI uses confirmed design tokens (colors, fonts, spacing) | Visual inspection |
| 17 | API contracts match documented endpoints and schemas | Automated test |
| 18 | Database schema matches DATABASE_CONTRACT.md | Schema inspection |

---

## 12. Requirement Traceability References

| Requirement ID | Source | Related Workflow | Related Module | Test Case |
|---|---|---|---|---|
| FR-001 | PROJECT_BASELINE.md §6.1 | WF-001 | Module 1 | TC-001 |
| FR-002 | PROJECT_BASELINE.md §6.1 | WF-001 | Module 1 | TC-002 |
| FR-003 | PROJECT_BASELINE.md §6.1 | WF-002 | Module 1 | TC-003 |
| FR-004 | PROJECT_BASELINE.md §6.1 | WF-002 | Module 1 | TC-004 |
| FR-005 | PROJECT_BASELINE.md §8.2 | WF-001 | Module 1 | TC-005 |
| FR-006 | PROJECT_BASELINE.md §15.2 | WF-001 | Module 1 | TC-006 |
| FR-007 | PROJECT_BASELINE.md §15.2 | WF-001 | Module 1 | TC-007 |
| FR-008 | PROJECT_BASELINE.md §8.2 | WF-002 | Module 1 | TC-008 |
| FR-009 | PROJECT_BASELINE.md §8.3 | WF-003 | Module 2 | TC-009 |
| FR-010 | PROJECT_BASELINE.md §8.3 | WF-003 | Module 2 | TC-010 |
| FR-011 | PROJECT_BASELINE.md §8.3 | WF-003 | Module 2 | TC-011 |
| FR-012 | PROJECT_BASELINE.md §8.3 | WF-004 | Module 2 | TC-012 |
| FR-013 | PROJECT_BASELINE.md §9 | WF-003 | Module 2 | TC-013 |
| FR-014 | PROJECT_BASELINE.md §8.4 | WF-005 | Module 3 | TC-014 |
| FR-015 | PROJECT_BASELINE.md §8.4 | WF-005 | Module 3 | TC-015 |
| FR-016 | PROJECT_BASELINE.md §8.4 | WF-006 | Module 3 | TC-016 |
| FR-017 | PROJECT_BASELINE.md §8.4 | WF-006 | Module 3 | TC-017 |
| FR-018 | PROJECT_BASELINE.md §8.4 | WF-007 | Module 3 | TC-018 |
| FR-019 | PROJECT_BASELINE.md §8.4 | WF-007 | Module 3 | TC-019 |

---

## Unresolved Product Questions

1. **Exact crop insurance scheme for MVP** — Which specific Maharashtra crop insurance scheme (PMFBY, state scheme, etc.)?
2. **Verified scheme data source** — Official PDF, portal, or API for the chosen scheme?
3. **Language list for launch** — Only Marathi/English, or include Hindi from start?
4. **BHASHINI fallback** — If API access denied, what is the voice strategy?
5. **Session persistence** — LocalStorage, backend session, or both?
6. **Demo form specification** — Exact fields and structure for browser extension demo?
7. **Reference number format** — What format for application_id?
8. **Status values** — Exact enumeration for application status?
9. **Grievance contacts** — Verified escalation contacts for crop insurance?
10. **Offline kiosk requirements** — What scheme data cached for offline mode?

---

*End of PRD.md*