# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Corrections & Offender Management · Created: 2026-05-26

## Philosophy

This model consolidates the corrections domain into a small number of wide tables where core identifiers and query-critical fields remain relational columns, while variable-depth structures — charges and sentences, housing history, programme enrolments, disciplinary records, supervision conditions, and jurisdiction-specific configurations — live in JSONB columns. Each major aggregate (facility, offender, custody record, supervision case) is a self-contained document that can be read in a single query.

Corrections data varies enormously across jurisdictions: sentence computation rules differ by state, charge code sets are jurisdiction-specific, classification instruments vary, and community supervision conditions range from simple reporting to intensive GPS monitoring with curfews. A normalized model requires ALTER TABLE for every new jurisdiction; this hybrid absorbs that variability in JSONB while maintaining relational integrity for the fields that drive operational queries (custody status, facility, offender identity, release dates).

The design treats the offender as the central aggregate — a single row contains booking history, current charges, housing, programmes, and assessments. For community supervision, a separate table maintains the supervision case with embedded contacts, conditions, and violations. This split reflects the operational reality: custody staff and community officers work in different contexts and rarely need cross-aggregate joins.

**Best for:** Multi-jurisdiction deployments, county jails needing rapid setup, agencies that frequently add state-specific fields without schema changes.

**Trade-offs:**
- (+) 6 tables vs. 15 — dramatically simpler schema management
- (+) New jurisdiction = JSONB config changes, not migrations
- (+) Full offender view is a single-row read
- (+) GIN indexes on JSONB support containment queries for charge codes, programme types, etc.
- (-) Sentence computation reads from JSONB instead of dedicated columns
- (-) No FK enforcement within JSONB (housing assignment validity is application-enforced)
- (-) Large offender records for long-term inmates with extensive history
- (-) CJIS/HIPAA compliance boundaries within a single JSONB column require field-level access control logic

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CJIS Security Policy | CJIS-relevant data flagged in audit log; FIDO2 auth config |
| NIEM Justice Domain 6.0 | niem_person_id on offenders; niem identifiers in charges_json |
| HL7 FHIR R4/R5 | fhir_patient_id on offenders for EHR linkage |
| HIPAA / 42 CFR Part 2 | Medical and substance use data in separate JSONB keys for scoping |
| PREA (28 CFR Part 115) | Tour data in movements; PREA screening in bookings_json |
| ISO 19794 | Biometric references in offenders.identity_json |
| PSA | Default assessment instrument; scores in assessments_json |
| ICAOS | Interstate compact fields in supervision.compact_json |
| OAuth 2.0 / OIDC / FIDO2 | Auth config in facilities.staff_json |

---

## Core Tables

### facilities

```sql
CREATE TABLE facilities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    facility_type   TEXT NOT NULL CHECK (facility_type IN (
                        'county_jail', 'state_prison', 'federal_prison',
                        'juvenile_detention', 'community_corrections',
                        'probation_office', 'parole_office',
                        'work_release', 'halfway_house',
                        'electronic_monitoring_center'
                    )),
    security_level  TEXT,
    state_code      TEXT,
    county_fips     TEXT,
    ori_number      TEXT,
    rated_capacity  INTEGER,
    identity_json   JSONB NOT NULL DEFAULT '{}',
    -- { "niem_org_id": "...", "timezone": "America/Chicago",
    --   "address": {...}, "phone": "...", "warden": "..." }
    housing_json    JSONB NOT NULL DEFAULT '[]',
    -- [{ "unit_id": "...", "name": "Pod A", "type": "general_population",
    --    "security_level": "medium", "gender": "male",
    --    "capacity": 48, "current_pop": 42, "is_cell": false,
    --    "cells": [
    --      { "cell_id": "...", "name": "A-101", "beds": 2,
    --        "occupied": 1, "status": "active" }
    --    ] }]
    staff_json      JSONB NOT NULL DEFAULT '[]',
    -- [{ "user_id": "...", "email": "...", "name": "...",
    --    "badge": "1234", "role": "floor_officer",
    --    "cjis_certified": true, "fido2_registered": true,
    --    "caseload_max": null, "is_active": true }]
    config_json     JSONB NOT NULL DEFAULT '{}',
    -- { "sentence_jurisdiction": "US-TX",
    --   "sentence_rules_version": "2026.1",
    --   "booking_number_format": "BK-{YYYY}-{SEQ:6}",
    --   "charge_code_set": "tx_penal_code_2025",
    --   "classification_instrument": "objective_jail_classification",
    --   "prea_tour_interval_minutes": 30,
    --   "gps_vendor": "bi_smartlink",
    --   "telephony_vendor": "viapath",
    --   "ehr_integration": { "protocol": "fhir_r4", "url": "..." } }
    programmes_json JSONB NOT NULL DEFAULT '[]',
    -- [{ "programme_id": "...", "name": "GED Prep", "type": "education_ged",
    --    "instructor": "...", "capacity": 20, "enrolled": 15,
    --    "schedule": "MWF 9-11", "criminogenic_need": "education_employment",
    --    "credit_eligible": true }]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_facilities_type ON facilities (facility_type);
CREATE INDEX idx_facilities_state ON facilities (state_code);
CREATE INDEX idx_facilities_ori ON facilities (ori_number) WHERE ori_number IS NOT NULL;
CREATE INDEX idx_facilities_housing ON facilities USING GIN (housing_json);
CREATE INDEX idx_facilities_programmes ON facilities USING GIN (programmes_json);
```

