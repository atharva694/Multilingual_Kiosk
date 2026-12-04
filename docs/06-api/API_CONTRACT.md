# API CONTRACT

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** PROJECT_BASELINE.md, PRD.md, WORKFLOW_AND_BUSINESS_RULES.md, TECHNICAL_ARCHITECTURE.md, MODULE_BOUNDARIES.md, UI_UX_CONTRACT.md, DATABASE_CONTRACT.md

---

## 1. API Overview

This document defines the complete API contract between the frontend, backend, and internal modules. It enables frontend and backend developers to work independently against agreed request and response specifications.

**Base URL:** `/api/v1`  
**Protocol:** HTTPS  
**Format:** JSON  
**Authentication:** Session-based (X-Session-ID header) + API Key (X-API-Key for server-to-server)

---

## 2. API Versioning

- **Versioning Strategy:** URL path versioning (`/api/v1/`)
- **Current Version:** v1
- **Deprecation Policy:** 6 months notice before breaking changes
- **Backward Compatibility:** Additive changes only within same version

---

## 3. Base URL Strategy

| Environment | Base URL |
|---|---|
| Development | `http://localhost:8000/api/v1` |
| Staging | `https://staging.ps26088.gov.in/api/v1` |
| Production | `https://api.ps26088.gov.in/api/v1` |
| Kiosk (Local) | `http://localhost:8000/api/v1` |

---

## 4. Authentication Requirements

### 4.1 Frontend → Backend (Citizen Session)

**Header:** `X-Session-ID: <uuid>`

- Required for all endpoints except session creation
- Session created via `POST /chat/session`
- Expired session (410) → Frontend creates new session automatically

### 4.2 Backend → Backend (Module Communication)

**Header:** `X-API-Key: <api-key>`

- Used for internal service-to-service calls
- Validated by `backend/app/core/security.py`
- Rate limited: 1000 req/min per key

### 4.3 Browser Extension → Backend

**Headers:** 
- `X-Session-ID: <uuid>`
- `Origin: chrome-extension://<extension-id>`

- Origin validated against registered extension IDs
- Same session as citizen's web session

---

## 5. Authorization Requirements

| Endpoint | Required Role | Notes |
|---|---|---|
| `POST /chat/session` | None | Creates anonymous session |
| `GET /chat/session/{id}` | Session owner | Validates session_id matches |
| `POST /chat/message` | Session owner | Validates session_id matches |
| `POST /chat/session/{id}/language` | Session owner | Validates session_id matches |
| `POST /chat/session/{id}/correct` | Session owner | Validates session_id matches |
| `GET /schemes` | Session owner | Optional filters |
| `GET /schemes/{id}` | Session owner | |
| `POST /eligibility/evaluate` | Session owner | Requires citizen_profile |
| `GET /documents/{scheme_id}` | Session owner | |
| `POST /applications` | Session owner | Requires explicit confirmation |
| `GET /applications` | Session owner | Returns session's applications |
| `GET /applications/{id}` | Session owner | Validates ownership |
| `POST /applications/{id}/events` | Session owner | Status updates |
| `GET /grievances/guidance` | Session owner | Requires issue_type |

---

## 6. Common Request Rules

### 6.1 Headers

| Header | Required | Description |
|---|---|---|
| `Content-Type` | Yes | `application/json` |
| `Accept` | Yes | `application/json` |
| `X-Session-ID` | Yes* | Citizen session UUID |
| `X-API-Key` | Yes* | Internal API key |
| `X-Request-ID` | No | Client-generated UUID for tracing |
| `Accept-Language` | No | `mr`, `en`, `hi` (overrides session) |

### 6.2 Request Body

- All POST/PUT bodies must be valid JSON
- Field names: snake_case
- Dates: ISO 8601 (`YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SSZ`)
- Numbers: No thousand separators
- Booleans: `true`/`false` (lowercase)

### 6.3 Query Parameters

- Field names: snake_case
- Arrays: Repeated parameter (`?status=submitted&status=approved`)
- Pagination: `page` (1-based), `page_size` (max 100)
- Filtering: `field=value` or `field[operator]=value`
- Sorting: `sort=field` or `sort=-field` (descending)

---

## 7. Common Response Format

### 7.1 Success Response

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-12-04T14:00:00Z",
    "version": "v1"
  }
}
```

### 7.2 Error Response

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message in session language",
    "details": {
      "field": "Specific field error"
    }
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-12-04T14:00:00Z",
    "version": "v1"
  }
}
```

