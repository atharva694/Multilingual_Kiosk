# DATABASE CONTRACT

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** PROJECT_BASELINE.md, PRD.md, WORKFLOW_AND_BUSINESS_RULES.md, TECHNICAL_ARCHITECTURE.md, MODULE_BOUNDARIES.md, UI_UX_CONTRACT.md

---

## 1. Database Overview

### 1.1 Purpose

This document defines the exact structure, relationships, and constraints of the application's persistent data. It serves as the single source of truth for database schema, enabling frontend, backend, and module developers to work independently against agreed data specifications.

### 1.2 Database Technology

| Environment | Database | Version | Status |
|---|---|---|---|
| Development / MVP | SQLite | 3.45+ | CONFIRMED |
| Staging / Production | PostgreSQL | 15+ | CONFIRMED |

**ORM:** SQLAlchemy 2.0+ (CONFIRMED)
**Migration Tool:** Alembic (CONFIRMED)

### 1.3 Data Modelling Principles

1. **Module Ownership:** Each table has a single owning module; other modules access via API only
2. **JSONB for Flexibility:** Structured but variable data (extracted_information, eligibility_rules) uses JSONB
3. **Explicit Foreign Keys:** All relationships enforced at database level
4. **Audit Timestamps:** All tables have `created_at` and `updated_at`
5. **Soft Deletes:** No hard deletes; use `is_active` or status fields
6. **UUID Primary Keys:** All tables use UUID (gen_random_uuid() / uuid_generate_v4())
7. **Naming Convention:** snake_case for tables and columns

---

## 2. Entity Inventory

| Entity | Table | Owning Module | Description |
|---|---|---|---|
| Session | `sessions` | M1 | Anonymous conversation session |
| Message | `messages` | M1 | Individual conversation messages |
| Citizen Information | `citizen_information` | M1 | Structured citizen profile data |
| Scheme | `schemes` | M2 | Verified government/cooperative schemes |
| Source Record | `source_records` | M2 | Verification metadata for schemes |
| Application | `applications` | M3 | Citizen application journey record |
| Application Event | `application_events` | M3 | Status history and tracking events |

