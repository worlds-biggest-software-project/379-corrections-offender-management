# Corrections & Offender Management — Phased Development Plan

> Project: 379-corrections-offender-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-{1,2,3}.md`. The relational schema is taken from **Data Model 1 (Entity-Centric Normalized Relational)** because foreign-key enforcement directly prevents the highest-liability illegal states in this domain — releasing an offender with an active detainer, assigning a movement to a nonexistent housing unit, or housing keep-separate offenders together. The **append-only, immutable audit log** concept is borrowed from Data Model 3 (Event-Sourced) and applied to the `audit_log` table only, satisfying CJIS AU-2/AU-3/AU-12 without committing the whole system to event sourcing. The **JSONB-for-jurisdiction-variability** approach from Data Model 2 is used selectively for `facilities.config_json`, sentence rule packs, and assessment `scores_json`.

This is a complexity-9 regulated domain. CJIS Security Policy, HIPAA, 42 CFR Part 2, and PREA (28 CFR Part 115) are treated as first-class, non-deferrable requirements built into the foundation, not bolted on later.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | Python 3.12 | Domain is forms/workflow/rules-engine heavy with significant AI integration (case-plan recommendations, incident drafting, parole summarisation). Python's ecosystem covers FHIR (`fhirclient`), LLM SDKs, and rule-engine work better than Go/Rust here, while remaining readable for a regulated, auditable codebase contributors must trust. |
| API framework | FastAPI | Native OpenAPI 3.1 generation (a stated differentiator vs. closed incumbents who gate API docs), Pydantic v2 validation for the strict field constraints this domain needs, async support for webhook/LLM/HL7 I/O, RFC 9457 Problem Details support via exception handlers. |
| Data validation | Pydantic v2 | Enforces the CHECK-constraint enums (custody_status, charge_class, etc.) at the API boundary before they reach the database; generates JSON Schema 2020-12 aligned with OpenAPI 3.1. |
| Database | PostgreSQL 16 | Data Model 1 relies on UUID PKs, `JSONB`, `TEXT[]` arrays, GIN indexes, partial indexes, partitioned `audit_log`, and `INET`/`TIMESTAMPTZ` types — all native to Postgres. Row-level security (RLS) supports facility scoping and 42 CFR Part 2 isolation. CJIS-compliant deployment targets (AWS GovCloud RDS, Azure Government) all offer managed Postgres. |
| ORM / migrations | SQLAlchemy 2.0 + Alembic | SQLAlchemy 2.0 typed ORM matches the normalized schema; Alembic provides the coordinated, reviewable migrations Data Model 1's 15-table schema requires. Migrations are part of the legal record (sentence-rule changes must be versioned). |
| Task queue | Celery + Redis | Async workloads: LLM calls (incident drafting, summarisation), HL7/FHIR exchange, NLETS/NCIC adapter calls, scheduled sentence recomputation, PREA tour-exception scans, contact-due reminders. Redis doubles as cache and Celery broker/result backend. |
| AI / LLM | Pluggable provider via `litellm` | Avoids lock-in; lets agencies route to a CJIS-compliant/self-hosted model (e.g., on-prem Llama via vLLM) rather than a public API — essential because prompts may contain CJI/PHI. All AI is human-in-the-loop, persisted to `ai_suggestions`, never auto-applied. |
| Auth | OAuth 2.0 / OIDC + FIDO2/WebAuthn | CJIS Advanced Authentication maps to NIST SP 800-63-3 AAL2; FIDO2 is phishing-resistant and CJIS-accepted. `authlib` for OAuth/OIDC, `webauthn` (py_webauthn) for FIDO2. JWT (RFC 7519) access tokens. SAML 2.0 deferred to v1.1 for state SSO. |
| Frontend | Next.js 16 (App Router) + shadcn/ui + TanStack Query | Officer consoles are form-heavy, role-based dashboards (table-stakes per features.md). Server Components for fast initial render; WCAG 2.2 AA via shadcn/Radix primitives for kiosks and supervisee portals. Separate from the API — the API is the product surface and must stand alone. |
| Mobile / handheld | No native app in scope; REST API + PWA | features.md identifies the handheld officer experience as an opportunity, but the differentiator is a *handheld-agnostic REST API* for movement/cell-check verification (vs. GUARDIAN RFID's hardware lock-in). Ship the API + an installable PWA for tour verification. |
| Sentence engine | Custom rule-pack engine (Python + JSON rule packs) | No open versioned engine exists (a stated gap). Rule packs are versioned JSON validated by JSON Schema; the engine is pure, deterministic, and unit-testable in isolation — critical for legal defensibility. |
| Standards exchange | NIEM 6.0 Justice + HL7 FHIR R4B | NIEM Justice is the canonical US criminal-justice exchange model; FHIR R4B for correctional EHR interop. Adapters are isolated behind interfaces so the core domain never depends on a wire format. |
| Containerisation | Docker + docker-compose | Self-hosted is a primary deployment mode (CJIS often forbids public SaaS); compose stack = api + worker + postgres + redis + frontend. |
| Testing | pytest + pytest-asyncio + testcontainers + Playwright | pytest for unit/integration; testcontainers spins real Postgres for integration; Playwright for E2E officer-console flows and WCAG checks. |
| Code quality | ruff (lint+format) + mypy (strict) + bandit | bandit (security linting) is non-negotiable for a CJIS system; mypy strict catches the type errors that become legal liabilities in sentence math. |
| Package manager | uv | Fast, reproducible lockfile (`uv.lock`) — reproducibility matters for an auditable build. |
| Secrets / config | pydantic-settings + env + Vault-compatible | No secrets in code; env-driven; supports HashiCorp Vault for CJIS key management. |
| Observability | structlog (JSON logs) + OpenTelemetry | Structured logs feed the audit trail; OTel traces for cross-service (api→worker→adapter) debugging. Logs must never leak CJI/PHI — a redaction filter is mandatory. |

### Project Structure

```
corrections-oms/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── README.md
├── LICENSE                          # Apache-2.0 with explicit warranty disclaimer
├── DEPLOYMENT.md                    # CJIS deployment guidance, sentence-engine review checkpoints
├── .env.example
├── migrations/                      # Alembic
│   ├── env.py
│   └── versions/
├── rule_packs/                      # Versioned sentence-computation rule packs
│   ├── schema/
│   │   └── rule_pack.schema.json    # JSON Schema 2020-12 for rule packs
│   ├── US-TX/
│   │   └── 2026.1.json
│   └── US-FL/
│       └── 2026.1.json
├── src/
│   └── oms/
│       ├── __init__.py
│       ├── main.py                  # FastAPI app factory, middleware, exception handlers
│       ├── config.py                # pydantic-settings Settings
│       ├── db/
│       │   ├── base.py              # SQLAlchemy declarative base, engine, session
│       │   ├── models/              # ORM models, one module per domain area
│       │   │   ├── facility.py
│       │   │   ├── user.py
│       │   │   ├── offender.py
│       │   │   ├── booking.py       # bookings + charges
│       │   │   ├── housing.py       # housing_units + movements
│       │   │   ├── programme.py     # programmes + assessments
│       │   │   ├── incident.py
│       │   │   ├── supervision.py
│       │   │   ├── court.py         # court_events + documents
│       │   │   ├── ai.py            # ai_suggestions
│       │   │   └── audit.py         # audit_log (append-only)
│       │   └── rls.py               # Row-level-security policy helpers
│       ├── schemas/                 # Pydantic request/response models (mirror enums)
│       ├── api/
│       │   ├── deps.py              # auth, current_user, facility scope, db session
│       │   ├── errors.py           # RFC 9457 Problem Details
│       │   └── routers/            # one router per domain area
│       ├── domain/                  # Pure business logic (no FastAPI, no I/O)
│       │   ├── sentence/            # Sentence-computation engine + rule-pack loader
│       │   ├── classification/      # Objective classification + keep-separate
│       │   ├── prea/                # Tour scheduling + exception detection
│       │   └── supervision/         # Contact scheduling, violation rules
│       ├── auth/                    # OIDC, FIDO2/WebAuthn, JWT, RBAC matrix
│       ├── audit/                   # Audit interceptor, redaction filter
│       ├── integrations/            # Adapters behind interfaces
│       │   ├── base.py             # Protocol definitions
│       │   ├── fhir/                # FHIR R4B client (correctional EHR)
│       │   ├── hl7v2/               # HL7 v2 MLLP adapter
│       │   ├── niem/                # NIEM 6.0 Justice serialisers
│       │   ├── nlets/               # NLETS/NCIC warrant/detainer adapter (pluggable)
│       │   └── gps/                 # GPS monitoring vendor adapter
│       ├── ai/
│       │   ├── client.py           # litellm wrapper, PII/CJI sanitiser
│       │   ├── prompts/             # Versioned prompt templates
│       │   ├── bias/                # Bias-audit toolkit
│       │   └── tasks.py            # Celery tasks for AI workloads
│       ├── workers/
│       │   ├── celery_app.py
│       │   └── schedules.py        # Beat schedule: recompute, reminders, PREA scans
│       └── reporting/               # Population, LOS, PREA, outcome dashboards
├── tests/
│   ├── conftest.py                  # testcontainers Postgres, fixtures, factory_boy
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/                    # Sample bookings, rule packs, FHIR bundles
└── frontend/
    ├── package.json
    ├── app/                         # Next.js App Router
    ├── components/                  # shadcn/ui components
    └── lib/                         # Generated API client from OpenAPI spec
