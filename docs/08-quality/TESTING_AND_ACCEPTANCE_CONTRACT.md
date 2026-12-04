# TESTING AND ACCEPTANCE CONTRACT

> **Document Information**
> - **Project:** Multilingual Cooperative Governance & Legal Assistance Chatbot
> - **Problem Statement ID:** SIH26088
> - **Version:** 1.0
> - **Status:** DRAFT
> - **Dependencies:** All previous contract documents

---

## 1. Quality Objectives

| Objective | Target | Measurement |
|---|---|---|
| **Functional Correctness** | All FRs verified | 100% acceptance criteria pass |
| **Reliability** | Zero critical defects in MVP | Defect tracking |
| **Usability** | Citizen completes journey unassisted | UAT with 5+ citizens |
| **Accessibility** | WCAG 2.1 AA compliance | Automated + manual audit |
| **Performance** | Response times within targets | Load testing |
| **Security** | No high/critical vulnerabilities | Security scan |
| **Maintainability** | Code coverage >80% | Coverage reports |

---

## 2. Testing Strategy

### 2.1 Test Pyramid

```
                    ┌─────────────┐
                    │   E2E Tests │  ← Few, high-value journeys
                    │   (10%)     │
               ┌────┴────────────┴────┐
               │  Integration Tests  │  ← Module boundaries, API contracts
               │     (30%)           │
        ┌──────┴────────────────────┴──────┐
        │        Unit Tests               │  ← Services, utilities, components
        │        (60%)                    │
        └─────────────────────────────────┘
```

### 2.2 Test Levels

| Level | Scope | Tools | Responsibility |
|---|---|---|---|
| **Unit** | Individual functions, components | Vitest (frontend), pytest (backend) | Module owners |
| **Component** | React components, API endpoints | Vitest + React Testing Library, pytest + TestClient | Module owners |
| **API Contract** | Request/response schemas | Schemathesis, Pact | Module owners + QA |
| **Integration** | Cross-module workflows | pytest, Playwright | QA + Module owners |
| **E2E** | Complete citizen journeys | Playwright | QA |
| **Accessibility** | WCAG 2.1 AA | axe-core, manual | QA |
| **Performance** | Latency, throughput | k6, Lighthouse | QA |
| **Security** | Vulnerabilities | OWASP ZAP, bandit | QA |

### 2.3 Test Environments

| Environment | Purpose | Data |
|---|---|---|
| **Local** | Developer testing | Synthetic, seeded |
| **CI/CD** | Automated gates | Synthetic, fixtures |
| **Staging** | Integration, UAT | Anonymized production-like |
| **Production** | Monitoring, canary | Real (read-only for tests) |

---

## 3. Test Environment Requirements

### 3.1 Local Development
- Node.js 18+, Python 3.11+
- SQLite database (auto-created)
- Mock BHASHINI/LLM (MSW/Prism)
- Chrome/Edge for extension testing

### 3.2 CI/CD Pipeline
```yaml
# .github/workflows/test.yml
stages:
  - lint: ESLint, Ruff, mypy
  - unit: Vitest, pytest --cov
  - contract: Schemathesis against openapi.yaml
  - integration: pytest -m integration
  - build: Vite build, Docker build
  - e2e: Playwright (staging)
  - accessibility: axe-core (staging)
  - security: bandit, OWASP ZAP (staging)
```

### 3.3 Staging
- PostgreSQL 15
- Real BHASHINI sandbox (if available)
- Real LLM provider (test quota)
- Deployed extension (unlisted Chrome Web Store)

---

## 4. Unit Testing

### 4.1 Frontend (Vitest + React Testing Library)

**Coverage Target:** >80% for services, hooks, utilities

| Test File | Target | Key Scenarios |
|---|---|---|
| `useConversation.test.js` | Hook | State transitions, message handling, correction |
| `useSpeech.test.js` | Hook | Recording, transcript, TTS playback, errors |
| `extractionService.test.js` | Service | Marathi/English/Hindi inputs, edge cases |
| `questionService.test.js` | Service | All conversation states, scheme requirements |
| `api.test.js` | Service | Interceptors, auth, error handling |
| `Button.test.jsx` | Component | Variants, states, accessibility |
| `QuestionCard.test.jsx` | Component | Loading, voice, text display |
| `DocumentCard.test.jsx` | Component | Status icons, toggle, guidance |