### offenders

```sql
CREATE TABLE offenders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id         UUID NOT NULL REFERENCES facilities(id),
    offender_number     TEXT NOT NULL,
    first_name          TEXT NOT NULL,
    last_name           TEXT NOT NULL,
    date_of_birth       DATE NOT NULL,
    custody_status      TEXT NOT NULL DEFAULT 'free' CHECK (custody_status IN (
                            'free', 'booked', 'classified', 'housed',
                            'in_transit', 'released', 'escaped',
                            'deceased', 'community_supervision'
                        )),
    current_facility_id UUID REFERENCES facilities(id),
    niem_person_id      TEXT,
    fhir_patient_id     TEXT,
    identity_json       JSONB NOT NULL DEFAULT '{}',
    -- { "middle_name": "...", "suffix": "...", "alias_names": [...],
    --   "gender": "male", "race": "white", "ethnicity": "not_hispanic_latino",
    --   "language": "en", "interpreter_needed": false,
    --   "ssn_last_four": "5678", "state_id": "...", "fbi_number": "...",
    --   "fingerprint_ref": "...", "mugshot_ref": "...",
    --   "address": {...}, "phone": "...", "emergency_contact": {...} }
    bookings_json       JSONB NOT NULL DEFAULT '[]',
    -- [{ "booking_id": "...", "booking_number": "BK-2026-000042",
    --    "type": "new_arrest", "status": "active",
    --    "booking_date": "2026-05-20T14:30:00Z",
    --    "booked_by": "...", "identity_verified": true,
    --    "arresting_agency": "APD", "arrest_date": "2026-05-20T13:00:00Z",
    --    "property": [...],
    --    "classification": { "score": 28, "level": "medium", "date": "..." },
    --    "keep_separate": [{ "offender_id": "...", "reason": "co-defendant" }],
    --    "prea_screening": { "risk_level": "neither", "date": "..." },
    --    "release": null }]
    charges_json        JSONB NOT NULL DEFAULT '[]',
    -- [{ "charge_id": "...", "booking_id": "...",
    --    "statute": "PC 22.01(a)(1)", "description": "Assault Bodily Injury",
    --    "class": "misdemeanor_a", "status": "convicted",
    --    "niem_charge_id": "...", "ncic_code": "1301",
    --    "sentence": { "type": "split", "incarceration_days": 180,
    --      "probation_months": 24, "start_date": "2026-06-01",
    --      "jail_credit_days": 12, "good_time_rate": 0.33,
    --      "good_time_earned": 0, "earned_credits": 0,
    --      "computed_release": "2026-10-15",
    --      "rule_version": "tx_2026.1", "last_computed": "..." },
    --    "bond": { "type": "surety", "amount": 500000 },
    --    "concurrent_with": [], "consecutive_to": [],
    --    "detainer": null }]
    housing_json        JSONB NOT NULL DEFAULT '{}',
    -- { "current": { "unit_id": "...", "unit_name": "Pod A",
    --    "cell_id": "...", "cell_name": "A-101", "since": "2026-05-20" },
    --   "history": [
    --     { "unit": "Intake", "from": "...", "to": "...", "reason": "classification" },
    --     { "unit": "Pod A / A-101", "from": "...", "to": null, "reason": "assignment" }
    --   ] }
    programmes_json     JSONB NOT NULL DEFAULT '[]',
    -- [{ "enrolment_id": "...", "programme_id": "...", "name": "GED Prep",
    --    "type": "education_ged", "status": "active",
    --    "enrolled_date": "2026-06-01", "sessions_attended": 8,
    --    "sessions_total": 40, "criminogenic_need": "education_employment",
    --    "credit_days_earned": 5, "outcome": null }]
    assessments_json    JSONB NOT NULL DEFAULT '[]',
    -- [{ "id": "...", "type": "custody_classification",
    --    "instrument": "oj_classification", "date": "2026-05-20",
    --    "assessed_by": "...", "scores": { "security_level": "medium", "points": 28 },
    --    "overall_risk": "moderate", "next_due": "2026-11-20",
    --    "bias_audit": null }]
    incidents_json      JSONB NOT NULL DEFAULT '[]',
    -- [{ "incident_id": "...", "number": "INC-2026-0012",
    --    "type": "fight", "severity": "moderate", "date": "2026-06-15",
    --    "role": "participant", "location": "Pod A dayroom",
    --    "finding": "guilty", "sanctions": [...] }]
    medical_json        JSONB NOT NULL DEFAULT '{}',
    -- HIPAA-protected
    -- { "alerts": { "medical": true, "mental_health": false,
    --    "suicide_watch": false, "substance_use": true },
    --   "conditions": [...], "medications_received": [...],
    --   "ehr_link": "fhir://..." }
    -- 42 CFR Part 2 substance use data kept separate:
    substance_use_json  JSONB NOT NULL DEFAULT '{}',
    -- { "flag": true, "programme_referral": "...",
    --   "consent_to_disclose": false }
    reentry_json        JSONB NOT NULL DEFAULT '{}',
    -- { "plan_status": "in_progress",
    --   "housing": { "status": "identified", "provider": "..." },
    --   "employment": { "status": "referred", "employer": "..." },
    --   "community_support": [...],
    --   "projected_release": "2026-10-15",
    --   "parole_hearing_date": "2026-09-01" }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_offenders_number ON offenders (facility_id, offender_number);
CREATE INDEX idx_offenders_name ON offenders (last_name, first_name);
CREATE INDEX idx_offenders_dob ON offenders (date_of_birth);
CREATE INDEX idx_offenders_status ON offenders (custody_status);
CREATE INDEX idx_offenders_niem ON offenders (niem_person_id) WHERE niem_person_id IS NOT NULL;
CREATE INDEX idx_offenders_fhir ON offenders (fhir_patient_id) WHERE fhir_patient_id IS NOT NULL;
CREATE INDEX idx_offenders_bookings ON offenders USING GIN (bookings_json);
CREATE INDEX idx_offenders_charges ON offenders USING GIN (charges_json);
CREATE INDEX idx_offenders_programmes ON offenders USING GIN (programmes_json);
CREATE INDEX idx_offenders_assessments ON offenders USING GIN (assessments_json);
```

