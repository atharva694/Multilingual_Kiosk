# APPLICATION JOURNEY MODULE CONTRACT (Module 3)

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Module ID:** M3
> - **Module Name:** Application Assistance, Tracking & Grievance Management
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Output Path:** `docs/07-modules/APPLICATION_JOURNEY_MODULE_CONTRACT.md`
> - **Dependencies:** All previous contract documents

---

## 1. Module Identity

| Attribute | Value |
|---|---|
| **Module ID** | M3 |
| **Module Name** | Application Assistance, Tracking & Grievance Management |
| **Purpose** | Help citizens proceed through compatible official application workflows and continue receiving guidance after application |
| **Responsible Developer Role** | Developer 2 (Backend) + Developer 1 (Frontend) — Joint ownership |
| **Technologies** | Python, FastAPI, SQLAlchemy, JavaScript, React, Chrome Extension Manifest V3 |

---

## 2. Module Purpose

This module handles the final stages of the citizen journey: guiding citizens to official portals, assisting with form filling via browser extension, managing explicit confirmation, creating application records, and providing ongoing status tracking and grievance guidance. It ensures citizens remain in control of their application submission and have visibility into the process afterward.

**Core Responsibility:** Bridge the gap between scheme eligibility (Module 2) and official government application submission, while maintaining a persistent application journey record for tracking and follow-up.

---

## 3. Module Responsibilities

### 3.1 Confirmed Responsibilities

| # | Responsibility | Description | Related FR | Related WF |
|---|---|---|---|---|
| R1 | Portal Guidance | Provide official portal URL, step-by-step instructions | FR-014 | WF-009 |
| R2 | Browser Extension | Identify compatible fields, map citizen data, fill with review | FR-015 | WF-010 |
| R3 | Voice-Assisted Entry | Support voice input for form fields via extension | FR-015 | WF-010 |
| R4 | Final Review | Present complete summary with edit capability | FR-016 | WF-011 |
| R5 | Explicit Confirmation | Require checkbox + button confirmation before submission | FR-016 | WF-011 |
| R6 | Application Record | Create persistent record with reference number | FR-017 | WF-012 |
| R7 | Status Tracking | Display status timeline, next actions, reminders | FR-018 | WF-013 |
| R8 | Grievance Guidance | Explain delays/rejections, provide escalation contacts | FR-019 | WF-014 |

### 3.2 Explicit Non-Responsibilities

| # | Non-Responsibility | Reason |
|---|---|---|
| NR1 | Conversation with citizens | Owned by Module 1 |
| NR2 | Information extraction | Owned by Module 1 |
| NR3 | Eligibility evaluation | Owned by Module 2 |
| NR4 | Document requirements | Owned by Module 2 |
| NR5 | Session management | Owned by Module 1 |
| NR6 | Voice input/output (main app) | Owned by Module 1 |
| NR7 | Automatic form submission | Extension NEVER auto-submits |
| NR8 | Official approval decisions | Government remains authority |

---

## 4. Module Scope

### 4.1 In Scope (MVP)

- Official portal guidance with instructions
- Browser extension for demo form (controlled test form)
- Field mapping: citizen profile → form fields
- Voice input for form fields (extension)
- Final review with explicit confirmation
- Application record creation with reference number
- "My Applications" list with status badges
- Application detail with timeline
- Grievance guidance for rejected/delayed/action_required
- Status source transparency (citizen_reported/manual_update/official_portal)

### 4.2 Out of Scope (MVP)

- Live government portal API integration
- Universal form filling (demo form only)
- Automatic status sync from portals
- Multi-portal support
- Document upload/OCR
- Automated grievance filing
- Multi-user/application sharing

---

## 5. User Stories