**Example Unit Test:**
```javascript
// frontend/src/hooks/__tests__/useConversation.test.js
import { renderHook, act } from '@testing-library/react';
import { useConversation } from '../useConversation';

describe('useConversation', () => {
  it('transitions from conversation to review when sufficient info', async () => {
    const { result } = renderHook(() => useConversation());
    
    await act(async () => {
      await result.current.sendMessage('दोन एकर', 'text');
      await result.current.sendMessage('सोयाबीन', 'text');
      // ... all required fields
    });
    
    expect(result.current.conversationStatus).toBe('information_review');
  });
  
  it('corrects previous answer and cascades', async () => {
    // ... correction flow test
  });
});
```

### 4.2 Backend (pytest)

**Coverage Target:** >80% for services, models, schemas

| Test File | Target | Key Scenarios |
|---|---|---|
| `test_session_service.py` | Service | CRUD, expiry, resumption, cleanup |
| `test_extraction_service.py` | Service | LLM extraction, fallback, validation |
| `test_question_service.py` | Service | Next question logic, scheme requirements |
| `test_rule_engine.py` | Service | All operators, PASS/FAIL/UNKNOWN, mandatory |
| `test_scheme_service.py` | Service | CRUD, filtering, verification, seeding |
| `test_application_service.py` | Service | Creation, confirmation, snapshot, events |
| `test_chat_routes.py` | API | All 5 endpoints, auth, validation |
| `test_scheme_routes.py` | API | All 4 endpoints, filters, pagination |
| `test_application_routes.py` | API | All 5 endpoints, ownership, conflicts |

**Example Unit Test:**
```python
# backend/tests/services/test_rule_engine.py
import pytest
from app.services.eligibility.rule_engine import RuleEngine

class TestRuleEngine:
    @pytest.fixture
    def engine(self):
        return RuleEngine()
    
    @pytest.fixture
    def pmfby_rules(self):
        return {
            "rules": [
                {"criterion_id": "land_ownership", "field": "land_area", "operator": ">=", "value": 0.5, "unit": "acres", "mandatory": True},
                {"criterion_id": "crop_type", "field": "crop", "operator": "in_list", "value": ["soybean", "cotton"], "mandatory": True},
            ]
        }
    
    def test_all_mandatory_pass(self, engine, pmfby_rules):
        profile = {"land_area": 2.0, "land_unit": "acres", "crop": "soybean"}
        result = engine.evaluate(profile, pmfby_rules)
        assert result.overall_status == "potentially_eligible"
        assert all(c.result == "PASS" for c in result.criteria_results)
    
    def test_mandatory_fail(self, engine, pmfby_rules):
        profile = {"land_area": 0.2, "land_unit": "acres", "crop": "soybean"}
        result = engine.evaluate(profile, pmfby_rules)
        assert result.overall_status == "not_meeting_criterion"
        assert any(c.result == "FAIL" and c.mandatory for c in result.criteria_results)
    
    def test_missing_field_unknown(self, engine, pmfby_rules):
        profile = {"crop": "soybean"}  # missing land_area
        result = engine.evaluate(profile, pmfby_rules)
        assert result.overall_status == "insufficient_information"
        assert any(c.result == "UNKNOWN" and c.mandatory for c in result.criteria_results)
```

---

## 5. Component Testing

### 5.1 React Component Tests

| Component | Test Scenarios |
|---|---|
| `WelcomePage` | Language selection, start button disabled/enabled, navigation |
| `ConversationPage` | Message display, input, voice button, correction, loading |
| `QuestionCard` | Text rendering, loading state, accessibility |
| `AnswerInput` | Text input, voice button, validation, placeholder |
| `VoiceControls` | Recording states, transcript display, TTS playback |
| `InformationReviewPage` | Sections, edit buttons, confirmation, navigation |
| `SchemeRecommendationPage` | Badge, explanation, criteria lists, navigation |
| `DocumentPreparationPage` | Checklist, toggles, guidance panels, apply button |
| `ApplicationAssistancePage` | Portal card, instructions, extension prompt |
| `FinalReviewPage` | Summary sections, editable fields, checkbox, submit |
| `MyApplicationsPage` | List, empty state, navigation |
| `ApplicationDetailPage` | Timeline, grievance, reminders, status update |