```

The structure groups by concern (api / domain / integrations / ai / audit), not by phase — each phase adds modules without restructuring.

---

## Phase 1: Foundation, Schema & Audit Spine

### Purpose
Establish the project skeleton, the full PostgreSQL schema from Data Model 1, configuration, and the immutable audit log that every subsequent operation writes to. Because audit is a legal requirement (CJIS AU controls) rather than a feature, it is built first so no later phase can write data without an audit trail. After this phase, the database, migrations, app factory, and audit interceptor exist and are tested, but no business endpoints yet.

### Tasks

#### 1.1 — Project scaffold, config, and tooling

**What**: Initialise the repo with uv, FastAPI app factory, pydantic-settings config, Docker stack, and CI quality gates.

**Design**:
- `pyproject.toml` declares deps: `fastapi`, `uvicorn[standard]`, `pydantic>=2.7`, `pydantic-settings`, `sqlalchemy>=2.0`, `alembic`, `asyncpg`, `psycopg2-binary`, `celery`, `redis`, `litellm`, `authlib`, `py_webauthn`, `structlog`, `python-jose`, dev: `pytest`, `pytest-asyncio`, `testcontainers`, `factory_boy`, `ruff`, `mypy`, `bandit`, `httpx`.
- `Settings` (pydantic-settings):
  ```python
  class Settings(BaseSettings):
      database_url: PostgresDsn
      redis_url: RedisDsn
      jwt_secret: SecretStr
      jwt_algorithm: str = "HS256"
      access_token_ttl_seconds: int = 900          # CJIS short-lived sessions
      llm_provider: str = "ollama/llama3.1"          # self-hostable default
      llm_base_url: str | None = None
      environment: Literal["dev", "staging", "prod"] = "dev"
      cjis_mode: bool = True                          # enforces stricter logging/redaction
      model_config = SettingsConfigDict(env_prefix="OMS_", env_file=".env")
  ```
- `main.py` exposes `create_app() -> FastAPI` registering middleware (request-id, structured logging, audit context), the RFC 9457 exception handler, and health endpoint `GET /healthz`.
- `docker-compose.yml`: services `postgres:16`, `redis:7`, `api`, `worker`, `frontend`.
- CI: `ruff check`, `ruff format --check`, `mypy --strict src`, `bandit -r src`, `pytest`.

**Testing**:
- `Unit: Settings loads from env with OMS_ prefix → correct typed values, defaults applied`
- `Unit: Settings with invalid DATABASE_URL → ValidationError naming the field`
- `Integration: GET /healthz → 200, {"status":"ok"}`
- `Integration: unhandled exception → RFC 9457 application/problem+json body with type, title, status, instance`
- `CI: ruff, mypy --strict, bandit all pass on empty scaffold`

#### 1.2 — Database schema & migrations (Data Model 1)

**What**: Implement all 15 tables from Data Model 1 as SQLAlchemy models with an initial Alembic migration.

**Design**:
- Translate Data Model 1 DDL verbatim into SQLAlchemy 2.0 typed models: `facilities`, `users`, `offenders`, `bookings`, `charges`, `housing_units`, `movements`, `programmes`, `assessments`, `incidents`, `supervision`, `court_events`, `documents`, `ai_suggestions`, `audit_log`.
- All PKs `UUID DEFAULT gen_random_uuid()`; all timestamps `TIMESTAMPTZ` (ISO 8601 per standards.md). Enums implemented as Postgres `CHECK` constraints (mirrored as Python `enum.StrEnum` for reuse in Pydantic).
- Preserve every index from Data Model 1, including partial indexes (`WHERE status='active'`), GIN index on `incidents.offenders_involved`, and the deferred FK `offenders.current_housing_id → housing_units.id`.
- `audit_log` declared `PARTITION BY RANGE (created_at)`; migration creates monthly partitions and a default partition; an Alembic data-migration helper creates future partitions.
- Enable `pgcrypto` extension (for `gen_random_uuid`).

**Testing**:
- `Integration (testcontainers): apply all migrations to fresh Postgres → 15 tables exist, all indexes present (introspect pg_indexes)`
- `Integration: insert movement referencing nonexistent housing_id → IntegrityError (FK enforced)`
- `Integration: insert booking with charge_class='felony_9' → CheckViolation`
- `Integration: insert audit_log row dated next month → routes to correct partition`
- `Integration: alembic downgrade base then upgrade head → idempotent, no errors`

#### 1.3 — Immutable audit log + interceptor

**What**: A write-only audit service plus middleware that records every state-changing API call with CJIS/HIPAA/42CFR2/PREA dimensions.

**Design**:
- `AuditService.record(actor, action, entity_type, entity_id, changes, *, cjis=False, hipaa=False, phi=False, part2=False, prea=False, reason=None)` inserts into `audit_log`. No UPDATE or DELETE methods exist; a DB role used by the app has `INSERT, SELECT` only on `audit_log` (enforced via migration GRANT).
- Audit context (request-id, user-id, ip, device-id, session-id) propagated via `contextvars`; middleware populates it per request.
- A redaction filter strips known PII/CJI fields (SSN, fingerprint refs, full names where flagged) from `changes_json` when `cjis_mode` is on and the field is not whitelisted.
- `actor_type` enum: user/system/ai/integration/cron/handheld_device/kiosk.

**Testing**:
- `Unit: record() builds row with correct compliance flags`
- `Unit: redaction filter removes ssn_last_four from changes_json, keeps offender_number`
- `Integration: attempt UPDATE on audit_log via app DB role → permission denied`
- `Integration: state-changing request → exactly one audit_log row with matching request-id, ip, action`
- `Integration: AI-actor write → actor_type='ai', pii_sanitised path exercised`

---

## Phase 2: Identity, AuthN/AuthZ & RBAC

### Purpose
Implement officer identity, CJIS Advanced Authentication (FIDO2), OIDC login, JWT sessions, and the role-based access control matrix with facility scoping and PHI/42-CFR-2 gating. Nothing in the offender domain may be touched without an authenticated, authorised, facility-scoped principal — so this precedes all custody features. After this phase, users can authenticate and every endpoint can be protected by role + scope.

### Tasks

#### 2.1 — User auth: OIDC + FIDO2 + JWT

**What**: Login via OIDC, step-up FIDO2/WebAuthn (CJIS Advanced Auth), and short-lived JWT access tokens with refresh.

**Design**:
- `POST /auth/oidc/start` → redirect to IdP; `GET /auth/oidc/callback` → exchange code, match/create `users` row by email.
- WebAuthn: `POST /auth/webauthn/register/options`, `/register/verify`, `/authenticate/options`, `/authenticate/verify`; sets `users.fido2_registered=true`.
- On successful auth, mint JWT (RFC 7519) with claims `sub`(user_id), `fac`(facility_id), `role`, `aal`(1 or 2), `exp` (900s). Refresh tokens stored hashed in Redis.
- `cjis_mode=True` requires `aal==2` (FIDO2 completed) for any endpoint touching CJI; AAL1 sessions get 403 on those routes.

**Testing**:
- `Unit: JWT minting/parsing round-trips claims; expired token → 401`
- `Integration (mocked IdP): oidc callback with valid code → user upserted, token issued`
- `Integration: webauthn register/verify happy path → fido2_registered=true`
- `Integration: AAL1 token on CJI endpoint with cjis_mode on → 403 with Problem Details`
- `Integration: tampered JWT signature → 401`

#### 2.2 — RBAC matrix + facility scoping + PHI gates

**What**: A permission matrix mapping the 18 roles to actions, enforced as FastAPI dependencies, plus facility scoping and PHI/Part-2 access gates backed by Postgres RLS.

**Design**:
- `Permission` enum (e.g. `BOOKING_CREATE`, `RELEASE_AUTHORISE`, `PHI_READ`, `PART2_READ`, `SENTENCE_OVERRIDE`, `AI_ACCEPT`). `ROLE_PERMISSIONS: dict[Role, set[Permission]]`.
- `require(*perms)` dependency: checks JWT role has all perms else 403; `medical_staff`/`mental_health` get `PHI_READ`; `PART2_READ` requires explicit `substance_use_consent` flag check.
- Facility scope: `current_facility()` dep extracts `fac` claim; all queries filtered by it. Postgres RLS policies on offender-bearing tables use a `SET app.current_facility` session var as defence-in-depth.
- Every authz denial writes an `audit_log` entry (`cjis_relevant=true`).

**Testing**:
- `Unit: ROLE_PERMISSIONS has no role with both medical and release-authorise (separation of duties)`
- `Integration: booking_officer hits RELEASE_AUTHORISE endpoint → 403, audit row written`
- `Integration: officer at facility A queries offender at facility B → 404 (scoped out)`
- `Integration (real Postgres): RLS blocks cross-facility row even with raw SQL if session var mismatched`
- `Integration: non-medical role reads document contains_phi=true → 403`

---

## Phase 3: Booking, Intake & Offender Record

### Purpose
Deliver the heart of the custody lifecycle: create the master offender record, perform booking/intake with identity verification and property/medication capture, and record charges. This is the entry point of every downstream workflow (housing, classification, sentence computation, release). After this phase a single-facility jail can book a person end-to-end.

### Tasks

#### 3.1 — Offender master record + de-duplication

**What**: CRUD for `offenders` with biometric-reference de-duplication across prior bookings.

**Design**:
- `POST /offenders`, `GET /offenders/{id}`, `PATCH /offenders/{id}`, `GET /offenders?q=&dob=&fbi_number=`.
- Pydantic `OffenderCreate` mirrors the schema enums (gender, ethnicity, custody_status). `date_of_birth` required; `ssn_last_four` write-redacted in audit.
- De-dup: on create, match on (`fbi_number`) OR (`fingerprint_ref`) OR (`last_name`+`first_name`+`date_of_birth`); if candidate found return `409` with `existing_offender_id` in Problem Details `extensions`, unless `?force=true`.
- External identifiers (`niem_person_id`, `fhir_patient_id`, `state_id_number`) are optional, indexed.

**Testing**:
- `Unit: OffenderCreate rejects gender='other' → ValidationError`
- `Integration: create offender → 201, audit row, custody_status='free'`
- `Integration: second booking same fbi_number → 409 with existing_offender_id`
- `Integration: ?force=true bypasses dedup → 201`
- `Integration: search by partial last_name → ranked matches, facility-scoped`

#### 3.2 — Booking / intake workflow

**What**: Create a booking with identity verification, property inventory, medications-received, and PREA screening.

**Design**:
- `POST /offenders/{id}/bookings` body: `booking_type`, `arresting_agency`, `arrest_date`, `property_json[]`, `medications_received[]`, `identity_method`. Sets `bookings.status='active'`, generates `booking_number` from `facilities.config_json.booking_number_format` (e.g. `BK-{YYYY}-{SEQ:6}`), sets `offenders.custody_status='booked'`.
- State machine for `offenders.custody_status`: `free → booked → classified → housed → (in_transit) → released`. Transition guarded by a `transition()` helper that rejects illegal jumps.
- PREA screening (`prea_screening_json`) captured at intake; sets `offenders.prea_risk_level`.
- Medications captured as names only (HIPAA: dosage lives in EHR via FHIR, Phase 8).

**Testing**:
- `Unit: booking_number formatter renders BK-2026-000123 from sequence 123`
- `Unit: custody transition free→housed (skipping booked) → IllegalTransition error`
- `Integration: create booking → 201, custody_status='booked', booking active, audit row`
- `Integration: booking with property items → property_json persisted, retrievable`
- `Integration: PREA screening recorded → prea_risk_level set, prea_screened=true`

#### 3.3 — Charges

**What**: Record charges against a booking with statute, class, and bond.

**Design**:
- `POST /bookings/{id}/charges`, `PATCH /charges/{id}` (status updates, conviction → sentence fields).
- `ChargeCreate`: `statute_code`, `statute_description`, `charge_class`, `bond_amount`(cents), `bond_type`, `ncic_code`. `charge_number` auto-sequenced within booking.
- Sentence fields (`sentence_type`, `sentence_years/months/days`, credits) populated only on `charge_status` transition to a convicted state; the sentence engine (Phase 5) computes dates — this task does not compute, only stores.

**Testing**:
- `Unit: ChargeCreate with bond_amount as float → ValidationError (cents must be int)`
- `Integration: add 3 charges → charge_number 1,2,3 within booking`
- `Integration: patch charge to 'convicted' with sentence_years=5 → stored, computed_release_date still null`
- `Integration: charge on booking at other facility → 403`

---

## Phase 4: Housing, Movements & PREA Tours

### Purpose
Assign offenders to housing with separation-rule enforcement, record auditable movements, and capture PREA-compliant cell checks/tours via a handheld-agnostic REST API. This realises the "verifiable cell-check audit trail" differentiator without hardware lock-in. After this phase, an offender can be housed safely and floor officers can log tours from any device.

### Tasks

#### 4.1 — Housing units & vacancy

**What**: Manage the self-referencing housing hierarchy and compute vacancy.

**Design**:
- `POST /facilities/{id}/housing-units` (pod/cell with `parent_unit_id`, `is_cell`, `rated_capacity`, `gender_designation`, `security_level`).
- `GET /facilities/{id}/housing-units?available=true&security_level=&gender=` uses the `idx_housing_vacancy` partial index to return cells where `current_population < rated_capacity`.
- `current_population` maintained transactionally on assignment/removal (no drift).

**Testing**:
- `Unit: pod→cell parent linkage valid; cell with parent that is itself a cell → ValidationError`
- `Integration: create pod + 4 cells → hierarchy queryable`
- `Integration: vacancy query excludes full cells`

#### 4.2 — Cell assignment with keep-separate enforcement

**What**: Assign an offender to a cell, blocking assignments that violate keep-separate rules, gender, or security level.

**Design**:
- `POST /offenders/{id}/housing` body: `to_housing_id`. Pre-checks, all returning `409` with the violated rule in `extensions`:
  1. Target cell gender_designation compatible with offender gender.
  2. Target cell security_level ≥ offender classification level.
  3. No current occupant is in `bookings.keep_separate_from` for this offender (bidirectional check).
  4. Cell has vacancy.
- On success: writes a `movements` row (`movement_type='cell_assignment'`), updates `offenders.current_housing_id` and `custody_status='housed'`, increments `current_population` — all in one transaction.

**Testing**:
- `Unit: keep-separate check is bidirectional (A avoids B ⇒ B avoids A)`
- `Integration: assign to cell holding keep-separate offender → 409, no movement written, population unchanged`
- `Integration: assign female offender to male-designated cell → 409`
- `Integration: valid assignment → movement row, custody_status='housed', population+1, audit row`
- `Integration: concurrent assignments to last bed → exactly one succeeds (row lock)`

#### 4.3 — Movements & PREA tour verification (handheld-agnostic)

**What**: Record movements and cell-check/PREA-tour events with verification metadata, plus a tour-compliance scan.

**Design**:
- `POST /movements` body: `offender_id?`, `housing_unit_id?`, `movement_type`, `verification_method` (rfid_scan/barcode_scan/manual/biometric/gps/camera), `device_id`. For `prea_tour`/`cell_check`, `offender_id` may be null (tour covers a unit); `prea_compliant` set by scheduling logic.
- `domain/prea/`: `PreaTourScheduler.expected_tours(facility, window)` from `config_json.prea_tour_interval_minutes`; `PreaTourScan.exceptions(facility, date)` returns intervals exceeding the configured interval between consecutive tour events on a unit (missed/late tours). Runs as a Celery beat task and on-demand.
- Movement history endpoint `GET /offenders/{id}/movements` returns the auditable timeline (ordered by `recorded_at`).

**Testing**:
- `Unit: expected_tours for 30-min interval over 8h shift → 16 windows`
- `Unit: scan with a 65-min gap (interval 30) → one exception flagged`
- `Integration: post prea_tour with device_id → movement row, prea_compliant computed`
- `Integration: tour history for offender → chronological, facility-scoped`
- `E2E (PWA, Playwright): officer scans cell → tour logged, appears in compliance view within poll interval`

---

## Phase 5: Sentence-Computation Engine

### Purpose
Implement the pluggable, versioned, jurisdiction-specific sentence-computation engine — the project's flagship differentiator (no open versioned engine exists). It computes release, parole-eligibility, mandatory-release, and max-expiration dates from charges, credits, and concurrent/consecutive relationships, deterministically and reproducibly. Because errors carry legal liability (over-detention/wrongful release), the engine is pure, fully unit-tested against fixtures, and writes a reproducible computation record. After this phase, release dates are computed and auditable.

### Tasks

#### 5.1 — Rule-pack format, loader & validation

**What**: Define the versioned JSON rule-pack format, a JSON-Schema validator, and a loader keyed by jurisdiction + version.

**Design**:
- `rule_packs/<JURISDICTION>/<VERSION>.json` validated against `rule_pack.schema.json` (JSON Schema 2020-12). Pack structure:
  ```json
  {
    "jurisdiction": "US-TX",
    "version": "2026.1",
    "effective_date": "2026-01-01",
    "good_time": { "default_rate": 0.5, "max_rate": 1.0,
                   "by_charge_class": { "felony_1": 0.0 } },
    "credits": { "jail_credit": true, "earned_credit_cap_days": 365 },
    "parole_eligibility": { "felony_1": { "fraction": 0.5 },
                            "felony_capital": { "eligible": false } },
    "mandatory_minimums": { "felony_capital": { "min_years": 40 } },
    "stacking": { "default": "concurrent" }
  }
  ```
- `RulePackLoader.load(jurisdiction, version) -> RulePack` (Pydantic), cached. `facilities.config_json.sentence_jurisdiction` + `sentence_rule_version` select the pack.
- Loading an invalid pack fails at startup, not at compute time.

**Testing**:
- `Unit: valid US-TX/2026.1.json → RulePack model`
- `Unit: pack missing good_time.default_rate → schema ValidationError naming path`
- `Unit: load unknown jurisdiction → RulePackNotFound`

#### 5.2 — Deterministic sentence calculator

**What**: A pure function computing all sentence dates from a set of charges and a rule pack.

**Design**:
- `compute_sentences(charges: list[ChargeInput], pack: RulePack, *, jail_credit_days: int, as_of: date) -> SentenceResult` — pure, no DB.
- Handles: base term (years/months/days) per charge; good-time accrual (`good_time_rate` from pack/class, minus `good_time_lost`, plus `earned_credit_days`); jail credit; concurrent vs consecutive stacking (`consecutive_to`/`concurrent_with` form a DAG — topologically order, sum consecutive chains, max concurrent groups); parole-eligibility fraction; mandatory minimums (floor); life/LWOP/death → no computed release.
- Returns per-charge and aggregate `computed_release_date`, `parole_eligibility_date`, `mandatory_release_date`, `max_expiration_date`, plus a `computation_trace` (ordered steps) for legal defensibility.
- `RELEASE_PRECISION` rule: all date math in whole days; `ISO 8601` outputs.

**Testing** (fixture-driven, the most critical test suite in the project):
- `Unit: single 5y felony_3, 100 days jail credit, 0.5 good-time → release date = start + 5y - 100d - good-time, trace matches`
- `Unit: two consecutive 2y sentences → 4y aggregate`
- `Unit: two concurrent 2y/3y → 3y aggregate`
- `Unit: consecutive chain A→B→C plus concurrent D → correct DAG resolution`
- `Unit: felony_capital with mandatory minimum 40y → parole_eligibility respects floor`
- `Unit: life_without_parole charge → computed_release_date is None`
- `Unit: same inputs across 1000 runs → identical output (determinism property test)`

#### 5.3 — Recompute orchestration & audit

**What**: Wire the calculator to persistence: recompute on charge change, write back computed dates, record the rule version and trace.

**Design**:
- `SentenceService.recompute(booking_id)` loads charges, selects pack from facility config, calls `compute_sentences`, writes `charges.computed_release_date` etc., sets `computation_rule_version`, `last_computed_at`, `computed_by='engine'`, persists `computation_trace` to a `documents`-linked record or `details_json`. Writes audit row (`action='sentence.recompute'`).
- Triggered by: charge POST/PATCH; nightly Celery beat (catches rule-pack updates); manual `POST /bookings/{id}/recompute-sentence`.
- Manual override endpoint `POST /charges/{id}/override-release-date` requires `SENTENCE_OVERRIDE` permission, captures `reason`, sets `computed_by=user_id` — audited.

**Testing**:
- `Integration: convict a charge → recompute runs, computed_release_date populated, audit row with rule version`
- `Integration: change rule pack version on facility → nightly recompute changes dates, old trace retained`
- `Integration: override without SENTENCE_OVERRIDE permission → 403`
- `Integration: override with reason → computed_by=user_id, reason in audit`

---

## Phase 6: Classification, Disciplinary & Programmes

### Purpose
Complete the in-custody management surface: objective classification (driving housing security level), the disciplinary lifecycle (incident → hearing → sanction, including good-time loss feeding back into the sentence engine), and the programmes catalogue with RNR-aligned tracking. After this phase the MVP custody feature set from features.md is functionally complete.

### Tasks

#### 6.1 — Classification & assessments

**What**: Record classification and other assessments via the bring-your-own-instrument `assessments` table, shipping objective jail classification and PSA as defaults.

**Design**:
- `POST /offenders/{id}/assessments` body: `assessment_type`, `instrument`, `instrument_version`, `scores_json`, `overall_risk`. Default instruments shipped: `oj_classification` (objective points → security_level) and `psa` (openly licensed; never COMPAS/LSI-R/ORAS).
- `domain/classification/objective.py` computes points → `classification_level`, writes back to the latest `bookings.classification_level`; supports documented override (`override`, `override_reason` in `scores_json`).
- `next_assessment_due` set per instrument cadence; surfaced in officer dashboard.

**Testing**:
- `Unit: objective classification points 42 → 'medium' per shipped matrix`
- `Unit: PSA scores_json validated to PSA factor shape (no proprietary items)`
- `Integration: classification assessment → booking.classification_level updated, audit row`
- `Integration: override with reason → captured, flagged in audit`

#### 6.2 — Disciplinary lifecycle

**What**: Incident → investigation → hearing → finding → sanction, with good-time-loss integration.

**Design**:
- `POST /incidents`, `PATCH /incidents/{id}` advancing `status` (reported→under_investigation→hearing_scheduled→hearing_held→adjudicated→closed). `finding` and `sanction_json` set at adjudication.
- Sanction types include `good_time_loss` → on adjudication, increments `charges.good_time_lost` and triggers `SentenceService.recompute` (release date moves). `segregation` → suggests an admin-seg housing move.
- `use_of_force` and PREA fields captured; PREA incidents (`prea_report=true`) flagged for the Phase 7 compliance reports.

**Testing**:
- `Unit: status transition reported→adjudicated (skipping hearing) → IllegalTransition`
- `Integration: adjudicate with good_time_loss=30 → charges.good_time_lost+=30, recompute fired, release date later`
- `Integration: PREA incident → prea_report=true, appears in PREA index`
- `Integration: appeal recorded → appeal_filed=true, audit row`

#### 6.3 — Programmes catalogue, enrolment & RNR

**What**: Enrol offenders in programmes, track attendance/completion, link to criminogenic needs, and award earned credits.

**Design**:
- `POST /offenders/{id}/programmes`, `PATCH /programmes/{id}` (attendance increments, completion). `programme_type`, `criminogenic_need` (RNR), `sessions_total`.
- On `status='completed'` with `outcome='successful'` and `earned_credit_eligible`: set `credit_days_earned`, increment `charges.earned_credit_days`, trigger recompute; set `certificate_issued`.
- Waitlist/capacity tracking; status transitions (waitlisted→enrolled→active→completed/withdrawn/removed).

**Testing**:
- `Unit: completing credit-eligible programme → credit_days_earned set per rule`
- `Integration: successful completion → earned_credit_days on charge increased, recompute fired`
- `Integration: mark sessions attended → sessions_attended increments, missed tracked`
- `Integration: enrol when programme tagged criminogenic_need → queryable by need for outcome reporting`

---

## Phase 7: Release Planning, Reporting & Compliance

### Purpose
Close the custody loop with a release workflow that refuses illegal releases (active detainers/holds), and deliver the reporting surface: population dashboards, length-of-stay, programme outcomes, and statutory PREA compliance reporting. After this phase the full MVP scope from features.md ships: booking → housing → release with PREA compliance and RBAC/audit.

### Tasks

#### 7.1 — Release workflow with hold/detainer gates

**What**: Authorise and execute release with validation gates that prevent wrongful release.

**Design**:
- `POST /bookings/{id}/release` body: `release_type`, requires `RELEASE_AUTHORISE`. Gates (each blocks with `409` + reason):
  1. No charge has `has_detainer=true` unfulfilled.
  2. No `court_events` warrant/detainer of type `detainer_lodged` without a matching `detainer_lifted`.
  3. `computed_release_date <= today` OR `release_type` is an early-release type with override + reason.
  4. No active disciplinary hold (open segregation sanction) unless overridden.
- On success: `bookings.status='released'`, `release_date`, `released_by_id`, `offenders.custody_status='released'`, vacate housing (population−1), Celery notification task to court/supervision agency (Phase 8 adapters; logged stub otherwise). Heavily audited (`cjis_relevant=true`).

**Testing**:
- `Unit: release gate detects active detainer → blocked`
- `Integration: release with active detainer → 409, no status change`
- `Integration: clean release → status='released', housing vacated, population-1, notification task enqueued, audit row`
- `Integration: early release with override + reason → allowed, reason audited`
- `Integration: release without RELEASE_AUTHORISE → 403`

#### 7.2 — Reporting & analytics

**What**: Population, length-of-stay, and programme-outcome reports as API endpoints + dashboard.

**Design**:
- `GET /reports/population?facility_id=&as_of=` → counts by custody_status, housing_unit, classification, gender; from indexed columns.
- `GET /reports/length-of-stay?facility_id=&from=&to=` → avg/median LOS from booking_date→release_date; cohort by charge_class.
- `GET /reports/programme-outcomes?facility_id=&need=` → completion rates by programme_type and criminogenic_need (RNR outcome view).
- Reports are read-only, facility-scoped, paginated; recidivism is a documented placeholder (requires post-release re-booking linkage, available via single offender record).

**Testing**:
- `Integration: population report → counts match seeded fixtures`
- `Integration: LOS report excludes still-active bookings`
- `Integration: programme-outcomes groups by criminogenic_need correctly`
- `Integration: report scoped to caller facility only`

#### 7.3 — PREA compliance reporting (28 CFR Part 115)

**What**: Statutory PREA reports: tour-compliance and PREA-incident summaries.

**Design**:
- `GET /reports/prea/tour-compliance?facility_id=&from=&to=` → per-unit expected vs actual tours, exception count and detail (reuses `domain/prea` scan), compliance percentage.
- `GET /reports/prea/incidents?facility_id=&from=&to=` → incidents where `prea_report=true`, grouped by `prea_category`, with status/finding distribution.
- Exportable as CSV and JSON; every access audited (`prea_relevant=true`).

**Testing**:
- `Integration: tour-compliance over a day with one missed tour → 1 exception, correct percentage`
- `Integration: PREA incident report → grouped by category, counts correct`
- `Integration: report access writes audit row with prea_relevant=true`
- `Integration: CSV export well-formed, headers present`

---

## Phase 8: Community Supervision, Court & Health Integrations (v1.1)

### Purpose
Extend beyond custody into the should-have scope: probation/parole caseload management, court warrant/detainer feeds, and HL7 v2 / FHIR R4B health interop. These build on the offender record and integration interfaces. Sub-phases 8B and 8C can be developed in parallel after 8A.

### Tasks

#### 8.1 (8A) — Community supervision caseload

**What**: Manage supervision cases with conditions, scheduled contacts, drug tests, violations, and ICAOS fields.

**Design**:
- `POST /offenders/{id}/supervision`, `PATCH /supervision/{id}`. `conditions_json[]`, `contact_standard`, `next_contact_due` (auto-scheduled by `domain/supervision`), drug-test fields, `violation_count`/`active_violation`, ICAOS sending/receiving state, fee/restitution cents.
- `POST /supervision/{id}/contacts` records a contact, advances `last_contact_date`/`next_contact_due`. `POST /supervision/{id}/violations` increments count, sets `active_violation`, may create a `court_events` `violation_hearing`.
- Officer caseload view `GET /users/{id}/caseload` with contacts due; `active_caseload` maintained on assignment.

**Testing**:
- `Unit: next_contact_due for weekly standard from a contact date → +7 days`
- `Integration: record contact → dates advance, audit row`
- `Integration: log violation → count+1, active_violation=true, court_event created`
- `Integration: ICAOS transfer fields set → appears in interstate index`

#### 8.2 (8B) — Court interface: warrants & detainers

**What**: Configurable adapter to ingest/emit warrants and detainers (NCIC/NLETS via partner), recorded as `court_events`.

**Design**:
- `CourtAdapter` Protocol: `ingest_warrant(payload) -> CourtEvent`, `emit_disposition(event)`. Ship a file/REST stub adapter; NLETS/NCIC adapter is a pluggable implementation gated behind CJIS-vetted config (not shipped active).
- Inbound warrant → `court_events` (`warrant_received`), sets `charges.has_detainer` where applicable; detainer lift → updates gate state used by Phase 7.1 release checks.
- NIEM 6.0 Justice serialiser (`integrations/niem`) for exchange payloads.

**Testing**:
- `Unit: NIEM serialiser emits valid Justice-domain person/charge structure (schema-validated)`
- `Integration (stub adapter): ingest warrant payload → court_event + detainer flag set`
- `Integration: detainer_lifted event → release gate for that booking clears`

#### 8.3 (8C) — Health integration: HL7 v2 + FHIR R4B

**What**: Adapters linking offender records to correctional EHRs for MAR and clinical data, respecting HIPAA and 42 CFR Part 2.

**Design**:
- `FhirClient` (R4B) resolves/creates a `Patient`, sets `offenders.fhir_patient_id`; pulls `MedicationAdministration` for MAR display (read-only flags only stored locally; full PHI stays in EHR).
- `Hl7v2Adapter` (MLLP) ingests ADT/medication messages, maps to local non-PHI flags (`medical_alert`, `mental_health_alert`).
- 42 CFR Part 2: substance-use data requires `substance_use_consent`; access writes audit (`part2_accessed=true`); no re-disclosure without consent record.

**Testing**:
- `Unit: FHIR Patient mapping from offender demographics → valid R4B resource`
- `Integration (mocked FHIR server): link patient → fhir_patient_id set, audit hipaa_relevant=true`
- `Integration: Part 2 data access without consent → 403, audit row`
- `Integration (mocked MLLP): ADT message → medical_alert flag set, no PHI persisted`

---

## Phase 9: AI-Native Augmentation & Bias Auditing

### Purpose
Deliver the AI-native differentiators as strictly human-in-the-loop, explainable, bias-audited augmentation — never autonomous decisions. Every AI output lands in `ai_suggestions` for accept/modify/reject, with PII/CJI sanitisation before any model call and a bias-audit toolkit for any scoring model. This is the project's stated ethical and competitive edge over black-box incumbents (COMPAS).

### Tasks

#### 9.1 — AI client, sanitisation & suggestion lifecycle

**What**: A guarded LLM client and the accept/modify/reject lifecycle backing all AI features.

**Design**:
- `ai/client.py`: `complete(prompt_template, context, *, redact=True)` via litellm. A `Sanitiser` strips/pseudonymises SSN, names, FBI/state numbers, and CJI before the prompt leaves the process when `cjis_mode`; mapping kept server-side to rehydrate the result.
- All outputs written to `ai_suggestions` with `model_id`, `model_version`, `confidence`, `explanation`, `pii_sanitised=true`, `status='pending'`.
- `POST /ai-suggestions/{id}/accept|modify|reject` requires `AI_ACCEPT`; records `accepted_by_id`, `feedback`; only on accept is the suggestion applied to the target entity. Every action audited (`actor_type='ai'` for generation).
- Versioned prompt templates in `ai/prompts/`.

**Testing**:
- `Unit: Sanitiser removes ssn/fbi_number from context; rehydration restores in output`
- `Integration (mocked LLM): generate suggestion → ai_suggestions row, status pending, sanitised`
- `Integration: accept without AI_ACCEPT permission → 403`
- `Integration: reject → status rejected, nothing applied, audit row`

#### 9.2 — AI features: incident drafting, case-plan & summarisation

**What**: Three flagship AI features built on 9.1.

**Design**:
- Incident-report drafting: `POST /incidents/{id}/ai-draft` from officer notes/voice transcript → structured `narrative` suggestion (human edits before save).
- Case-plan recommendation: `POST /offenders/{id}/ai-case-plan` grounded in the latest RNR assessment (`assessments`), returns programme recommendations tied to `criminogenic_need` with explicit rationale; never reads proprietary instrument internals.
- Parole-board / disclosure summarisation: `POST /offenders/{id}/ai-summary` → structured brief from documents/court_events.
- All return `ai_suggestions`; none mutate domain data without human accept.

**Testing**:
- `Integration (mocked LLM): incident draft → suggestion with narrative, not auto-saved`
- `Integration: case-plan recommendation cites the RNR need from the assessment`
- `Integration: summary generated only from facility-scoped, permitted documents`

#### 9.3 — Bias-audit toolkit

**What**: Metrics and reporting that audit any deployed scoring model for fairness, surfaced alongside scores.

**Design**:
- `ai/bias/`: `audit(scores, protected_attr, outcomes) -> BiasReport` computing demographic parity, equalized-odds difference, and calibration-by-group; writes to `assessments.bias_audit_json` / `ai_suggestions.bias_audit_json`.
- `GET /reports/bias-audit?instrument=&from=&to=` aggregates audits per instrument; flags instruments breaching configurable thresholds.
- Documentation explicitly forbids embedding COMPAS/LSI-R/ORAS; PSA is the shipped default.

**Testing**:
- `Unit: demographic parity on a fixture with known disparity → expected metric`
- `Unit: equalized-odds difference computed correctly on labelled fixture`
- `Integration: scoring assessment → bias_audit_json populated`
- `Integration: bias report flags instrument exceeding threshold`

---

## Phase 10: Hardening, Standards Conformance & Deployment

### Purpose
Bring the platform to a production-defensible state: CJIS/HIPAA/42-CFR-2/PREA conformance verification, OpenAPI spec publication, accessibility, performance, and CJIS-aligned deployment artefacts. After this phase the system is documented, conformance-checked, and deployable to a CJIS-compliant environment.

### Tasks

#### 10.1 — Security & compliance conformance

**What**: Verify and document CJIS, HIPAA, 42 CFR Part 2, and PREA controls; run security tooling.

**Design**:
- OWASP ASVS 4.0.3 + API Security Top 10 (2023) checklist mapped to endpoints. TLS 1.3 enforced (RFC 8446); encryption-at-rest documented.
- Audit-coverage test: every state-changing endpoint produces an audit row (automated assertion via a test harness that exercises the OpenAPI operation list).
- Redaction-in-logs test: structured logs scanned for SSN/CJI patterns → must be zero.
- bandit + `pip-audit`/`uv`-based dependency vulnerability scan in CI.

**Testing**:
- `Integration: every POST/PATCH/DELETE operation in OpenAPI produces ≥1 audit row`
- `Security: log output contains no SSN/FBI-number patterns`
- `Security: bandit and dependency scan report zero high-severity findings`
- `Integration: HTTP (non-TLS) request refused in prod config`

#### 10.2 — OpenAPI publication, SDK & docs

**What**: Publish the OpenAPI 3.1 spec, generate a client SDK, and write deployment docs — the openness differentiator.

**Design**:
- FastAPI emits OpenAPI 3.1; served at `/openapi.json` and rendered docs. Spec committed and diffed in CI (breaking-change gate).
- Generate a typed TS client into `frontend/lib` and a Python client package from the spec.
- `DEPLOYMENT.md`: CJIS deployment targets (AWS GovCloud / Azure Government), key management (Vault), sentence-engine human-review checkpoints, and the Apache-2.0 warranty-disclaimer guidance from research.md's legal summary.

**Testing**:
- `Integration: /openapi.json validates against OpenAPI 3.1 meta-schema`
- `CI: committed spec matches generated spec (no drift)`
- `Integration: generated TS client compiles and calls a live endpoint in E2E`

#### 10.3 — Accessibility, performance & E2E hardening

**What**: WCAG 2.2 AA verification, load testing of hot paths, and full-lifecycle E2E.

**Design**:
- Playwright + axe-core accessibility scan on officer console, kiosk, and supervisee portal screens → zero serious/critical violations (WCAG 2.2 AA).
- Load test: booking creation, cell-assignment concurrency, and movement/tour ingestion at target throughput; assert p95 latency budget and no FK/lock errors under contention.
- E2E lifecycle: book → charge → classify → house → programme → discipline (good-time loss) → recompute → release, asserting state and audit at each step.

**Testing**:
- `E2E: full custody lifecycle passes with correct final state and complete audit chain`
- `Accessibility: axe scan on all public screens → zero serious/critical`
- `Load: 100 concurrent cell assignments to distinct cells → all succeed, p95 within budget`
- `Load: contention on one cell's last bed → exactly one success, others 409`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation, Schema & Audit Spine      ─── required by everything
    │