| ID | User Story | Acceptance Criteria |
|---|---|---|
| US-017 | As a citizen, I want to be guided to the official portal so that I know where to apply | Portal URL + step-by-step instructions shown |
| US-018 | As a citizen, I want the extension to fill form fields so that I don't have to type everything | Extension detects fields, shows values, allows edit/confirm |
| US-019 | As a citizen, I want to speak form values so that I don't have to type on mobile/kiosk | Mic button on field → BHASHINI ASR → value shown → confirm |
| US-020 | As a citizen, I want to review everything before submitting so that I catch mistakes | Final review shows all data; edit buttons work; checkbox required |
| US-021 | As a citizen, I want a reference number so that I can track my application | APP-YYYYMMDD-XXXX generated on confirmation |
| US-022 | As a citizen, I want to see my application status so that I know what's happening | My Applications shows status, timeline, next action |
| US-023 | As a citizen, I want to know what to do if my application is rejected so that I can fix it | Grievance guidance shows steps, contacts, escalation path |

---

## 6. Functional Requirements

| FR ID | Title | Description | Priority |
|---|---|---|---|
| FR-014 | Official Portal Guidance | Provide portal URL, instructions, extension install prompt | P0 |
| FR-015 | Browser Extension Form Assistance | Map citizen data to fields, fill with review, voice support | P0 |
| FR-016 | Final Review and Confirmation | Complete summary, editable fields, explicit confirmation | P0 |
| FR-017 | Application Record Creation | Persistent record with reference, snapshot, status | P0 |
| FR-018 | Application Status Tracking | List, timeline, next actions, reminders, source transparency | P0 |
| FR-019 | Grievance Guidance | Explain issues, provide contacts, escalation paths | P0 |

---

## 7. Related Business Rules

| BR ID | Rule | Enforcement |
|---|---|---|
| BR-013 | No auto-submit | Extension never submits; citizen clicks portal button |
| BR-014 | Explicit confirmation | Checkbox + button required; no default selection |
| BR-015 | Portal is authority | Clear messaging: "Official portal makes final decision" |
| BR-016 | Reference number tracking | Store portal reference if provided; else mark pending |
| BR-017 | Status source transparency | Show source: official_portal/citizen_reported/manual_update |
| BR-018 | No auto-grievance filing | Provide contacts/links only; never file automatically |

---

## 8. Complete Workflow

### 8.1 Official Portal Guidance (WF-009)
```
1. Citizen clicks "Proceed to Apply" on DocumentPreparationPage
2. Frontend → GET /apply/{schemeId} (or uses session data)
3. PortalService.get_portal_guidance(scheme_id) → {portal_url, instructions, extension_info}
3. Frontend displays ApplicationAssistancePage with:
   - PortalCard: official URL, description
   - InstructionList: numbered steps
   - ExtensionPrompt: install link if not detected
   - "Open Portal" button (target=_blank)
4. Citizen clicks Open Portal → new tab with official portal
5. Extension detects compatible portal → offers assistance
```

### 8.2 Browser Extension Form Assistance (WF-010)
```
1. Extension content script loads on compatible portal
2. Extension detects form fields via pre-configured selectors
3. Extension → GET /api/v1/chat/session/{id} (with X-Session-ID) → citizen_profile
4. Extension maps profile fields to form fields:
   - aadhaar_last4 → Aadhaar field
   - land_area + land_unit → Land area field
   - crop → Crop dropdown
   - district → District dropdown
   - annual_income → Income field
5. For each mapped field: show tooltip with interpreted value
6. Citizen actions per field: Accept (fill), Edit (modify), Skip
7. Voice input: Mic button → BHASHINI ASR → fill → show for confirmation
8. Extension tracks filled fields; "Review All" banner at bottom
9. CRITICAL: Extension NEVER auto-submits; citizen clicks portal's submit
```

### 8.3 Final Review and Confirmation (WF-011)
```
1. Citizen returns to assistant tab after form filling
2. Frontend → GET /final-review (or uses session data)
3. FinalReviewPage displays ReviewSummary with sections:
   - Personal Information
   - Land & Crop Details
   - Income & Insurance
   - Selected Scheme & Eligibility
   - Documents Prepared
   - Portal & Reference
4. Each field has Edit button → inline edit → save
5. Confirmation checkbox: "I confirm this information is correct" (required)
6. Submit button: "Confirm & Submit to Official Portal" (destructive style)
7. On click: POST /applications {confirmation: true}
8. Backend creates application record → returns application_id
9. Frontend shows success with reference number
10. Citizen directed back to portal for final submission
```

