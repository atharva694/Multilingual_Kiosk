# WORKFLOW AND BUSINESS RULES SPECIFICATION

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** PROJECT_BASELINE.md, PRD.md

---

## 1. Workflow Overview

This document specifies the complete workflow and business logic for the citizen assistance platform. It describes how the system behaves when citizens interact with it, eliminating ambiguity about what happens first, what information is required, what decisions the system makes, what happens next, what happens when something fails, and how a user resumes an interrupted process.

The workflows are organized around the three approved functional modules:
1. **Module 1:** AI Chatbot & Conversational Intelligence
2. **Module 2:** Scheme Intelligence, Eligibility & Preparation
3. **Module 3:** Application Assistance, Tracking & Grievance Management

All workflows support the end-to-end citizen journey:
**Tell Problem → Understand Case → Find Right Path → Prepare → Apply → Review & Confirm → Track & Resolve**

---

## 2. Global Application Flow

```mermaid
flowchart TD
    A[Citizen Arrives] --> B[Welcome Screen: Language Selection]
    B --> C[Guided Conversation: Intent & Information Collection]
    C --> D{Sufficient Info?}
    D -->|No| C
    D -->|Yes| E[Information Review Screen]
    E --> F[Scheme Recommendation & Eligibility Evaluation]
    F --> G{Eligible?}
    G -->|Insufficient Info| C
    G -->|Not Eligible| H[Explain Why + Alternative Guidance]
    G -->|Potentially Eligible| I[Document Preparation Screen]
    I --> J[Official Portal Guidance]
    J --> K[Browser Extension Form Assistance]
    K --> L[Final Review & Confirmation]
    L --> M{Confirmed?}
    M -->|No| L
    M -->|Yes| N[Application Record Created]
    N --> O[My Applications: Status Tracking]
    O --> P{Status Update?}
    P -->|Action Required| Q[Grievance Guidance / Next Action]
    P -->|Completed| R[Final Outcome]
    Q --> O
    R --> O
```

### Global Flow States

| State | Description | Entry Condition | Exit Condition |
|---|---|---|---|
| `welcome` | Language selection | Application load | Language selected |
| `conversation` | Guided Q&A | Language selected | Sufficient info collected |
| `information_review` | Citizen reviews extracted data | Conversation complete | Citizen confirms/edits |
| `service_recommendation` | Scheme matching & eligibility | Info confirmed | Scheme(s) identified |
| `document_preparation` | Document checklist & guidance | Scheme recommended | Citizen ready to apply |
| `application_assistance` | Portal guidance & extension | Documents prepared | Form filled |
| `final_review` | Complete summary review | Form filled | Explicit confirmation |
| `application_submitted` | Record created | Confirmed | Status tracking active |
| `status_tracking` | Ongoing monitoring | Application submitted | Final outcome reached |

---

## 3. User Authentication and Session Flow

**Note:** The approved scope does not include user authentication, accounts, or login. Sessions are anonymous and ephemeral, tied to browser session or kiosk session.

### 3.1 Session Creation (WF-001)

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-001 |
| **Workflow Name** | Anonymous Session Creation |
| **Purpose** | Create a conversation session without authentication |
| **Trigger** | Citizen arrives at welcome screen |
| **Actor** | Citizen (implicit) |
| **Preconditions** | None |
| **Required Input** | Selected language |
| **Step-by-step Execution** |
| 1 | Generate unique session_id (UUID) |
| 2 | Create session record in database with: session_id, language, created_at, conversation_status='welcome', extracted_information={}, message_history=[] |
| 3 | Return session_id to frontend |
| 4 | Frontend stores session_id in memory/localStorage |
| **Decision Points** | None |
| **Expected Output** | session_id, initial conversation state |
| **Postconditions** | Session exists in database; frontend has session_id |
| **Failure Conditions** | Database unavailable → show error, retry |
| **Recovery Behaviour** | Retry session creation; if persistent, show offline message |

### 3.2 Session Resumption (WF-002)

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-002 |
| **Workflow Name** | Session Resumption After Interruption |
| **Purpose** | Allow citizen to continue conversation after page refresh, browser close, or kiosk handoff |
| **Trigger** | Frontend loads with existing session_id in localStorage |
| **Actor** | Citizen (implicit) |
| **Preconditions** | session_id exists in localStorage; session exists in database |
| **Required Input** | session_id |
| **Step-by-step Execution** |
| 1 | Frontend sends GET /api/v1/chat/session/{session_id} |
| 2 | Backend retrieves session record |
| 3 | If session exists and not expired (30 min inactivity): return full session state |
| 4 | Frontend restores conversation UI to last state |
| 5 | If session expired: create new session (WF-001) |
| **Decision Points** | Session expired? → New session |
| **Expected Output** | Full session state (language, conversation_status, extracted_information, message_history) |
| **Postconditions** | Citizen sees conversation at exact point of interruption |
| **Failure Conditions** | Session not found → New session; Database error → Retry |
| **Recovery Behaviour** | Graceful fallback to new session with notification |

---

## 4. Individual Module Workflows

### 4.1 Module 1: AI Chatbot & Conversational Intelligence

