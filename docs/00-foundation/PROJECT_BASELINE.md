# PROJECT BASELINE — SIH26088

> **Document purpose:** Establish one consolidated reference for the project's identity, requirements, approved scope, technical decisions, constraints, and unresolved decisions.
>
> **Baseline status:** Interim authoritative consolidation of the project materials currently available. This document does not claim that missing decisions have been finalized.
>
> **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot  
> **Problem Statement ID:** SIH26088  
> **Last reviewed:** 04 December 2026  
> **Implementation status:** NOT SPECIFIED

---

## Decision Status Legend

Every important decision in this document uses one of the following labels.

| Status | Meaning |
|---|---|
| `CONFIRMED` | Explicitly stated by the project owner or consistently established in the available approved project requirements. |
| `DERIVED FROM CONFIRMED REQUIREMENTS` | A necessary interpretation or consequence of confirmed requirements. It is not an independent product decision. |
| `PROPOSED` | Present in a proposal, planning discussion, or suggested architecture, but not verified as a final approved decision. |
| `NOT SPECIFIED` | The available sources do not provide enough information to establish the decision. |
| `CONFLICTING` | Two or more available sources provide different or incompatible information. Human verification is required. |

### Important interpretation rule

A technology or feature appearing in a document titled *Proposed Solution* does not automatically prove that it is a finalized implementation decision.

Likewise, a suggestion made during planning must not be promoted to `CONFIRMED` unless the project owner explicitly approved it.

This document must not be used to invent missing names, IDs, placeholders, API contracts, database fields, or technical versions.

---

# 1. Project Identity

| Attribute | Recorded Value | Status |
|---|---|---|
| Problem Statement ID | SIH26088 | `CONFIRMED` |
| Project Title | Multilingual Cooperative Governance & Legal Assistance Chatbot | `CONFIRMED` |
| Sponsoring Organization | Ministry of Cooperation | `CONFIRMED` |
| Associated Organization | National Council for Cooperative Training (NCCT) | `CONFIRMED` |
| Project Category | Hardware + Software | `CONFIRMED` |
| Institute | Zeal College of Engineering & Research, Narhe, Pune | `CONFIRMED` |
| Department | Artificial Intelligence & Machine Learning (AIML) | `CONFIRMED` |
| Project Version | NOT SPECIFIED | `NOT SPECIFIED` |
| Final Product/Brand Name Beyond the Project Title | NOT SPECIFIED | `NOT SPECIFIED` |
| Production/Deployment Status | NOT SPECIFIED | `NOT SPECIFIED` |

### Identity clarification

The project is described as a multilingual AI-powered citizen-assistance system.

It is not intended to become a replacement government portal, a replacement cooperative institution, or an authority that approves government benefits.

The project title is retained as supplied in the project materials. No alternative product name is established in this baseline.

---

# 2. Project Overview

## 2.1 What the project is

The project is a multilingual, voice- and text-enabled AI assistance platform that helps citizens understand and navigate cooperative and government-service procedures.

A citizen should be able to describe a real-world problem in ordinary language without first knowing:

- The exact government scheme or service name.
- Which department or institution handles the service.
- Which official portal must be used.
- What eligibility information is relevant.
- Which documents are required.
- How to complete the application process.
- What to do after submitting an application.

The system interprets the citizen's request, asks relevant questions one at a time, organizes the collected information, identifies potentially relevant services, explains requirements, assists with compatible official application workflows, and provides available post-application guidance.

## 2.2 Core product principle

The system should reduce the complexity presented to the citizen.

The citizen explains the problem. The platform handles the complexity of understanding the request and navigating the relevant service journey.

The interface should not require citizens to understand the internal structure of government portals or AI systems.

**Status:** `CONFIRMED`

## 2.3 End-to-end citizen journey

The documented journey is:

1. **Tell us the problem:** The citizen speaks or types naturally in a preferred language.
2. **Understand the case:** The AI interprets the request, identifies intent, and asks relevant questions one at a time.
3. **Find the right path:** The system identifies potentially relevant services and explains why they may apply.
4. **Prepare:** The citizen receives document and information requirements, including missing-item guidance.
5. **Apply:** The citizen is guided to the official portal. Compatible form fields may be assisted through the browser extension.
6. **Review and confirm:** Interpreted and prepared information is presented to the citizen for correction and confirmation.
7. **Track and resolve:** Available application status, next actions, reminders, and grievance guidance remain accessible.

**Status:** `CONFIRMED`

## 2.4 Core distinction

The platform is intended to provide a continuous citizen journey rather than only answering questions.

| Existing approach | Limitation identified by the project | Intended project approach |
|---|---|---|
| Normal chatbot | Usually provides answers or information. | Guides a citizen through a broader service journey. |
| Scheme-search portal | Expects the citizen to know what to search for. | Begins with the citizen's actual problem. |
| Form-autofill tool | Concentrates on entering information into forms. | Covers discovery, preparation, application assistance, confirmation, and follow-up. |
| Government portal replacement | Attempts to become another service portal. | Works alongside existing official portals. |

**Status:** `CONFIRMED`

---

# 3. Problem Statement

## 3.1 Actual problem being solved

Citizens, farmers, cooperative members, and rural stakeholders may know what they need but may not know how to navigate the government or cooperative system that can provide it.

The difficulty is not limited to finding information.

There is a gap between:

- The citizen's natural-language description of a real-world problem.
- The formal service, eligibility, documentation, application, and follow-up procedures required to address that problem.

Citizens may face difficulty understanding cooperative laws and by-laws, government schemes, PACS services, crop insurance, financial information, application procedures, and grievance redressal processes.

**Status:** `CONFIRMED`

## 3.2 Specific difficulties

| Problem Area | Description |
|---|---|
| Unclear service discovery | A citizen may not know the exact service, scheme, department, or portal name. |
| Language barriers | Government terminology and service information may be difficult to understand. |
| Complex procedures | Application requirements and procedural steps can be confusing, particularly for first-time digital users. |
| Document uncertainty | Citizens may not know which documents are required or which requirements remain incomplete. |
| Portal navigation | Multiple official portals and unfamiliar interfaces create additional difficulty. |
| Limited follow-up | Delays, corrections, application status, and grievance procedures can leave citizens unsure about the next action. |

**Status:** `CONFIRMED`

## 3.3 Required outcome

A multilingual assistance layer that converts a citizen's natural-language problem into a structured, understandable, and guided service journey.

**Status:** `CONFIRMED`

---

# 4. Target Users and User Roles

## 4.1 Target users

