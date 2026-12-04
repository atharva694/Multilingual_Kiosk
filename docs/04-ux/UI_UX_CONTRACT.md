# UI/UX CONTRACT

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** PROJECT_BASELINE.md, PRD.md, WORKFLOW_AND_BUSINESS_RULES.md, TECHNICAL_ARCHITECTURE.md, MODULE_BOUNDARIES.md

---

## 1. UI/UX Principles

| Principle | Description | Source |
|---|---|---|
| **Citizen-First Language** | Use simple, understandable language; avoid government jargon | PROJECT_BASELINE §13.1 |
| **Problem-First Discovery** | Start with citizen's actual need, not scheme names | PROJECT_BASELINE §13.1 |
| **Guided Interaction** | Ask one relevant question at a time | PROJECT_BASELINE §13.1 |
| **Multilingual Access** | Support preferred-language communication throughout | PROJECT_BASELINE §13.1 |
| **Voice and Text** | Support both interaction methods equally | PROJECT_BASELINE §13.1 |
| **Citizen Control** | Let citizen review and correct interpreted information | PROJECT_BASELINE §13.1 |
| **Explicit Confirmation** | Important application information must be confirmed by citizen | PROJECT_BASELINE §13.1 |
| **Process Continuity** | Provide available next steps after application | PROJECT_BASELINE §13.1 |
| **Kiosk Accessibility** | Support physical access for citizens needing assisted digital access | PROJECT_BASELINE §13.1 |
| **Colour Not Sole Indicator** | Never communicate status using colour alone; include text/icon | PS_26088 §2 |

---

## 2. Application Sitemap

```
┌─ Welcome (Language Selection)
│
├─ Conversation (Guided Q&A)
│   ├─ Question 1: Land Details
│   ├─ Question 2: Crop Type
│   ├─ Question 3: Location
│   ├─ Question 4: Income
│   ├─ Question 5: Crop Damage
│   ├─ Question 6: Existing Insurance
│   └─ ... (dynamic based on scheme)
│
├─ Information Review (Citizen Verification)
│
├─ Scheme Recommendation (Eligibility Results)
│
├─ Document Preparation (Checklist & Guidance)
│
├─ Application Assistance (Portal Guidance)
│
├─ Final Review & Confirmation
│
└─ My Applications (Status Tracking)
    └─ Application Detail
```

---

## 3. Route Hierarchy

| Route | Page Component | Parent | Access | Module |
|---|---|---|---|---|
| `/` | WelcomePage | — | Public | M1 |
| `/chat` | ConversationPage | `/` | Session required | M1 |
| `/review` | InformationReviewPage | `/chat` | Session required | M1 |
| `/scheme/:schemeId` | SchemeRecommendationPage | `/review` | Session required | M2 |
| `/documents/:schemeId` | DocumentPreparationPage | `/scheme/:schemeId` | Session required | M2 |
| `/apply/:schemeId` | ApplicationAssistancePage | `/documents/:schemeId` | Session required | M3 |
| `/final-review` | FinalReviewPage | `/apply/:schemeId` | Session required | M3 |
| `/my-applications` | MyApplicationsPage | `/` | Session required | M3 |
| `/application/:appId` | ApplicationDetailPage | `/my-applications` | Session required | M3 |
| `/kiosk/*` | KioskWrapper + above | — | Kiosk mode | All |

---

## 4. Screen Inventory

| Screen ID | Screen Name | Route | Module | Purpose |
|---|---|---|---|---|
| SC-001 | Welcome & Language Selection | `/` | M1 | Choose language, start conversation |
| SC-002 | Guided Conversation | `/chat` | M1 | One-question-at-a-time flow |
| SC-003 | Information Review | `/review` | M1 | Verify extracted information |
| SC-004 | Scheme Recommendation | `/scheme/:schemeId` | M2 | Show matched scheme with eligibility |
| SC-005 | Document Preparation | `/documents/:schemeId` | M2 | Document checklist with guidance |
| SC-006 | Application Assistance | `/apply/:schemeId` | M3 | Portal guidance, extension help |
| SC-007 | Final Review & Confirmation | `/final-review` | M3 | Complete summary, explicit confirm |
| SC-008 | My Applications | `/my-applications` | M3 | List applications with status |
| SC-009 | Application Detail | `/application/:appId` | M3 | Full timeline, grievance guidance |

---

## 5. Screen Specifications

### 5.1 SC-001: Welcome & Language Selection

| Attribute | Value |
|---|---|
| **Screen ID** | SC-001 |
| **Screen Name** | Welcome & Language Selection |
| **Purpose** | Citizen selects preferred language and starts conversation |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/` |
| **Parent Route** | — |
| **Entry Conditions** | New session or expired session |
| **UI Elements** |
| - Language selector cards (Marathi, English) | Component: `LanguageSelector` |
| - Welcome message in each language | Text |
| - Start button (disabled until language selected) | Component: `Button` (primary) |
| - Accessibility: screen reader labels, keyboard navigation | — |
| **Component Names** | `WelcomePage`, `LanguageSelector`, `Button` |
| **CSS Class Names** | `.welcome-page`, `.language-selector`, `.language-card`, `.btn-primary` |
| **Element IDs** | `#welcome-page`, `#language-selector`, `#lang-mar`, `#lang-en`, `#start-btn` |
| **Approved Placeholders** | "मराठी", "English", "भाषा निवडा / Select Language" |
| **Inputs** | Language selection (mr/en) |
| **Outputs** | Session language set, redirect to `/chat` |
| **User Actions** | Click language card, click Start |
| **Validation Rules** | Language must be selected before Start enabled |
| **Navigation Behaviour** | On Start → POST /session/{id}/language → redirect to `/chat` |
| **Loading State** | Button shows spinner during API call |
| **Empty State** | N/A |
| **Success State** | Redirect to conversation with first question |
| **Error State** | Toast: "भाषा सेट करताना त्रुटी आली / Error setting language" |
| **Mobile Behaviour** | Full-width language cards, stacked vertically |
| **Accessibility Requirements** | ARIA labels, focus indicators, 48px touch targets |
| **Related Workflow IDs** | WF-001, WF-003 |