### 5.2 API Endpoint Tests

| Endpoint | Test Scenarios |
|---|---|
| `POST /chat/session` | Creates session, returns ID, sets expiry |
| `GET /chat/session/{id}` | Returns full state, 410 if expired, 403 if mismatch |
| `POST /chat/session/{id}/language` | Sets language, returns first question |
| `POST /chat/message` | Processes message, extracts, returns next/review |
| `POST /chat/session/{id}/correct` | Corrects answer, cascades, returns updated |
| `GET /schemes` | Filters, pagination, active only |
| `GET /schemes/{id}` | Full details, rules, documents |
| `POST /eligibility/evaluate` | All statuses, criteria results, explanation |
| `GET /documents/{scheme_id}` | Documents with citizen_status |
| `POST /applications` | Confirmation required, creates record, returns ID |
| `GET /applications` | List with pagination, status filter |
| `GET /applications/{id}` | Detail with timeline, grievance |
| `POST /applications/{id}/events` | Adds event, updates status |
| `GET /grievances/guidance` | All 4 issue types, contacts, escalation |

---

## 6. API Testing

### 6.1 Contract Testing (Schemathesis)

```python
# backend/tests/contract/test_api_contract.py
import schemathesis
from hypothesis import given

schema = schemathesis.from_path("../docs/06-api/openapi.yaml", base_url="http://testserver")

@schema.parametrize()
@given(case=schema.strategies)
def test_api_contract(case, client):
    response = case.call(client)
    case.validate_response(response)
```

### 6.2 Contract Test Scenarios

| Scenario | Verification |
|---|---|
| Valid request → 2xx | Response matches schema |
| Invalid request → 400 | ErrorResponse schema |
| Missing auth → 401/410 | ErrorResponse schema |
| Wrong session → 403 | ErrorResponse schema |
| Not found → 404 | ErrorResponse schema |
| Duplicate → 409 | ErrorResponse schema |
| Rate limited → 429 | Retry-After header |
| Server error → 500 | ErrorResponse schema |
| Service unavailable → 503 | ErrorResponse with retry_after |

---

## 7. Integration Testing

### 7.1 Cross-Module Integration Tests

| Test ID | Workflow | Modules | Verification |
|---|---|---|---|
| IT-001 | Session → Language → Conversation → Review | M1 | Full conversation flow |
| IT-002 | Review → Eligibility Evaluation → Scheme | M1 → M2 | Session data passed correctly |
| IT-003 | Scheme → Documents → Apply → Portal | M2 → M3 | Session data passed correctly |
| IT-004 | Portal → Extension → Final Review → Application | M3 + Ext | Extension fills, review confirms |
| IT-005 | Application → Status Tracking → Grievance | M3 | Timeline, events, guidance |
| IT-006 | Session Expiry → Resume → New Session | M1 | 410 handling, data preservation |
| IT-007 | Answer Correction → Re-evaluation | M1 → M2 | Cascade updates work |
| IT-008 | Voice Input → Extraction → Eligibility | M1 + BHASHINI | Voice path works |

### 7.2 Integration Test Example