### supervision

```sql
CREATE TABLE supervision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    supervision_type TEXT NOT NULL CHECK (supervision_type IN (
                        'pretrial', 'probation', 'parole',
                        'mandatory_release', 'community_control',
                        'drug_court', 'mental_health_court',
                        'veterans_court', 'interstate_compact'
                    )),
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'pending', 'active', 'absconded', 'revoked',
                        'completed', 'terminated_early',
                        'transferred', 'deceased'
                    )),
    assigned_officer_id UUID,
    risk_level      TEXT,
    start_date      DATE NOT NULL,
    expiration_date DATE,
    court_case_number TEXT,
    conditions_json JSONB NOT NULL DEFAULT '[]',
    -- [{ "condition": "no alcohol", "type": "substance",
    --    "compliance": "compliant", "last_checked": "2026-05-20" },
    --  { "condition": "GPS monitoring", "type": "electronic",
    --    "vendor": "bi_smartlink", "device_id": "BL-9876",
    --    "curfew": { "start": "21:00", "end": "06:00" } }]
    contacts_json   JSONB NOT NULL DEFAULT '[]',
    -- [{ "contact_id": "...", "date": "2026-05-20T10:30:00Z",
    --    "type": "office_visit", "officer": "...",
    --    "notes": "Reported on time. Employment stable.",
    --    "drug_test": { "administered": true, "result": "negative" },
    --    "location": { "lat": 30.27, "lng": -97.74 } }]
    violations_json JSONB NOT NULL DEFAULT '[]',
    -- [{ "violation_id": "...", "date": "2026-07-15",
    --    "type": "failed_drug_test", "substance": "cannabis",
    --    "status": "hearing_scheduled", "hearing_date": "2026-08-01",
    --    "outcome": null, "sanction": null }]
    fees_json       JSONB NOT NULL DEFAULT '{}',
    -- { "supervision_fee": { "assessed": 240000, "paid": 80000, "waived": 0 },
    --   "restitution": { "owed": 500000, "paid": 125000 },
    --   "payments": [{ "date": "...", "amount": 10000, "type": "supervision_fee" }] }
    compact_json    JSONB NOT NULL DEFAULT '{}',
    -- { "sending_state": "US-FL", "receiving_state": "US-TX",
    --   "transfer_date": "2026-03-01", "compact_case_id": "..." }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_supervision_offender ON supervision (offender_id);
CREATE INDEX idx_supervision_officer ON supervision (assigned_officer_id);
CREATE INDEX idx_supervision_status ON supervision (facility_id, status) WHERE status = 'active';
CREATE INDEX idx_supervision_type ON supervision (supervision_type);
CREATE INDEX idx_supervision_conditions ON supervision USING GIN (conditions_json);
CREATE INDEX idx_supervision_contacts ON supervision USING GIN (contacts_json);
CREATE INDEX idx_supervision_violations ON supervision USING GIN (violations_json);
```