---

### 5.2 SC-002: Guided Conversation

| Attribute | Value |
|---|---|
| **Screen ID** | SC-002 |
| **Screen Name** | Guided Conversation |
| **Purpose** | One-question-at-a-time conversation to collect citizen information |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/chat` |
| **Parent Route** | `/` |
| **Entry Conditions** | Language selected, session active |
| **UI Elements** |
| - Conversation history panel | Component: `ConversationHistory` |
| - Current question card (large text 22-26px) | Component: `QuestionCard` |
| - Answer input (text area + voice button) | Component: `AnswerInput` |
| - Voice controls (mic button, speaking indicator) | Component: `VoiceControls` |
| - Progress indicator (step X of ~Y) | Component: `ProgressIndicator` |
| - Correction affordance (edit icons on history) | Component: `EditIcon` |
| **Component Names** | `ConversationPage`, `ConversationHistory`, `QuestionCard`, `AnswerInput`, `VoiceControls`, `ProgressIndicator` |
| **CSS Class Names** | `.conversation-page`, `.conversation-history`, `.question-card`, `.answer-input`, `.voice-controls`, `.progress-indicator`, `.message-bubble`, `.message-user`, `.message-assistant` |
| **Element IDs** | `#conversation-page`, `#question-card`, `#answer-input`, `#voice-btn`, `#transcript-display`, `#send-btn`, `#history-list` |
| **Approved Placeholders** | "तुमचे उत्तर यथे टाइप करा किंवा माइक दाबा...", "Type or speak your answer..." |
| **Inputs** | Citizen response (text or voice transcript) |
| **Outputs** | Next question OR transition to review |
| **User Actions** | Type answer, click mic to speak, click send, click edit on history |
| **Validation Rules** | Non-empty answer required; voice transcript shown for confirmation |
| **Navigation Behaviour** | On answer → POST /chat/message → next question OR redirect to `/review` |
| **Loading State** | Question card shows "सोचत आहे... / Thinking..." with pulse animation |
| **Empty State** | First question shown immediately after language selection |
| **Success State** | Next question displayed; history updated |
| **Error State** | Inline error: "उत्तर पाठवताना त्रुटी / Error sending answer" |
| **Mobile Behaviour** | Full-width input, bottom-fixed voice button, scrollable history |
| **Accessibility Requirements** | Live region for new messages, mic button ARIA pressed state, 48px targets |
| **Related Workflow IDs** | WF-004, WF-005, WF-006 |

---

### 5.3 SC-003: Information Review

| Attribute | Value |
|---|---|
| **Screen ID** | SC-003 |
| **Screen Name** | Information Review |
| **Purpose** | Citizen reviews and corrects all extracted information before scheme matching |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/review` |
| **Parent Route** | `/chat` |
| **Entry Conditions** | Conversation complete (sufficient info collected) |
| **UI Elements** |
| - Sectioned review cards (Personal, Land, Crop, Income, Insurance) | Component: `ReviewSection` |
| - Field rows with label, value, source quote, edit button | Component: `ReviewField` |
| - "Looks Correct" confirmation button | Component: `Button` (primary) |
| - "Go Back" to conversation | Component: `Button` (secondary) |
| **Component Names** | `InformationReviewPage`, `ReviewSection`, `ReviewField`, `Button` |
| **CSS Class Names** | `.review-page`, `.review-section`, `.review-field`, `.field-label`, `.field-value`, `.field-source`, `.edit-btn`, `.btn-primary`, `.btn-secondary` |
| **Element IDs** | `#review-page`, `#review-sections`, `#field-{fieldName}`, `#edit-{fieldName}`, `#confirm-btn`, `#back-btn` |
| **Approved Placeholders** | "तुम्ही म्हटलं: [original quote]", "You said: [original quote]" |
| **Inputs** | Field corrections (via edit), confirmation |
| **Outputs** | Confirmed profile → trigger eligibility evaluation |
| **User Actions** | Click edit on field, modify value, save, click "Looks Correct" |
| **Validation Rules** | All mandatory fields must have values; numeric fields validated |
| **Navigation Behaviour** | On confirm → POST /eligibility/evaluate → redirect to `/scheme/{id}` |
| **Loading State** | Confirm button shows spinner during evaluation |
| **Empty State** | N/A (always has data from conversation) |
| **Success State** | Redirect to scheme recommendation |
| **Error State** | Toast: "माहिती तपासताना त्रुटी / Error verifying information" |
| **Mobile Behaviour** | Stacked sections, collapsible, full-width buttons |
| **Accessibility Requirements** | Edit buttons announced as "Edit [field name]", focus management |
| **Related Workflow IDs** | WF-006, WF-007 |

---