### 8.4 Application Record Creation (WF-012)
```
1. POST /applications {session_id, scheme_id, confirmation: true}
2. Backend generates application_id: APP-YYYYMMDD-XXXX
3. Creates application record with:
   - citizen_profile_snapshot (frozen extracted_information)
   - documents_prepared (from session)
   - portal_url, portal_reference_number (null initially)
   - status: 'submitted'
   - status_history: [{status: 'submitted', source: 'citizen_confirmed'}]
   - next_action: 'wait_for_verification'
4. Writes application_id to session
5. Returns {application_id, status, next_action}
6. Frontend shows success screen with reference number
```

### 8.5 Application Status Tracking (WF-013)
```
1. Citizen visits /my-applications
2. Frontend → GET /applications?session_id={id}
3. Backend returns all applications for session
4. Frontend displays ApplicationList with ApplicationCard:
   - Scheme name, application_id, submission date
   - StatusBadge (color + text)
   - Next action
5. Click card → /application/{appId}
6. ApplicationDetailPage shows:
   - ApplicationHeader: scheme, reference, date
   - StatusTimeline: vertical timeline with events
   - NextActionBanner (if action_required)
   - GrievanceCard (if rejected/delayed)
   - ReminderList
   - "Report Status Update" button
```

### 8.6 Grievance Guidance (WF-014)
```
1. Trigger: Application status = rejected/delayed/action_required OR citizen clicks help
2. Frontend → GET /grievances/guidance?issue_type={type}&application_id={id}
3. GrievanceService.get_guidance(issue_type, scheme_id) → guidance
4. Returns {guidance, steps[], contacts[], escalation_path, official_portal_url}
5. Frontend displays GrievanceCard with:
   - Plain language explanation
   - Numbered action steps
   - Contact cards (name, office, phone, email)
   - Escalation path
   - Link to official grievance portal
6. Citizen can click "Report Status Update" to add event
```

---

## 9. Frontend Specification

### 9.1 Screen and Route Inventory

| Screen | Route | Component | Purpose |
|---|---|---|---|
| Application Assistance | `/apply/:schemeId` | `ApplicationAssistancePage` | Portal guidance, extension help |
| Final Review | `/final-review` | `FinalReviewPage` | Complete summary, confirmation |
| My Applications | `/my-applications` | `MyApplicationsPage` | List applications with status |
| Application Detail | `/application/:appId` | `ApplicationDetailPage` | Timeline, grievance, next actions |

### 9.2 Component Inventory

| Component | Path | Responsibility | Props |
|---|---|---|---|
| `ApplicationAssistancePage` | `pages/ApplicationAssistancePage.jsx` | Portal guidance, extension prompt | `schemeId` |
| `PortalCard` | `components/application/PortalCard.jsx` | Official portal URL, description | `portal` object |
| `InstructionList` | `components/application/InstructionList.jsx` | Numbered application steps | `steps[]` |
| `ExtensionPrompt` | `components/application/ExtensionPrompt.jsx` | Install extension CTA | `installed`, `onInstall` |
| `FinalReviewPage` | `pages/FinalReviewPage.jsx` | Complete review with confirmation | — |
| `ReviewSummary` | `components/application/ReviewSummary.jsx` | All sections container | `data` |
| `ReviewSection` | `components/application/ReviewSection.jsx` | Grouped editable fields | `title`, `fields` |
| `EditableField` | `components/application/EditableField.jsx` | Label, value, edit button | `label`, `value`, `onEdit` |
| `ConfirmationDialog` | `components/application/ConfirmationDialog.jsx` | Checkbox + destructive button | `onConfirm`, `disabled` |
| `MyApplicationsPage` | `pages/MyApplicationsPage.jsx` | Application list with empty state | — |
| `ApplicationList` | `components/application/ApplicationList.jsx` | Container for cards | `applications[]` |
| `ApplicationCard` | `components/application/ApplicationCard.jsx` | Scheme, ref, date, status, next action | `application` |
| `StatusBadge` | `components/application/StatusBadge.jsx` | Status with icon + text | `status`, `source` |
| `ApplicationDetailPage` | `pages/ApplicationDetailPage.jsx` | Full detail with timeline | `appId` |
| `ApplicationHeader` | `components/application/ApplicationHeader.jsx` | Scheme, reference, date | `application` |
| `StatusTimeline` | `components/application/StatusTimeline.jsx` | Vertical timeline | `events[]` |
| `TimelineEvent` | `components/application/TimelineEvent.jsx` | Single event: status, date, source | `event` |
| `NextActionBanner` | `components/application/NextActionBanner.jsx` | Highlighted next action | `action`, `due_date` |
| `GrievanceCard` | `components/application/GrievanceCard.jsx` | Guidance, steps, contacts | `guidance` |
| `ReminderList` | `components/application/ReminderList.jsx` | Deadlines, expiries | `reminders[]` |