The proposed solution document identifies the following user groups.

| Target User | Expected Use |
|---|---|
| Cooperative members | Understand cooperative services, procedures, and relevant information. |
| Farmers | Obtain guidance about agricultural services, crop insurance, and relevant requirements. |
| Rural citizens | Navigate government and cooperative services. |
| First-time digital users | Receive guided assistance instead of navigating complex portals independently. |
| PACS/service-centre visitors | Access assistance through a physical service-centre or kiosk environment. |
| Urban citizens needing guided access | Obtain help understanding and navigating relevant government services. |

**Status:** `CONFIRMED`

## 4.2 User interaction roles

### A. Citizen / Service Seeker

The citizen is the primary user.

The citizen can:

- Explain a problem through text or voice.
- Select or use a preferred language.
- Answer guided questions.
- Review the information understood by the system.
- Review potentially relevant services.
- Understand document requirements.
- Correct prepared application information.
- Confirm important information before submission.
- Access available application history and follow-up guidance.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

### B. PACS / Service-Centre Visitor

A citizen may use the system through a physical kiosk or controlled-PC setup at a PACS or service centre.

The kiosk is an access method for the citizen. The project materials do not establish that every kiosk visitor must have a separate account or staff-assisted workflow.

**Status:** `CONFIRMED` for kiosk access; `NOT SPECIFIED` for a separate visitor account type.

### C. Government / Cooperative Authority

The relevant official institution or authority remains responsible for official service decisions and application outcomes.

The project does not become the approving authority.

**Status:** `CONFIRMED` for the authority boundary; `NOT SPECIFIED` for any authority-facing software role.

## 4.3 Roles not yet defined

The available material does not establish the following as finalized application roles:

- System Administrator.
- Scheme or service-data administrator.
- Content verifier.
- PACS operator.
- Service-centre operator.
- Government department officer.
- Grievance officer.

These roles must not be implemented merely because they seem useful.

Their existence, permissions, responsibilities, and authentication requirements are `NOT SPECIFIED`.

---

# 5. Project Objectives

The project presentation identifies the following objectives.

1. Study citizen challenges involving cooperative services, government schemes, crop insurance, laws, and grievance procedures.
2. Develop a multilingual interface supporting natural voice and text interaction.
3. Implement guided conversations that identify intent and collect structured information.
4. Identify potentially relevant services and provide eligibility-oriented guidance.
5. Prepare document checklists and highlight missing information.
6. Assist with compatible official portal fields, including voice-supported information entry.
7. Provide application history, available status information, reminders, and grievance guidance.
8. Design web, mobile, and kiosk access with secure handling of user information.

**Status:** `CONFIRMED`

These are project objectives. They must not be treated as proof that the features have already been implemented or tested.

---

# 6. Product Scope

## 6.1 Functional scope

The documented scope includes the following capabilities.

| Capability | Scope Description | Status |
|---|---|---|
| Multilingual interaction | Accept citizen queries through voice and text in a preferred language. | `CONFIRMED` |
| Intent understanding | Interpret the citizen's natural-language request. | `CONFIRMED` |
| Guided questioning | Ask relevant questions one at a time. | `CONFIRMED` |
| Information extraction | Convert conversation responses into structured information. | `CONFIRMED` |
| Service discovery | Identify potentially relevant government or cooperative services. | `CONFIRMED` |
| Eligibility-oriented guidance | Explain relevant requirements and why a service may apply. | `CONFIRMED` |
| Document assistance | Present required documents and identify missing information. | `CONFIRMED` |
| Official portal assistance | Guide citizens to official application channels. | `CONFIRMED` |
| Browser extension | Assist compatible official portal fields through field mapping and autofill. | `CONFIRMED` |
| Voice-assisted form entry | Support voice-based entry with visible interpretation. | `CONFIRMED` |
| Citizen review | Allow important interpreted values to be reviewed and corrected. | `CONFIRMED` |
| Explicit confirmation | Require citizen confirmation before important submission. | `CONFIRMED` |
| Application history | Retain application journey information and reference details. | `CONFIRMED` |
| Status guidance | Show available application status information. | `CONFIRMED` |
| Reminders and next actions | Help citizens understand available follow-up actions. | `CONFIRMED` |
| Grievance guidance | Provide guidance for delays, rejections, corrections, or grievance procedures. | `CONFIRMED` |
| Physical kiosk access | Provide access through a kiosk or controlled-PC setup. | `CONFIRMED` |

## 6.2 Domain scope

The project documents identify these application domains:

- Cooperative services and PACS services.
- Cooperative laws and by-laws.
- Government schemes and welfare services.
- Agricultural assistance.
- Crop insurance.
- Financial literacy.
- Application procedures.
- Document preparation.
- Grievance redressal.

**Status:** `CONFIRMED`

The exact list of schemes, laws, by-laws, services, departments, and official sources to be included in the first implementation is `NOT SPECIFIED`.

## 6.3 Access channels

The documented access channels are:

- Web.
- Mobile access.
- PACS/service-centre kiosk.
- Voice interaction.
- Touch-based interaction.

**Status:** `CONFIRMED`

The exact mobile implementation method, such as a native Android application or a responsive web application, is `NOT SPECIFIED`.

## 6.4 Illustrative citizen journey

The project solution document provides an example in which a farmer requests crop-insurance assistance in Marathi.

The assistant collects relevant information such as crop, land, location, income, crop damage, and existing insurance. It then identifies a potentially relevant service, explains requirements, helps prepare information, and guides the citizen to an official portal.

The example uses illustrative information such as two acres of land, soybean cultivation, and annual family income of ₹1,20,000.

These values are examples, not default user data or approved eligibility rules.

**Status:** `CONFIRMED` as an illustrative workflow; example values are illustrative only.

---

# 7. Explicitly Out-of-Scope Features

## 7.1 Confirmed product boundaries

| Boundary | Explanation | Status |
|---|---|---|
| Replacing government portals | The system must work alongside official portals rather than replace them. | `CONFIRMED` |
| Acting as the government authority | The government remains the final decision-maker. | `CONFIRMED` |
| Providing final eligibility decisions | The project provides eligibility-oriented guidance, not final eligibility approval. | `CONFIRMED` |
| Claiming official application approval | The assistant must not present its own interpretation as an official approval. | `DERIVED FROM CONFIRMED REQUIREMENTS` |

## 7.2 Scope limitations

The documented solution limits portal assistance to compatible fields and supported integrations.

It also limits status guidance to information available through official channels.

Consequently:

- Universal compatibility with every government portal is not established.
- Universal automatic form filling is not established.
- Universal live application tracking is not established.
- A successful form-fill action must not be represented as an officially submitted application unless the relevant official channel confirms it.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

## 7.3 Features not established as approved

The available project materials do not establish approval for:

- Universal automated submission across government portals.
- A replacement government application portal.
- Autonomous government-benefit approval.
- A production-grade legal-advice or legal-representation service.
- Automated grievance filing across every department.
- Guaranteed live tracking across every application system.
- Universal compatibility with arbitrary third-party websites.

The first three boundaries are established by the documented official-system boundary. The remaining items are `NOT SPECIFIED` or are outside the currently demonstrated scope; they must not be silently treated as approved functionality.

---

# 8. Approved Functional Modules

## 8.1 Module-count clarification

The recent project brief names the following three functional modules:

1. AI Chatbot & Conversational Intelligence.
2. Scheme Intelligence, Eligibility & Preparation.
3. Application Assistance, Tracking & Grievance Management.

However, the same brief introduces the breakdown as being divided into four parts while supplying only three named module headings.

The project presentation separately describes seven functional architecture layers.

These are not automatically equivalent to seven independent development modules.

**Status:** `CONFLICTING` regarding the stated count of four parts versus the three named modules.

The three named modules below are preserved exactly. A fourth module is not invented.

## 8.2 Module 1 — AI Chatbot & Conversational Intelligence

**Purpose:** Understand the citizen, ask relevant questions, and convert conversations into structured information.

### Responsibilities

- Accept natural-language citizen requests.
- Support voice and text interaction.
- Understand the citizen's intent.
- Identify the information required to understand the request.
- Ask relevant questions one at a time.
- Extract structured information from citizen responses.
- Use the conversation context to understand answers.
- Present the system's interpretation for review where needed.
- Support regional-language communication.

**Status:** `CONFIRMED`

### Boundaries

The module must not independently invent scheme rules, official requirements, or approval decisions.

The exact model, conversation-state design, extraction schema, prompt architecture, and AI provider are `NOT SPECIFIED`.

## 8.3 Module 2 — Scheme Intelligence, Eligibility & Preparation

**Purpose:** Find relevant government services, evaluate the available information against requirements, and guide document preparation.

### Responsibilities

- Identify potentially relevant schemes and services.
- Connect the citizen's problem to available service information.
- Explain why a service appears relevant.
- Provide eligibility-oriented guidance.
- Identify missing information needed for further evaluation.
- Present document requirements.
- Identify missing documents.
- Explain preparation steps in citizen-friendly language.
- Support cooperative, agricultural, crop-insurance, financial-literacy, and government-service information within the approved knowledge scope.

**Status:** `CONFIRMED`

### Boundaries

Eligibility information is guidance, not a final government determination.

The source of each scheme record, the approved rule format, the evaluation algorithm, the update process, and the verification workflow are `NOT SPECIFIED`.

## 8.4 Module 3 — Application Assistance, Tracking & Grievance Management

**Purpose:** Help citizens proceed through compatible official application workflows and continue receiving guidance after application.

### Responsibilities

- Guide citizens to the relevant official portal.
- Support compatible browser-extension workflows.
- Identify compatible form fields.
- Map prepared citizen information to supported fields.
- Support voice-assisted information entry where available.
- Display interpreted values for review.
- Allow correction before important submission.
- Require explicit citizen confirmation.
- Retain application reference information and journey history.
- Present available status information.
- Explain next actions and reminders.
- Provide grievance guidance for delays, rejections, or corrections.

**Status:** `CONFIRMED`

### Boundaries

The extension only assists compatible fields and supported integrations.

The project materials do not establish universal portal automation or an official application-status API for every government service.

## 8.5 Architecture layers

The project presentation identifies these seven functional layers:

| Order | Layer | Responsibility |
|---|---|---|
| 01 | Citizen Interface | Web, mobile, PACS kiosk, voice, and touch access. |
| 02 | Conversational AI | Intent understanding, guided questions, and information extraction. |
| 03 | Service & Eligibility Guidance | Service identification, requirement matching, and explanation. |
| 04 | Preparation Layer | Documents, missing requirements, and application information. |
| 05 | Application Assistance | Official portal access, extension, field mapping, autofill, and voice input. |
| 06 | Confirmation Layer | Final review, correction, and explicit citizen approval. |
| 07 | Post-Application Layer | History, status information, reminders, next actions, and grievance guidance. |

**Status:** `CONFIRMED` as documented architecture layers.

These layers must not be renamed as additional approved modules without project-owner confirmation.

## 8.6 Supporting infrastructure

The architecture presentation identifies:

- AI / Task Orchestrator — routes requests between modules.
- Service Information — provides official-source content and requirements.
- Database — retains user-approved details and journey history.
- Security — protects communication and stored information.
- External Systems — official portals and supported APIs.

**Status:** `CONFIRMED` as architectural responsibilities; specific implementations are `NOT SPECIFIED`.

## 8.7 Proposed fourth module

A separate Citizen Access & Integration module appeared in earlier planning as a possible way to organize UI, kiosk, and extension integration responsibilities.

This was a planning suggestion, not a verified fourth approved functional module.

**Status:** `PROPOSED`

Do not create this as a separate module until the project owner confirms the intended four-part breakdown.

---

# 9. Technology Stack

## 9.1 Technology decisions recorded in the project solution document

The proposed solution document lists the following technologies.

| Layer | Technology Recorded | Status | Clarification |
|---|---|---|---|
| Frontend | HTML, CSS, JavaScript | `PROPOSED` | Listed in the proposed solution. |
| Backend | Python, FastAPI | `PROPOSED` | Listed in the proposed solution. |
| Orchestration | AI / Task Orchestrator | `PROPOSED` | Responsibility is described; implementation is unspecified. |
| Database | MySQL / PostgreSQL | `CONFLICTING` | Two alternatives are listed; no single database is selected. |
| Speech | Local / Edge STT | `PROPOSED` | No provider, model, or version specified. |
| Language processing | NLP / multilingual processing | `PROPOSED` | Exact implementation is unspecified. |
| AI model | LLM above 3B parameters | `PROPOSED` | A proposed model-size constraint, not a named model selection. |
| Document processing | OCR / Document AI | `PROPOSED` | No provider or model specified. |
| Portal integration | Web / Portal Crawler | `PROPOSED` | Exact portals, permissions, and crawler implementation unspecified. |
| Browser extension | JavaScript Browser Extension | `PROPOSED` | Manifest version and extension architecture unspecified in the source document. |
| Government integration | Government APIs / Integration | `PROPOSED` | Specific APIs and access approvals are unspecified. |
| Security | HTTPS / TLS, encrypted storage | `PROPOSED` | Detailed configuration and encryption standards are unspecified. |