### 7.3 Paginated Response

```json
{
  "success": true,
  "data": {
    "items": [...],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 45,
      "total_pages": 3,
      "has_next": true,
      "has_prev": false
    }
  },
  "error": null,
  "meta": { ... }
}
```

---

## 8. API Error Format

### 8.1 Standard Error Codes

| Code | HTTP Status | Description |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Request body/query validation failed |
| `UNAUTHORIZED` | 401 | Invalid/missing API key |
| `SESSION_EXPIRED` | 410 | Session expired or not found |
| `SESSION_MISMATCH` | 403 | Session ID doesn't match resource |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Duplicate resource (e.g., application) |
| `UNPROCESSABLE_ENTITY` | 422 | Semantic validation failed |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Unexpected server error |
| `SERVICE_UNAVAILABLE` | 503 | External dependency down (BHASHINI, LLM) |
| `EXTERNAL_API_ERROR` | 502 | External API returned error |

### 8.2 Error Details by Type

**VALIDATION_ERROR (400):**
```json
{
  "code": "VALIDATION_ERROR",
  "message": "अवैध विनंती / Invalid request",
  "details": {
    "language": "भाषा आवश्यक आहे / Language is required",
    "land_area": "जमीन क्षेत्र सकारात्मक असावे / Land area must be positive"
  }
}
```

**SESSION_EXPIRED (410):**
```json
{
  "code": "SESSION_EXPIRED",
  "message": "सत्र संपले / Session expired",
  "details": {
    "expired_at": "2026-12-04T13:30:00Z",
    "action": "create_new_session"
  }
}
```

**SERVICE_UNAVAILABLE (503):**
```json
{
  "code": "SERVICE_UNAVAILABLE",
  "message": "सेवा फिलहाल उपलब्ध नाही / Service temporarily unavailable",
  "details": {
    "service": "bhashini",
    "retry_after_seconds": 60
  }
}
```

---

## 9. Endpoint Inventory

| API ID | Method | Path | Module | Purpose |
|---|---|---|---|---|
| API-001 | POST | `/chat/session` | M1 | Create new conversation session |
| API-002 | GET | `/chat/session/{id}` | M1 | Get session state |
| API-003 | POST | `/chat/session/{id}/language` | M1 | Set session language |
| API-004 | POST | `/chat/message` | M1 | Send citizen message |
| API-005 | POST | `/chat/session/{id}/correct` | M1 | Correct previous answer |
| API-006 | GET | `/schemes` | M2 | List schemes |
| API-007 | GET | `/schemes/{id}` | M2 | Get scheme details |
| API-008 | POST | `/eligibility/evaluate` | M2 | Evaluate citizen eligibility |
| API-009 | GET | `/documents/{scheme_id}` | M2 | Get document requirements |
| API-010 | POST | `/applications` | M3 | Create application record |
| API-011 | GET | `/applications` | M3 | List citizen applications |
| API-012 | GET | `/applications/{id}` | M3 | Get application details |
| API-013 | POST | `/applications/{id}/events` | M3 | Add status event |
| API-014 | GET | `/grievances/guidance` | M3 | Get grievance guidance |

---

## 10. Endpoint Specifications

### 10.1 API-001: Create Session

**POST** `/chat/session`

**Purpose:** Create a new anonymous conversation session

**Authentication:** None