### 9.3 State Management

**Hooks:**
- `useApplications()` — Fetch list, manage selected application
- `useApplicationDetail(appId)` — Fetch detail, timeline, grievance
- `usePortalGuidance(schemeId)` — Fetch portal info
- `useExtension()` — Extension connection status, field mapping

---

## 10. Backend Specification

### 10.1 Service Responsibilities

| Service | Path | Responsibility |
|---|---|---|
| `ApplicationService` | `services/applications/application_service.py` | Application record lifecycle, creation |
| `TrackingService` | `services/applications/tracking_service.py` | Status updates, timeline, next actions |
| `GrievanceService` | `services/applications/grievance_service.py` | Guidance retrieval, escalation contacts |
| `PortalService` | `services/applications/portal_service.py` | Portal integration, extension support |

### 10.2 API Endpoints (Owned)

| Endpoint | Method | Path | Description |
|---|---|---|---|
| API-010 | POST | `/applications` | Create application record |
| API-011 | GET | `/applications` | List citizen applications |
| API-012 | GET | `/applications/{id}` | Get application details with timeline |
| API-013 | POST | `/applications/{id}/events` | Add status event |
| API-014 | GET | `/grievances/guidance` | Get grievance guidance |

### 10.3 Database Entities (Owned)

| Table | Model | Path |
|---|---|---|
| `applications` | `Application` | `models/application.py` |
| `application_events` | `ApplicationEvent` | `models/application.py` |

### 10.4 Key Data Structures

**Application.citizen_profile_snapshot (JSONB):**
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
  "aadhaar_last4": "1234",
  "consent_given": true
}
```

**Application.documents_prepared (JSONB):**
```json
[
  {"document_id": "aadhaar", "name": "Aadhaar Card", "status": "have", "mandatory": true, "citizen_confirmed": true},
  {"document_id": "land_record", "name": "Land Record", "status": "have", "mandatory": true, "citizen_confirmed": true},
  {"document_id": "bank_passbook", "name": "Bank Passbook", "status": "missing", "mandatory": true, "citizen_confirmed": false}
]
```

**ApplicationEvent.metadata (JSONB):**
```json
{
  "officer_name": "Patil Sir",
  "office": "Taluka Agriculture Office, Pune",
  "document_reference": "DOC-2026-001234",
  "follow_up_date": "2026-12-15"
}
```

---

## 11. Browser Extension Specification

### 11.1 Extension Architecture

```
extension/
├── manifest.json          # Manifest V3 configuration
├── background.js          # Service worker: session management, API calls
├── content.js             # Content script: form detection, field mapping, UI injection
└── popup/
    ├── popup.html         # Extension popup UI
    ├── popup.js           # Popup logic
    └── popup.css          # Popup styles