---

## AI & Audit

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID,
    suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
                        'incident_draft', 'case_plan_recommendation',
                        'programme_match', 'parole_summary',
                        'risk_pattern', 'anomaly_detection',
                        'translation', 'classification_recommendation',
                        'reentry_resource', 'early_warning',
                        'sentence_audit', 'prea_tour_exception',
                        'bias_audit', 'document_summarisation'
                    )),
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'modified', 'expired'
                    )),
    model_id        TEXT NOT NULL,
    suggestion_json JSONB NOT NULL,
    confidence      NUMERIC(4, 3),
    explanation     TEXT,
    bias_audit_json JSONB,
    accepted_by     TEXT,
    accepted_at     TIMESTAMPTZ,
    feedback        TEXT,
    pii_sanitised   BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_suggestions_offender ON ai_suggestions (offender_id);
CREATE INDEX idx_ai_suggestions_type ON ai_suggestions (suggestion_type);
CREATE INDEX idx_ai_suggestions_pending ON ai_suggestions (status) WHERE status = 'pending';
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    user_id         UUID,
    actor_type      TEXT NOT NULL DEFAULT 'user' CHECK (actor_type IN (
                        'user', 'system', 'ai', 'integration',
                        'cron', 'handheld_device', 'kiosk'
                    )),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    changes_json    JSONB,
    ip_address      INET,
    device_id       TEXT,
    session_id      TEXT,
    cjis_relevant   BOOLEAN NOT NULL DEFAULT false,
    hipaa_relevant  BOOLEAN NOT NULL DEFAULT false,
    phi_accessed    BOOLEAN NOT NULL DEFAULT false,
    part2_accessed  BOOLEAN NOT NULL DEFAULT false,
    prea_relevant   BOOLEAN NOT NULL DEFAULT false,
    reason          TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_facility ON audit_log (facility_id, created_at);
CREATE INDEX idx_audit_log_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_log_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_log_cjis ON audit_log (cjis_relevant, created_at) WHERE cjis_relevant = true;
CREATE INDEX idx_audit_log_hipaa ON audit_log (hipaa_relevant, created_at) WHERE hipaa_relevant = true;
CREATE INDEX idx_audit_log_part2 ON audit_log (part2_accessed, created_at) WHERE part2_accessed = true;
CREATE INDEX idx_audit_log_prea ON audit_log (prea_relevant, created_at) WHERE prea_relevant = true;
```

---

## Example Queries

### Find offenders with approaching release dates

```sql
SELECT id, offender_number, first_name, last_name,
       c->>'statute' AS top_charge,
       (c->'sentence'->>'computed_release')::date AS release_date