### 5.4 SC-004: Scheme Recommendation

| Attribute | Value |
|---|---|
| **Screen ID** | SC-004 |
| **Screen Name** | Scheme Recommendation |
| **Purpose** | Show matched scheme with eligibility explanation and missing criteria |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/scheme/:schemeId` |
| **Parent Route** | `/review` |
| **Entry Conditions** | Eligibility evaluation complete |
| **UI Elements** |
| - Scheme card (name, category, description) | Component: `SchemeCard` |
| - Eligibility badge (Potentially Eligible / Not Eligible / Insufficient Info) | Component: `EligibilityBadge` |
| - "Why this applies" explanation | Component: `EligibilityExplanation` |
| - Matched criteria list (✅) | Component: `CriteriaList` |
| - Missing criteria list (❌) with guidance | Component: `CriteriaList` |
| - Source reference (official URL, verification date) | Text |
| - Action buttons: "View Documents", "Not My Scheme" | Component: `Button` |
| **Component Names** | `SchemeRecommendationPage`, `SchemeCard`, `EligibilityBadge`, `EligibilityExplanation`, `CriteriaList`, `Button` |
| **CSS Class Names** | `.scheme-page`, `.scheme-card`, `.eligibility-badge`, `.badge-potentially-eligible`, `.badge-not-eligible`, `.badge-insufficient`, `.explanation`, `.criteria-list`, `.criteria-met`, `.criteria-missing`, `.source-ref` |
| **Element IDs** | `#scheme-page`, `#scheme-card`, `#eligibility-badge`, `#explanation`, `#matched-criteria`, `#missing-criteria`, `#source-ref`, `#docs-btn`, `#back-btn` |
| **Approved Placeholders** | "हा योजना का योग्य आहे", "Why this scheme applies", "स्त्रोत: [URL], सत्यापित: [date]" |
| **Inputs** | Scheme ID from route, eligibility result from session |
| **Outputs** | Navigation to documents or back to conversation |
| **User Actions** | Read explanation, click "View Documents", click "Not My Scheme" |
| **Validation Rules** | Scheme must be active and not expired |
| **Navigation Behaviour** | "View Documents" → `/documents/{schemeId}`; "Not My Scheme" → back to conversation for more schemes |
| **Loading State** | Skeleton cards while fetching |
| **Empty State** | "कोणतेही योजना सापडले नाही / No schemes found" with guidance |
| **Success State** | Scheme displayed with full eligibility breakdown |
| **Error State** | Toast: "योजना माहिती मिळवताना त्रुटी / Error loading scheme" |
| **Mobile Behaviour** | Single column, collapsible criteria lists |
| **Accessibility Requirements** | Badge includes text not just colour, criteria lists screen-reader friendly |
| **Related Workflow IDs** | WF-007, WF-008 |

---

### 5.5 SC-005: Document Preparation

| Attribute | Value |
|---|---|
| **Screen ID** | SC-005 |
| **Screen Name** | Document Preparation |
| **Purpose** | Show required documents, status (have/missing), and preparation guidance |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/documents/:schemeId` |
| **Parent Route** | `/scheme/:schemeId` |
| **Entry Conditions** | Scheme recommended, citizen ready to prepare |
| **UI Elements** |
| - Document checklist (card per document) | Component: `DocumentChecklist` |
| - Status icons: ✅ Have, ❌ Missing, ⚠️ Needs Verification | Component: `StatusIcon` |
| - Document name, description, mandatory badge | Text + Component: `Badge` |
| - "I have this" toggle (for citizen to mark) | Component: `Toggle` |
| - Preparation guidance (expandable) | Component: `GuidancePanel` |
| - "Proceed to Apply" button | Component: `Button` (primary) |
| **Component Names** | `DocumentPreparationPage`, `DocumentChecklist`, `DocumentCard`, `StatusIcon`, `Badge`, `Toggle`, `GuidancePanel`, `Button` |
| **CSS Class Names** | `.documents-page`, `.document-checklist`, `.document-card`, `.status-icon`, `.icon-have`, `.icon-missing`, `.icon-verify`, `.mandatory-badge`, `.guidance-panel`, `.btn-primary` |
| **Element IDs** | `#documents-page`, `#checklist`, `#doc-{docId}`, `#status-{docId}`, `#toggle-{docId}`, `#guidance-{docId}`, `#apply-btn` |
| **Approved Placeholders** | "आधार कार्ड", "Aadhaar Card", "मिळवण्याची माहिती: [guidance]" |
| **Inputs** | Citizen marks documents as "have", proceeds to apply |
| **Outputs** | Documents prepared status written to session |
| **User Actions** | Toggle "I have this", expand guidance, click "Proceed to Apply" |
| **Validation Rules** | Mandatory documents must be marked "have" before proceed (warning only) |
| **Navigation Behaviour** | "Proceed to Apply" → `/apply/{schemeId}` |
| **Loading State** | Apply button spinner |
| **Empty State** | N/A |
| **Success State** | Redirect to application assistance |
| **Error State** | Toast: "दस्तऐवज माहिती मिळवताना त्रुटी / Error loading documents" |
| **Mobile Behaviour** | Stacked cards, expandable guidance, sticky apply button |
| **Accessibility Requirements** | Toggle announced with document name, guidance panel focus trap |
| **Related Workflow IDs** | WF-008, WF-009 |

---

### 5.6 SC-006: Application Assistance