**Request Body:**
```json
{
  "kiosk_mode": false
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "conversation_status": "welcome",
    "language": null,
    "expires_at": "2026-12-04T14:30:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (validation), 500 (db error)

**Related:** FR-001, WF-001, FR-005

---

### 10.2 API-002: Get Session

**GET** `/chat/session/{id}`

**Purpose:** Retrieve full session state for resumption

**Authentication:** X-Session-ID (must match {id})

**Response (200):**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "language": "mr",
    "conversation_status": "conversation",
    "extracted_information": {
      "land_area": 2.0,
      "land_unit": "acres",
      "crop": "soybean"
    },
    "message_history": [
      {"role": "assistant", "content": "किती जमीन आहे?", "timestamp": "..."},
      {"role": "user", "content": "दोन एकर", "timestamp": "..."}
    ],
    "recommended_scheme_id": null,
    "eligibility_result": null,
    "documents_prepared": [],
    "application_id": null,
    "created_at": "2026-12-04T14:00:00Z",
    "updated_at": "2026-12-04T14:05:00Z",
    "expires_at": "2026-12-04T14:35:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 401 (missing auth), 403 (session mismatch), 410 (expired), 404 (not found)

**Related:** FR-005, WF-002

---

### 10.3 API-003: Set Language

**POST** `/chat/session/{id}/language`

**Purpose:** Set citizen's preferred language

**Authentication:** X-Session-ID (must match {id})

**Request Body:**
```json
{
  "language": "mr"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "language": "mr",
    "conversation_status": "conversation",
    "message": "किती जमीन आहे?",
    "intent": "crop_insurance",
    "extracted_information": {},
    "missing_information": ["land_area", "land_unit", "crop", "district", "annual_income", "crop_damage", "existing_insurance"],
    "next_action": "ask_question"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (invalid language), 401, 403, 410, 404

**Language Codes:** `mr` (Marathi), `en` (English), `hi` (Hindi)

**Related:** FR-001, WF-003

---

### 10.4 API-004: Send Message

**POST** `/chat/message`

**Purpose:** Send citizen message, receive next question or review summary

**Authentication:** X-Session-ID

**Request Body:**
```json
{
  "session_id": "uuid",
  "message": "दोन एकर",
  "input_mode": "text"
}
```

**Response (200) - Next Question:**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "message": "कोणते पीक घेतले आहे?",
    "language": "mr",
    "intent": "crop_insurance",
    "conversation_status": "conversation",
    "extracted_information": {
      "land_area": 2.0,
      "land_unit": "acres"
    },
    "missing_information": ["crop", "district", "annual_income", "crop_damage", "existing_insurance"],
    "next_action": "ask_question"
  },
  "error": null,
  "meta": { ... }
}
```

**Response (200) - Review Ready:**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "message": "माहिती तपासण्यासाठी तयार आहे",
    "language": "mr",
    "intent": "crop_insurance",
    "conversation_status": "information_review",
    "extracted_information": {
      "land_area": 2.0,
      "land_unit": "acres",
      "crop": "soybean",
      "district": "Pune",
      "annual_income": 120000,
      "crop_damage": true,
      "existing_insurance": false
    },
    "missing_information": [],
    "next_action": "review_information"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (validation), 401, 403, 410, 404, 503 (LLM/BHASHINI down)

**Related:** FR-002, FR-003, FR-004, FR-006, WF-004

---

### 10.5 API-005: Correct Answer

**POST** `/chat/session/{id}/correct`

**Purpose:** Correct a previous answer and cascade updates

**Authentication:** X-Session-ID (must match {id})

**Request Body:**
```json
{
  "question_index": 1,
  "new_answer": "तीन एकर",
  "input_mode": "text"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "message": "कोणते पीक घेतले आहे?",
    "language": "mr",
    "intent": "crop_insurance",
    "conversation_status": "conversation",
    "extracted_information": {
      "land_area": 3.0,
      "land_unit": "acres"
    },
    "missing_information": ["crop", "district", "annual_income", "crop_damage", "existing_insurance"],
    "next_action": "ask_question"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (invalid index), 401, 403, 410, 404

**Related:** FR-008, WF-005

---

### 10.6 API-006: List Schemes

**GET** `/schemes`

**Purpose:** List available schemes with optional filters

**Authentication:** X-Session-ID

**Query Parameters:**
| Parameter | Type | Description |
|---|---|---|
| `jurisdiction` | string | Filter by jurisdiction (default: Maharashtra) |
| `category` | string | Filter by category |
| `is_active` | boolean | Filter active only (default: true) |
| `page` | integer | Page number (default: 1) |
| `page_size` | integer | Items per page (default: 20, max: 100) |

**Response (200):**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "scheme_id": "PMFBY-MH-2024",
        "scheme_name": "Pradhan Mantri Fasal Bima Yojana - Maharashtra 2024",
        "category": "insurance",
        "description": "Crop insurance scheme for farmers in Maharashtra",
        "jurisdiction": "Maharashtra",
        "is_active": true,
        "effective_from": "2024-01-01",
        "effective_until": "2025-12-31",
        "last_verified_at": "2026-11-15"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 1,
      "total_pages": 1,
      "has_next": false,
      "has_prev": false
    }
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 401, 403, 410

**Related:** FR-009, WF-007

---

### 10.7 API-007: Get Scheme Details

**GET** `/schemes/{id}`

**Purpose:** Get full scheme details including rules and documents