```python
# backend/tests/integration/test_full_journey.py
import pytest
from httpx import AsyncClient

@pytest.mark.integration
async def test_full_citizen_journey(client: AsyncClient):
    # 1. Create session
    resp = await client.post("/chat/session", json={"kiosk_mode": False})
    assert resp.status_code == 201
    session_id = resp.json()["data"]["session_id"]
    headers = {"X-Session-ID": session_id}
    
    # 2. Set language
    resp = await client.post(f"/chat/session/{session_id}/language", 
                             json={"language": "mr"}, headers=headers)
    assert resp.status_code == 200
    assert resp.json()["data"]["conversation_status"] == "conversation"
    
    # 3. Conversation flow (6 questions)
    answers = [
        "दोन एकर",      # land
        "सोयाबीन",      # crop
        "पुणे",          # district
        "एक लाख वीस हजार", # income
        "होय",           # crop damage
        "नाही"           # existing insurance
    ]
    
    for answer in answers:
        resp = await client.post("/chat/message", 
                                 json={"session_id": session_id, "message": answer, "input_mode": "text"},
                                 headers=headers)
        assert resp.status_code == 200
    
    # 4. Should reach information_review
    assert resp.json()["data"]["conversation_status"] == "information_review"
    
    # 5. Confirm review → eligibility
    resp = await client.post("/eligibility/evaluate", 
                             json={"citizen_profile": resp.json()["data"]["extracted_information"], 
                                   "scheme_id": "..."},
                             headers=headers)
    assert resp.status_code == 200
    assert resp.json()["data"]["overall_status"] == "potentially_eligible"
    
    # 6. Get documents
    scheme_id = resp.json()["data"]["scheme_id"]
    resp = await client.get(f"/documents/{scheme_id}", headers=headers)
    assert resp.status_code == 200
    
    # 7. Create application
    resp = await client.post("/applications", 
                             json={"session_id": session_id, "scheme_id": scheme_id, "confirmation": True},
                             headers=headers)
    assert resp.status_code == 201
    app_id = resp.json()["data"]["application_id"]
    
    # 8. Verify application appears in list
    resp = await client.get("/applications", headers=headers)
    assert resp.status_code == 200
    assert any(a["application_id"] == app_id for a in resp.json()["data"]["items"])
```

---

## 8. End-to-End Testing

### 8.1 E2E Test Scenarios (Playwright)

| Test ID | Scenario | Steps | Expected |
|---|---|---|---|
| E2E-001 | Happy Path: Crop Insurance | Welcome → Marathi → 6 answers → Review → Scheme → Docs → Portal → Extension → Review → Confirm → My Apps | Application created, reference shown |
| E2E-002 | Correction Flow | Answer 3 questions → Edit Q1 → Verify cascade → Continue | Downstream questions updated |
| E2E-003 | Voice Input | Click mic → Speak → Transcript shown → Confirm → Processed | Text extracted correctly |
| E2E-004 | Kiosk Mode | Load /kiosk → Auto-fullscreen → 5 min idle → Reset | Returns to welcome, storage cleared |
| E2E-005 | Session Expiry | Start conversation → Wait 35 min → Refresh → New session | 410 handled, new session created |
| E2E-006 | Rejected Application Grievance | Create app → Set status rejected → View detail → Grievance guidance | Steps, contacts, escalation shown |
| E2E-007 | Language Switch | Start in English → New session Marathi → All text Marathi | No English text remains |
| E2E-008 | Mobile Responsive | View on 375px width → All screens usable | No horizontal scroll, 48px targets |

### 8.2 Playwright Test Example

```typescript
// frontend/e2e/happy-path.spec.ts
import { test, expect } from '@playwright/test';

test('Complete crop insurance journey in Marathi', async ({ page }) => {
  // Welcome
  await page.goto('/');
  await expect(page.locator('#lang-mar')).toBeVisible();
  await page.click('#lang-mar');
  await page.click('#start-btn');
  
  // Conversation - 6 questions
  const answers = ['दोन एकर', 'सोयाबीन', 'पुणे', 'एक लाख वीस हजार', 'होय', 'नाही'];
  for (const answer of answers) {
    await expect(page.locator('#question-card')).toBeVisible();
    await page.fill('#answer-input', answer);
    await page.click('#send-btn');
    await expect(page.locator('#question-card')).toContainText('सोचत आहे');
    await expect(page.locator('#question-card')).not.toContainText('सोचत आहे');
  }
  
  // Review
  await expect(page).toHaveURL('/review');
  await expect(page.locator('#confirm-btn')).toBeVisible();
  await page.click('#confirm-btn');
  
  // Scheme
  await expect(page).toHaveURL(/\/scheme\//);
  await expect(page.locator('.badge-potentially-eligible')).toBeVisible();
  await page.click('#docs-btn');
  
  // Documents
  await expect(page).toHaveURL(/\/documents\//);
  await expect(page.locator('.icon-have')).toHaveCount(1); // Aadhaar inferred
  await page.click('#apply-btn');
  
  // Application Assistance
  await expect(page).toHaveURL(/\/apply\//);
  await page.click('#open-portal-btn');
  
  // ... extension interaction in new tab ...
  
  // Final Review
  await page.goto('/final-review');
  await expect(page.locator('#confirm-checkbox')).toBeVisible();
  await page.check('#confirm-checkbox');
  await page.click('#submit-btn');
  
  // Success
  await expect(page.locator('.toast-success')).toContainText('अर्ज सादर केले');
  await expect(page.locator('#application-id')).toContainText('APP-');
  
  // My Applications
  await page.goto('/my-applications');
  await expect(page.locator('.application-card')).toBeVisible();
});
```