```

### 11.2 Manifest V3 Configuration

```json
{
  "manifest_version": 3,
  "name": "PS26088 Citizen Assistant",
  "version": "1.0.0",
  "description": "Assists citizens with government form filling",
  "permissions": ["activeTab", "storage", "scripting"],
  "host_permissions": ["https://pmfby.gov.in/*", "http://localhost:8000/*"],
  "background": {
    "service_worker": "background.js"
  },
  "content_scripts": [{
    "matches": ["https://pmfby.gov.in/*", "http://localhost:3000/*"],
    "js": ["content.js"],
    "css": ["content.css"],
    "run_at": "document_idle"
  }],
  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {"16": "icon16.png", "48": "icon48.png", "128": "icon128.png"}
  },
  "web_accessible_resources": [{
    "resources": ["tooltip.html", "tooltip.css"],
    "matches": ["<all_urls>"]
  }]
}
```

### 11.3 Content Script Responsibilities

| Responsibility | Implementation |
|---|---|
| Portal Detection | Match URL against configured patterns |
| Field Detection | Query selectors for each supported field |
| Field Mapping | Map citizen_profile fields to form selectors |
| UI Injection | Tooltip on focus, accept/edit/skip buttons |
| Voice Input | Mic button per field → BHASHINI ASR → fill |
| Review Banner | Fixed bottom bar with filled count, "Review All" |
| State Sync | Communicate with background via chrome.runtime |

### 11.4 Field Mapping Configuration (Demo Form)

```javascript
// extension/fieldMappings.js
const FIELD_MAPPINGS = {
  "pmfby.gov.in": {
    "aadhaar": { selector: "#aadhaar-input", type: "text", format: "last4" },
    "land_area": { selector: "#land-area", type: "number", unit: "acres" },
    "land_unit": { selector: "#land-unit", type: "select", options: ["acres", "hectares", "guntha"] },
    "crop": { selector: "#crop-select", type: "select" },
    "district": { selector: "#district-select", type: "select" },
    "annual_income": { selector: "#income-input", type: "number" },
    "crop_damage": { selector: "#damage-yes", type: "radio", value: true },
    "existing_insurance": { selector: "#insurance-no", type: "radio", value: false }
  },
  "localhost:3000": { ... } // Demo form mapping
};
```

### 11.5 Extension-Backend Communication

- **Authentication:** `X-Session-ID` header + `Origin: chrome-extension://<id>`
- **Endpoints Used:**
  - `GET /api/v1/chat/session/{id}` — Get citizen profile
  - `GET /api/v1/schemes/{id}` — Get scheme for portal guidance
- **Rate Limited:** Same as session tier (60 req/min)

---

## 12. Shared Component Dependencies

| Component | Source | Usage |
|---|---|---|
| Design Tokens | `frontend/src/styles/tokens.css` | All styling |
| `Button` | `components/common/Button.jsx` | All actions (primary, secondary, destructive) |
| `Card` | `components/common/Card.jsx` | Application cards, portal card |
| `Badge` | `components/common/Badge.jsx` | Status badges, mandatory indicators |
| `Toggle` | `components/common/Toggle.jsx` | Document "I have this" (if reused) |
| `Icon` | `components/common/Icon.jsx` | Timeline icons, status icons |
| `Modal` | `components/common/Modal.jsx` | Confirmation dialogs |
| `Tooltip` | `components/common/Tooltip.jsx` | Field guidance |
| `api.js` | `services/api.js` | HTTP client |
| `language.js` | `utils/language.js` | Translations |
| `format.js` | `utils/format.js` | Date/number formatting |

---

## 13. Inter-Module Dependencies

### 13.1 M2 → M3 (Scheme Data for Application)
- **M3 reads:** `GET /api/v1/schemes/{id}` for portal_url, instructions
- **M3 reads:** `GET /api/v1/documents/{scheme_id}` for document mapping
- **Session provides:** `recommended_scheme_id`, `documents_prepared`

### 13.2 M1 → M3 (Application Creation)
- **M1 calls:** `POST /api/v1/applications` on final confirmation
- **M3 writes to session:** `application_id`

### 13.3 M3 → M1 (Application Link for History)
- **M1 reads session:** `GET /api/v1/chat/session/{id}` gets `application_id`
- **Used for:** "My Applications" navigation

### 13.4 M3 → M2 (Scheme Details)
- **M3 reads:** `GET /api/v1/schemes/{id}` for grievance guidance context

---

## 14. Inputs and Outputs

### 14.1 Inputs
| Input | Source | Format |
|---|---|---|
| Scheme ID | M2 (session) | UUID |
| Citizen profile | M1 (session) | Structured JSON |
| Documents prepared | M2 (session) | Array of DocumentStatus |
| Form field values | Extension (portal) | Field-value pairs |
| Confirmation | Citizen (UI) | Boolean (must be true) |
| Status update | Citizen (UI) | {status, description, source, metadata} |
| Grievance query | Citizen (UI) | {issue_type, scheme_id, application_id} |