#### WF-003: Language Selection

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-003 |
| **Workflow Name** | Language Selection |
| **Purpose** | Set citizen's preferred language for entire session |
| **Trigger** | Citizen clicks language option on welcome screen |
| **Actor** | Citizen |
| **Preconditions** | Session created (WF-001); welcome screen displayed |
| **Required Input** | language_code (mr/en) |
| **Step-by-step Execution** |
| 1 | Citizen selects Marathi (मराठी) or English |
| 2 | Frontend sends POST /api/v1/chat/session/{id}/language with {language: "mr"} |
| 3 | Backend updates session language; sets conversation_status='conversation' |
| 4 | Backend generates first question in selected language |
| 5 | Return {session_id, message, language, conversation_status, next_action: 'ask_question'} |
| 6 | Frontend displays question; conversation begins |
| **Decision Points** | Invalid language code → Default to English |
| **Expected Output** | First question in selected language |
| **Postconditions** | Session language locked; conversation active |
| **Failure Conditions** | API error → Retry; show error toast |
| **Recovery Behaviour** | Retry language update; if failed, allow re-selection |

#### WF-004: Guided Conversation - Question/Answer Cycle

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-004 |
| **Workflow Name** | Guided Conversation Cycle |
| **Purpose** | Collect structured citizen information through one-question-at-a-time flow |
| **Trigger** | Citizen submits answer (text or voice) |
| **Actor** | Citizen |
| **Preconditions** | Session in conversation_status='conversation'; question displayed |
| **Required Input** | {session_id, citizen_response, input_mode: 'text'|'voice'} |
| **Step-by-step Execution** |
| 1 | Frontend sends POST /api/v1/chat/message with citizen response |
| 2 | Backend receives message; appends to message_history |
| 3 | **If voice:** Send audio to BHASHINI ASR → get transcript → process as text |
| 4 | LLM/extraction engine analyzes response in context of conversation history |
| 5 | Extract structured entities (land_area, crop, district, income, etc.) |
| 6 | Merge extracted data into session.extracted_information |
| 7 | Determine next question based on: scheme requirements, missing fields, conversation context |
| 8 | **If sufficient info for eligibility:** Set conversation_status='information_review'; prepare review summary |
| 9 | **Else:** Generate next question in citizen's language |
| 10 | Return {session_id, message, language, intent, conversation_status, extracted_information, missing_information, next_action} |
| 11 | Frontend displays response; if next_action='ask_question', show new question |
| **Decision Points** |
| - Sufficient information collected? → Transition to information_review |
| - Extraction confidence low? → Ask clarification question |
| - Citizen says "change previous answer" → Trigger correction flow (WF-005) |
| - BHASHINI ASR fails? → Fallback to text input with error notice |
| **Expected Output** | Next question OR review summary |
| **Postconditions** | Session updated with new extracted information; conversation_status updated |
| **Failure Conditions** | LLM/extraction error → Apologize, re-ask question; API timeout → Retry |
| **Recovery Behaviour** | Preserve conversation history; allow re-answer; graceful degradation |

#### WF-005: Answer Correction

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-005 |
| **Workflow Name** | Previous Answer Correction |
| **Purpose** | Allow citizen to correct any previous answer and propagate changes |
| **Trigger** | Citizen clicks "Edit" on a previous Q&A pair in conversation history |
| **Actor** | Citizen |
| **Preconditions** | At least one Q&A pair exists; conversation_status in ['conversation', 'information_review'] |
| **Required Input** | {session_id, question_index, new_answer} |
| **Step-by-step Execution** |
| 1 | Frontend shows conversation history with edit icons |
| 2 | Citizen clicks edit on question N; enters new answer |
| 3 | Frontend sends POST /api/v1/chat/message with correction flag and question_index |
| 4 | Backend replaces answer at question_index in message_history |
| 5 | Re-run extraction on corrected answer |
| 6 | Re-evaluate all subsequent extracted_information (cascade update) |
| 7 | Re-determine next question based on updated profile |
| 8 | Return updated session state with new next question or review summary |
| 9 | Frontend updates conversation display from question N onward |
| **Decision Points** | Correction changes eligibility? → Re-evaluate scheme recommendation |
| **Expected Output** | Updated conversation state; new next question or review |
| **Postconditions** | Extracted information reflects correction; downstream questions adapted |
| **Failure Conditions** | Extraction error on correction → Keep old value, notify citizen |
| **Recovery Behaviour** | Show correction failed; allow re-try; preserve history |

#### WF-006: Information Review Transition

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-006 |
| **Workflow Name** | Transition to Information Review |
| **Purpose** | Present collected information for citizen verification before scheme matching |
| **Trigger** | Conversation engine determines sufficient information collected |
| **Actor** | System (automatic) |
| **Preconditions** | All required fields for at least one scheme domain populated |
| **Required Input** | Current session.extracted_information |
| **Step-by-step Execution** |
| 1 | Backend sets conversation_status='information_review' |
| 2 | Generate structured summary: all extracted fields with labels in citizen's language |
| 3 | Group by category: Personal, Land, Crop, Income, Insurance, Documents |
| 4 | Mark each field with source: "You said: [original quote]" |
| 5 | Return review summary with conversation_status='information_review' |
| 6 | Frontend displays review screen with edit option per field |
| **Decision Points** | Citizen edits field → Trigger WF-005; Citizen confirms → Trigger WF-007 |
| **Expected Output** | Review summary screen |
| **Postconditions** | Citizen can verify/correct all extracted data |
| **Failure Conditions** | None (display only) |
| **Recovery Behaviour** | N/A |

### 4.2 Module 2: Scheme Intelligence, Eligibility & Preparation