| Attribute | Value |
|---|---|
| **Screen ID** | SC-006 |
| **Screen Name** | Application Assistance |
| **Purpose** | Guide citizen to official portal, provide extension assistance info |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/apply/:schemeId` |
| **Parent Route** | `/documents/:schemeId` |
| **Entry Conditions** | Documents reviewed, citizen ready to apply |
| **UI Elements** |
| - Portal card (official URL, description) | Component: `PortalCard` |
| - Step-by-step instructions (numbered list) | Component: `InstructionList` |
| - Browser extension install prompt (if not installed) | Component: `ExtensionPrompt` |
| - "Open Portal" button (opens in new tab) | Component: `Button` (primary) |
| - "Extension Help" link | Component: `Link` |
| - "Back to Documents" | Component: `Button` (secondary) |
| **Component Names** | `ApplicationAssistancePage`, `PortalCard`, `InstructionList`, `ExtensionPrompt`, `Button`, `Link` |
| **CSS Class Names** | `.apply-page`, `.portal-card`, `.instruction-list`, `.extension-prompt`, `.btn-primary`, `.btn-secondary` |
| **Element IDs** | `#apply-page`, `#portal-card`, `#instructions`, `#extension-prompt`, `#open-portal-btn`, `#back-btn` |
| **Approved Placeholders** | "अधिकृत पोर्टल: [URL]", "Official Portal: [URL]", "पावलं: 1. ... 2. ..." |
| **Inputs** | Citizen clicks Open Portal, installs extension |
| **Outputs** | Portal opened in new tab; extension installed |
| **User Actions** | Click Open Portal, install extension, read instructions |
| **Validation Rules** | Portal URL must be valid HTTPS |
| **Navigation Behaviour** | Open Portal → new tab; citizen returns → `/final-review` |
| **Loading State** | Button spinner while opening |
| **Empty State** | N/A |
| **Success State** | Portal opens; citizen returns for final review |
| **Error State** | Toast: "पोर्टल उघडताना त्रुटी / Error opening portal" |
| **Mobile Behaviour** | Portal opens in same tab (mobile constraint); back button returns |
| **Accessibility Requirements** | New tab announced, extension prompt dismissible |
| **Related Workflow IDs** | WF-009, WF-010 |

---

### 5.7 SC-007: Final Review & Confirmation

| Attribute | Value |
|---|---|
| **Screen ID** | SC-007 |
| **Screen Name** | Final Review & Confirmation |
| **Purpose** | Complete summary review with explicit citizen confirmation before submission |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/final-review` |
| **Parent Route** | `/apply/:schemeId` |
| **Entry Conditions** | Form filled (via extension or manually), citizen back in assistant |
| **UI Elements** |
| - Complete summary sections (Personal, Land/Crop, Income, Scheme, Documents, Portal) | Component: `ReviewSummary` |
| - Editable fields with inline edit | Component: `EditableField` |
| - Confirmation checkbox (required) | Component: `Checkbox` |
| - "Confirm & Submit to Official Portal" button | Component: `Button` (primary, destructive-style) |
| - "Go Back" button | Component: `Button` (secondary) |
| **Component Names** | `FinalReviewPage`, `ReviewSummary`, `ReviewSection`, `EditableField`, `Checkbox`, `Button` |
| **CSS Class Names** | `.final-review-page`, `.review-summary`, `.review-section`, `.editable-field`, `.confirmation-checkbox`, `.btn-primary-destructive`, `.btn-secondary` |
| **Element IDs** | `#final-review-page`, `#summary`, `#section-{name}`, `#field-{name}`, `#confirm-checkbox`, `#submit-btn`, `#back-btn` |
| **Approved Placeholders** | "मी याची पुष्टी करतो की माहिती बरोबर आहे", "I confirm this information is correct" |
| **Inputs** | Field edits, checkbox confirmation, submit |
| **Outputs** | Application record created, redirect to portal for final submit |
| **User Actions** | Edit fields, check confirmation box, click submit |
| **Validation Rules** | Checkbox MUST be checked; all mandatory fields filled |
| **Navigation Behaviour** | On submit → POST /applications → success → redirect to portal |
| **Loading State** | Submit button shows "सादर करत आहे... / Submitting..." |
| **Empty State** | N/A |
| **Success State** | Application created screen with reference number |
| **Error State** | Inline: "अर्ज सादर करताना त्रुटी / Error submitting application" |
| **Mobile Behaviour** | Stacked sections, sticky submit button, checkbox full-width |
| **Accessibility Requirements** | Checkbox announced as required, focus on first error, destructive button warning |
| **Related Workflow IDs** | WF-011, WF-012 |

---

### 5.8 SC-008: My Applications