### 14.2 Outputs
| Output | Consumer | Format |
|---|---|---|
| Portal URL + instructions | Frontend (Citizen) | {portal_url, instructions[], extension_info} |
| Extension field mapping | Extension | {field_mappings, citizen_profile} |
| Application record | M1 (session), Frontend | ApplicationData with application_id |
| Application list | Frontend (Citizen) | Array of ApplicationListItem |
| Application detail | Frontend (Citizen) | ApplicationDetailData with timeline |
| Grievance guidance | Frontend (Citizen) | GrievanceGuidanceData |
| Status event | Database, Frontend | ApplicationEvent |

---

## 15. Validation Rules

| Field | Rule | Error Code |
|---|---|---|
| `confirmation` | Required, must be true | VALIDATION_ERROR |
| `application_id` (path) | Valid UUID, exists, owned by session | NOT_FOUND, SESSION_MISMATCH |
| `status` | Enum: submitted, under_verification, approved, rejected, action_required, completed | VALIDATION_ERROR |
| `source` | Enum: citizen_reported, manual_update, official_portal | VALIDATION_ERROR |
| `issue_type` | Required, enum: rejected, delayed, document_issue, eligibility_dispute | VALIDATION_ERROR |
| `portal_reference_number` | Optional, max 100 chars | VALIDATION_ERROR |
| `metadata` | Optional object | VALIDATION_ERROR |

---

## 16. Error Handling

| Error Scenario | Handling | User Message |
|---|---|---|
| Duplicate application (same session+scheme) | 409 CONFLICT, return existing application_id | "अर्ज आधीच सादर केलेले आहे" |
| Application not found | 404 NOT_FOUND | "अर्ज सापडले नाही" |
| Session mismatch | 403 SESSION_MISMATCH | "या अर्जवर तुमचा हक्क नाही" |
| Extension portal not supported | Show manual instructions | "या पोर्टलवर स्वयंचलित भराव उपलब्ध नाही" |
| BHASHINI ASR fails in extension | Fallback to text; show error in tooltip | "आवाज समजली नाही, कृपया टाइप करा" |
| Grievance guidance not found | Return generic guidance + contacts | "सामान्य मार्गदर्शन: [contacts]" |
| Database error | Retry with backoff, 500 if persistent | "तांत्रिक त्रुटी, पुन्हा प्रयत्न करा" |

---

## 17. Security Requirements

| Requirement | Implementation |
|---|---|
| No auto-submit | Extension never calls form.submit(); citizen clicks portal button |
| Explicit confirmation | Checkbox required + destructive-style button |
| Portal authority messaging | "Official portal makes final decision" on all screens |
| Reference number tracking | Store portal_reference_number when provided |
| Status source transparency | status_source required on all events |
| No auto-grievance filing | Links only; never POST to grievance portals |
| Extension origin validation | Backend validates `Origin: chrome-extension://<approved-id>` |
| Session ownership | All application endpoints validate session_id ownership |
| Minimal data in extension | Only field mappings + citizen profile (no history) |

---

## 18. Edge Cases

| Edge Case | Handling |
|---|---|
| Citizen closes portal tab before final review | Application not created; can resume from `/apply/{schemeId}` |
| Extension on unsupported portal | Show "Manual entry required" with copy-paste guidance |
| Portal reference number provided later | PATCH /applications/{id} (future) or manual update via event |
| Citizen reports status "approved" | Create event with source=citizen_reported; status=approved |
| Multiple applications for same scheme | Allowed (different sessions); each gets unique application_id |
| Kiosk citizen walks away mid-form | 5 min auto-reset clears extension storage; session expires in 30 min |
| Grievance for scheme without guidance | Return generic government grievance contacts |
| Document status changes after submission | Not tracked in MVP; citizen reports via status update |

---

## 19. Testing Requirements

### 19.1 Unit Tests
- `ApplicationService.create_application()` — Confirmation required, snapshot frozen
- `TrackingService` — Status transitions, next_action computation
- `GrievanceService` — Guidance lookup by issue_type
- `PortalService` — Portal URL validation, instruction formatting
- Extension field mapping logic