---

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    SESSION ||--o{ MESSAGE : contains
    SESSION ||--|| CITIZEN_INFORMATION : has
    SESSION ||--o{ APPLICATION : creates
    SCHEME ||--o{ ELIGIBILITY_RULE : defines
    SCHEME ||--o{ DOCUMENT_REQUIREMENT : requires
    SCHEME ||--|| SOURCE_RECORD : sourced_from
    APPLICATION ||--o{ APPLICATION_EVENT : tracks
    APPLICATION }|--|| SCHEME : for
    CITIZEN_INFORMATION ||--o{ DOCUMENT_STATUS : prepares
```

**Note:** `ELIGIBILITY_RULE`, `DOCUMENT_REQUIREMENT`, and `DOCUMENT_STATUS` are embedded as JSONB within their parent tables (`schemes.eligibility_rules`, `schemes.required_documents`, `applications.documents_prepared`).

---

## 4. Table Specifications

### 4.1 sessions

**Purpose:** Anonymous conversation session tracking  
**Owning Module:** M1 (Chatbot)  
**Access:** M1: RW, M2: R, M3: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Session identifier |
| language | VARCHAR(5) | NOT NULL | — | Language code: mr, en, hi |
| conversation_status | VARCHAR(30) | NOT NULL | 'welcome' | Current workflow state |
| extracted_information | JSONB | NOT NULL | '{}' | Structured citizen data from conversation |
| message_history | JSONB | NOT NULL | '[]' | Full conversation transcript |
| recommended_scheme_id | UUID | FK, NULLABLE | — | Reference to schemes.id |
| eligibility_result | JSONB | NULLABLE | — | Eligibility evaluation output |
| documents_prepared | JSONB | NOT NULL | '[]' | Document checklist status |
| application_id | UUID | FK, NULLABLE | — | Reference to applications.id |
| created_at | TIMESTAMPTZ | NOT NULL | now() | Session creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | Last activity timestamp |
| expires_at | TIMESTAMPTZ | NOT NULL | now() + interval '30 minutes' | Session expiry |

**conversation_status Values:**
- `welcome` - Language selection
- `conversation` - Active Q&A
- `information_review` - Citizen reviewing extracted data
- `service_recommendation` - Scheme matching in progress
- `document_preparation` - Document checklist
- `application_assistance` - Portal guidance
- `final_review` - Final confirmation
- `application_submitted` - Record created
- `status_tracking` - Ongoing monitoring
- `completed` - Final outcome reached
- `expired` - 30 min inactivity
- `abandoned` - Citizen cancelled

**Indexes:**
```sql
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
CREATE INDEX idx_sessions_language ON sessions(language);
CREATE INDEX idx_sessions_conversation_status ON sessions(conversation_status);
CREATE INDEX idx_sessions_recommended_scheme ON sessions(recommended_scheme_id);
CREATE INDEX idx_sessions_application ON sessions(application_id);
```

**Check Constraints:**
```sql
ALTER TABLE sessions ADD CONSTRAINT chk_language 
    CHECK (language IN ('mr', 'en', 'hi'));

ALTER TABLE sessions ADD CONSTRAINT chk_conversation_status 
    CHECK (conversation_status IN (
        'welcome', 'conversation', 'information_review', 'service_recommendation',
        'document_preparation', 'application_assistance', 'final_review',
        'application_submitted', 'status_tracking', 'completed', 'expired', 'abandoned'
    ));
```

---

### 4.2 messages

**Purpose:** Individual conversation messages  
**Owning Module:** M1 (Chatbot)  
**Access:** M1: RW, M2: R, M3: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Message identifier |
| session_id | UUID | FK, NOT NULL | — | Reference to sessions.id |
| role | VARCHAR(10) | NOT NULL | — | user, assistant, system |
| content | TEXT | NOT NULL | — | Message text |
| input_mode | VARCHAR(10) | NOT NULL | 'text' | text, voice |
| extracted_data | JSONB | NULLABLE | — | Structured data extracted from this message |
| timestamp | TIMESTAMPTZ | NOT NULL | now() | Message timestamp |

**Indexes:**
```sql
CREATE INDEX idx_messages_session_timestamp ON messages(session_id, timestamp);
CREATE INDEX idx_messages_session_role ON messages(session_id, role);
```

**Check Constraints:**
```sql
ALTER TABLE messages ADD CONSTRAINT chk_role 
    CHECK (role IN ('user', 'assistant', 'system'));

ALTER TABLE messages ADD CONSTRAINT chk_input_mode 
    CHECK (input_mode IN ('text', 'voice'));
```

**Foreign Key:**
```sql
ALTER TABLE messages ADD CONSTRAINT fk_messages_session 
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE;
```

---

### 4.3 citizen_information

**Purpose:** Structured citizen profile data  
**Owning Module:** M1 (Chatbot)  
**Access:** M1: RW, M2: R, M3: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Profile identifier |
| session_id | UUID | FK, UNIQUE, NOT NULL | — | Reference to sessions.id |
| land_area | DECIMAL(10,2) | NULLABLE | — | Land area value |
| land_unit | VARCHAR(10) | NULLABLE | — | acres, hectares, guntha |
| crop | VARCHAR(50) | NULLABLE | — | Crop name |
| district | VARCHAR(50) | NULLABLE | — | District name |
| village | VARCHAR(100) | NULLABLE | — | Village name |
| annual_income | INTEGER | NULLABLE | — | Annual income in rupees |
| crop_damage | BOOLEAN | NULLABLE | — | Crop damage occurred |
| existing_insurance | BOOLEAN | NULLABLE | — | Already has crop insurance |
| aadhaar_last4 | VARCHAR(4) | NULLABLE | — | Last 4 digits for display only |
| consent_given | BOOLEAN | NOT NULL | false | Explicit consent for data storage |
| created_at | TIMESTAMPTZ | NOT NULL | now() | Profile creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | Last update timestamp |

**Indexes:**
```sql
CREATE INDEX idx_citizen_session ON citizen_information(session_id);
```

**Check Constraints:**
```sql
ALTER TABLE citizen_information ADD CONSTRAINT chk_land_unit 
    CHECK (land_unit IS NULL OR land_unit IN ('acres', 'hectares', 'guntha'));

ALTER TABLE citizen_information ADD CONSTRAINT chk_land_area_positive 
    CHECK (land_area IS NULL OR land_area > 0);

ALTER TABLE citizen_information ADD CONSTRAINT chk_annual_income_positive 
    CHECK (annual_income IS NULL OR annual_income > 0);

ALTER TABLE citizen_information ADD CONSTRAINT chk_aadhaar_last4 
    CHECK (aadhaar_last4 IS NULL OR aadhaar_last4 ~ '^\d{4}$');
```

**Foreign Key:**
```sql
ALTER TABLE citizen_information ADD CONSTRAINT fk_citizen_session 
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE;
```

---

### 4.4 schemes

**Purpose:** Verified government/cooperative scheme records  
**Owning Module:** M2 (Scheme Intelligence)  
**Access:** M2: RW, M1: R, M3: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Internal identifier |
| scheme_id | VARCHAR(50) | UNIQUE, NOT NULL | — | Human-readable scheme ID |
| scheme_name | VARCHAR(200) | NOT NULL | — | Official scheme name |
| category | VARCHAR(50) | NOT NULL | — | agriculture, insurance, cooperative, etc. |
| description | TEXT | NOT NULL | — | Verified description |
| eligibility_rules | JSONB | NOT NULL | — | Structured eligibility criteria |
| required_documents | JSONB | NOT NULL | — | Document requirements |
| application_url | VARCHAR(500) | NOT NULL | — | Official portal URL |
| source_url | VARCHAR(500) | NOT NULL | — | Verification source URL |
| effective_from | DATE | NOT NULL | — | Rule validity start |
| effective_until | DATE | NULLABLE | — | Rule validity end (if applicable) |
| last_verified_at | TIMESTAMPTZ | NOT NULL | — | Last verification timestamp |
| jurisdiction | VARCHAR(100) | NOT NULL | — | Applicable location (e.g., Maharashtra) |
| is_active | BOOLEAN | NOT NULL | true | Active status |
| created_at | TIMESTAMPTZ | NOT NULL | now() | Record creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | Last update timestamp |

**Indexes:**
```sql
CREATE INDEX idx_schemes_jurisdiction_active ON schemes(jurisdiction, is_active);
CREATE INDEX idx_schemes_category ON schemes(category);
CREATE INDEX idx_schemes_effective ON schemes(effective_from, effective_until);
CREATE INDEX idx_schemes_scheme_id ON schemes(scheme_id);
```

**Check Constraints:**
```sql
ALTER TABLE schemes ADD CONSTRAINT chk_category 
    CHECK (category IN ('agriculture', 'insurance', 'cooperative', 'financial_literacy', 'government_service', 'grievance', 'other'));

ALTER TABLE schemes ADD CONSTRAINT chk_effective_dates 
    CHECK (effective_until IS NULL OR effective_until >= effective_from);

ALTER TABLE schemes ADD CONSTRAINT chk_scheme_id_format 
    CHECK (scheme_id ~ '^[A-Z0-9_-]+$');
```

**Foreign Key:**
```sql
-- Self-referential for source_records handled in source_records table
```

---

### 4.5 source_records

**Purpose:** Verification metadata for schemes  
**Owning Module:** M2 (Scheme Intelligence)  
**Access:** M2: RW, M1: R, M3: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Source record identifier |
| scheme_id | UUID | FK, NOT NULL | — | Reference to schemes.id |
| source_type | VARCHAR(30) | NOT NULL | — | government_portal, pdf, api, gazette, notification |
| source_url | VARCHAR(500) | NOT NULL | — | Source document URL |
| verified_by | VARCHAR(100) | NOT NULL | — | Verifier name/ID |
| verified_at | TIMESTAMPTZ | NOT NULL | — | Verification timestamp |
| notes | TEXT | NULLABLE | — | Additional verification notes |
| created_at | TIMESTAMPTZ | NOT NULL | now() | Record creation timestamp |

**Indexes:**
```sql
CREATE INDEX idx_source_records_scheme ON source_records(scheme_id);
CREATE INDEX idx_source_records_verified_at ON source_records(verified_at);
```

**Check Constraints:**
```sql
ALTER TABLE source_records ADD CONSTRAINT chk_source_type 
    CHECK (source_type IN ('government_portal', 'pdf', 'api', 'gazette', 'notification', 'other'));
```

**Foreign Key:**
```sql
ALTER TABLE source_records ADD CONSTRAINT fk_source_scheme 
    FOREIGN KEY (scheme_id) REFERENCES schemes(id) ON DELETE CASCADE;
```

---

### 4.6 applications

**Purpose:** Citizen application journey records  
**Owning Module:** M3 (Application Assistance)  
**Access:** M3: RW, M1: R, M2: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Internal identifier |
| application_id | VARCHAR(30) | UNIQUE, NOT NULL | — | Human-readable: APP-YYYYMMDD-XXXX |
| session_id | UUID | FK, NOT NULL | — | Reference to sessions.id |
| scheme_id | UUID | FK, NOT NULL | — | Reference to schemes.id |
| citizen_profile_snapshot | JSONB | NOT NULL | — | Frozen citizen data at submission |
| documents_prepared | JSONB | NOT NULL | — | Document status at submission |
| portal_url | VARCHAR(500) | NOT NULL | — | Official portal URL used |
| portal_reference_number | VARCHAR(100) | NULLABLE | — | Reference from official portal |
| status | VARCHAR(30) | NOT NULL | 'submitted' | Current application status |
| next_action | VARCHAR(200) | NULLABLE | — | Next required action |
| status_source | VARCHAR(20) | NOT NULL | 'citizen_reported' | citizen_reported, manual_update, official_portal |
| created_at | TIMESTAMPTZ | NOT NULL | now() | Application creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | Last update timestamp |

**Indexes:**
```sql
CREATE INDEX idx_applications_session ON applications(session_id);
CREATE INDEX idx_applications_scheme ON applications(scheme_id);
CREATE INDEX idx_applications_status ON applications(status);
CREATE INDEX idx_applications_application_id ON applications(application_id);
CREATE INDEX idx_applications_created_at ON applications(created_at);
```

**Check Constraints:**
```sql
ALTER TABLE applications ADD CONSTRAINT chk_status 
    CHECK (status IN ('submitted', 'under_verification', 'approved', 'rejected', 'action_required', 'completed'));

ALTER TABLE applications ADD CONSTRAINT chk_status_source 
    CHECK (status_source IN ('citizen_reported', 'manual_update', 'official_portal'));

ALTER TABLE applications ADD CONSTRAINT chk_application_id_format 
    CHECK (application_id ~ '^APP-\d{8}-\w{4}$');
```

**Foreign Keys:**
```sql
ALTER TABLE applications ADD CONSTRAINT fk_application_session 
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE RESTRICT;

ALTER TABLE applications ADD CONSTRAINT fk_application_scheme 
    FOREIGN KEY (scheme_id) REFERENCES schemes(id) ON DELETE RESTRICT;
```

---

### 4.7 application_events

**Purpose:** Application status history and tracking events  
**Owning Module:** M3 (Application Assistance)  
**Access:** M3: RW, M1: R, M2: R

| Column | Type | Constraints | Default | Description |
|---|---|---|---|---|
| id | UUID | PK, NOT NULL | gen_random_uuid() | Event identifier |
| application_id | UUID | FK, NOT NULL | — | Reference to applications.id |
| status | VARCHAR(30) | NOT NULL | — | Status at this event |
| description | TEXT | NULLABLE | — | Event description |
| source | VARCHAR(20) | NOT NULL | — | citizen_reported, manual_update, official_portal |
| metadata | JSONB | NULLABLE | — | Additional context (officer name, document ref, etc.) |
| created_at | TIMESTAMPTZ | NOT NULL | now() | Event timestamp |

**Indexes:**
```sql
CREATE INDEX idx_application_events_application ON application_events(application_id, created_at);
CREATE INDEX idx_application_events_status ON application_events(status);
```

**Check Constraints:**
```sql
ALTER TABLE application_events ADD CONSTRAINT chk_event_status 
    CHECK (status IN ('submitted', 'under_verification', 'approved', 'rejected', 'action_required', 'completed'));

ALTER TABLE application_events ADD CONSTRAINT chk_event_source 
    CHECK (source IN ('citizen_reported', 'manual_update', 'official_portal'));
```

**Foreign Key:**
```sql
ALTER TABLE application_events ADD CONSTRAINT fk_event_application 
    FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
```

---

## 5. Column Specifications Summary

### 5.1 JSONB Column Structures

#### sessions.extracted_information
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

#### sessions.message_history
```json
[
  {
    "role": "assistant",
    "content": "किती जमीन आहे?",
    "timestamp": "2026-12-04T10:00:00Z",
    "extracted_data": null
  },
  {
    "role": "user",
    "content": "दोन एकर",
    "timestamp": "2026-12-04T10:00:15Z",
    "extracted_data": {"land_area": 2.0, "land_unit": "acres"}
  }
]
```

#### sessions.eligibility_result
```json
{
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
  "evaluated_at": "2026-12-04T10:05:00Z"
}
```

#### sessions.documents_prepared
```json
[
  {
    "document_id": "aadhaar",
    "name": "Aadhaar Card",
    "status": "have",
    "mandatory": true,
    "citizen_confirmed": true
  },
  {
    "document_id": "land_record",
    "name": "Land Record (7/12 Extract)",
    "status": "missing",
    "mandatory": true,
    "citizen_confirmed": false,
    "guidance": "Obtain from Talathi office or mahabhulekh.maharashtra.gov.in"
  }
]
```

#### schemes.eligibility_rules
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
    },
    {
      "criterion_id": "farmer_category",
      "field": "annual_income",
      "operator": "<=",
      "value": 300000,
      "mandatory": false,
      "description": "Small/marginal farmer priority (income <= 3 lakh)"
    }
  ]
}
```

#### schemes.required_documents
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
    },
    {
      "document_id": "land_record",
      "name": "Land Record (7/12 Extract)",
      "description": "Proof of land ownership",
      "mandatory": true,
      "obtaining_guidance": "Obtain from Talathi office or mahabhulekh.maharashtra.gov.in",
      "source_reference": "Maharashtra Revenue Department"
    },
    {
      "document_id": "bank_passbook",
      "name": "Bank Passbook",
      "description": "Bank account details for premium payment",
      "mandatory": true,
      "obtaining_guidance": "Any nationalized bank passbook with IFSC",
      "source_reference": "PMFBY Guidelines"
    }
  ]
}
```

#### applications.citizen_profile_snapshot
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

#### applications.documents_prepared
```json
[
  {
    "document_id": "aadhaar",
    "name": "Aadhaar Card",
    "status": "have",
    "mandatory": true,
    "citizen_confirmed": true
  },
  {
    "document_id": "land_record",
    "name": "Land Record (7/12 Extract)",
    "status": "have",
    "mandatory": true,
    "citizen_confirmed": true
  },
  {
    "document_id": "bank_passbook",
    "name": "Bank Passbook",
    "status": "missing",
    "mandatory": true,
    "citizen_confirmed": false
  }
]
```

#### application_events.metadata
```json
{
  "officer_name": "Patil Sir",
  "office": "Taluka Agriculture Office, Pune",
  "document_reference": "DOC-2026-001234",
  "follow_up_date": "2026-12-15"
}
```

---

## 6. Primary Keys and Foreign Keys

### 6.1 Primary Keys

All tables use UUID primary keys generated by the database:
- SQLite: `uuid()` extension or application-generated
- PostgreSQL: `gen_random_uuid()` (pgcrypto) or `uuid_generate_v4()` (uuid-ossp)

### 6.2 Foreign Key Relationships

| Child Table | Child Column | Parent Table | Parent Column | On Delete | On Update |
|---|---|---|---|---|---|
| messages | session_id | sessions | id | CASCADE | CASCADE |
| citizen_information | session_id | sessions | id | CASCADE | CASCADE |
| sessions | recommended_scheme_id | schemes | id | SET NULL | CASCADE |
| sessions | application_id | applications | id | SET NULL | CASCADE |
| source_records | scheme_id | schemes | id | CASCADE | CASCADE |
| applications | session_id | sessions | id | RESTRICT | CASCADE |
| applications | scheme_id | schemes | id | RESTRICT | CASCADE |
| application_events | application_id | applications | id | CASCADE | CASCADE |

**Note:** `RESTRICT` on applications prevents orphaned applications; sessions can be deleted only if no applications exist.

---

## 7. Unique Constraints

| Table | Constraint Name | Columns | Purpose |
|---|---|---|---|
| sessions | pk_sessions | id | Primary key |
| sessions | uq_sessions_recommended_scheme | recommended_scheme_id | One scheme per session (nullable) |
| messages | pk_messages | id | Primary key |
| citizen_information | pk_citizen_info | id | Primary key |
| citizen_information | uq_citizen_session | session_id | One profile per session |
| schemes | pk_schemes | id | Primary key |
| schemes | uq_schemes_scheme_id | scheme_id | Human-readable unique ID |
| source_records | pk_source_records | id | Primary key |
| applications | pk_applications | id | Primary key |
| applications | uq_applications_application_id | application_id | Human-readable unique ID |
| application_events | pk_application_events | id | Primary key |

---

## 8. Check Constraints

| Table | Constraint | Condition |
|---|---|---|
| sessions | chk_language | language IN ('mr', 'en', 'hi') |
| sessions | chk_conversation_status | Valid status enum |
| messages | chk_role | role IN ('user', 'assistant', 'system') |
| messages | chk_input_mode | input_mode IN ('text', 'voice') |
| citizen_information | chk_land_unit | land_unit IN ('acres', 'hectares', 'guntha') |
| citizen_information | chk_land_area_positive | land_area > 0 |
| citizen_information | chk_annual_income_positive | annual_income > 0 |
| citizen_information | chk_aadhaar_last4 | aadhaar_last4 ~ '^\d{4}$' |
| schemes | chk_category | Valid category enum |
| schemes | chk_effective_dates | effective_until >= effective_from |
| schemes | chk_scheme_id_format | scheme_id ~ '^[A-Z0-9_-]+$' |
| source_records | chk_source_type | Valid source_type enum |
| applications | chk_status | Valid status enum |
| applications | chk_status_source | Valid status_source enum |
| applications | chk_application_id_format | application_id ~ '^APP-\d{8}-\w{4}$' |
| application_events | chk_event_status | Valid status enum |
| application_events | chk_event_source | Valid source enum |

---

## 9. Default Values

| Table | Column | Default |
|---|---|---|
| sessions | id | gen_random_uuid() |
| sessions | conversation_status | 'welcome' |
| sessions | extracted_information | '{}' |
| sessions | message_history | '[]' |
| sessions | documents_prepared | '[]' |
| sessions | created_at | now() |
| sessions | updated_at | now() |
| sessions | expires_at | now() + interval '30 minutes' |
| messages | id | gen_random_uuid() |
| messages | timestamp | now() |
| citizen_information | id | gen_random_uuid() |
| citizen_information | consent_given | false |
| citizen_information | created_at | now() |
| citizen_information | updated_at | now() |
| schemes | id | gen_random_uuid() |
| schemes | is_active | true |
| schemes | created_at | now() |
| schemes | updated_at | now() |
| source_records | id | gen_random_uuid() |
| source_records | created_at | now() |
| applications | id | gen_random_uuid() |
| applications | status | 'submitted' |
| applications | status_source | 'citizen_reported' |
| applications | created_at | now() |
| applications | updated_at | now() |
| application_events | id | gen_random_uuid() |
| application_events | created_at | now() |

---

## 10. Indexing Strategy

### 10.1 Query Patterns and Indexes

| Query Pattern | Table | Index | Columns |
|---|---|---|---|
| Session cleanup job | sessions | idx_sessions_expires_at | expires_at |
| Language-based queries | sessions | idx_sessions_language | language |
| Status-based session queries | sessions | idx_sessions_conversation_status | conversation_status |
| Session → scheme lookup | sessions | idx_sessions_recommended_scheme | recommended_scheme_id |
| Session → application lookup | sessions | idx_sessions_application | application_id |
| Conversation history | messages | idx_messages_session_timestamp | session_id, timestamp |
| Session messages by role | messages | idx_messages_session_role | session_id, role |
| Citizen profile lookup | citizen_information | idx_citizen_session | session_id |
| Active schemes by jurisdiction | schemes | idx_schemes_jurisdiction_active | jurisdiction, is_active |
| Schemes by category | schemes | idx_schemes_category | category |
| Scheme validity period | schemes | idx_schemes_effective | effective_from, effective_until |
| Scheme by human ID | schemes | idx_schemes_scheme_id | scheme_id |
| Source records by scheme | source_records | idx_source_records_scheme | scheme_id |
| Source records by date | source_records | idx_source_records_verified_at | verified_at |
| Applications by session | applications | idx_applications_session | session_id |
| Applications by scheme | applications | idx_applications_scheme | scheme_id |
| Applications by status | applications | idx_applications_status | status |
| Application by human ID | applications | idx_applications_application_id | application_id |
| Applications by date | applications | idx_applications_created_at | created_at |
| Application timeline | application_events | idx_application_events_application | application_id, created_at |
| Events by status | application_events | idx_application_events_status | status |

### 10.2 Partial Indexes (PostgreSQL)

```sql
-- Only index active sessions for faster lookups
CREATE INDEX idx_sessions_active ON sessions(id) 
    WHERE conversation_status NOT IN ('expired', 'abandoned', 'completed');

-- Only index active schemes
CREATE INDEX idx_schemes_active ON schemes(id) 
    WHERE is_active = true AND (effective_until IS NULL OR effective_until >= CURRENT_DATE);
```

---

## 11. Data Ownership by Module

| Table | Owner | Readers | Writers | Notes |
|---|---|---|---|---|
| sessions | M1 | M1, M2, M3 | M1 | M2/M3 read via API only |
| messages | M1 | M1, M2, M3 | M1 | M2/M3 read via API only |
| citizen_information | M1 | M1, M2, M3 | M1 | M2/M3 read via API only |
| schemes | M2 | M1, M2, M3 | M2 | M1/M3 read via API only |
| source_records | M2 | M1, M2, M3 | M2 | M1/M3 read via API only |
| applications | M3 | M1, M2, M3 | M3 | M1/M2 read via API only |
| application_events | M3 | M1, M2, M3 | M3 | M1/M2 read via API only |

**Enforcement:** Database-level permissions not used (SQLite limitation). Enforced by:
- Module boundary rules in MODULE_BOUNDARIES.md
- Code review
- API-only access pattern

---

## 12. Data Validation Rules

### 12.1 Application-Level Validation (Pydantic Schemas)

All data validated at API layer before database write:

| Field | Validation |
|---|---|
| language | Enum: mr, en, hi |
| conversation_status | Enum: 11 valid states |
| role | Enum: user, assistant, system |
| input_mode | Enum: text, voice |
| land_unit | Enum: acres, hectares, guntha |
| land_area | Positive decimal, max 2 decimal places |
| annual_income | Positive integer, max 999999999 |
| aadhaar_last4 | Regex: ^\d{4}$ |
| scheme_id | Regex: ^[A-Z0-9_-]+$ |
| category | Enum: 7 valid categories |
| source_type | Enum: 6 valid types |
| status (application) | Enum: 6 valid states |
| status_source | Enum: 3 valid sources |
| application_id | Regex: ^APP-\d{8}-\w{4}$ |

### 12.2 Database-Level Validation (Check Constraints)

All check constraints defined in Sections 4-8 enforced at database level.

### 12.3 Business Rule Validation

| Rule | Implementation |
|---|---|
| BR-007: Verified rules only | SchemeService validates source_url, last_verified_at on create/update |
| BR-009: Source citation required | Scheme schema requires source_url, last_verified_at |
| BR-010: Expired schemes hidden | Query filter: effective_until IS NULL OR effective_until >= CURRENT_DATE |
| BR-013: No auto-submit | Application creation requires explicit confirmation flag |
| BR-014: Explicit confirmation | FinalReviewPage requires checkbox checked |
| BR-016: Reference number tracking | portal_reference_number stored when provided |
| BR-017: Status source transparency | status_source required on all status events |
| BR-019: Minimal data collection | Only journey-relevant fields in citizen_information |
| BR-021: No sensitive identifiers | aadhaar_last4 only; full Aadhaar never stored |

---

## 13. Data Lifecycle

### 13.1 Session Lifecycle

```
CREATE (WF-001) → ACTIVE (conversation) → EXPIRED (30 min inactivity)
                                    ↓
                              ABANDONED (citizen cancel)
                                    ↓
                              COMPLETED (application submitted)
```

**Retention:**
- Active sessions: 30 minutes from last activity
- Completed sessions: 90 days (for application reference)
- Expired/Abandoned: 7 days (analytics), then hard delete

### 13.2 Application Lifecycle

```
CREATED (submitted) → UNDER_VERIFICATION → APPROVED/REJECTED
                           ↓
                      ACTION_REQUIRED → UNDER_VERIFICATION
                           ↓
                      COMPLETED (final outcome)
```

**Retention:**
- Applications: 7 years (government record retention)
- Events: Same as parent application
- Citizen profile snapshot: Same as application

### 13.3 Scheme Data Lifecycle

```
CREATED (verified) → ACTIVE → EXPIRED (effective_until passed)
                           ↓
                      INACTIVE (superseded)
```

**Retention:**
- Active schemes: Indefinite
- Expired/Inactive: 3 years for audit trail
- Source records: Same as scheme

---

## 14. Audit and Timestamp Requirements

### 14.1 Mandatory Timestamps

| Table | created_at | updated_at | Additional |
|---|---|---|---|
| sessions | ✅ | ✅ | expires_at |
| messages | ✅ | ❌ | timestamp |
| citizen_information | ✅ | ✅ | — |
| schemes | ✅ | ✅ | effective_from, effective_until, last_verified_at |
| source_records | ✅ | ❌ | verified_at |
| applications | ✅ | ✅ | — |
| application_events | ✅ | ❌ | — |

### 14.2 Updated_at Maintenance

- **Application responsibility:** All UPDATE statements must set `updated_at = now()`
- **SQLAlchemy:** Use `@event.listens_for` or `onupdate=func.now()`
- **Triggers (PostgreSQL):** Optional trigger for safety

```sql
-- PostgreSQL trigger for updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_sessions_updated_at BEFORE UPDATE ON sessions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
-- Repeat for other tables
```

---

## 15. Data Retention and Deletion

### 15.1 Retention Periods

| Data Type | Retention | Deletion Method |
|---|---|---|
| Active sessions | 30 min inactivity | Soft delete (status=expired) |
| Completed sessions | 90 days | Hard delete (cascade) |
| Applications | 7 years | Archive (status=completed) |
| Application events | 7 years | Archive with application |
| Scheme records | Indefinite (active) | Soft delete (is_active=false) |
| Expired schemes | 3 years | Hard delete |
| Source records | 3 years after scheme expiry | Hard delete |

### 15.2 Deletion Policies

- **Soft delete preferred:** Use status flags (is_active, conversation_status)
- **Hard delete only:** After retention period, via scheduled job
- **Cascade rules:** Defined in FK constraints (Section 6.2)
- **GDPR/Privacy:** Citizen can request deletion → anonymize citizen_information, keep application record

### 15.3 Anonymization Procedure

```sql
-- On citizen deletion request:
UPDATE citizen_information SET
    land_area = NULL,
    land_unit = NULL,
    crop = NULL,
    district = NULL,
    village = NULL,
    annual_income = NULL,
    crop_damage = NULL,
    existing_insurance = NULL,
    aadhaar_last4 = NULL,
    consent_given = false
WHERE session_id = ?;

UPDATE sessions SET
    extracted_information = '{}',
    message_history = '[]'
WHERE id = ?;
```

---

## 16. Sensitive Data Handling

### 16.1 Data Classification

| Classification | Tables/Columns | Protection |
|---|---|---|
| **Public** | schemes.*, source_records.* | No special protection |
| **Internal** | sessions.conversation_status, applications.status | API authentication |
| **PII (Minimal)** | citizen_information.*, sessions.extracted_information | Encryption at rest (PostgreSQL), minimal collection |
| **Sensitive** | aadhaar_last4 | Display only, never full number |

### 16.2 Encryption Requirements

| Environment | At Rest | In Transit |
|---|---|---|
| Development (SQLite) | None (file permissions) | HTTPS (localhost) |
| Staging (PostgreSQL) | pgcrypto column encryption | TLS 1.2+ |
| Production (PostgreSQL) | Transparent Data Encryption | TLS 1.3, mTLS for internal |

### 16.3 Key Management

- **Development:** Not applicable
- **Staging/Production:** AWS KMS / HashiCorp Vault / Azure Key Vault
- **Rotation:** Annual for data encryption keys

---

## 17. Migration Rules

### 17.1 Migration Process

1. **Developer creates migration:** `alembic revision --autogenerate -m "description"`
2. **Review generated script:** Verify no data loss, correct constraints
3. **Test migration:** Apply to development database, run tests
4. **Code review:** Required for all migrations
5. **Deploy:** Apply in staging, then production

### 17.2 Migration Rules

| Rule | Description |
|---|---|
| **No destructive changes** | Never DROP COLUMN or DROP TABLE in production without 2-phase approach |
| **Backward compatible** | New columns must be nullable or have defaults |
| **Data migrations separate** | Schema changes and data changes in separate migrations |
| **Rollback tested** | Every migration must have working downgrade() |
| **Naming convention** | `YYYYMMDD_HHMM_description.py` |
| **Single transaction** | Each migration runs in single transaction (PostgreSQL) |

### 17.3 Example Migration Pattern

```python
# Add new column (safe)
def upgrade():
    op.add_column('sessions', sa.Column('kiosk_mode', sa.Boolean(), 
        nullable=False, server_default='false'))

def downgrade():
    op.drop_column('sessions', 'kiosk_mode')

# Rename column (2-phase)
# Phase 1: Add new, copy data
def upgrade():
    op.add_column('schemes', sa.Column('scheme_code', sa.String(50)))
    op.execute('UPDATE schemes SET scheme_code = scheme_id')
    op.alter_column('schemes', 'scheme_code', nullable=False)
    op.create_unique_constraint('uq_schemes_scheme_code', 'schemes', ['scheme_code'])

# Phase 2: Drop old (separate migration after deploy)
```

---

## 18. Database Acceptance Criteria

| # | Criterion | Verification |
|---|---|---|
| 1 | All tables created with correct columns, types, constraints | Schema inspection |
| 2 | All foreign keys enforce referential integrity | Insert invalid FK → error |
| 3 | All check constraints enforce valid values | Insert invalid enum → error |
| 4 | All unique constraints prevent duplicates | Insert duplicate → error |
| 5 | All indexes exist for query patterns | EXPLAIN ANALYZE shows index scan |
| 6 | JSONB columns accept valid structures | Insert valid JSON → success |
| 7 | JSONB columns reject invalid structures | Insert invalid JSON → error (PostgreSQL) |
| 8 | Timestamps auto-populate on insert | Insert row → created_at set |
| 9 | updated_at updates on modification | Update row → updated_at changes |
| 10 | Cascade deletes work correctly | Delete session → messages deleted |
| 11 | RESTRICT prevents orphaned applications | Delete session with app → error |
| 12 | Migration applies cleanly | `alembic upgrade head` → success |
| 13 | Migration rolls back cleanly | `alembic downgrade -1` → success |
| 14 | Seed data loads correctly | `python -m app.data.seed` → success |
| 15 | Module ownership enforced | Code review: no cross-module table access |

---

## 19. Seed Data Requirements

### 19.1 Minimum Seed Data for MVP

```python
# backend/app/data/seed.py
SCHEMES = [
    {
        "scheme_id": "PMFBY-MH-2024",
        "scheme_name": "Pradhan Mantri Fasal Bima Yojana - Maharashtra 2024",
        "category": "insurance",
        "description": "Crop insurance scheme for farmers in Maharashtra",
        "eligibility_rules": { ... },  # As defined in Section 5.1
        "required_documents": { ... },  # As defined in Section 5.1
        "application_url": "https://pmfby.gov.in",
        "source_url": "https://pmfby.gov.in/guidelines",
        "effective_from": "2024-01-01",
        "effective_until": "2025-12-31",
        "last_verified_at": "2026-11-15",
        "jurisdiction": "Maharashtra",
        "is_active": True
    }
]
```

### 19.2 Verification Checklist for Seed Data

- [ ] Every scheme has source_url and last_verified_at
- [ ] eligibility_rules follow defined JSON structure
- [ ] required_documents follow defined JSON structure
- [ ] effective_from <= effective_until (if set)
- [ ] jurisdiction matches target deployment
- [ ] scheme_id follows format convention
- [ ] category is from approved enum

---

## 20. Performance Considerations

### 20.1 Query Optimization

| Query | Optimization |
|---|---|
| Session by ID | PK index (automatic) |
| Messages by session | Composite index (session_id, timestamp) |
| Active schemes by jurisdiction | Partial index (jurisdiction, is_active) WHERE is_active |
| Applications by session | Index (session_id) |
| Application timeline | Composite index (application_id, created_at) |

### 20.2 SQLite Limitations (MVP)

- Single writer at a time (WAL mode helps)
- No partial indexes
- JSONB → JSON (SQLite JSON1 extension)
- No concurrent schema changes

### 20.3 PostgreSQL Optimizations (Production)

- Connection pooling (PgBouncer)
- Read replicas for reporting
- Partitioning for application_events (by month)
- Materialized views for analytics

---

*End of DATABASE_CONTRACT.md*