---

## 9. Database Testing

### 9.1 Migration Tests

| Test | Verification |
|---|---|
| `alembic upgrade head` | Applies cleanly |
| `alembic downgrade -1` | Rolls back cleanly |
| Schema matches DATABASE_CONTRACT.md | All tables, columns, constraints, indexes |
| Seed data loads | `python -m app.data.seed` succeeds |
| FK constraints enforced | Invalid inserts rejected |
| Check constraints enforced | Invalid values rejected |
| Unique constraints enforced | Duplicates rejected |

### 9.2 Data Integrity Tests

| Test | Verification |
|---|---|
| Session cascade delete | Delete session → messages, citizen_info deleted |
| Application restrict delete | Delete session with app → error |
| JSONB validation | Invalid JSON rejected (PostgreSQL) |
| Timestamp auto-update | updated_at changes on UPDATE |
| Partial indexes work | Queries use indexes (EXPLAIN) |

---

## 10. Security Testing

### 10.1 Automated Security Tests

| Tool | Target | Frequency |
|---|---|---|
| `bandit` | Python code | CI/CD |
| `npm audit` | Node dependencies | CI/CD |
| `OWASP ZAP` | Running API | Staging deploy |
| `schemathesis` | API fuzzing | CI/CD |

### 10.2 Manual Security Tests

| Test | Verification |
|---|---|
| API key exposure | No keys in frontend, logs, repo |
| SQL injection | All queries use ORM |
| XSS | React auto-escapes; CSP headers |
| CSRF | SameSite cookies; API stateless |
| Session fixation | New session on language set |
| Path traversal | File uploads not in MVP |
| Rate limiting | 429 after threshold |
| CORS | Restricted origins only |

---

## 11. Responsive Testing

### 11.1 Breakpoint Test Matrix

| Screen | Mobile (375px) | Tablet (768px) | Desktop (1024px) | Kiosk (1366px) |
|---|---|---|---|---|
| Welcome | ✅ Stack cards | ✅ 2-col | ✅ 2-col | ✅ 2-col large |
| Conversation | ✅ Full width | ✅ Sidebar | ✅ Sidebar | ✅ Sidebar large |
| Review | ✅ Stack sections | ✅ Stack | ✅ 2-col | ✅ 2-col |
| Scheme | ✅ Stack | ✅ Stack | ✅ 2-col | ✅ 2-col |
| Documents | ✅ Stack cards | ✅ Stack | ✅ 2-col grid | ✅ 3-col grid |
| Apply | ✅ Stack | ✅ Stack | ✅ 2-col | ✅ 2-col |
| Final Review | ✅ Stack | ✅ Stack | ✅ 2-col | ✅ 2-col |
| My Apps | ✅ Stack cards | ✅ Stack | ✅ 2-col | ✅ 3-col |
| App Detail | ✅ Stack | ✅ Stack | ✅ 2-col | ✅ 2-col |

### 11.2 Touch Target Verification

- All interactive elements ≥ 48px (mobile/desktop), ≥ 56px (kiosk)
- 8px minimum spacing between targets
- No hover-only interactions on touch devices

---

## 12. Accessibility Testing

### 12.1 Automated (axe-core)