| Attribute | Value |
|---|---|
| **Screen ID** | SC-008 |
| **Screen Name** | My Applications |
| **Purpose** | List all citizen applications with status and next actions |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/my-applications` |
| **Parent Route** | `/` |
| **Entry Conditions** | At least one application exists for session |
| **UI Elements** |
| - Application list (cards) | Component: `ApplicationList` |
| - Application card: scheme, reference, date, status badge, next action | Component: `ApplicationCard` |
| - Status badge with icon + text | Component: `StatusBadge` |
| - Empty state: "No applications yet" + "Start New" button | Component: `EmptyState` |
| **Component Names** | `MyApplicationsPage`, `ApplicationList`, `ApplicationCard`, `StatusBadge`, `EmptyState`, `Button` |
| **CSS Class Names** | `.my-apps-page`, `.application-list`, `.application-card`, `.status-badge`, `.status-submitted`, `.status-verification`, `.status-approved`, `.status-rejected`, `.status-action-required`, `.empty-state`, `.btn-primary` |
| **Element IDs** | `#my-apps-page`, `#app-list`, `#app-{appId}`, `#status-{appId}`, `#next-action-{appId}`, `#empty-state`, `#new-app-btn` |
| **Approved Placeholders** | "अर्ज क्रमांक: [APP-YYYYMMDD-XXXX]", "स्थिती: [status]", "पुढील कृती: [action]" |
| **Inputs** | Click application for detail |
| **Outputs** | Navigation to application detail |
| **User Actions** | Click application card, click "Start New Application" |
| **Validation Rules** | N/A |
| **Navigation Behaviour** | Click card → `/application/{appId}`; "Start New" → `/` (new session) |
| **Loading State** | Skeleton cards while fetching |
| **Empty State** | Friendly illustration + "Start New Application" button |
| **Success State** | List populated with applications |
| **Error State** | Toast: "अर्ज मिळवताना त्रुटी / Error loading applications" |
| **Mobile Behaviour** | Full-width cards, swipe to refresh |
| **Accessibility Requirements** | Status badge includes text, cards keyboard navigable |
| **Related Workflow IDs** | WF-013 |

---

### 5.9 SC-009: Application Detail

| Attribute | Value |
|---|---|
| **Screen ID** | SC-009 |
| **Screen Name** | Application Detail |
| **Purpose** | Full timeline, status history, grievance guidance, next actions |
| **Accessible User Roles** | Citizen, PACS Visitor |
| **Route** | `/application/:appId` |
| **Parent Route** | `/my-applications` |
| **Entry Conditions** | Application exists for session |
| **UI Elements** |
| - Header: scheme, reference, submission date | Component: `ApplicationHeader` |
| - Status timeline (vertical) | Component: `StatusTimeline` |
| - Timeline events: status, date, source, description | Component: `TimelineEvent` |
| - Next action banner (if action_required) | Component: `NextActionBanner` |
| - Grievance guidance section (if rejected/delayed) | Component: `GrievanceCard` |
| - Reminders (deadlines, document expiry) | Component: `ReminderList` |
| - "Report Status Update" button | Component: `Button` (secondary) |
| - "Back to My Applications" | Component: `Button` (secondary) |
| **Component Names** | `ApplicationDetailPage`, `ApplicationHeader`, `StatusTimeline`, `TimelineEvent`, `NextActionBanner`, `GrievanceCard`, `ReminderList`, `Button` |
| **CSS Class Names** | `.app-detail-page`, `.app-header`, `.status-timeline`, `.timeline-event`, `.event-status`, `.event-date`, `.event-source`, `.next-action-banner`, `.grievance-card`, `.reminder-list`, `.btn-secondary` |
| **Element IDs** | `#app-detail-page`, `#app-header`, `#timeline`, `#event-{eventId}`, `#next-action`, `#grievance`, `#reminders`, `#report-btn`, `#back-btn` |
| **Approved Placeholders** | "स्थिती: [status]", "दिनांक: [date]", "स्त्रोत: [source]", "शिकायत मार्गदर्शन: [guidance]" |
| **Inputs** | Citizen reports status update |
| **Outputs** | Status event recorded |
| **User Actions** | Read timeline, click "Report Status Update", click grievance links |
| **Validation Rules** | Status update requires description |
| **Navigation Behaviour** | "Report Status Update" → modal/form → POST /applications/{id}/events |
| **Loading State** | Skeleton while fetching |
| **Empty State** | N/A |
| **Success State** | Full detail displayed |
| **Error State** | Toast: "तपशील मिळवताना त्रुटी / Error loading details" |
| **Mobile Behaviour** | Stacked timeline, sticky back button |
| **Accessibility Requirements** | Timeline announced as list, grievance links accessible |
| **Related Workflow IDs** | WF-013, WF-014 |

---

## 6. Shared Layout Components

| Component | Purpose | Path | Used By |
|---|---|---|---|
| `Header` | App title, language indicator, session status | `frontend/src/components/layout/Header.jsx` | All pages |
| `Footer` | Version, links, support contact | `frontend/src/components/layout/Footer.jsx` | All pages |
| `KioskMode` | Full-screen wrapper, auto-reset timer | `frontend/src/components/layout/KioskMode.jsx` | Kiosk routes |
| `ToastContainer` | Global notifications | `frontend/src/components/common/ToastContainer.jsx` | All pages |
| `LoadingOverlay` | Full-page loading | `frontend/src/components/common/LoadingOverlay.jsx` | All pages |
| `Modal` | Accessible dialog wrapper | `frontend/src/components/common/Modal.jsx` | Multiple |
| `Tooltip` | Hover/focus information | `frontend/src/components/common/Tooltip.jsx` | Multiple |

---

## 7. Reusable Component Specifications

### 7.1 Button

| Variant | CSS Class | Use Case |
|---|---|---|
| Primary | `.btn-primary` | Main actions (Start, Confirm, Submit, Apply) |
| Secondary | `.btn-secondary` | Back, Cancel, Alternative actions |
| Destructive | `.btn-primary-destructive` | Final confirmation (Submit to portal) |
| Ghost | `.btn-ghost` | Subtle actions (Edit, View) |
| Icon | `.btn-icon` | Icon-only (mic, close, expand) |