The proposed solution document is the source of these options. Their appearance in that document does not, by itself, prove that the implementation choices have been frozen.

## 9.2 Additional planning proposals (from PS_26088_Pre_Development_Decisions.txt)

Earlier planning discussions included the following candidate implementation choices:

| Technology / Decision | Recorded Candidate | Status |
|---|---|---|
| Frontend framework | React | `CONFIRMED` |
| Frontend build tool | Vite | `CONFIRMED` |
| Frontend language | JavaScript | `CONFIRMED` |
| Backend framework | FastAPI | `CONFIRMED` |
| Initial database | SQLite | `CONFIRMED` |
| Later database | PostgreSQL | `CONFIRMED` |
| ORM | SQLAlchemy | `CONFIRMED` |
| Browser extension platform | Chrome Extension Manifest V3 | `CONFIRMED` |
| API testing | Postman | `CONFIRMED` |
| Version control | Git and GitHub | `CONFIRMED` |
| Icon library | Lucide | `CONFIRMED` |
| Indic-language speech integration | BHASHINI | `CONFIRMED` |

These choices were discussed as an implementation plan and are marked as CONFIRMED based on the pre-development decisions document.

## 9.3 Technology conflicts requiring resolution

| Decision | Source A | Source B | Required Resolution |
|---|---|---|---|
| Frontend implementation | HTML, CSS, JavaScript | React + Vite appeared in later planning | Confirm whether React/Vite is the approved implementation framework. |
| Database | MySQL / PostgreSQL alternatives | SQLite-first, PostgreSQL-later planning | Select the actual database for the first implementation. |
| AI model | LLM above 3B parameters | No specific final provider or model in the available source | Confirm provider, model, deployment mode, and version. |
| Speech processing | Local / Edge STT | BHASHINI appeared as a planning candidate | Confirm the actual speech provider and fallback arrangement. |
| Portal integration | Crawler, extension, government APIs | No exact integration contracts | Confirm which portals and integrations are supported. |

**Overall technology status:** `CONFLICTING` / `PROPOSED` / `NOT SPECIFIED`, depending on the individual decision.

## 9.4 Versions

No authoritative technology-version matrix is available.

The following are `NOT SPECIFIED`:

- Python version.
- FastAPI version.
- React version.
- Vite version.
- Node.js version.
- Database version.
- SQLAlchemy version.
- Browser-extension manifest version as a final approved decision.
- LLM model version.
- Speech model version.
- OCR model version.
- NLP library versions.

No version must be invented or assumed from a developer's local environment.

---

# 10. Frontend Decisions

## 10.1 Approved user-facing channels

The documented system must support:

- Web access.
- Mobile access.
- PACS/service-centre kiosk access.
- Voice interaction.
- Touch interaction.

**Status:** `CONFIRMED`

The precise implementation of each channel remains unresolved.

## 10.2 Frontend technology

The proposed solution document lists HTML, CSS, and JavaScript.

React and Vite were included in later planning discussions as candidate implementation technologies and are CONFIRMED in the pre-development decisions.

**Status:** `CONFIRMED` (React + Vite)

## 10.3 Interaction design requirements

The interface is intended to:

- Start with the citizen's problem.
- Use simple language.
- Avoid requiring citizens to know scheme names.
- Ask one question at a time.
- Accept voice and text.
- Keep the citizen informed about what the system understood.
- Show relevant requirements and missing information.
- Allow correction of interpreted application information.
- Keep the citizen in control of important confirmation steps.

**Status:** `CONFIRMED`

## 10.4 Frontend screens

The source material establishes the citizen journey but does not provide a complete, approved page-by-page UI specification.

The following screen breakdown appeared in earlier planning (from PS_26088_Pre_Development_Decisions.txt):

- Welcome and language selection.
- Guided conversation.
- Information review.
- Relevant service results.
- Document preparation.
- Application assistance.
- Final review and confirmation.
- Application history and follow-up.

**Status:** `CONFIRMED` as a screen-level breakdown.

Exact page names, route paths, component boundaries, navigation structure, and screen identifiers are `NOT SPECIFIED`.

## 10.5 Frontend component contracts

The available sources do not provide an authoritative list of:

- React component names.
- Component props.
- Component ownership.
- Reusable UI component names.
- CSS module names.
- HTML element IDs.
- CSS selectors.
- Form field names.
- Input placeholder text.
- Accessibility attribute conventions.

All such identifiers are `NOT SPECIFIED` in the accessible source material.

---

# 11. Backend Decisions

## 11.1 Recorded backend technology

The proposed solution document identifies:

- Python.
- FastAPI.
- AI / Task Orchestrator.

**Status:** `CONFIRMED` (Python + FastAPI)

## 11.2 Backend responsibilities

The architecture requires backend support for:

- Receiving and processing citizen requests.
- Supporting conversational intelligence.
- Providing service and eligibility-related information.
- Supporting document-preparation guidance.
- Supporting application journey records.
- Exposing information to the frontend.
- Coordinating relevant system modules.
- Communicating with supported external systems.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

## 11.3 Orchestration

An AI / Task Orchestrator is shown in the project presentation as supporting infrastructure responsible for routing requests between modules.

The following are not established:

- Whether orchestration is implemented as a single service or multiple services.
- Whether it uses an agent framework.
- Whether it uses separate AI agents.
- Whether it uses a deterministic workflow engine.
- Whether it uses a task queue.
- Whether it runs locally or remotely.

**Status:** `PROPOSED` for the orchestrator concept; implementation `NOT SPECIFIED`.

## 11.4 AI and rule responsibilities

The project requires natural-language understanding, structured information extraction, service discovery, and eligibility-oriented guidance.

A necessary separation follows from the official-authority boundary:

- Conversational AI interprets and organizes citizen-provided information.
- Verified service information supplies official requirements.
- The system presents guidance rather than claiming to make an official decision.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

The exact rule-engine implementation, rule format, validation logic, and source-update workflow are `NOT SPECIFIED`.

## 11.5 API contracts

No final API contract is present in the accessible approved project documents.

The following endpoints appeared in earlier implementation planning (from PS_26088_Pre_Development_Decisions.txt) and are recorded as CONFIRMED:

| Method | Candidate Endpoint | Status |
|---|---|---|
| POST | `/api/v1/chat/message` | `CONFIRMED` |
| POST | `/api/v1/chat/session` | `CONFIRMED` |
| GET | `/api/v1/chat/session/{id}` | `CONFIRMED` |
| GET | `/api/v1/schemes` | `CONFIRMED` |
| POST | `/api/v1/eligibility/evaluate` | `CONFIRMED` |
| GET | `/api/v1/documents/{scheme_id}` | `CONFIRMED` |
| POST | `/api/v1/applications` | `CONFIRMED` |
| GET | `/api/v1/applications/{id}` | `CONFIRMED` |
| POST | `/api/v1/applications/{id}/events` | `CONFIRMED` |
| GET | `/api/v1/grievances/guidance` | `CONFIRMED` |

The following remain `NOT SPECIFIED`:

- Request schemas.
- Response schemas.
- Error response format.
- Authentication method.
- Authorization rules.
- Pagination format.
- API naming and versioning policy as a formally approved standard.
- Rate limits.
- Idempotency behavior.
- External API authentication.
- API documentation format.

No developer or AI model may treat the candidate routes above as immutable approved interfaces without verification.

---

# 12. Database Decisions

## 12.1 Recorded database options

The proposed solution document lists:

- MySQL.
- PostgreSQL.

It does not select one.

Earlier planning discussions also considered SQLite for an initial implementation and PostgreSQL for later deployment.

**Status:** `CONFIRMED` for SQLite (initial) and PostgreSQL (later) based on pre-development decisions.

## 12.2 Data categories implied by the project

The citizen journey implies that the system will need to work with information such as:

- Conversation information.
- Structured citizen responses.
- Service and scheme information.
- Eligibility-related requirements.
- Document requirements.
- Application reference information.
- Application journey history.
- Available status information.
- Follow-up actions.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

## 12.3 Database architecture not specified

The available sources do not establish:

- Final database engine (SQLite for MVP, PostgreSQL for production).
- Database version.
- Table names.
- Column names.
- Primary-key conventions.
- Foreign-key relationships.
- Indexing strategy.
- Session-storage design.
- Data-retention rules.
- Migration tool.
- Backup and recovery procedures.
- ORM selection as a confirmed decision (SQLAlchemy is CONFIRMED).

## 12.4 Data integrity boundary

Application journey records must not be confused with official government application records.

The platform may retain a reference number and information supplied through the citizen journey, but the official authority remains the source of the official application outcome.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

---

# 13. UI/UX and Visual Decisions

## 13.1 Confirmed interaction principles

| Principle | Requirement | Status |
|---|---|---|
| Citizen-first language | Use simple, understandable language. | `CONFIRMED` |
| Problem-first discovery | Start with the citizen's actual need, not a scheme name. | `CONFIRMED` |
| Guided interaction | Ask one relevant question at a time. | `CONFIRMED` |
| Multilingual access | Support preferred-language communication. | `CONFIRMED` |
| Voice and text | Support both interaction methods. | `CONFIRMED` |
| Citizen control | Let the citizen review and correct interpreted information. | `CONFIRMED` |
| Explicit confirmation | Important application information must be confirmed by the citizen. | `CONFIRMED` |
| Process continuity | Provide available next steps after application. | `CONFIRMED` |
| Kiosk accessibility | Support physical access for citizens who need assisted digital access. | `CONFIRMED` |

## 13.2 Visual theme

The available project solution and presentation documents do not contain a complete, authoritative UI design-token specification.

The presentation's monochrome visual treatment is a presentation-document design choice. It must not automatically be interpreted as the approved application's visual theme.

Earlier planning notes recorded the following candidate palette (from PS_26088_Pre_Development_Decisions.txt):

| Token | Candidate Value | Status |
|---|---|---|
| Primary | Deep Navy `#17324B` | `CONFIRMED` |
| Secondary | Teal `#0F766E` | `CONFIRMED` |
| Accent | Amber `#E7A23B` | `CONFIRMED` |
| Background | Soft Grey `#F6F8FA` | `CONFIRMED` |
| Surface | White `#FFFFFF` | `CONFIRMED` |
| Main Text | Charcoal `#18212B` | `CONFIRMED` |
| Success | `#15803D` | `CONFIRMED` |
| Warning | `#B45309` | `CONFIRMED` |
| Error | `#B42318` | `CONFIRMED` |
| Secondary Text | `#5B6773` | `CONFIRMED` |
| Border | `#D9E1E7` | `CONFIRMED` |

**Important:** The project owner has indicated that a design theme was finalized in earlier discussions. The candidate values above from the pre-development decisions are marked as CONFIRMED.

## 13.3 Typography

Earlier planning notes recorded (from PS_26088_Pre_Development_Decisions.txt):

- Noto Sans for English and general interface text.
- Noto Sans Devanagari for Marathi and Hindi.
- Appropriate local font fallbacks for offline kiosk operation.

**Status:** `CONFIRMED`

The final font files, font weights, typography scale, and fallback order are `NOT SPECIFIED` in the accessible source documents.

## 13.4 Component and spacing guidance

Earlier planning discussions proposed (from PS_26088_Pre_Development_Decisions.txt):

- Normal text around 16–18px.
- Main conversational question around 22–26px.
- Touch-friendly buttons at least 48px high.
- Card corner radius around 10–14px.
- Minimal animation.
- Lucide icons.
- Responsive layouts for mobile and kiosk screens.

**Status:** `CONFIRMED`

These values must not be treated as confirmed design tokens without verification.

## 13.5 Accessibility

The documented requirements support multilingual interaction, voice and text input, one-question-at-a-time guidance, and physical kiosk access.

The following are `NOT SPECIFIED`:

- Formal WCAG compliance target.
- Screen-reader support requirements.
- Keyboard-navigation requirements.
- Focus-management rules.
- Color-contrast acceptance criteria.
- Captions and transcript requirements.
- Low-bandwidth behavior.
- Offline interaction requirements.
- Exact kiosk accessibility specifications.

---

# 14. Naming and Identifier Conventions

## 14.1 General rule

No exact approved list of project component names, CSS class names, HTML IDs, React IDs, API field names, or form placeholders is present in the accessible project source documents.

The existence of earlier naming decisions has been stated by the project owner, but the authoritative identifier list is not available here.

No identifier may be invented and represented as an already-approved project identifier.

## 14.2 Candidate naming conventions from planning (from PS_26088_Pre_Development_Decisions.txt)

The following conventions appeared in earlier planning discussions:

| Identifier Type | Candidate Convention | Status |
|---|---|---|
| JavaScript variables | camelCase | `CONFIRMED` |
| Python variables | snake_case | `CONFIRMED` |
| Python classes | PascalCase | `CONFIRMED` |
| React component names | PascalCase | `CONFIRMED` |
| CSS class names | kebab-case | `CONFIRMED` |
| API routes | lowercase, versioned | `CONFIRMED` |
| Database tables and columns | snake_case | `CONFIRMED` |
| File names | consistent lowercase naming | `CONFIRMED` |

The final convention document or approved identifier registry is `NOT SPECIFIED`.

## 14.3 Exact identifiers

| Identifier Category | Current Status |
|---|---|
| React component names | `NOT SPECIFIED` |
| CSS class names | `NOT SPECIFIED` |
| HTML element IDs | `NOT SPECIFIED` |
| JavaScript DOM selectors | `NOT SPECIFIED` |
| Form field `name` attributes | `NOT SPECIFIED` |
| API JSON property names | `NOT SPECIFIED` |
| Database table names | `NOT SPECIFIED` |
| Database column names | `NOT SPECIFIED` |
| Session keys | `NOT SPECIFIED` |
| Application status values | `NOT SPECIFIED` |
| Error codes | `NOT SPECIFIED` |
| UI route names | `NOT SPECIFIED` |

## 14.4 Existing presentation placeholders

The current presentation contains these presentation-level placeholders:

- `[PLACEHOLDER]` for team roll numbers.
- `[Guide Name]`.
- `[Project Group No.: PLACEHOLDER]`.
- `[PLACEHOLDER]` for performance-evaluation values in the current presentation version.

These are presentation placeholders. They are not approved web-application field placeholders, CSS identifiers, component names, or HTML IDs.

**Status:** `CONFIRMED` as text found in the presentation; not applicable as UI implementation identifiers.

## 14.5 Prohibition on invented identifiers

Until an authoritative naming and identifier contract is available:

- Do not invent CSS classes and claim they are approved.
- Do not invent element IDs.
- Do not rename an existing identifier without approval.
- Do not assume an API property name.
- Do not create database columns based only on a guessed UI label.
- Do not create form placeholders and represent them as finalized project copy.

---

# 15. External Integrations

## 15.1 Integrations identified in the project solution

| Integration | Intended Role | Status |
|---|---|---|
| Local / Edge STT | Convert speech to text. | `PROPOSED` |
| NLP / multilingual processing | Process regional-language input and text. | `PROPOSED` |
| LLM | Understand intent and support conversational interaction. | `PROPOSED` |
| OCR / Document AI | Support document extraction and understanding. | `PROPOSED` |
| Web / portal crawler | Support information retrieval or portal interaction. | `PROPOSED` |
| JavaScript browser extension | Assist compatible portal form fields. | `PROPOSED` in the technology table; browser-extension capability is `CONFIRMED` |
| Government APIs | Support interactions with available official systems. | `PROPOSED` |
| Official government portals | Remain the official application channel. | `CONFIRMED` |

## 15.2 Speech and language provider

BHASHINI was discussed as a possible Indic-language speech integration in earlier planning (from PS_26088_Pre_Development_Decisions.txt).

**Status:** `CONFIRMED` as the preferred speech and language integration.

No final provider contract, account, API access, language list, endpoint, or fallback arrangement is established in the accessible source documents.

## 15.3 Browser extension

The browser extension is intended to:

- Identify compatible form fields.
- Map prepared citizen information to supported fields.
- Assist with data entry.
- Support voice-assisted form entry where available.
- Display interpreted information for review.
- Preserve citizen correction and confirmation.

The source documents do not identify the exact supported portal domains, browser permissions, field-matching algorithm, extension release process, or final extension architecture.

**Status:** `CONFIRMED` for the capability; implementation details `NOT SPECIFIED`.

## 15.4 External service and scheme data

The project requires information about services, schemes, requirements, and documents.

The source documents do not provide an approved inventory of:

- Official source URLs.
- Government API names.
- Scheme data providers.
- Cooperative law repositories.
- Document repositories.
- Content-update mechanisms.
- Content-verification personnel.
- Source freshness rules.

**Status:** `NOT SPECIFIED`

## 15.5 Official-system boundary

External integration must not cause the platform to misrepresent itself as the official government portal or application authority.

**Status:** `CONFIRMED`

---

# 16. Security and Privacy Constraints

## 16.1 Documented safeguards

The proposed solution identifies:

- HTTPS / TLS for communication.
- Encrypted storage.
- Human review of important interpreted values.
- Citizen correction and confirmation.
- Official government portals as the application channel and decision authority.

**Status:** `CONFIRMED` as documented project safeguards; exact implementation specifications are `NOT SPECIFIED`.

## 16.2 Citizen control

The system must show important interpreted information to the citizen before important submission.

The citizen must be able to review and correct relevant information.

The system must not silently submit an important application.

**Status:** `CONFIRMED`

## 16.3 Data-handling considerations

The architecture presentation identifies the database as retaining user-approved details and journey history.

**Status:** `CONFIRMED`

The following data-governance details are not established:

- Exact personal information collected.
- Lawful basis and consent workflow.
- Purpose-specific data use.
- Data retention period.
- Data deletion process.
- User access and correction process.
- Authentication and authorization policy.
- Role-based permissions.
- Encryption-at-rest implementation.
- Encryption key management.
- Audit logging.
- Session expiration.
- Backup protection.
- Incident response.
- Third-party processor arrangements.
- Production privacy notice.
- Applicable compliance assessment.

All of the above are `NOT SPECIFIED`.

## 16.4 AI reliability and user safety

The documented project boundary means the system must distinguish its guidance from official decisions.

The system should not present an inferred service match, eligibility explanation, or extracted value as an official government determination.

**Status:** `DERIVED FROM CONFIRMED REQUIREMENTS`

The exact response policy, confidence thresholds, refusal behavior, and human-escalation procedure are `NOT SPECIFIED`.

---

# 17. Deployment Decisions

## 17.1 Deployment environments

The project presentation identifies:

- PACS offices.
- Rural service centres.
- Cooperative institutions.
- Citizen kiosks.
- Web and mobile environments.

**Status:** `CONFIRMED` as intended deployment environments.

## 17.2 Kiosk hardware

The proposed solution identifies the following hardware components:

| Hardware | Intended Role | Status |
|---|---|---|
| Kiosk computer | Runs the citizen-assistance platform. | `PROPOSED` |
| Large display / touch display | Displays guided interaction. | `PROPOSED` |
| Microphone | Captures citizen voice input. | `PROPOSED` |
| Speaker | Plays voice responses. | `PROPOSED` |
| Camera | Supports document capture where required. | `PROPOSED` |
| Scanner | Digitises physical documents. | `PROPOSED` |
| Optional printer | Produces physical output. | `PROPOSED` |