#### WF-007: Scheme Recommendation & Eligibility Evaluation

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-007 |
| **Workflow Name** | Scheme Matching and Eligibility Evaluation |
| **Purpose** | Identify relevant schemes and evaluate citizen eligibility against verified rules |
| **Trigger** | Citizen confirms information review (clicks "Looks Correct") |
| **Actor** | System (automatic) |
| **Preconditions** | conversation_status='information_review'; citizen confirmed data |
| **Required Input** | session.extracted_information (complete citizen profile) |
| **Step-by-step Execution** |
| 1 | Backend sets conversation_status='service_recommendation' |
| 2 | Retrieve all active schemes for citizen's jurisdiction (Maharashtra) |
| 3 | For each scheme: evaluate eligibility_rules against citizen profile |
| 4 | Rule engine processes each criterion: PASS / FAIL / UNKNOWN |
| 5 | Compute overall eligibility: |
|   | - POTENTIALLY_ELIGIBLE: All mandatory criteria PASS |
|   | - NOT_MEETING_CRITERION: At least one mandatory criterion FAIL |
|   | - INSUFFICIENT_INFORMATION: Mandatory criteria UNKNOWN |
| 6 | Rank schemes by: eligibility status, relevance score, citizen priority |
| 7 | For top scheme: generate explanation with matched criteria, missing criteria, source references |
| 8 | Return {schemes: [...], recommended_scheme, eligibility_result, explanation, conversation_status} |
| 9 | Frontend displays recommended scheme with "Why this applies" and eligibility breakdown |
| **Decision Points** |
| - No schemes match? → Show "No schemes found" with guidance |
| - Multiple potentially eligible? → Show top 3 with comparison |
| - INSUFFICIENT_INFORMATION? → Return to conversation (WF-004) for missing fields |
| **Expected Output** | Ranked scheme list with eligibility details and explanations |
| **Postconditions** | Recommended scheme identified; citizen understands why |
| **Failure Conditions** | Rule engine error → Log error, show generic message; No schemes in DB → Show empty state |
| **Recovery Behaviour** | Fallback to manual scheme browsing; retry evaluation |