**Authentication:** X-Session-ID

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "scheme_id": "PMFBY-MH-2024",
    "scheme_name": "Pradhan Mantri Fasal Bima Yojana - Maharashtra 2024",
    "category": "insurance",
    "description": "Crop insurance scheme for farmers in Maharashtra",
    "eligibility_rules": {
      "rules": [
        {
          "criterion_id": "land_ownership",
          "field": "land_area",
          "operator": ">=",
          "value": 0.5,
          "unit": "acres",
          "mandatory": true,
          "description": "Must own at least 0.5 acres of cultivable land"
        }
      ]
    },
    "required_documents": {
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
    },
    "application_url": "https://pmfby.gov.in",
    "source_url": "https://pmfby.gov.in/guidelines",
    "effective_from": "2024-01-01",
    "effective_until": "2025-12-31",
    "last_verified_at": "2026-11-15",
    "jurisdiction": "Maharashtra",
    "is_active": true
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 401, 403, 410, 404

**Related:** FR-009, FR-012, WF-007, WF-008

---

### 10.8 API-008: Evaluate Eligibility

**POST** `/eligibility/evaluate`

**Purpose:** Evaluate citizen profile against scheme eligibility rules

**Authentication:** X-Session-ID

**Request Body:**
```json
{
  "citizen_profile": {
    "land_area": 2.0,
    "land_unit": "acres",
    "crop": "soybean",
    "district": "Pune",
    "annual_income": 120000,
    "crop_damage": true,
    "existing_insurance": false
  },
  "scheme_id": "PMFBY-MH-2024"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "scheme_id": "PMFBY-MH-2024",
    "overall_status": "potentially_eligible",
    "criteria_results": [
      {
        "criterion_id": "land_ownership",
        "field": "land_area",
        "operator": ">=",
        "expected": 0.5,
        "actual": 2.0,
        "result": "PASS",
        "mandatory": true
      },
      {
        "criterion_id": "crop_type",
        "field": "crop",
        "operator": "in_list",
        "expected": ["soybean", "cotton", "wheat"],
        "actual": "soybean",
        "result": "PASS",
        "mandatory": true
      }
    ],
    "missing_criteria": [],
    "explanation": "आपण २ एकर सोयाबीन पीक घेतले आहे, ज्यामुळे आपण PMFBY योजनेसाठी पात्र आहात.",
    "evaluated_at": "2026-12-04T14:05:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Response (200) - Not Eligible:**
```json
{
  "success": true,
  "data": {
    "scheme_id": "PMFBY-MH-2024",
    "overall_status": "not_meeting_criterion",
    "criteria_results": [
      {
        "criterion_id": "land_ownership",
        "field": "land_area",
        "operator": ">=",
        "expected": 0.5,
        "actual": 0.2,
        "result": "FAIL",
        "mandatory": true
      }
    ],
    "missing_criteria": [],
    "explanation": "या योजनेसाठी किमान ०.५ एकर जमीन आवश्यक आहे. आपल्याकडे ०.२ एकर आहे.",
    "evaluated_at": "2026-12-04T14:05:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Response (200) - Insufficient Info:**
```json
{
  "success": true,
  "data": {
    "scheme_id": "PMFBY-MH-2024",
    "overall_status": "insufficient_information",
    "criteria_results": [
      {
        "criterion_id": "land_ownership",
        "field": "land_area",
        "operator": ">=",
        "expected": 0.5,
        "actual": null,
        "result": "UNKNOWN",
        "mandatory": true
      }
    ],
    "missing_criteria": ["land_area", "land_unit"],
    "explanation": "पात्रता तपासण्यासाठी जमीन क्षेत्र आवश्यक आहे.",
    "evaluated_at": "2026-12-04T14:05:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (validation), 401, 403, 410, 404 (scheme not found), 500

**Related:** FR-010, FR-011, WF-007

---

### 10.9 API-009: Get Document Requirements

**GET** `/documents/{scheme_id}`

**Purpose:** Get document checklist for a scheme

**Authentication:** X-Session-ID

**Response (200):**
```json
{
  "success": true,
  "data": {
    "scheme_id": "PMFBY-MH-2024",
    "documents": [
      {
        "document_id": "aadhaar",
        "name": "Aadhaar Card",
        "description": "Identity proof",
        "mandatory": true,
        "obtaining_guidance": "Download from uidai.gov.in or visit nearest Aadhaar centre",
        "source_reference": "UIDAI",
        "citizen_status": "have"
      },
      {
        "document_id": "land_record",
        "name": "Land Record (7/12 Extract)",
        "description": "Proof of land ownership",
        "mandatory": true,
        "obtaining_guidance": "Obtain from Talathi office or mahabhulekh.maharashtra.gov.in",
        "source_reference": "Maharashtra Revenue Department",
        "citizen_status": "missing"
      },
      {
        "document_id": "bank_passbook",
        "name": "Bank Passbook",
        "description": "Bank account details for premium payment",
        "mandatory": true,
        "obtaining_guidance": "Any nationalized bank passbook with IFSC",
        "source_reference": "PMFBY Guidelines",
        "citizen_status": "missing"
      }
    ],
    "preparation_guidance": "या ३ दस्तऐवज आवश्यक आहेत. आधार कार्ड तुमच्याकडे आहे. जमीन अभिलेख आणि बँक पासबुक मिळवावे लागेल."
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 401, 403, 410, 404

**Related:** FR-012, WF-008

---

### 10.10 API-010: Create Application

**POST** `/applications`

**Purpose:** Create application record after citizen confirmation

**Authentication:** X-Session-ID

**Request Body:**
```json
{
  "session_id": "uuid",
  "scheme_id": "uuid",
  "confirmation": true,
  "portal_reference_number": null
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "application_id": "APP-20261204-A1B2",
    "id": "uuid",
    "session_id": "uuid",
    "scheme_id": "uuid",
    "status": "submitted",
    "next_action": "wait_for_verification",
    "status_source": "citizen_reported",
    "created_at": "2026-12-04T14:10:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (confirmation false), 401, 403, 410, 409 (duplicate), 500

**Related:** FR-016, FR-017, WF-011, WF-012

---

### 10.11 API-011: List Applications

**GET** `/applications`

**Purpose:** List all applications for the citizen's session

**Authentication:** X-Session-ID

**Query Parameters:**
| Parameter | Type | Description |
|---|---|---|
| `status` | string | Filter by status (repeatable) |
| `page` | integer | Page number (default: 1) |
| `page_size` | integer | Items per page (default: 20) |

**Response (200):**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "application_id": "APP-20261204-A1B2",
        "scheme_id": "uuid",
        "scheme_name": "PMFBY Maharashtra 2024",
        "status": "submitted",
        "status_source": "citizen_reported",
        "submitted_at": "2026-12-04T14:10:00Z",
        "next_action": "wait_for_verification",
        "portal_reference_number": null
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 1,
      "total_pages": 1,
      "has_next": false,
      "has_prev": false
    }
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 401, 403, 410

**Related:** FR-018, WF-013

---

### 10.12 API-012: Get Application Details

**GET** `/applications/{id}`

**Purpose:** Get full application details with timeline

**Authentication:** X-Session-ID (validates ownership)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "application_id": "APP-20261204-A1B2",
    "scheme_id": "uuid",
    "scheme_name": "PMFBY Maharashtra 2024",
    "citizen_profile_snapshot": {
      "land_area": 2.0,
      "land_unit": "acres",
      "crop": "soybean",
      "district": "Pune",
      "annual_income": 120000,
      "crop_damage": true,
      "existing_insurance": false
    },
    "documents_prepared": [
      {"document_id": "aadhaar", "name": "Aadhaar Card", "status": "have", "mandatory": true},
      {"document_id": "land_record", "name": "Land Record", "status": "have", "mandatory": true},
      {"document_id": "bank_passbook", "name": "Bank Passbook", "status": "missing", "mandatory": true}
    ],
    "portal_url": "https://pmfby.gov.in",
    "portal_reference_number": null,
    "status": "submitted",
    "next_action": "wait_for_verification",
    "status_source": "citizen_reported",
    "status_history": [
      {
        "id": "uuid",
        "status": "submitted",
        "description": "Application submitted by citizen",
        "source": "citizen_reported",
        "metadata": {},
        "created_at": "2026-12-04T14:10:00Z"
      }
    ],
    "reminders": [],
    "created_at": "2026-12-04T14:10:00Z",
    "updated_at": "2026-12-04T14:10:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 401, 403, 410, 404

**Related:** FR-018, WF-013

---

### 10.13 API-013: Add Application Event

**POST** `/applications/{id}/events`

**Purpose:** Record a status update or event

**Authentication:** X-Session-ID (validates ownership)

**Request Body:**
```json
{
  "status": "under_verification",
  "description": "Application received by Taluka office",
  "source": "citizen_reported",
  "metadata": {
    "officer_name": "Patil Sir",
    "office": "Taluka Agriculture Office, Pune",
    "follow_up_date": "2026-12-15"
  }
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "application_id": "uuid",
    "status": "under_verification",
    "description": "Application received by Taluka office",
    "source": "citizen_reported",
    "metadata": {
      "officer_name": "Patil Sir",
      "office": "Taluka Agriculture Office, Pune",
      "follow_up_date": "2026-12-15"
    },
    "created_at": "2026-12-04T15:00:00Z"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (validation), 401, 403, 410, 404

**Related:** FR-018, WF-013

---

### 10.14 API-014: Get Grievance Guidance

**GET** `/grievances/guidance`

**Purpose:** Get grievance guidance for application issues

**Authentication:** X-Session-ID

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `issue_type` | string | Yes | rejected, delayed, document_issue, eligibility_dispute |
| `scheme_id` | uuid | No | Specific scheme context |
| `application_id` | uuid | No | Specific application context |

**Response (200):**
```json
{
  "success": true,
  "data": {
    "issue_type": "rejected",
    "guidance": "आपले अर्ज नामंजूर झाल्याचे कारण कागदपत्रांची त्रुटी किंवा पात्रता न बसणे असू शकते. खालील पावले घ्या:",
    "steps": [
      "नामंजूरी पत्राचा अभ्यास करा",
      "तिथी आत अपील दाखल करा (सामान्यत: ३० दिवस)",
      "तलुका कृषी कार्यालयात संपर्क करा",
      "आवश्यक कागदपत्र पुन्हा तयार करा"
    ],
    "contacts": [
      {
        "name": "Taluka Agriculture Officer",
        "office": "Taluka Agriculture Office, Pune",
        "phone": "020-XXXXXXXX",
        "email": "tao.pune@maharashtra.gov.in"
      },
      {
        "name": "PMFBY Helpline",
        "office": "National",
        "phone": "1800-XXX-XXXX",
        "email": "pmfby@gov.in"
      }
    ],
    "escalation_path": "Taluka Officer → District Agriculture Officer → State Nodal Officer",
    "official_portal_url": "https://pmfby.gov.in/grievance"
  },
  "error": null,
  "meta": { ... }
}
```

**Errors:** 400 (missing issue_type), 401, 403, 410

**Related:** FR-019, WF-014

---

## 11. Request Schemas

### 11.1 Common Schemas

**SessionCreateRequest:**
```json
{
  "kiosk_mode": "boolean (optional, default: false)"
}
```

**LanguageRequest:**
```json
{
  "language": "string (enum: mr, en, hi)"
}
```

**ChatMessageRequest:**
```json
{
  "session_id": "uuid",
  "message": "string (1-5000 chars)",
  "input_mode": "string (enum: text, voice)"
}
```

**CorrectionRequest:**
```json
{
  "question_index": "integer (>=0)",
  "new_answer": "string (1-5000 chars)",
  "input_mode": "string (enum: text, voice)"
}
```

**EligibilityEvaluateRequest:**
```json
{
  "citizen_profile": {
    "land_area": "number (optional, >0)",
    "land_unit": "string (optional, enum: acres, hectares, guntha)",
    "crop": "string (optional)",
    "district": "string (optional)",
    "village": "string (optional)",
    "annual_income": "integer (optional, >0)",
    "crop_damage": "boolean (optional)",
    "existing_insurance": "boolean (optional)"
  },
  "scheme_id": "uuid"
}
```

**ApplicationCreateRequest:**
```json
{
  "session_id": "uuid",
  "scheme_id": "uuid",
  "confirmation": "boolean (must be true)",
  "portal_reference_number": "string (optional)"
}
```

**ApplicationEventRequest:**
```json
{
  "status": "string (enum: submitted, under_verification, approved, rejected, action_required, completed)",
  "description": "string (optional, max 2000 chars)",
  "source": "string (enum: citizen_reported, manual_update, official_portal)",
  "metadata": "object (optional)"
}
```

---

## 12. Response Schemas

### 12.1 Common Response Envelopes

**SuccessResponse<T>:**
```json
{
  "success": true,
  "data": "T",
  "error": null,
  "meta": {
    "request_id": "uuid",
    "timestamp": "ISO8601",
    "version": "v1"
  }
}
```

**ErrorResponse:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "string",
    "message": "string",
    "details": "object (optional)"
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "ISO8601",
    "version": "v1"
  }
}
```

**PaginatedResponse<T>:**
```json
{
  "success": true,
  "data": {
    "items": "T[]",
    "pagination": {
      "page": "integer",
      "page_size": "integer",
      "total_items": "integer",
      "total_pages": "integer",
      "has_next": "boolean",
      "has_prev": "boolean"
    }
  },
  "error": null,
  "meta": { ... }
}
```

---

## 13. Validation Rules

### 13.1 Field-Level Validation

| Field | Rules |
|---|---|
| `language` | Required, enum: mr, en, hi |
| `session_id` | Required, valid UUID, must exist and not expired |
| `message` | Required, 1-5000 characters |
| `input_mode` | Required, enum: text, voice |
| `question_index` | Required, integer >= 0, < message_history.length |
| `citizen_profile.land_area` | Optional, number > 0, max 2 decimals |
| `citizen_profile.land_unit` | Optional, enum: acres, hectares, guntha |
| `citizen_profile.annual_income` | Optional, integer > 0, max 999999999 |
| `confirmation` | Required, must be true |
| `status` | Required, enum: submitted, under_verification, approved, rejected, action_required, completed |
| `source` | Required, enum: citizen_reported, manual_update, official_portal |
| `issue_type` | Required, enum: rejected, delayed, document_issue, eligibility_dispute |

### 13.2 Cross-Field Validation

| Rule | Fields | Error |
|---|---|---|
| Session ownership | session_id (header) = session_id (body) | SESSION_MISMATCH |
| Application ownership | application.session_id = header session_id | SESSION_MISMATCH |
| Scheme active | scheme.is_active = true, effective dates valid | NOT_FOUND |
| Confirmation required | application.confirmation = true | VALIDATION_ERROR |

---

## 14. HTTP Status Codes

| Code | Usage |
|---|---|
| 200 | Successful GET, POST (non-create) |
| 201 | Successful resource creation (POST /session, POST /applications, POST /events) |
| 400 | Validation error (VALIDATION_ERROR) |
| 401 | Missing/invalid authentication (UNAUTHORIZED) |
| 403 | Authorization failure (SESSION_MISMATCH) |
| 404 | Resource not found (NOT_FOUND) |
| 409 | Conflict (duplicate application) (CONFLICT) |
| 410 | Session expired (SESSION_EXPIRED) |
| 422 | Semantic validation failed (UNPROCESSABLE_ENTITY) |
| 429 | Rate limited (RATE_LIMITED) |
| 500 | Internal server error (INTERNAL_ERROR) |
| 502 | External API error (EXTERNAL_API_ERROR) |
| 503 | Service unavailable (SERVICE_UNAVAILABLE) |

---

## 15. Pagination and Filtering

### 15.1 Pagination

- **Default page_size:** 20
- **Max page_size:** 100
- **Page numbering:** 1-based
- **Response includes:** total_items, total_pages, has_next, has_prev

### 15.2 Filtering

| Endpoint | Filter Parameters |
|---|---|
| `GET /schemes` | jurisdiction, category, is_active |
| `GET /applications` | status (repeatable) |
| `GET /grievances/guidance` | issue_type (required), scheme_id, application_id |

### 15.3 Sorting

| Endpoint | Sort Fields | Default |
|---|---|---|
| `GET /schemes` | created_at, scheme_name, effective_from | -created_at |
| `GET /applications` | created_at, status, scheme_name | -created_at |
| `GET /applications/{id}/events` | created_at | created_at |

---

## 16. Idempotency Where Required

### 16.1 Idempotent Endpoints

| Endpoint | Idempotency Key | Behavior |
|---|---|---|
| `POST /applications` | `X-Idempotency-Key` (optional) | Duplicate within 5 min returns existing |
| `POST /applications/{id}/events` | `X-Idempotency-Key` (optional) | Duplicate ignored |

### 16.2 Implementation

- Client generates UUID for idempotency key
- Server stores key with result for 24 hours
- Subsequent requests with same key return cached result

---

## 17. Rate Limiting Requirements

| Tier | Limit | Window | Scope |
|---|---|---|---|
| Anonymous | 30 req/min | Rolling | Per IP |
| Session | 60 req/min | Rolling | Per session_id |
| API Key | 1000 req/min | Rolling | Per api_key |
| BHASHINI calls | 10 req/min | Rolling | Per session_id |
| LLM calls | 20 req/min | Rolling | Per session_id |

**Headers Returned:**
- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`

---

## 18. Module-to-Module Communication

### 18.1 Internal API Calls

All inter-module communication uses the same HTTP API with `X-API-Key` authentication.

**M1 → M2 (Eligibility Evaluation):**
```http
POST /api/v1/eligibility/evaluate
X-API-Key: internal-key
X-Session-ID: <session-id>
Content-Type: application/json

{
  "citizen_profile": { ... },
  "scheme_id": "uuid"
}
```

**M1 → M3 (Application Creation):**
```http
POST /api/v1/applications
X-API-Key: internal-key
X-Session-ID: <session-id>
Content-Type: application/json

{
  "session_id": "uuid",
  "scheme_id": "uuid",
  "confirmation": true
}
```

**M3 → M2 (Scheme Details for Portal):**
```http
GET /api/v1/schemes/{id}
X-API-Key: internal-key
```

### 18.2 Event Notifications

Modules may emit events for loose coupling:

| Event | Publisher | Subscribers | Payload |
|---|---|---|---|
| `session.created` | M1 | M2, M3 | {session_id, language} |
| `conversation.completed` | M1 | M2 | {session_id, extracted_information} |
| `eligibility.evaluated` | M2 | M1, M3 | {session_id, scheme_id, result} |
| `application.created` | M3 | M1 | {session_id, application_id} |
| `application.status_changed` | M3 | M1 | {application_id, status, source} |

---

## 19. API Security

### 19.1 Transport Security

- **HTTPS mandatory** for all non-localhost environments
- **TLS 1.2+** required
- **HSTS** enabled in production

### 19.2 Input Security

- All inputs validated by Pydantic schemas
- SQL injection prevented by SQLAlchemy ORM
- XSS prevented by React auto-escaping
- No eval/deserialization of user input

### 19.3 API Key Management

- Keys stored in environment variables
- Rotated quarterly
- Scoped: `internal`, `extension`, `admin`
- Audit log on key usage

### 19.4 CORS Policy

```python
# Development
allow_origins = ["http://localhost:5173", "chrome-extension://*"]

# Production
allow_origins = ["https://ps26088.gov.in", "chrome-extension://<approved-id>"]
allow_credentials = True
allow_methods = ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
allow_headers = ["*"]
```

---

## 20. Mock API Requirements

### 20.1 Development Mock Server

- **Tool:** Prism / MSW (Mock Service Worker)
- **Location:** `frontend/mocks/handlers.ts`
- **Coverage:** All 14 endpoints
- **Scenarios:** Success, validation error, 410, 503, rate limit

### 20.2 Test Data

```typescript
// Mock session
const mockSession = {
  session_id: "test-session-uuid",
  language: "mr",
  conversation_status: "conversation",
  extracted_information: { land_area: 2, land_unit: "acres" },
  // ...
};

// Mock scheme
const mockScheme = {
  id: "test-scheme-uuid",
  scheme_id: "PMFBY-MH-2024",
  scheme_name: "PMFBY Maharashtra 2024",
  // ...
};
```

---

## 21. API Acceptance Criteria

| # | Criterion | Verification |
|---|---|---|
| 1 | All 14 endpoints respond with correct status codes | Automated contract tests |
| 2 | Request/response schemas match specification | Schema validation tests |
| 3 | Authentication works (session, API key) | Integration tests |
| 4 | Authorization enforced (ownership checks) | Integration tests |
| 5 | Error responses match format | Contract tests |
| 6 | Pagination works correctly | Integration tests |
| 7 | Filtering/sorting works | Integration tests |
| 8 | Rate limiting enforced | Load tests |
| 9 | Idempotency works for applications | Integration tests |
| 10 | CORS configured correctly | Browser tests |
| 11 | OpenAPI spec generated and valid | `GET /docs` returns spec |
| 12 | Mock server matches real API | Contract tests against mock |
| 13 | All error codes documented and used | Code review |
| 14 | Multilingual error messages work | Manual test with mr/en/hi |
| 15 | Session expiry returns 410 | Integration test |

---

## 22. OpenAPI Specification

The complete machine-readable OpenAPI 3.1 specification is maintained in:
- **File:** `docs/06-api/openapi.yaml`
- **Generated from:** FastAPI automatic generation + manual annotations
- **Served at:** `GET /docs` (Swagger UI), `GET /redoc` (ReDoc)

---

*End of API_CONTRACT.md*