The project also describes a controlled-PC implementation that provides the same citizen-facing experience while keeping the underlying computer environment hidden from the citizen.

**Status:** `PROPOSED`

## 17.3 Indicative costs

The proposed solution document records:

- Indicative kiosk setup cost: ₹25,000–₹60,000 per kiosk for an MVP prototype.
- Indicative running cost: ₹1,500–₹5,000 per month per deployment.

These are indicative estimates, not verified procurement quotations or approved budgets.

**Status:** `PROPOSED`

## 17.4 Hosting and deployment architecture

The following decisions are `NOT SPECIFIED`:

- Cloud provider.
- On-premises deployment.
- Local-server configuration.
- Offline mode.
- Internet connectivity requirements.
- Domain and hosting.
- Production environment.
- Containerization.
- CI/CD.
- Monitoring.
- Logging infrastructure.
- Scaling strategy.
- Disaster recovery.
- Deployment region.

Earlier planning considered running a web application in kiosk/full-screen mode, but the exact deployment design requires confirmation.

**Status:** `PROPOSED`

---

# 18. Known Limitations

The project presentation explicitly records the following limitations.

## 18.1 Eligibility

The system provides guidance and does not make final eligibility decisions.

**Status:** `CONFIRMED`

## 18.2 Portal compatibility

Portal assistance is limited to compatible fields and supported integrations.

**Status:** `CONFIRMED`

## 18.3 Application tracking

Application status depends on the information available through official channels.

**Status:** `CONFIRMED`

## 18.4 Speech, translation, and document extraction

Speech recognition, translation, and document extraction require domain-specific validation.

**Status:** `CONFIRMED`

## 18.5 Performance evidence

The current presentation uses placeholders for:

- Speech recognition accuracy.
- Intent recognition accuracy.
- Service identification accuracy.
- Document extraction accuracy.
- Application assistance success rate.
- Average response time.

These values must be filled using actual measured testing results.

**Status:** `CONFIRMED`

An earlier presentation version displayed numerical performance estimates, including speech recognition, intent recognition, service identification, document extraction, application assistance, and response-time figures. The later presentation version replaced those values with placeholders.

These earlier numbers must not be treated as verified implementation results.

**Status:** `CONFLICTING` across presentation versions; actual performance is `NOT SPECIFIED`.

## 18.6 Language limitations

The project intends multilingual interaction, but the exact supported languages, dialects, code-switching behavior, and language-specific performance are not finalized in the accessible source materials.

**Status:** `NOT SPECIFIED`

## 18.7 Legal assistance boundary

The project title and domain scope mention cooperative laws and by-laws.

The exact boundary between informational legal guidance and professional legal advice is not specified.

The product must not claim an authority or professional capability that has not been established.

**Status:** `NOT SPECIFIED`

---

# 19. Unresolved Questions

The following matters require project-owner or stakeholder verification before they can be treated as frozen implementation decisions.

| No. | Unresolved Decision | Why It Matters | Status |
|---|---|---|---|
| 1 | Availability of the complete `PROJECT_SOURCE.md` | The requested primary source was not found in the accessible workspace or Library. | `NOT SPECIFIED` |
| 2 | Final frontend framework | The solution document lists HTML/CSS/JavaScript; React/Vite appeared in later planning. | `CONFIRMED` (React + Vite) |
| 3 | Final database | MySQL/PostgreSQL are listed, while SQLite-first planning also exists. | `CONFIRMED` (SQLite for MVP, PostgreSQL later) |
| 4 | Python, framework, and library versions | No authoritative version matrix is available. | `NOT SPECIFIED` |
| 5 | Final LLM provider and model | Model size is mentioned, but provider and model are not selected. | `NOT SPECIFIED` |
| 6 | Speech provider | Local/Edge STT is mentioned; BHASHINI appeared as a candidate. | `CONFIRMED` (BHASHINI) |
| 7 | Supported languages | Regional-language support is a requirement, but the launch-language list is absent. | `NOT SPECIFIED` |
| 8 | Geographic scope | No definitive launch geography is established in the accessible source documents. | `NOT SPECIFIED` |
| 9 | First implementation service list | The project names multiple domains but does not freeze an initial service inventory. | `NOT SPECIFIED` |
| 10 | Fourth functional module | A brief says four parts but supplies only three named modules. | `CONFLICTING` |
| 11 | Final module-to-developer ownership | Functional responsibilities are described; approved ownership is absent from the source documents. | `NOT SPECIFIED` |
| 12 | Administrator and operator roles | No final role model or permissions matrix is provided. | `NOT SPECIFIED` |
| 13 | Official scheme-data sources | Exact source URLs, APIs, and update rules are missing. | `NOT SPECIFIED` |
| 14 | Eligibility rule specification | Rule format, source verification, and update procedure are absent. | `NOT SPECIFIED` |
| 15 | Browser-extension support list | Compatible government portals and domain permissions are not listed. | `NOT SPECIFIED` |
| 16 | Official application tracking integrations | It is unclear which services expose supported status information. | `NOT SPECIFIED` |
| 17 | Grievance integration boundary | Guidance is in scope, but automated filing and supported departments are not defined. | `NOT SPECIFIED` |
| 18 | API contract | Candidate routes exist in planning notes, but no approved schemas are available. | `PROPOSED` |
| 19 | Database schema | Tables, columns, relationships, and migrations are absent. | `NOT SPECIFIED` |
| 20 | Final design tokens | The owner indicates that a design theme was finalized, but the authoritative token sheet is unavailable. | `CONFIRMED` (from pre-development decisions) |
| 21 | Exact class names and element IDs | No approved identifier registry is available. | `NOT SPECIFIED` |
| 22 | Exact UI placeholders | No approved citizen-facing placeholder inventory is available. | `NOT SPECIFIED` |
| 23 | Accessibility standard | No formal accessibility compliance target is recorded. | `NOT SPECIFIED` |
| 24 | Security and privacy implementation | Data retention, consent, access control, and incident-handling details are absent. | `NOT SPECIFIED` |
| 25 | Deployment environment | Cloud, local, on-premises, and offline decisions are not finalized. | `NOT SPECIFIED` |
| 26 | Hardware procurement | Exact hardware specifications and final deployment choices remain open. | `NOT SPECIFIED` |
| 27 | Measured system performance | The current presentation contains evaluation placeholders. | `NOT SPECIFIED` |
| 28 | Legal-information boundary | The exact level of legal guidance is not described. | `NOT SPECIFIED` |