FROM offenders,
     jsonb_array_elements(charges_json) AS c
WHERE custody_status = 'housed'
  AND facility_id = $1
  AND (c->'sentence'->>'computed_release')::date BETWEEN now() AND now() + interval '30 days'
ORDER BY (c->'sentence'->>'computed_release')::date;
```

### Population dashboard by housing unit type

```sql
SELECT h->>'name' AS unit_name,
       h->>'type' AS unit_type,
       (h->>'capacity')::int AS capacity,
       (h->>'current_pop')::int AS population,
       (h->>'capacity')::int - (h->>'current_pop')::int AS vacancy
FROM facilities,
     jsonb_array_elements(housing_json) AS h
WHERE id = $1
ORDER BY h->>'name';
```

### Community supervision violations requiring hearings

```sql
SELECT s.id, o.offender_number, o.first_name, o.last_name,
       s.supervision_type, v->>'type' AS violation_type,
       (v->>'hearing_date')::date AS hearing_date
FROM supervision s
JOIN offenders o ON o.id = s.offender_id,
     jsonb_array_elements(s.violations_json) AS v
WHERE s.status = 'active'
  AND s.facility_id = $1
  AND v->>'status' = 'hearing_scheduled'
ORDER BY (v->>'hearing_date')::date;
```

### Programme completion rates by criminogenic need

```sql
SELECT p->>'criminogenic_need' AS need,
       count(*) AS total_enrolments,
       count(*) FILTER (WHERE p->>'outcome' = 'successful') AS successful,
       round(100.0 * count(*) FILTER (WHERE p->>'outcome' = 'successful') / count(*), 1) AS success_pct
FROM offenders,
     jsonb_array_elements(programmes_json) AS p
WHERE facility_id = $1
  AND p->>'status' IN ('completed', 'withdrawn', 'removed')
GROUP BY p->>'criminogenic_need'
ORDER BY success_pct DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Facility | 1 | Housing, staff, programmes, config all in JSONB |
| Offender | 1 | Central aggregate: bookings, charges, housing, programmes, assessments, medical |
| Supervision | 1 | Community supervision with conditions, contacts, violations, fees |
| AI & Audit | 2 | Suggestions and partitioned audit log |
| **Total** | **6** | One additional table (movements) could be added for high-volume facilities |

---

## Key Design Decisions

1. **Offender as central aggregate** — all custody-related data (bookings, charges, sentences, housing, programmes, assessments, incidents) lives in one row. An officer's "pull up this inmate" view is a single SELECT.

2. **Separate supervision table** — community supervision cases are a distinct aggregate because they have different lifecycle, different officers, different query patterns (caseload views), and may span multiple custody episodes. An offender with multiple probation/parole terms has multiple supervision rows.

3. **Housing as facility-level JSONB** — the unit/cell hierarchy lives in `facilities.housing_json`, making facility configuration a single document. Population counts are updated in-place. For facilities with thousands of cells, this may need to be split, but for typical county jails (50-500 beds) a single JSONB document is manageable.

4. **Sentence data embedded in charges_json** — each charge entry contains its sentence and computation fields. The sentence engine reads/writes to these JSONB paths. This keeps charge-sentence pairing atomic and avoids join overhead during computation.

5. **42 CFR Part 2 in separate JSONB key** — `substance_use_json` is isolated from `medical_json` to support the distinct access-control and re-disclosure rules. Application middleware can enforce Part 2 access independently of general HIPAA PHI controls.

6. **Contact history embedded in supervision** — field contacts, office visits, and drug test results live in `supervision.contacts_json` as an ordered array. For high-contact-volume officers, pagination uses array slicing (`contacts_json[offset:limit]`).

7. **Programme catalogue at facility level** — `facilities.programmes_json` is the programme catalogue; `offenders.programmes_json` tracks enrolments. This avoids a separate programmes table while keeping catalogue management at the facility.

8. **Movement tracking omitted from core schema** — high-volume movement/cell-check data could grow large in JSONB. For facilities with RFID/handheld integration, a dedicated `movements` table (as in the normalized model) may be added. For facilities using manual tracking, movement history in `offenders.housing_json.history` suffices.