Phase 2: Identity, AuthN/AuthZ & RBAC          ─── requires Phase 1
    │
Phase 3: Booking, Intake & Offender Record     ─── requires Phase 2  (core value begins)
    │
    ├── Phase 4: Housing, Movements & PREA Tours      ─── requires Phase 3
    │
    └── Phase 5: Sentence-Computation Engine          ─── requires Phase 3
             │   (5.1/5.2 are pure; can start in parallel with Phase 4)
             │
Phase 6: Classification, Disciplinary & Programmes    ─── requires Phases 4 & 5
    │   (6.2 good-time loss depends on Phase 5; 6.3 credits depend on Phase 5)
    │
Phase 7: Release Planning, Reporting & Compliance     ─── requires Phases 4, 5, 6
    │
Phase 8: Community Supervision, Court & Health (v1.1)  ─── requires Phase 3 (+ Phase 7 gates for 8B)
    ├── 8A Community supervision   ─── can parallel with 8B, 8C
    ├── 8B Court / warrants        ─── feeds Phase 7.1 release gates
    └── 8C Health (HL7/FHIR)       ─── can parallel with 8A, 8B
    │
Phase 9: AI-Native Augmentation & Bias Auditing       ─── requires Phases 3, 6 (assessments); 9.2 benefits from 8
    │