#### WF-008: Document Preparation Guidance

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-008 |
| **Workflow Name** | Document Checklist and Preparation Guidance |
| **Purpose** | Show required documents, identify what citizen has vs. needs, provide obtaining guidance |
| **Trigger** | Citizen views recommended scheme (after WF-007) |
| **Actor** | System (automatic) |
| **Preconditions** | Scheme recommended; eligibility evaluated |
| **Required Input** | scheme_id, citizen profile (extracted_information) |
| **Step-by-step Execution** |
| 1 | Backend sets conversation_status='document_preparation' |
| 2 | Retrieve scheme.required_documents (from verified scheme record) |
| 3 | For each document: infer citizen likely_has based on profile (e.g., has Aadhaar if Indian citizen) |
| 4 | Mark each: ✅ likely_have, ❌ missing, ⚠️ needs_verification |
| 5 | For missing: generate preparation guidance (where to get, what's needed, timeline) |
| 6 | Return {documents: [...], preparation_guidance, conversation_status} |
| 7 | Frontend displays checklist with status icons and guidance links |
| **Decision Points** | Citizen marks document as "I have this" → Update local status; Citizen requests help → Show detailed guidance |
| **Expected Output** | Document checklist with status and guidance |
| **Postconditions** | Citizen knows exactly what documents to prepare |
| **Failure Conditions** | Document data missing from scheme record → Show "Data unavailable" |
| **Recovery Behaviour** | Allow manual document entry; note incomplete data |

### 4.3 Module 3: Application Assistance, Tracking & Grievance Management

#### WF-009: Official Portal Guidance

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-009 |
| **Workflow Name** | Official Portal Guidance |
| **Purpose** | Direct citizen to official application portal with instructions |
| **Trigger** | Citizen clicks "Proceed to Apply" after document preparation |
| **Actor** | Citizen |
| **Preconditions** | conversation_status='document_preparation'; scheme recommended |
| **Required Input** | scheme_id |
| **Step-by-step Execution** |
| 1 | Backend sets conversation_status='application_assistance' |
| 2 | Retrieve scheme.application_url, scheme.application_instructions |
| 3 | Generate step-by-step portal guidance in citizen's language |
| 4. | Provide browser extension installation link (if not installed) |
| 5 | Return {portal_url, instructions, extension_info, conversation_status} |
| 6 | Frontend displays portal guidance; "Open Portal" button opens URL in new tab |
| **Decision Points** | Extension installed? → Auto-detect and offer assistance |
| **Expected Output** | Portal URL, instructions, extension guidance |
| **Postconditions** | Citizen navigates to official portal with clear instructions |
| **Failure Conditions** | Portal URL invalid → Show error, contact info |
| **Recovery Behaviour** | Provide manual steps; scheme contact information |

#### WF-010: Browser Extension Form Assistance

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-010 |
| **Workflow Name** | Browser Extension Assisted Form Filling |
| **Purpose** | Help citizen fill official portal form using collected information |
| **Trigger** | Citizen on supported portal with extension active |
| **Actor** | Citizen (with extension) |
| **Preconditions** | Extension installed; citizen authenticated with session; on compatible portal |
| **Required Input** | Citizen profile (from session), portal DOM |
| **Step-by-step Execution** |
| 1 | Extension detects compatible form fields (pre-configured selectors) |
| 2 | Extension requests citizen data from backend via API (with session auth) |
| 3 | Backend returns citizen profile (filtered for portal fields) |
| 4 | Extension maps profile fields to form fields |
| 5 | For each mapped field: show preview tooltip with interpreted value |
| 6 | Citizen can: Accept (fill), Edit (modify), Skip (leave blank) |
| 7 | **Voice input:** Citizen clicks mic on field → BHASHINI ASR → fill field → show for confirmation |
| 8 | Extension tracks all filled fields; citizen reviews all before submission |
| 9 | **Critical:** Extension NEVER auto-submits; citizen must click portal's submit button |
| **Decision Points** | Field mapping confidence low? → Show as "suggested", require manual entry |
| **Expected Output** | Form fields filled with citizen-verified data |
| **Postconditions** | Form ready for citizen submission on official portal |
| **Failure Conditions** | Portal structure changed → Mapping fails, show manual entry |
| **Recovery Behaviour** | Fallback to manual copy-paste guidance; report mapping issue |

#### WF-011: Final Review and Confirmation

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-011 |
| **Workflow Name** | Final Review and Explicit Confirmation |
| **Purpose** | Ensure citizen reviews all information before official submission |
| **Trigger** | Citizen completes form (via extension or manually) and returns to assistant |
| **Actor** | Citizen |
| **Preconditions** | Form filled on portal; citizen back in assistant tab |
| **Required Input** | Citizen confirms readiness to submit |
| **Step-by-step Execution** |
| 1 | Backend sets conversation_status='final_review' |
| 2 | Compile complete summary: |
|   | - Personal information (name, contact, Aadhaar last 4) |
|   | - Land & crop details |
|   | - Income & insurance status |
|   | - Selected scheme & eligibility rationale |
|   | - Documents prepared |
|   | - Portal & reference info |
| 3 | Display each field with edit option |
| 4 | Require explicit checkbox: "I confirm this information is correct" |
| 5 | Require explicit button: "Confirm & Submit to Official Portal" |
| 6 | On confirm: Create application record (WF-012); redirect to portal for final submit |
| **Decision Points** | Citizen edits field → Update profile, re-show review; Citizen cancels → Return to portal guidance |
| **Expected Output** | Confirmed application record; citizen directed to portal submit |
| **Postconditions** | Application record created with status='submitted'; citizen on portal |
| **Failure Conditions** | Record creation fails → Show error, allow retry |
| **Recovery Behaviour** | Preserve review data; retry record creation |

#### WF-012: Application Record Creation

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-012 |
| **Workflow Name** | Create Application Journey Record |
| **Purpose** | Persist citizen's application journey for tracking and history |
| **Trigger** | Citizen confirms final review (WF-011) |
| **Actor** | System (automatic) |
| **Preconditions** | Final review confirmed; all journey data available |
| **Required Input** | Complete session data, scheme_id, portal_reference (if available) |
| **Step-by-step Execution** |
| 1 | Generate application_id (format: APP-YYYYMMDD-XXXX) |
| 2 | Create application record with: |
|   | - application_id, session_id, scheme_id |
|   | - citizen_profile (snapshot of extracted_information) |
|   | - documents_prepared (list with status) |
|   | - portal_url, portal_reference_number (if provided) |
|   - status: 'submitted' |
|   - status_history: [{status: 'submitted', timestamp, source: 'citizen_confirmed'}] |
|   - next_action: 'wait_for_verification' |
|   - created_at, updated_at |
| 3 | Link to session for history |
| 4 | Return {application_id, status, next_action} |
| 5 | Frontend shows success screen with application_id |
| **Decision Points** | Portal provides reference number → Store immediately; No reference → Mark as 'pending_portal_reference' |
| **Expected Output** | Application record created; citizen gets reference number |
| **Postconditions** | Application appears in "My Applications"; tracking active |
| **Failure Conditions** | Database error → Retry with exponential backoff; Duplicate → Handle gracefully |
| **Recovery Behaviour** | Queue for retry; notify citizen "Record being saved" |

#### WF-013: Application Status Tracking

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-013 |
| **Workflow Name** | Application Status Tracking and Next Actions |
| **Purpose** | Provide ongoing visibility into application status and required actions |
| **Trigger** | Citizen visits "My Applications" screen |
| **Actor** | Citizen |
| **Preconditions** | At least one application record exists for session |
| **Required Input** | session_id (or citizen identifier) |
| **Step-by-step Execution** |
| 1 | Frontend requests GET /api/v1/applications?session_id={id} |
| 2 | Backend returns all applications for session |
| 3 | For each application: |
|   | - Display: scheme, application_id, submission_date, current_status |
|   | - Status timeline with dates and sources |
|   - Next action required (if any) |
|   - Reminders (deadlines, document expiry) |
| 4 | Status sources: 'official_portal' (if integrated), 'citizen_reported', 'manual_update' |
| 5 | Citizen can: View details, Report status update, Request grievance guidance |
| **Decision Points** | Status = 'action_required' → Highlight next action; Status = 'rejected' → Auto-show grievance guidance (WF-014) |
| **Expected Output** | Application list with status, timeline, next actions |
| **Postconditions** | Citizen informed of current state and what to do next |
| **Failure Conditions** | No applications → Empty state with "Start new application" |
| **Recovery Behaviour** | N/A |

#### WF-014: Grievance Guidance

| Attribute | Detail |
|---|---|
| **Workflow ID** | WF-014 |
| **Workflow Name** | Grievance Guidance for Delays, Rejections, Corrections |
| **Purpose** | Help citizen understand problems and navigate resolution |
| **Trigger** | Application status indicates problem (rejected, delayed, action_required) OR citizen requests help |
| **Actor** | Citizen |
| **Preconditions** | Application record exists; status indicates issue |
| **Required Input** | application_id, issue_type |
| **Step-by-step Execution** |
| 1 | Backend retrieves application and scheme grievance_guidance |
| 2 | Match issue_type to guidance categories: |
|   | - REJECTED: Explain common reasons, correction steps, appeal process |
|   | - DELAYED: Expected timeline, follow-up contacts, escalation path |
|   | - DOCUMENT_ISSUE: Which document, how to correct, where to submit |
|   | - ELIGIBILITY_DISPUTE: Criteria not met, evidence needed, review request |
| 3 | Provide official contacts: department, officer, portal, helpline |
| 4 | Link to official grievance portal (if available) |
| 5 | Return {guidance, contacts, escalation_path, official_portal_url} |
| 6 | Frontend displays guidance with actionable steps |
| **Decision Points** | Citizen wants to file grievance → Provide portal link (NO auto-filing) |
| **Expected Output** | Clear, actionable grievance guidance |
| **Postconditions** | Citizen knows what happened, why, and what to do |
| **Failure Conditions** | Guidance not available for scheme → Show generic guidance + contact scheme authority |
| **Recovery Behaviour** | Fallback to generic government grievance portal |

---

## 5. Business Rules

Each rule has a unique ID (BR-XXX), description, applicable module, triggering condition, expected system behaviour, exceptions, and related requirements.

### 5.1 Conversation Rules

| Rule ID | Description | Module | Trigger | Expected Behaviour | Exceptions | Related Requirements |
|---|---|---|---|---|---|---|
| BR-001 | One question at a time | Module 1 | Any question displayed | Only ONE question visible; no multi-field forms | Information review screen shows all | FR-003 |
| BR-002 | Language persistence | Module 1 | Session created | Language locked for session; cannot change mid-conversation | New session for new language | FR-001 |
| BR-003 | Answer correction allowed | Module 1 | Citizen clicks edit | Any previous answer editable; downstream re-evaluated | Cannot edit after final confirmation | FR-008 |
| BR-004 | Voice optional | Module 1 | Voice input attempted | Text always works; voice is enhancement | BHASHINI unavailable → text only | FR-006, FR-007 |
| BR-005 | No AI-invented rules | Module 1 | Information extraction | AI only extracts; never creates eligibility rules | N/A | FR-004 |
| BR-006 | Session timeout | Module 1 | 30 min inactivity | Session expires; new session on return | Kiosk mode: longer timeout configurable | WF-002 |

### 5.2 Eligibility & Scheme Rules

| Rule ID | Description | Module | Trigger | Expected Behaviour | Exceptions | Related Requirements |
|---|---|---|---|---|---|---|
| BR-007 | Verified rules only | Module 2 | Eligibility evaluation | Only rules from verified scheme records used | N/A | FR-010 |
| BR-008 | Guidance not approval | Module 2 | Eligibility result displayed | Always show "Potentially eligible" NOT "Approved" | N/A | FR-009 |
| BR-009 | Source citation required | Module 2 | Any scheme info shown | Every rule/document cites source_url and last_verified_at | N/A | FR-013 |
| BR-010 | Expired schemes hidden | Module 2 | Scheme retrieval | Schemes past effective_until excluded | Admin override for reference | FR-013 |
| BR-011 | Missing info = ask | Module 2 | Evaluation returns UNKNOWN | Return to conversation for specific missing fields | If citizen cannot provide → mark insufficient | FR-011 |
| BR-012 | Document status inference | Module 2 | Document checklist shown | Infer likely_have from profile (e.g., Aadhaar for Indian citizens) | Citizen can override | FR-012 |

### 5.3 Application & Portal Rules

| Rule ID | Description | Module | Trigger | Expected Behaviour | Exceptions | Related Requirements |
|---|---|---|---|---|---|---|
| BR-013 | No auto-submit | Module 3 | Extension fills form | Extension NEVER submits form; citizen clicks portal button | N/A | FR-015 |
| BR-014 | Explicit confirmation | Module 3 | Final review | Checkbox + button required; no default selection | N/A | FR-016 |
| BR-015 | Portal is authority | Module 3 | Any portal interaction | Clear messaging: "Official portal makes final decision" | N/A | FR-014 |
| BR-016 | Reference number tracking | Module 3 | Application submitted | Record portal reference if provided; else mark pending | N/A | FR-017 |
| BR-017 | Status source transparency | Module 3 | Status displayed | Show source: official_portal / citizen_reported / manual_update | N/A | FR-018 |
| BR-018 | No auto-grievance filing | Module 3 | Grievance guidance | Provide contacts/links only; never file automatically | N/A | FR-019 |

### 5.4 Data & Privacy Rules

| Rule ID | Description | Module | Trigger | Expected Behaviour | Exceptions | Related Requirements |
|---|---|---|---|---|---|---|
| BR-019 | Minimal data collection | All | Any data request | Only collect fields needed for current journey step | N/A | NFR-017 |
| BR-020 | Consent before collection | Module 1 | First question | Show consent notice before collecting personal info | N/A | NFR-018 |
| BR-021 | No sensitive identifiers | All | Schema design | No Aadhaar full number, biometrics, bank details in database | Last 4 of Aadhaar for display only | NFR-020 |
| BR-022 | Session data isolation | All | Multi-session | Sessions cannot access each other's data | N/A | NFR-012 |

---

## 6. State Transitions

### 6.1 Conversation Status Transitions

| Current State | Trigger | Condition | Next State | Invalid Transitions |
|---|---|---|---|---|
| `welcome` | Language selected | Valid language | `conversation` | Direct to any other |
| `conversation` | Answer submitted | Sufficient info | `information_review` | To `application_assistance` |
| `conversation` | Answer submitted | Insufficient info | `conversation` (next question) | — |
| `conversation` | Correction made | Any | `conversation` (re-evaluated) | — |
| `information_review` | Citizen confirms | Data verified | `service_recommendation` | — |
| `information_review` | Citizen edits | Correction made | `conversation` (at edit point) | — |
| `service_recommendation` | Scheme evaluated | Potentially eligible | `document_preparation` | — |
| `service_recommendation` | Scheme evaluated | Not eligible | `service_recommendation` (show alternatives) | — |
| `service_recommendation` | Scheme evaluated | Insufficient info | `conversation` (ask missing) | — |
| `document_preparation` | Citizen ready | Documents reviewed | `application_assistance` | — |
| `application_assistance` | Form filled | Citizen returns | `final_review` | — |
| `final_review` | Citizen confirms | Explicit confirmation | `application_submitted` | — |
| `final_review` | Citizen edits | Correction made | `application_assistance` / `document_preparation` | — |
| `application_submitted` | Record created | Success | `status_tracking` | — |
| `status_tracking` | Status update | Any | `status_tracking` (updated) | — |
| `status_tracking` | Final outcome | Approved/Rejected | `status_tracking` (terminal) | — |

### 6.2 Application Status Transitions

| Current State | Trigger | Condition | Next State | Invalid Transitions |
|---|---|---|---|---|
| `submitted` | Portal confirms | Reference received | `under_verification` | Direct to `approved` |
| `submitted` | Manual update | Citizen reports | `under_verification` | — |
| `under_verification` | Verification complete | Approved | `approved` | — |
| `under_verification` | Verification complete | Rejected | `rejected` | — |
| `under_verification` | More info needed | Portal requests | `action_required` | — |
| `action_required` | Citizen provides | Info submitted | `under_verification` | — |
| `action_required` | Deadline missed | No response | `rejected` | — |
| `rejected` | Citizen appeals | Grievance filed | `under_verification` (re-review) | — |
| `approved` | Benefit disbursed | Complete | `completed` | — |

### 6.3 Recovery Behaviour for Invalid Transitions

| Invalid Transition | Recovery Action |
|---|---|
| Skip states (e.g., welcome → application_assistance) | Redirect to correct state based on session data |
| Backward transition not allowed (e.g., approved → under_verification) | Show current state; allow only valid actions |
| Session expired mid-flow | Create new session; offer to restore from application record |
| Database state corrupted | Log error; reset to last known valid state; notify admin |

---

## 7. Exception Workflows

### 7.1 Missing Information (EX-001)

| Scenario | Citizen cannot provide required information (e.g., doesn't know land area) |
|---|---|
| **Trigger** | Citizen responds "I don't know" or skips question |
| **System Behaviour** |
| 1 | Mark field as `unknown` in extracted_information |
| 2 | If field is mandatory for eligibility: note as `insufficient_information` |
| 3 | Continue with other questions; don't block flow |
| 4 | At eligibility evaluation: return `INSUFFICIENT_INFORMATION` for affected schemes |
| 5 | Show schemes that don't require the missing field |
| 6 | Provide guidance: "To check [Scheme X], you'll need [missing info]. You can get this from [source]." |
| **Recovery** | Citizen can return later with information; session preserves progress |

### 7.2 Invalid Information (EX-002)

| Scenario | Citizen provides clearly invalid data (e.g., negative land area, future date) |
|---|---|
| **Trigger** | Extraction validation fails |
| **System Behaviour** |
| 1 | Detect invalid value during extraction |
| 2 | Respond: "That doesn't seem right. [Field] should be [expected format]. Could you please check?" |
| 3 | Re-ask same question with guidance |
| 4 | Allow up to 3 retries; then mark as `unknown` and continue (EX-001) |
| **Recovery** | Correction flow (WF-005) available anytime |

### 7.3 Network Interruption (EX-003)

| Scenario | Frontend loses connectivity during conversation |
|---|---|
| **Trigger** | API request fails with network error |
| **System Behaviour** |
| 1 | Frontend queues outgoing messages in localStorage |
| 2 | Show "Offline mode - your answers are saved locally" banner |
| 3 | Allow continued interaction with cached scheme data (read-only) |
| 4 | On reconnect: flush queue; sync session state |
| 5 | If conflict: show diff; let citizen choose |
| **Recovery** | Automatic sync; manual resolution if conflict |

### 7.4 External Service Failure (EX-004)

| Scenario | BHASHINI ASR/TTS, LLM, or portal unavailable |
|---|---|
| **Trigger** | External API returns error or times out |
| **System Behaviour** |
| **BHASHINI ASR fails:** | Fallback to text input; show "Voice unavailable, please type" |
| **BHASHINI TTS fails:** | Silent fallback; text still displayed |
| **LLM/extraction fails:** | Use rule-based keyword extraction fallback; log for review |
| **Portal unreachable:** | Show cached portal instructions; "Try again later" |
| **Recovery** | Automatic retry with exponential backoff; circuit breaker after 3 failures |

### 7.5 Incomplete Applications (EX-005)

| Scenario | Citizen abandons flow mid-conversation |
|---|---|
| **Trigger** | Session expires (30 min inactivity) or browser closed |
| **System Behaviour** |
| 1 | Session marked `expired` in database |
| 2 | Application record NOT created (only on explicit confirmation) |
| 3 | On return: WF-002 offers resume if session_id valid |
| 4 | If expired: new session; citizen starts over |
| 5. | **Kiosk mode:** Auto-reset after 5 min inactivity; wipe local data |
| **Recovery** | Citizen can start new application; previous partial data not lost (in expired session) |

### 7.6 User Abandonment (EX-006)

| Scenario | Citizen explicitly cancels or walks away from kiosk |
|---|---|
| **Trigger** | Citizen clicks "Cancel Application" or kiosk timeout |
| **System Behaviour** |
| 1 | If before final confirmation: mark session `abandoned`; no application record |
| 2 | If after submission: application record remains `submitted` |
| 3 | Kiosk: auto-logout, clear localStorage, return to welcome screen |
| 4 | **Privacy:** No personal data retained on kiosk after session ends |
| **Recovery** | New citizen starts fresh session |

### 7.7 Duplicate Requests (EX-007)

| Scenario | Citizen accidentally submits same application twice |
|---|---|
| **Trigger** | Double-click confirm; network retry creates duplicate |
| **System Behaviour** |
| 1 | Backend checks for recent application with same session_id + scheme_id |
| 2. | If duplicate detected (within 5 min): return existing application_id |
| 3 | Frontend shows "Application already submitted" with reference |
| 4 | No duplicate record created |
| **Recovery** | Idempotency key on confirmation request |

### 7.8 Session Expiration (EX-008)

| Scenario | Session reaches 30-minute inactivity timeout |
|---|---|
| **Trigger** | Backend session cleanup job or frontend detects expiry |
| **System Behaviour** |
| 1 | Backend marks session `expired` |
| 2 | Frontend: on next API call, receives 410 Gone |
| 3 | Frontend creates new session (WF-001) |
| 4 | If application exists: show "Continue tracking existing application" option |
| **Recovery** | Seamless new session; application history preserved |

---

## 8. Inter-Module Workflows

### 8.1 Module 1 → Module 2: Information Handoff

```mermaid
sequenceDiagram
    participant M1 as Module 1 (Chatbot)
    participant M2 as Module 2 (Scheme Intelligence)
    participant DB as Database
    
    M1->>DB: Store extracted_information in session
    M1->>M2: Trigger eligibility evaluation (internal API)
    M2->>DB: Read session.extracted_information
    M2->>DB: Read scheme rules
    M2->>M2: Run rule engine
    M2->>DB: Write eligibility_result to session
    M2->>M1: Return scheme recommendations
    M1->>Citizen: Display results
```

**Data Contract:**
- Module 1 provides: `{land_area, land_unit, crop, district, annual_income, crop_damage, existing_insurance, ...}`
- Module 2 returns: `{schemes: [{scheme_id, name, eligibility_status, matched_criteria, missing_criteria, explanation}], recommended_scheme_id}`

### 8.2 Module 2 → Module 3: Scheme-to-Application Handoff

```mermaid
sequenceDiagram
    participant M2 as Module 2 (Scheme Intelligence)
    participant M3 as Module 3 (Application Assistance)
    participant DB as Database
    
    M2->>DB: Write recommended_scheme_id, documents_prepared to session
    Citizen->>M3: Clicks "Proceed to Apply"
    M3->>DB: Read session for scheme_id, citizen_profile
    M3->>M3: Generate portal guidance
    M3->>Citizen: Show portal URL, instructions, extension info
```

**Data Contract:**
- Module 2 provides: `scheme_id, application_url, required_documents, eligibility_explanation`
- Module 3 uses: All citizen profile + scheme data for form mapping

### 8.3 Module 3 → Module 1: Application Record Linking

```mermaid
sequenceDiagram
    participant M3 as Module 3 (Application Assistance)
    participant M1 as Module 1 (Chatbot)
    participant DB as Database
    
    M3->>DB: Create application record linked to session_id
    M3->>DB: Update session with application_id
    M1->>Citizen: Show "My Applications" with new record
```

**Data Contract:**
- Module 3 creates: `application_id, session_id, scheme_id, citizen_profile_snapshot, status, status_history`
- Module 1 reads: All applications for session_id

### 8.4 Shared Session State

All modules read/write to the same session record in the database:

| Field | Owner | Readers | Writers |
|---|---|---|---|
| `session_id` | System | All | System (create) |
| `language` | Module 1 | All | Module 1 (WF-003) |
| `conversation_status` | Module 1 | All | Module 1, Module 2, Module 3 |
| `extracted_information` | Module 1 | Module 2, Module 3 | Module 1 (WF-004, WF-005) |
| `message_history` | Module 1 | Module 1 | Module 1 |
| `recommended_scheme_id` | Module 2 | Module 3 | Module 2 (WF-007) |
| `eligibility_result` | Module 2 | Module 3 | Module 2 (WF-007) |
| `documents_prepared` | Module 2 | Module 3 | Module 2 (WF-008) |
| `application_id` | Module 3 | Module 1 | Module 3 (WF-012) |
| `portal_reference` | Module 3 | Module 1 | Module 3 (manual update) |

---

## 9. Workflow Diagrams

### 9.1 Complete Citizen Journey Sequence Diagram

```mermaid
sequenceDiagram
    actor Citizen
    participant FE as Frontend
    participant BE as Backend API
    participant M1 as Module 1
    participant M2 as Module 2
    participant M3 as Module 3
    participant BH as BHASHINI
    participant Portal as Official Portal
    
    Citizen->>FE: Opens application
    FE->>BE: POST /api/v1/chat/session
    BE->>FE: session_id
    FE->>Citizen: Welcome screen (language selection)
    Citizen->>FE: Selects Marathi
    FE->>BE: POST /session/{id}/language {mr}
    BE->>M1: Set language, generate Q1
    M1->>FE: "किती जमीन आहे?"
    FE->>Citizen: Displays question
    Citizen->>FE: Speaks "दोन एकर"
    FE->>BH: ASR audio
    BH->>FE: Transcript "दोन एकर"
    FE->>BE: POST /chat/message {response}
    BE->>M1: Extract {land_area: 2, land_unit: acres}
    M1->>BE: Next question
    BE->>FE: "कोणते पीक घेतले?"
    ... (continues for all questions) ...
    M1->>BE: Sufficient info → information_review
    BE->>FE: Review summary
    Citizen->>FE: Confirms "Looks correct"
    FE->>BE: Trigger eligibility
    BE->>M2: Evaluate against scheme rules
    M2->>BE: Eligibility result + recommended scheme
    BE->>FE: Scheme + explanation + documents
    Citizen->>FE: Reviews documents, clicks "Apply"
    FE->>BE: Get portal guidance
    BE->>M3: Generate portal instructions
    M3->>FE: Portal URL + extension info
    Citizen->>Portal: Opens portal (new tab)
    Citizen->>Extension: Fills form with assistance
    Citizen->>FE: Returns, clicks "Final Review"
    FE->>BE: Final review data
    BE->>FE: Complete summary
    Citizen->>FE: Confirms & submits
    FE->>BE: Create application record
    BE->>M3: Store application
    M3->>FE: application_id
    FE->>Citizen: Success + reference number
    Citizen->>FE: Later visits "My Applications"
    FE->>BE: GET /applications
    BE->>FE: Application list with status
```

### 9.2 Error/Exception Flow Diagram

```mermaid
flowchart TD
    A[API Request] --> B{Success?}
    B -->|Yes| C[Process Response]
    B -->|No| D{Error Type}
    D -->|Network| E[Queue Locally\nShow Offline Banner]
    D -->|BHASHINI| F[Fallback to Text\nLog Error]
    D -->|LLM/Extraction| G[Rule-based Fallback\nLog for Review]
    D -->|Database| H[Retry with Backoff\nCircuit Breaker]
    D -->|Validation| I[Show Field Error\nAllow Correction]
    D -->|Session Expired| J[Create New Session\nOffer Resume]
    E --> K[On Reconnect: Sync Queue]
    F --> L[Continue Text Mode]
    G --> M[Continue with Reduced Accuracy]
    H --> N[Alert Admin if Persistent]
    I --> O[Re-ask Question]
    J --> P[Preserve Application Records]
```

---

## 10. Workflow-to-Requirement Traceability

| Workflow ID | Workflow Name | Functional Requirements | Business Rules | Non-Functional Requirements |
|---|---|---|---|---|
| WF-001 | Session Creation | FR-001 | BR-002, BR-019, BR-020 | NFR-008, NFR-015 |
| WF-002 | Session Resumption | FR-005 | BR-006, BR-022 | NFR-008, NFR-009 |
| WF-003 | Language Selection | FR-001 | BR-002 | NFR-028 |
| WF-004 | Conversation Cycle | FR-002, FR-003, FR-004, FR-006, FR-007 | BR-001, BR-003, BR-004, BR-005 | NFR-001, NFR-002, NFR-027, NFR-028 |
| WF-005 | Answer Correction | FR-008 | BR-003 | NFR-029 |
| WF-006 | Information Review | FR-004, FR-005 | BR-003 | NFR-029 |
| WF-007 | Scheme Recommendation | FR-009, FR-010, FR-011, FR-013 | BR-007, BR-008, BR-009, BR-010, BR-011 | NFR-003, NFR-014 |
| WF-008 | Document Preparation | FR-012 | BR-012 | NFR-017 |
| WF-009 | Portal Guidance | FR-014 | BR-015 | NFR-017 |
| WF-010 | Extension Assistance | FR-015 | BR-013, BR-015 | NFR-013, NFR-029 |
| WF-011 | Final Review | FR-016 | BR-014, BR-015 | NFR-030 |
| WF-012 | Application Record | FR-017 | BR-016, BR-019, BR-021 | NFR-010, NFR-014 |
| WF-013 | Status Tracking | FR-018 | BR-017 | NFR-017 |
| WF-014 | Grievance Guidance | FR-019 | BR-018 | NFR-017 |

---

## 11. Implementation Notes for Developers

### 11.1 Session Management
- Use SQLite for MVP; sessions table with JSON columns for flexible state
- Implement session cleanup job (cron) for expired sessions
- Frontend: store session_id in localStorage; include in all API requests

### 11.2 Conversation Engine
- Module 1 owns conversation state machine
- Extraction: Use LLM with structured output (Pydantic models) + rule-based fallback
- Maintain message_history as array of `{role, content, timestamp, extracted_data}`

### 11.3 Rule Engine (Module 2)
- Rules stored as structured JSON in scheme records
- Engine evaluates each criterion independently
- Support operators: equals, greater_than, less_than, in_list, not_in_list, date_range
- Return per-criterion result for transparency

### 11.4 Browser Extension
- Manifest V3; content script for form detection
- Pre-configured field selectors per supported portal
- Communicate with backend via authenticated API calls
- Never inject submit events

### 11.5 Error Handling
- All API responses follow standard format: `{success, data, error}`
- Frontend: global error boundary with user-friendly messages
- Logging: structured logs with session_id, workflow_id, error_code

---

*End of WORKFLOW_AND_BUSINESS_RULES.md*