```typescript
// frontend/e2e/accessibility.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('All pages pass WCAG 2.1 AA', async ({ page }) => {
  const pages = ['/', '/chat', '/review', '/scheme/...', '/documents/...', 
                 '/apply/...', '/final-review', '/my-applications', '/application/...'];
  
  for (const path of pages) {
    await page.goto(path);
    const results = await new AxeBuilder({ page }).analyze();
    expect(results.violations).toEqual([]);
  }
});
```

### 12.2 Manual Accessibility Tests

| Test | Verification |
|---|---|
| Keyboard navigation | Tab through all interactive elements |
| Focus visible | 3px outline on all focused elements |
| Screen reader | NVDA/JAWS reads all content correctly |
| Language attribute | `lang="mr"`/`en`/`hi` on html |
| Heading hierarchy | h1 → h2 → h3 logical |
| ARIA labels | Icon buttons, live regions |
| Color contrast | 4.5:1 text, 3:1 UI |
| Zoom 200% | No content loss, horizontal scroll only |
| Reduced motion | Animations disabled |

---

## 13. Performance Testing

### 13.1 Load Testing (k6)

```javascript
// k6/load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 10 },  // Ramp up
    { duration: '5m', target: 10 },  // Stay
    { duration: '2m', target: 20 },  // Stress
    { duration: '5m', target: 20 },
    { duration: '2m', target: 0 },   // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95th percentile < 500ms
    http_req_failed: ['rate<0.01'],    // Error rate < 1%
  },
};

export default function () {
  const sessionRes = http.post('http://api/chat/session', JSON.stringify({kiosk_mode: false}), {
    headers: { 'Content-Type': 'application/json' },
  });
  check(sessionRes, { 'session created': (r) => r.status === 201 });
  
  const sessionId = sessionRes.json('data.session_id');
  const headers = { 'Content-Type': 'application/json', 'X-Session-ID': sessionId };
  
  http.post('http://api/chat/session/${sessionId}/language', JSON.stringify({language: 'mr'}), { headers });
  
  const answers = ['दोन एकर', 'सोयाबीन', 'पुणे', 'एक लाख वीस हजार', 'होय', 'नाही'];
  for (const answer of answers) {
    const msgRes = http.post('http://api/chat/message', JSON.stringify({
      session_id: sessionId, message: answer, input_mode: 'text'
    }), { headers });
    check(msgRes, { 'message processed': (r) => r.status === 200 });
    sleep(0.5);
  }
}
```

### 13.2 Performance Targets

| Metric | Target | Measurement |
|---|---|---|
| Chat response (text) | < 3s | p95 |
| Chat response (voice) | < 5s | p95 (incl. ASR/TTS) |
| Eligibility evaluation | < 2s | p95 |
| Page load (initial) | < 3s | Lighthouse |
| API response (p95) | < 500ms | k6 |
| Concurrent sessions (SQLite) | 1 | Architecture limit |
| Concurrent sessions (PostgreSQL) | 100+ | Load test |

---

## 14. Failure and Recovery Testing

### 14.1 Failure Scenarios

| Scenario | Test | Expected Behavior |
|---|---|---|
| BHASHINI ASR down | Mock 503 | Fallback to text, toast shown |
| BHASHINI TTS down | Mock 503 | Silent fallback, text displayed |
| LLM provider down | Mock 503 | Rule-based fallback extraction |
| Database down | Stop DB | 500 with retry guidance |
| Session expired mid-flow | Wait 35 min | 410, new session offered |
| Network interruption | Offline mode | Local queue, sync on reconnect |
| Invalid citizen data | Negative land area | Re-ask with guidance |
| Duplicate application | Double confirm | 409, existing app returned |

### 14.2 Recovery Verification

| Recovery | Verification |
|---|---|
| Session resume | localStorage session_id → GET /session → state restored |
| Answer correction | Edit Q1 → cascade → downstream updated |
| Offline sync | Queue flushed → server state matches |
| Circuit breaker reset | After 60s → BHASHINI calls resume |
| Migration rollback | `alembic downgrade` → schema restored |

---

## 15. Test Case Format

### 15.1 Standard Test Case Template