Phase 10: Hardening, Standards Conformance & Deploy    ─── requires all prior phases
```

**Parallelism opportunities:**
- Phases 4 and 5 can be developed concurrently once Phase 3 lands (5.1/5.2 are pure functions needing no custody endpoints).
- Within Phase 8, sub-phases 8A, 8B, 8C are independent and parallelisable; 8B should land before relying on its release-gate integration in production.
- Frontend console work can proceed in parallel from Phase 3 onward against the OpenAPI spec.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks in the phase implemented.
2. All unit and integration tests for the phase pass; sentence-engine fixtures (Phase 5) pass at 100%.
3. `ruff check` and `ruff format --check` pass.
4. `mypy --strict src` passes.
5. `bandit -r src` reports zero high-severity findings.
6. `docker compose build` succeeds; the compose stack starts healthy.
7. The phase's feature works end-to-end (demonstrated by at least one integration or E2E test).
8. Every new state-changing endpoint writes an `audit_log` row (verified by the audit-coverage harness from Phase 10.1, scoped to the new endpoints).
9. New config options documented in `.env.example` and `README.md`.
10. New API endpoints appear in the generated OpenAPI 3.1 spec; the committed spec is updated and diff-reviewed.
11. Alembic migrations created, reversible, and applied in CI against a clean Postgres (testcontainers).
12. New roles/permissions added to the RBAC matrix with separation-of-duties preserved.
13. Any CJI/PHI/Part-2-touching path verified to redact in logs and to record the correct audit compliance flags.