**Props:** `variant`, `size` (sm/md/lg), `disabled`, `loading`, `onClick`, `children`
**States:** Default, Hover, Focus, Active, Disabled, Loading
**Accessibility:** ARIA disabled, focus ring, 48px min height

### 7.2 Input / TextArea

| Variant | CSS Class | Use Case |
|---|---|---|
| Default | `.input` | Text answers |
| TextArea | `.textarea` | Longer responses |
| WithIcon | `.input-with-icon` | Voice button attached |

**Props:** `value`, `onChange`, `placeholder`, `disabled`, `error`, `icon`, `onIconClick`
**States:** Default, Focus, Error, Disabled
**Accessibility:** Label association, error announced, 48px height

### 7.3 Card

| Variant | CSS Class | Use Case |
|---|---|---|
| Default | `.card` | Scheme, document, application cards |
| Interactive | `.card-interactive` | Clickable cards (navigation) |
| Elevated | `.card-elevated` | Modals, important info |

**Props:** `children`, `variant`, `onClick`, `className`
**Accessibility:** Role=button if interactive, focus styles

### 7.4 Badge

| Variant | CSS Class | Use Case |
|---|---|---|
| Default | `.badge` | Category, mandatory |
| Status | `.badge-status` | Eligibility, document status |
| Dot | `.badge-dot` | Timeline events |

**Props:** `variant`, `children`, `dotColor`
**Accessibility:** Text included, not just colour

### 7.5 Toggle

| Variant | CSS Class | Use Case |
|---|---|---|
| Default | `.toggle` | "I have this" document marking |
| Switch | `.toggle-switch` | Settings |

**Props:** `checked`, `onChange`, `label`, `disabled`
**Accessibility:** Role=switch, ARIA checked, focus ring

### 7.6 StatusIcon