### 19.2 Integration Tests
- Full flow: portal guidance → extension fill → final review → application created
- Status tracking: list → detail → report update → timeline updated
- Grievance guidance for each issue_type
- Extension on demo form: detect, map, fill, review

### 19.3 Acceptance Tests
| Test ID | Scenario | Expected |
|---|---|---|
| AT-017 | Portal guidance shows PMFBY URL + 5 steps | URL correct, steps in Marathi |
| AT-018 | Extension fills demo form with 8 fields | All mapped fields show tooltips |
| AT-019 | Voice input on field → transcript → confirm | Value filled after confirmation |
| AT-020 | Final review: edit income, confirm, submit | Application created with new income |
| AT-021 | Application record has APP-YYYYMMDD-XXXX format | Regex match, unique |
| AT-022 | My Applications shows status badge + next action | "wait_for_verification" shown |
| AT-023 | Rejected application shows grievance guidance | Steps, contacts, escalation path |

---

## 20. Allowed Files and Directories

### Frontend
```
frontend/src/pages/ApplicationAssistancePage.jsx
frontend/src/pages/FinalReviewPage.jsx
frontend/src/pages/MyApplicationsPage.jsx
frontend/src/pages/ApplicationDetailPage.jsx
frontend/src/components/application/**
```

### Backend
```
backend/app/services/applications/**
backend/app/api/routes/applications.py
backend/app/api/routes/grievances.py
backend/app/models/application.py
backend/app/schemas/application.py
```

### Extension
```
extension/**
```

---

## 21. Forbidden Modifications

| Forbidden | Reason |
|---|---|
| Import from `services/conversation/` | Module boundary violation |
| Import from `services/eligibility/` | Module boundary violation |
| Direct query `sessions` table | Use M1 API |
| Direct query `citizen_information` table | Use M1 API |
| Direct query `schemes` table | Use M2 API |
| Modify `tokens.css` | Shared resource, requires approval |
| Create duplicate UI components | Use shared components |
| Hardcode colors/spacing | Use design tokens |
| Extension auto-submit | BR-013 violation |
| Missing confirmation checkbox | BR-014 violation |

---

## 22. Definition of Done

- [ ] All 4 screens implemented and responsive (mobile, desktop, kiosk)
- [ ] All 5 API endpoints match API_CONTRACT.md exactly
- [ ] Database models match DATABASE_CONTRACT.md
- [ ] Browser extension works with demo form (detect, map, fill, review)
- [ ] Extension follows all non-negotiable rules (no auto-submit, etc.)
- [ ] Final review requires explicit confirmation
- [ ] Application record created with reference number
- [ ] Status tracking shows timeline, next actions, reminders
- [ ] Grievance guidance for all 4 issue types
- [ ] Design token compliance: zero hardcoded values
- [ ] Unit tests: >80% coverage for services
- [ ] Integration tests: All acceptance tests pass
- [ ] No forbidden imports or database access
- [ ] Code review completed
- [ ] Documentation updated

---

## 23. Integration Requirements

### 23.1 Provided to M1 (Chatbot)
- `POST /api/v1/applications` creates application record
- Session updated with `application_id`

### 23.2 Provided to M2 (Scheme Intelligence)
- `GET /api/v1/schemes/{id}` reads scheme for portal guidance
- `GET /api/v1/documents/{scheme_id}` reads documents for extension mapping

### 23.3 Consumed from M1
- `citizen_profile` from session (via `GET /chat/session/{id}`)
- `application_id` written to session for M1's "My Applications"

### 23.4 Consumed from M2
- `recommended_scheme_id` from session
- `documents_prepared` from session
- Scheme details via API for portal guidance

---

## 24. Blocking Dependencies

| Dependency | Status | Impact if Missing |
|---|---|---|
| Demo form specification | NOT SPECIFIED | Extension cannot be developed/tested |
| Official portal field selectors | NOT SPECIFIED | Extension mapping incomplete |
| Grievance contact data | NOT SPECIFIED | Guidance panels empty |
| BHASHINI for extension | PROPOSED | Voice in extension disabled |
| Portal reference number format | NOT SPECIFIED | Application record field undefined |

---

*End of APPLICATION_JOURNEY_MODULE_CONTRACT.md*