| Field | Description |
|---|---|
| **Test ID** | TC-XXX (unique) |
| **Test Name** | Descriptive name |
| **Related Requirement IDs** | FR-XXX, NFR-XXX, BR-XXX |
| **Related Workflow ID** | WF-XXX |
| **Related Module** | M1, M2, M3, Ext |
| **Preconditions** | Setup required |
| **Test Input** | Data, actions |
| **Execution Steps** | Numbered steps |
| **Expected Result** | Observable outcome |
| **Failure Condition** | What constitutes failure |
| **Priority** | P0 / P1 / P2 |
| **Test Level** | Unit / Component / API / Integration / E2E |

### 15.2 Example Test Cases

#### TC-001: Language Selection
- **Related:** FR-001, WF-003, M1
- **Preconditions:** Fresh browser, no localStorage
- **Input:** Click Marathi card
- **Steps:** 1. Load `/` 2. Click `#lang-mar` 3. Click `#start-btn`
- **Expected:** Redirect to `/chat`, first question in Marathi
- **Failure:** English question shown, or no redirect
- **Priority:** P0
- **Level:** E2E

#### TC-002: Marathi Devanagari Extraction
- **Related:** FR-004, WF-004, M1
- **Preconditions:** Session in conversation, language=mr
- **Input:** "दोन एकर"
- **Steps:** 1. POST /chat/message with message
- **Expected:** extracted_information.land_area=2, land_unit="acres"
- **Failure:** Extraction missing or wrong unit
- **Priority:** P0
- **Level:** API

#### TC-003: Eligibility - All Pass
- **Related:** FR-010, WF-007, M2
- **Preconditions:** PMFBY scheme seeded
- **Input:** Profile with 2 acres soybean in Pune
- **Steps:** 1. POST /eligibility/evaluate
- **Expected:** overall_status="potentially_eligible", all criteria PASS
- **Failure:** Any FAIL or UNKNOWN on mandatory
- **Priority:** P0
- **Level:** Unit + Integration

#### TC-004: Document Status Inference
- **Related:** FR-012, WF-008, M2
- **Preconditions:** Scheme with 3 docs, citizen profile with land
- **Input:** GET /documents/{scheme_id}
- **Expected:** aadhaar=have, land_record=missing, bank_passbook=missing
- **Failure:** Wrong status inference
- **Priority:** P0
- **Level:** Integration

#### TC-005: Application Creation Requires Confirmation
- **Related:** FR-016, FR-017, WF-011, WF-012, M3
- **Preconditions:** Session with scheme, documents
- **Input:** POST /applications with confirmation=false
- **Steps:** 1. POST /applications {confirmation: false}
- **Expected:** 400 VALIDATION_ERROR
- **Failure:** 201 Created
- **Priority:** P0
- **Level:** API

#### TC-006: Extension Never Auto-Submits
- **Related:** BR-013, FR-015, M3
- **Preconditions:** Extension on demo form, fields mapped
- **Input:** Citizen clicks "Accept All"
- **Steps:** 1. Fill all fields 2. Do not click portal submit
- **Expected:** Form not submitted, portal submit button unchanged
- **Failure:** Form submitted automatically
- **Priority:** P0
- **Level:** E2E (Extension)

---

## 16. Defect Classification

| Severity | Definition | SLA | Examples |
|---|---|---|---|
| **Critical** | System unusable, data loss, security breach | Fix in 24h | Session data lost, PII exposed, 500 on all requests |
| **High** | Major feature broken, blocks user journey | Fix in 3 days | Conversation breaks, eligibility wrong, app not created |
| **Medium** | Minor feature broken, workaround exists | Fix in 1 sprint | Voice not working, UI misaligned, slow response |
| **Low** | Cosmetic, enhancement, documentation | Next release | Typo, color slightly off, missing tooltip |

---

## 17. Release Acceptance Criteria

### 17.1 Module-Level Definition of Done

| Module | Criteria |
|---|---|
| **M1 (Chatbot)** | All 3 screens, 5 APIs, conversation flow, voice fallback, session mgmt, >80% coverage |
| **M2 (Scheme)** | Both screens, 4 APIs, rule engine, PMFBY seeded, verification, >80% coverage |
| **M3 (Application)** | 4 screens, 5 APIs, extension demo, confirmation, tracking, grievance, >80% coverage |
| **Extension** | Detect, map, fill, review, voice, no auto-submit, demo form |
| **Shared** | Design tokens, common components, API client, config, logging |