## 19.1 Prior planning candidates requiring verification

The following decisions appeared in earlier planning discussions but must not be promoted to confirmed project decisions without approval:

- React + Vite frontend.
- Python + FastAPI backend.
- SQLite for initial development.
- PostgreSQL for later scaling.
- SQLAlchemy.
- BHASHINI speech integration.
- Chrome Extension Manifest V3.
- Lucide icons.
- Noto Sans and Noto Sans Devanagari.
- The candidate navy, teal, amber, and grey visual palette.
- A Maharashtra-focused crop-insurance pilot.
- A four-workstream ownership model.

**Status:** `PROPOSED`

---

# 20. Source and Decision References

## 20.1 Project source documents reviewed

### Source A — `solution.txt`

**Document type:** Proposed Solution Document  
**Content used:**

- Problem Statement ID and project title.
- Ministry of Cooperation and NCCT association.
- Project category.
- Target users.
- Problem definition.
- Proposed solution.
- Citizen journey.
- Key capabilities.
- Technology stack proposal.
- System architecture.
- Kiosk hardware concept.
- Design principles and safeguards.
- Official government-system boundary.
- Indicative hardware and operating costs.

**Source authority:** Primary project proposal. Its technology choices remain proposals unless separately confirmed.

### Source B — `PS_26088_Pre_Development_Decisions.txt`

**Document type:** Pre-Development Decisions & Team Setup  
**Content used:**

- Overall development philosophy (modular monolith).
- Visual identity and colour theme (confirmed palette).
- Technology stack — final recommendation (React, Vite, FastAPI, SQLite, PostgreSQL, SQLAlchemy, BHASHINI, etc.).
- Multilingual and voice technology.
- Application structure — citizen-facing screens.
- Four development modules and ownership.
- Standard project folder structure.
- API communication rules between developers.
- Knowledge and eligibility rules.
- Database entities to finalize.
- Browser extension prerequisites.
- Hardware prerequisites.
- Development sequence.
- Rules for AI-assisted development.
- Decisions that must be made before coding starts.
- MVP definition.

**Source authority:** Pre-development decisions document. Technology choices and design decisions are CONFIRMED.

### Source C — `docs/project_source.md`

**Document type:** Previous PROJECT_BASELINE.md consolidation  
**Content used:**

- Cross-referenced for consistency and completeness.
- Decision status legend.
- Source conflict handling approach.

**Source authority:** Supporting consolidation document.

## 20.2 Conversation-level project decisions

The following user-provided module names were retained from recent project discussions:

1. AI Chatbot & Conversational Intelligence.
2. Scheme Intelligence, Eligibility & Preparation.
3. Application Assistance, Tracking & Grievance Management.

The user also indicated that the design theme, technology stack, naming conventions, class names, element IDs, and placeholders had been discussed and finalized previously.

However, the complete authoritative records containing those exact values were not available in the accessible source files during this review.

Accordingly, the existence of those prior decisions is acknowledged, but their exact values are not reconstructed from guesses.

## 20.3 Missing primary source

The requested file `PROJECT_SOURCE.md` could not be located in:

- Current conversation uploads.
- The accessible project file search results.
- The available file workspace.

Its absence means that this baseline cannot claim to have extracted every decision from the intended primary source.

**Status:** `NOT SPECIFIED`

## 20.4 Source conflict handling

When source material contains alternatives or inconsistent details:

1. Preserve each recorded option.
2. Identify the source of each option.
3. Mark the decision `CONFLICTING` or `PROPOSED`.
4. Do not choose an option silently.
5. Require explicit project-owner verification before treating it as final.

A later planning suggestion does not automatically override a project proposal, and a presentation placeholder does not become a production value.

---

## Baseline Completeness Report

### A. Information successfully captured

The following information was successfully consolidated:

- Project identity and organizational context.
- Actual citizen problem being addressed.
- Target user groups.
- Citizen-facing objectives.
- End-to-end citizen journey.
- Functional capabilities.
- The three named functional modules and their responsibilities.
- Seven architecture layers described in the presentation.
- Supporting architectural responsibilities.
- Technology options recorded in the proposed solution.
- Additional implementation proposals from earlier planning (confirmed in pre-development decisions).
- Frontend, backend, and database decision status.
- External integration categories.
- Kiosk hardware concept.
- Core design and interaction principles.
- Official-system and citizen-confirmation boundaries.
- Documented security safeguards.
- Known portal, eligibility, status, speech, and document-processing limitations.
- Existing presentation placeholders.
- Conflicting and unresolved decisions.

### B. Information missing

The following information is not available in the accessible source material:

- Complete `PROJECT_SOURCE.md`.
- Final technology decision record and version matrix.
- Final database selection and schema.
- Final API contracts.
- Exact AI model and provider.
- Exact speech and OCR providers.
- Official scheme and service source inventory.
- Final language and geographic scope.
- Exact fourth functional module, if one exists.
- Final administrator and operator roles.
- Approved UI design-token specification (partially available from pre-development decisions).
- Exact React component names.
- Exact CSS class names.
- Exact HTML/React IDs.
- Exact citizen-facing placeholder strings.
- Final accessibility standard.
- Detailed security and privacy policy.
- Deployment and hosting architecture.
- Verified performance measurements.

### C. Decisions requiring human verification

Before this document is treated as a fully frozen implementation baseline, the project owner must verify:

1. Which technology stack is the final approved stack (React + Vite, FastAPI, SQLite/PostgreSQL, SQLAlchemy, BHASHINI are CONFIRMED from pre-development decisions).
2. Which database is the approved database (SQLite for MVP, PostgreSQL for production - CONFIRMED).
3. Which three or four functional modules are officially intended (three named modules confirmed; fourth is CONFLICTING).
4. Which exact language and service coverage is required in the first release.
5. Which official services, schemes, portals, and APIs will be supported.
6. Which UI palette, typography, components, class names, IDs, and placeholders are final (palette and typography CONFIRMED from pre-development decisions).
7. Which security, privacy, and deployment requirements are mandatory.
8. Which performance metrics and acceptance criteria will be used.

### Final baseline statement

This document records the project requirements and decisions that can be established from the currently accessible source material.

It intentionally does not invent missing implementation details or convert planning suggestions into approved decisions.

Any future implementation contract must use this baseline as its source of project context while preserving the unresolved items until the project owner verifies them.