| Status | CSS Class | Icon | Colour |
|---|---|---|---|
| Have | `.icon-have` | CheckCircle | Success (#15803D) |
| Missing | `.icon-missing` | XCircle | Error (#B42318) |
| Verify | `.icon-verify` | AlertTriangle | Warning (#B45309) |

**Props:** `status` (have/missing/verify)
**Accessibility:** Text label included via sr-only

### 7.7 EligibilityBadge

| Status | CSS Class | Text | Colour |
|---|---|---|---|
| Potentially Eligible | `.badge-potentially-eligible` | "संभाव्य पात्र / Potentially Eligible" | Success |
| Not Eligible | `.badge-not-eligible` | "पात्र नाही / Not Eligible" | Error |
| Insufficient Info | `.badge-insufficient` | "माहिती अपूर्ण / Insufficient Information" | Warning |

**Props:** `status`
**Accessibility:** Text always present, not colour-only

---

## 8. Form Design and Validation

### 8.1 Validation Rules

| Field | Rule | Error Message |
|---|---|---|
| Language | Required | "कृपया भाषा निवडा / Please select language" |
| Answer | Non-empty | "कृपया उत्तर द्या / Please provide an answer" |
| Land Area | Positive number | "जमीन क्षेत्र सकारात्मक असावे / Land area must be positive" |
| Income | Positive integer | "उत्पन्न सकारात्मक असावे / Income must be positive" |
| Confirmation Checkbox | Required checked | "कृपया पुष्टी करा / Please confirm" |

### 8.2 Validation Behaviour

- **Inline validation** on blur for form fields
- **Real-time validation** for confirmation checkbox
- **Error display** below field with icon + text
- **Focus management** on first error on submit
- **Voice input** validated after transcript confirmation

---

## 9. Navigation Behaviour

### 9.1 Primary Navigation

- **Forward:** User actions (Start, Send, Confirm, Apply) → API → Next screen
- **Backward:** Back buttons → Previous screen (preserve state)
- **Correction:** Edit in history → Re-evaluate → Updated conversation
- **Session expiry:** 410 response → Redirect to `/` with new session

### 9.2 Deep Linking

- `/scheme/:schemeId` - Requires valid session with recommendation
- `/documents/:schemeId` - Requires scheme in session
- `/apply/:schemeId` - Requires documents prepared
- `/final-review` - Requires form filled
- `/application/:appId` - Requires application in session

**Invalid deep link** → Redirect to appropriate prior step

### 9.3 Kiosk Navigation

- No browser chrome (address bar, tabs)
- Hardware back button disabled
- Auto-reset: 5 min inactivity → clear storage → reload `/`
- Session expiry: 30 min → new session

---

## 10. Responsive Behaviour

### 10.1 Breakpoints

| Breakpoint | Variable | Target Devices |
|---|---|---|
| Mobile | `--bp-mobile: 480px` | Phones, small touch |
| Tablet | `--bp-tablet: 768px` | Tablets, small laptops |
| Desktop | `--bp-desktop: 1024px` | Laptops, monitors |
| Kiosk | `--bp-kiosk: 1366px` | Kiosk displays (1366x768+) |

### 10.2 Layout Adaptations

| Component | Mobile (<480px) | Tablet (480-768px) | Desktop (>768px) | Kiosk (>1366px) |
|---|---|---|---|---|
| Question text | 22px | 24px | 26px | 28px |
| Button height | 48px | 48px | 48px | 56px |
| Card padding | 16px | 20px | 24px | 24px |
| Conversation history | Full width, bottom | Full width | Sidebar (300px) | Sidebar (400px) |
| Document checklist | Stacked | Stacked | 2-column grid | 3-column grid |
| Application list | Stacked cards | Stacked cards | 2-column | 3-column |

### 10.3 Touch Targets

- **Minimum:** 48px × 48px (all interactive elements)
- **Recommended:** 56px × 56px (kiosk mode)
- **Spacing:** 8px minimum between targets

---

## 11. Accessibility Requirements

### 11.1 WCAG 2.1 AA Target

| Criterion | Implementation |
|---|---|
| 1.1.1 Non-text Content | All icons have ARIA labels; images have alt text |
| 1.3.1 Info and Relationships | Semantic HTML (header, main, section, article, nav) |
| 1.4.3 Contrast (Minimum) | Design tokens meet 4.5:1 (text), 3:1 (UI) |
| 1.4.4 Resize Text | Rem units, browser zoom to 200% supported |
| 2.1.1 Keyboard | All interactive elements focusable, operable |
| 2.1.2 No Keyboard Trap | Focus management in modals, drawers |
| 2.4.3 Focus Order | Logical tab order, visible focus ring |
| 2.4.7 Focus Visible | 3px solid outline in `--color-primary` |
| 3.1.1 Language of Page | `lang` attribute set per session language |
| 3.2.1 On Focus | No unexpected changes on focus |
| 3.3.2 Labels or Instructions | All inputs have associated labels |
| 4.1.2 Name, Role, Value | Custom components use ARIA roles |

### 11.2 Screen Reader Support

- Live regions for dynamic content (new messages, loading)
- ARIA labels on icon-only buttons
- Heading hierarchy (h1 → h2 → h3)
- Landmarks: banner, main, navigation, contentinfo

### 11.3 Voice Interaction Accessibility

- Transcript always shown visually
- Mic button announces recording state
- TTS can be paused/stopped
- Text-only mode fully functional

---

## 12. Interaction States

| Component | Default | Hover | Focus | Active | Disabled | Loading |
|---|---|---|---|---|---|---|
| Button | Base | Background -10% | Ring 3px | Scale 0.98 | Opacity 0.5, cursor not-allowed | Spinner, text "Loading..." |
| Input | Border `--color-border` | Border `--color-secondary` | Ring 3px | — | Background `--color-background` | — |
| Card | Shadow `--shadow-sm` | Shadow `--shadow-md` | Ring 3px | — | — | Skeleton |
| Toggle | Track `--color-border` | Track `--color-secondary` | Ring 3px | Thumb slide | Opacity 0.5 | — |
| Link | `--color-secondary` | Underline | Ring 3px | Color `--color-primary` | — | — |

---

## 13. Error and Feedback States

### 13.1 Toast Notifications

| Type | CSS Class | Icon | Duration | Use Case |
|---|---|---|---|---|
| Success | `.toast-success` | CheckCircle | 4s | Application submitted |
| Error | `.toast-error` | XCircle | 6s | API failures |
| Warning | `.toast-warning` | AlertTriangle | 5s | Missing mandatory docs |
| Info | `.toast-info` | Info | 4s | Session resumed |

**Position:** Top-right (desktop), bottom (mobile/kiosk)
**Stacking:** Max 3 visible, queue others

### 13.2 Inline Errors

- Below field/input with `.error` class
- Red text (`--color-error`) + XCircle icon
- Announced to screen readers via `aria-live="polite"`

### 13.3 Empty States

| Context | Illustration | Message | Action |
|---|---|---|---|
| No schemes | 📭 | "कोणतेही योजना सापडले नाही" | "पुढचं प्रयत्न करा" |
| No applications | 📋 | "अजून कोणतेही अर्ज नाही" | "नवीन अर्ज सुरू करा" |
| No conversation | 💬 | "संवाद सुरू करा" | "भाषा निवडा" |

---

## 14. Empty and Loading States

### 14.1 Loading States

| Context | Implementation |
|---|---|
| Page transition | Skeleton screens (shimmer) |
| API call | Button spinner, disabled |
| Voice processing | Pulse animation on mic, "Listening..." |
| Eligibility evaluation | Full-page overlay "माहिती तपासत आहे..." |
| Portal opening | Button spinner, "उघडत आहे..." |

### 14.2 Skeleton Components

| Component | Skeleton Variant |
|---|---|
| QuestionCard | Gray block 22px height, 80% width |
| SchemeCard | Card outline with 3 gray lines |
| DocumentCard | Card with icon placeholder, 2 lines |
| ApplicationCard | Card with 3 gray lines, badge placeholder |
| TimelineEvent | Circle + 2 lines |

---

## 15. UI-to-Workflow Traceability

| Screen | Workflow | Key Interactions |
|---|---|---|
| SC-001 Welcome | WF-001, WF-003 | Language selection → session create |
| SC-002 Conversation | WF-004, WF-005 | Answer → extraction → next question |
| SC-003 Review | WF-006 | Edit → correction → confirm → eligibility |
| SC-004 Scheme | WF-007 | View eligibility → documents |
| SC-005 Documents | WF-008 | Mark have → apply |
| SC-006 Apply | WF-009, WF-010 | Open portal → extension → final review |
| SC-007 Final Review | WF-011, WF-012 | Edit → confirm → submit → record |
| SC-008 My Apps | WF-013 | Click → detail |
| SC-009 App Detail | WF-013, WF-014 | Report status → grievance |

---

## 16. Design Consistency Rules

### 16.1 Colour Usage

| Token | Usage | NOT For |
|---|---|---|
| `--color-primary` | Headers, navigation, primary buttons | Body text, backgrounds |
| `--color-secondary` | Primary actions, selected states, links | Error states |
| `--color-accent` | Important notices, highlights, attention | Primary actions |
| `--color-success` | Completed, have, positive status | Primary actions |
| `--color-warning` | Pending, missing, attention needed | Success states |
| `--color-error` | Rejected, missing mandatory, errors | Success states |
| `--color-text` | All body text, headings | Disabled text |
| `--color-text-secondary` | Secondary text, hints, timestamps | Primary content |
| `--color-border` | Input borders, card borders, dividers | Text |
| `--color-background` | Page background only | Cards, surfaces |
| `--color-surface` | Cards, modals, panels | Page background |

### 16.2 Typography Scale

| Element | Font Size | Font Weight | Line Height |
|---|---|---|---|
| Main question | `--text-question` (24px) | 500 | 1.4 |
| Body text | `--text-base` (16px) | 400 | 1.6 |
| Small text | `--text-sm` (14px) | 400 | 1.5 |
| Button text | `--text-base` (16px) | 500 | 1.2 |
| Label | `--text-sm` (14px) | 500 | 1.4 |
| Caption | `--text-sm` (14px) | 400 | 1.4 |

**Font Families:**
- Latin: `var(--font-primary)` (Noto Sans)
- Devanagari: `var(--font-devanagari)` (Noto Sans Devanagari)
- Fallback: system-ui, sans-serif

### 16.3 Spacing System

| Token | Value | Usage |
|---|---|---|
| `--space-xs` | 4px | Icon gaps, inline spacing |
| `--space-sm` | 8px | Form field gaps, card padding |
| `--space-md` | 16px | Section gaps, component padding |
| `--space-lg` | 24px | Page section gaps |
| `--space-xl` | 32px | Major layout gaps |

### 16.4 Border Radius

| Token | Value | Usage |
|---|---|---|
| `--radius-sm` | 4px | Inputs, badges, small elements |
| `--radius-md` | 8px | Buttons, cards, modals |
| `--radius-lg` | 12px | Large cards, panels |
| `--radius-xl` | 16px | Full-screen modals, kiosk containers |

### 16.5 Shadows

| Token | Value | Usage |
|---|---|---|
| `--shadow-sm` | 0 1px 2px rgba(0,0,0,0.05) | Cards, inputs |
| `--shadow-md` | 0 4px 6px rgba(0,0,0,0.07) | Elevated cards, hover |
| `--shadow-lg` | 0 10px 15px rgba(0,0,0,0.1) | Modals, dropdowns |

### 16.6 Icon System

- **Library:** Lucide React
- **Size:** 20px default, 24px for primary actions
- **Stroke Width:** 2px
- **Colour:** Inherit `currentColor` (uses text colour)

### 16.7 Animation Guidelines

- **Duration:** 150ms (fast), 250ms (normal), 350ms (slow)
- **Easing:** `cubic-bezier(0.4, 0, 0.2, 1)` (Material standard)
- **Reduced Motion:** Respect `prefers-reduced-motion`
- **Allowed:** Fade, slide, scale, shimmer (skeleton)
- **Forbidden:** Bounce, elastic, complex keyframes

---

## 17. Kiosk-Specific Specifications

### 17.1 Hardware Adaptations

| Aspect | Specification |
|---|---|
| Display | 21-24" touchscreen, 1366x768 minimum |
| Input | Touch (primary), physical keyboard (optional) |
| Audio | USB microphone, external speakers |
| Browser | Chrome/Edge kiosk mode (`--kiosk --app=URL`) |
| OS | Windows 10/11 or Linux (Ubuntu) |

### 17.2 UI Adjustments

| Adjustment | Value |
|---|---|
| Base font size | 18px (vs 16px desktop) |
| Question text | 28px |
| Touch targets | 56px minimum |
| Button height | 56px |
| Card padding | 24px |
| Auto-hide cursor | After 3s inactivity |
| Screen timeout | Never (kiosk mode) |
| Session timeout | 30 min (configurable) |
| Auto-reset | 5 min inactivity → clear → reload |

### 17.3 Accessibility (Kiosk)

- High contrast mode toggle
- Text size adjuster (A-, A, A+)
- Voice-only mode (no touch required)
- Physical keyboard navigation support
- Screen reader compatible (NVDA/JAWS)

---

## 18. Browser Extension UI

### 18.1 Popup

| Element | Specification |
|---|---|
| Size | 360px × 500px |
| Header | Extension name, status indicator |
| Body | Connected session, mapped fields count |
| Actions | "Open Assistant", "Disconnect" |
| Footer | Version, help link |

### 18.2 Content Script (Form Assistance)

| Element | Specification |
|---|---|
| Field Tooltip | Appears on focus, shows interpreted value |
| Accept Button | Green, "Use this value" |
| Edit Button | Blue, "Modify" |
| Skip Button | Gray, "Skip this field" |
| Voice Button | Mic icon on each field |
| Review Banner | Fixed bottom, shows filled count, "Review All" |

### 18.3 Extension States

| State | Visual |
|---|---|
| Disconnected | Gray icon, "Connect to Assistant" |
| Connected | Green icon, "Ready to Assist" |
| Active | Blue pulse, "Assisting on this page" |
| Error | Red icon, "Connection Failed" |

---

*End of UI_UX_CONTRACT.md*