### 17.2 Pull Request Testing Requirements

| Check | Required |
|---|---|
| Lint (ESLint, Ruff) | ✅ |
| Type check (TypeScript, mypy) | ✅ |
| Unit tests pass | ✅ |
| Component tests pass | ✅ |
| Coverage >80% (changed files) | ✅ |
| Contract tests pass | ✅ |
| No new security issues | ✅ |
| Accessibility scan pass | ✅ |
| Code review approved | ✅ |

### 17.3 Integration Acceptance Criteria

| Check | Required |
|---|---|
| All integration tests pass | ✅ |
| Cross-module workflows verified | ✅ |
| API contract tests pass | ✅ |
| Database migrations apply/rollback | ✅ |
| Seed data loads correctly | ✅ |

### 17.4 Staging Acceptance Criteria

| Check | Required |
|---|---|
| All E2E tests pass | ✅ |
| Accessibility audit (WCAG 2.1 AA) | ✅ |
| Performance targets met | ✅ |
| Security scan clean | ✅ |
| UAT with 5+ citizens | ✅ |
| Kiosk mode tested on hardware | ✅ |
| Extension tested on Chrome/Edge | ✅ |

### 17.5 Production Release Criteria

| Check | Required |
|---|---|
| Staging criteria met | ✅ |
| No Critical/High defects open | ✅ |
| Rollback plan documented | ✅ |
| Monitoring alerts configured | ✅ |
| Runbook updated | ✅ |
| Stakeholder sign-off | ✅ |

---

## 18. Test Data Management

### 18.1 Synthetic Test Data

| Data Type | Source | Refresh |
|---|---|---|
| Citizen profiles | `tests/fixtures/profiles.json` | Per test run |
| Scheme data | `backend/app/data/schemes/` | Seed script |
| Session fixtures | `tests/fixtures/sessions.json` | Per test run |
| Application fixtures | `tests/fixtures/applications.json` | Per test run |

### 18.2 Data Isolation

- Each test gets fresh database (SQLite in-memory for unit, PostgreSQL transaction rollback for integration)
- No shared state between tests
- Parallel test execution safe

---

## 19. Test Reporting

### 19.1 Required Reports

| Report | Tool | Frequency |
|---|---|---|
| Unit test coverage | Vitest, pytest-cov | Every PR |
| Integration test results | pytest, Playwright | Every PR |
| E2E test results | Playwright | Staging deploy |
| Accessibility violations | axe-core | Staging deploy |
| Performance benchmarks | k6, Lighthouse | Weekly |
| Security findings | bandit, ZAP | Staging deploy |
| Defect trends | GitHub Issues | Sprint review |

### 19.2 Dashboard

- **GitHub Actions:** CI/CD pipeline status
- **Playwright Report:** E2E test traces, screenshots
- **Coverage:** Codecov/CodeClimate
- **Performance:** Grafana dashboards (staging/prod)

---

## 20. Testing Checklist Summary

### 20.1 Pre-Development
- [ ] Test fixtures created
- [ ] Mock servers configured (MSW, Prism)
- [ ] CI/CD pipeline with test stages
- [ ] Coverage thresholds set

### 20.2 During Development
- [ ] Unit tests written with code (TDD preferred)
- [ ] Component tests for new UI
- [ ] API contract tests for new endpoints
- [ ] Integration tests for cross-module work

### 20.3 Pre-Merge
- [ ] All tests pass in CI
- [ ] Coverage >80% on changed files
- [ ] No new accessibility violations
- [ ] Security scan clean

### 20.4 Pre-Staging
- [ ] All integration tests pass
- [ ] E2E smoke tests pass
- [ ] Database migrations verified
- [ ] Performance baseline established

### 20.4 Pre-Production
- [ ] Full E2E suite passes
- [ ] Accessibility audit clean
- [ ] Load test meets targets
- [ ] Security scan clean
- [ ] UAT sign-off obtained

---

*End of TESTING_AND_ACCEPTANCE_CONTRACT.md*