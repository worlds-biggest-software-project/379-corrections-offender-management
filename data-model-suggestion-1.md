# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Corrections & Offender Management · Created: 2026-05-26

## Philosophy

This model assigns a dedicated table to every major corrections domain concept — facilities, offenders, bookings, charges, sentences, housing units, movements, programmes, incidents, assessments, supervision, court events, and documents — connected through explicit foreign keys. The design follows the offender lifecycle from booking through custody, programming, release, and community supervision, with referential integrity enforced at every transition point.

The schema is aligned with NIEM Justice Domain exchange models for inter-agency data sharing and separates CJIS-governed data (criminal history, warrants) from HIPAA/42 CFR Part 2-protected health data at the table level. Sentence computation is supported through dedicated `charges` and `sentences` columns with jurisdiction-specific rule metadata, enabling the pluggable sentence-computation engine described in the project specification.

Risk assessment uses a bring-your-own-instrument pattern: the `assessments` table stores structured scores from any instrument (PSA, validated open tools, or agency-licensed instruments) without embedding proprietary item content.

**Best for:** State departments of corrections, large county jails, and agencies needing NIEM-compliant data exchange, CJIS audit compliance, and clear separation of custody vs. community supervision data.

**Trade-offs:**
- (+) Direct FK enforcement prevents illegal states (e.g., movement to nonexistent housing unit)
- (+) NIEM-aligned identifiers enable court, NLETS, and NCIC interoperability
- (+) Sentence computation fields are first-class columns — rule engine reads directly
- (+) CJIS, HIPAA, and 42 CFR Part 2 data segregated at table level
- (-) 15 tables with extensive foreign keys; schema migrations require coordination
- (-) Jurisdiction-specific fields (state sentence rules, local charge codes) need config tables or ALTER TABLE
- (-) Community supervision and custody share the offender record but have different lifecycle concerns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CJIS Security Policy | Audit log with cjis_relevant flag; FIDO2/Advanced Auth on users; encryption columns |
| NIEM Justice Domain 6.0 | niem_person_id, niem_case_id on offenders and charges for exchange |
| NLETS | Warrant/detainer events reference NLETS message IDs |
| NCIC | ncic_number on warrants/detainers for nationwide tracking |
| HL7 FHIR R4/R5 | fhir_patient_id on offenders for correctional EHR linkage |
| HIPAA | Medical fields isolated; phi_accessed audit flag |
| 42 CFR Part 2 | Substance use data flagged separately from general medical |
| PREA (28 CFR Part 115) | Tour verification events, PREA screening on bookings |
| ISO 19794 | Biometric data references on bookings (fingerprint, face) |
| PSA (Public Safety Assessment) | Default risk instrument; scores stored in assessments |
| ICAOS | Interstate compact fields on supervision for transfer tracking |
| OAuth 2.0 / OIDC / FIDO2 | User auth model supports CJIS Advanced Authentication |
| CloudEvents 1.0 | Event metadata pattern for movement/tour audit entries |
| NIST SP 800-53 Rev 5 | Audit log satisfies AU-2/AU-3/AU-12; access control model for AC controls |

---

## Facility & Staff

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
    security_level  TEXT CHECK (security_level IN (
                        'minimum', 'medium', 'maximum', 'supermax',
                        'community', 'not_applicable'
                    )),
    state_code      TEXT,                -- ISO 3166-2
    county_fips     TEXT,
    ori_number      TEXT,                -- CJIS ORI
    niem_org_id     TEXT,
    rated_capacity  INTEGER,
    operational_capacity INTEGER,
    timezone        TEXT NOT NULL DEFAULT 'America/New_York',
    config_json     JSONB NOT NULL DEFAULT '{}',
    -- { "sentence_jurisdiction": "US-TX",
    --   "sentence_rule_version": "2026.1",
    --   "booking_number_format": "BK-{YYYY}-{SEQ:6}",
    --   "prea_tour_interval_minutes": 30,
    --   "classification_instrument": "objective_jail_classification",
    --   "charge_code_set": "tx_penal_code_2025",
    --   "gps_vendor": "bi_smartlink",
    --   "telephony_vendor": "viapath" }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_facilities_type ON facilities (facility_type);
CREATE INDEX idx_facilities_state ON facilities (state_code);
CREATE INDEX idx_facilities_ori ON facilities (ori_number) WHERE ori_number IS NOT NULL;
```

### users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    email           TEXT NOT NULL UNIQUE,
    full_name       TEXT NOT NULL,
    badge_number    TEXT,
    role            TEXT NOT NULL CHECK (role IN (
                        'booking_officer', 'floor_officer', 'shift_supervisor',
                        'classification_officer', 'case_manager',
                        'programme_coordinator', 'medical_staff', 'mental_health',
                        'warden', 'deputy_warden', 'facility_admin',
                        'probation_officer', 'parole_officer', 'field_supervisor',
                        'records_clerk', 'transport_officer',
                        'prea_coordinator', 'system_admin'
                    )),
    caseload_max    INTEGER,
    active_caseload INTEGER NOT NULL DEFAULT 0,
    cjis_certified  BOOLEAN NOT NULL DEFAULT false,
    cjis_certified_at TIMESTAMPTZ,
    hipaa_trained   BOOLEAN NOT NULL DEFAULT false,
    fido2_registered BOOLEAN NOT NULL DEFAULT false,  -- CJIS Advanced Auth
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_facility ON users (facility_id);
CREATE INDEX idx_users_role ON users (facility_id, role);
CREATE INDEX idx_users_badge ON users (badge_number) WHERE badge_number IS NOT NULL;
```

---

## Offender Management

### offenders

```sql
CREATE TABLE offenders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id         UUID NOT NULL REFERENCES facilities(id),
    offender_number     TEXT NOT NULL,        -- agency-assigned ID
    first_name          TEXT NOT NULL,
    middle_name         TEXT,
    last_name           TEXT NOT NULL,
    suffix              TEXT,
    alias_names         TEXT[] DEFAULT '{}',
    date_of_birth       DATE NOT NULL,
    gender              TEXT NOT NULL CHECK (gender IN (
                            'male', 'female', 'non_binary', 'transgender_male',
                            'transgender_female', 'intersex'
                        )),
    race                TEXT,
    ethnicity           TEXT CHECK (ethnicity IN (
                            'hispanic_latino', 'not_hispanic_latino', 'unknown'
                        )),
    primary_language    TEXT,                 -- ISO 639-1
    interpreter_needed  BOOLEAN NOT NULL DEFAULT false,
    ssn_last_four       TEXT,
    -- External identifiers
    niem_person_id      TEXT,
    fhir_patient_id     TEXT,                -- correctional EHR link
    state_id_number     TEXT,                -- state DOC number
    fbi_number          TEXT,                -- FBI UCN
    -- Biometrics (references, not raw data)
    fingerprint_ref     TEXT,                -- LiveScan/ABIS reference
    mugshot_ref         TEXT,                -- photo storage reference
    -- Current status
    custody_status      TEXT NOT NULL DEFAULT 'free' CHECK (custody_status IN (
                            'free', 'booked', 'classified', 'housed',
                            'in_transit', 'released', 'escaped',
                            'deceased', 'community_supervision'
                        )),
    current_facility_id UUID REFERENCES facilities(id),
    current_housing_id  UUID,                -- FK added after housing_units table
    -- PREA screening
    prea_screening_date DATE,
    prea_risk_level     TEXT CHECK (prea_risk_level IN (
                            'potential_victim', 'potential_aggressor',
                            'both', 'neither', 'not_screened'
                        )),
    -- Medical flags (non-PHI; PHI in EHR via FHIR)
    medical_alert       BOOLEAN NOT NULL DEFAULT false,
    mental_health_alert BOOLEAN NOT NULL DEFAULT false,
    suicide_watch       BOOLEAN NOT NULL DEFAULT false,
    substance_use_flag  BOOLEAN NOT NULL DEFAULT false,  -- 42 CFR Part 2 trigger
    -- Community supervision
    supervision_status  TEXT CHECK (supervision_status IN (
                            'none', 'pretrial', 'probation', 'parole',
                            'mandatory_release', 'community_control',
                            'interstate_compact', 'completed', 'revoked'
                        )),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_offenders_number ON offenders (facility_id, offender_number);
CREATE INDEX idx_offenders_name ON offenders (last_name, first_name);
CREATE INDEX idx_offenders_dob ON offenders (date_of_birth);
CREATE INDEX idx_offenders_status ON offenders (custody_status);
CREATE INDEX idx_offenders_fbi ON offenders (fbi_number) WHERE fbi_number IS NOT NULL;
CREATE INDEX idx_offenders_niem ON offenders (niem_person_id) WHERE niem_person_id IS NOT NULL;
CREATE INDEX idx_offenders_fhir ON offenders (fhir_patient_id) WHERE fhir_patient_id IS NOT NULL;
CREATE INDEX idx_offenders_supervision ON offenders (supervision_status)
    WHERE supervision_status IS NOT NULL AND supervision_status != 'none';
```

---

## Booking & Charges

### bookings

```sql
CREATE TABLE bookings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    booking_number  TEXT NOT NULL,
    booking_type    TEXT NOT NULL CHECK (booking_type IN (
                        'new_arrest', 'warrant', 'court_order',
                        'probation_violation', 'parole_violation',
                        'transfer_in', 'self_surrender',
                        'weekend_program', 'work_release_return'
                    )),
    status          TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                        'active', 'released', 'transferred', 'deceased', 'escaped'
                    )),
    booking_date    TIMESTAMPTZ NOT NULL,
    -- Identity verification
    identity_verified BOOLEAN NOT NULL DEFAULT false,
    identity_method TEXT CHECK (identity_method IN (
                        'fingerprint', 'photo_id', 'facial_recognition',
                        'booking_officer', 'biometric_match'
                    )),
    -- Arresting info
    arresting_agency TEXT,
    arresting_officer TEXT,
    arrest_date     TIMESTAMPTZ,
    arrest_location TEXT,
    -- Property
    property_json   JSONB NOT NULL DEFAULT '[]',
    -- [{ "item": "wallet", "description": "...", "serial": null,
    --    "storage_location": "B-142", "released_to": null }]
    -- Medications received
    medications_received TEXT[] DEFAULT '{}',  -- HIPAA: names only, dosage in EHR
    -- Classification screening
    classification_score INTEGER,
    classification_level TEXT CHECK (classification_level IN (
                        'minimum', 'medium', 'maximum', 'administrative_segregation',
                        'protective_custody', 'medical', 'mental_health'
                    )),
    classification_date TIMESTAMPTZ,
    classified_by_id UUID REFERENCES users(id),
    -- Separation rules
    keep_separate_from UUID[] DEFAULT '{}',   -- offender IDs
    keep_separate_reasons TEXT[] DEFAULT '{}',
    -- PREA
    prea_screened   BOOLEAN NOT NULL DEFAULT false,
    prea_screening_json JSONB,
    -- Booking officer
    booked_by_id    UUID NOT NULL REFERENCES users(id),
    -- Release
    release_date    TIMESTAMPTZ,
    release_type    TEXT CHECK (release_type IN (
                        'bond', 'ror', 'time_served', 'sentence_complete',
                        'parole', 'mandatory_release', 'court_order',
                        'transfer', 'death', 'escape',
                        'charges_dropped', 'probation'
                    )),
    released_by_id  UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_bookings_number ON bookings (facility_id, booking_number);
CREATE INDEX idx_bookings_offender ON bookings (offender_id);
CREATE INDEX idx_bookings_status ON bookings (facility_id, status);
CREATE INDEX idx_bookings_date ON bookings (booking_date);
CREATE INDEX idx_bookings_active ON bookings (facility_id, status) WHERE status = 'active';
```

### charges

```sql
CREATE TABLE charges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id      UUID NOT NULL REFERENCES bookings(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    charge_number   INTEGER NOT NULL,        -- sequence within booking
    statute_code    TEXT NOT NULL,
    statute_description TEXT NOT NULL,
    charge_class    TEXT NOT NULL CHECK (charge_class IN (
                        'felony_1', 'felony_2', 'felony_3', 'felony_capital',
                        'misdemeanor_a', 'misdemeanor_b', 'misdemeanor_c',
                        'infraction', 'violation', 'other'
                    )),
    charge_status   TEXT NOT NULL DEFAULT 'pending' CHECK (charge_status IN (
                        'pending', 'filed', 'bound_over', 'indicted',
                        'convicted', 'acquitted', 'dismissed',
                        'nolle_prosequi', 'pled_guilty', 'pled_no_contest'
                    )),
    -- NIEM charge identifiers
    niem_charge_id  TEXT,
    ncic_code       TEXT,                    -- NCIC offense code
    -- Sentence (populated upon conviction)
    sentence_type   TEXT CHECK (sentence_type IN (
                        'incarceration', 'probation', 'split',
                        'time_served', 'fine_only', 'community_service',
                        'deferred_adjudication', 'life', 'life_without_parole',
                        'death'
                    )),
    sentence_years  INTEGER,
    sentence_months INTEGER,
    sentence_days   INTEGER,
    sentence_start_date DATE,
    -- Credits
    jail_credit_days INTEGER NOT NULL DEFAULT 0,
    good_time_rate  NUMERIC(4, 2),           -- e.g., 0.50 for day-for-day
    good_time_earned INTEGER NOT NULL DEFAULT 0,
    good_time_lost  INTEGER NOT NULL DEFAULT 0,
    earned_credit_days INTEGER NOT NULL DEFAULT 0,
    -- Computed dates (updated by sentence engine)
    computed_release_date DATE,
    parole_eligibility_date DATE,
    mandatory_release_date DATE,
    max_expiration_date DATE,
    -- Sentence modifiers
    concurrent_with UUID[] DEFAULT '{}',     -- other charge IDs
    consecutive_to  UUID[] DEFAULT '{}',     -- other charge IDs
    -- Detainers
    has_detainer    BOOLEAN NOT NULL DEFAULT false,
    detainer_agency TEXT,
    detainer_warrant TEXT,
    -- Computation metadata
    computation_rule_version TEXT,            -- jurisdiction rule pack version
    last_computed_at TIMESTAMPTZ,
    computed_by     TEXT,                     -- 'engine' or user_id
    bond_amount     BIGINT,                  -- cents
    bond_type       TEXT CHECK (bond_type IN (
                        'cash', 'surety', 'personal_recognizance',
                        'property', 'none', 'no_bond'
                    )),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_charges_booking ON charges (booking_id);
CREATE INDEX idx_charges_offender ON charges (offender_id);
CREATE INDEX idx_charges_status ON charges (charge_status);
CREATE INDEX idx_charges_release ON charges (computed_release_date)
    WHERE computed_release_date IS NOT NULL;
CREATE INDEX idx_charges_niem ON charges (niem_charge_id) WHERE niem_charge_id IS NOT NULL;
CREATE INDEX idx_charges_detainer ON charges (has_detainer) WHERE has_detainer = true;
```

---

## Housing & Movements

### housing_units

```sql
CREATE TABLE housing_units (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    unit_name       TEXT NOT NULL,        -- e.g., "Pod A", "Cell Block 3"
    unit_type       TEXT NOT NULL CHECK (unit_type IN (
                        'general_population', 'administrative_segregation',
                        'protective_custody', 'medical', 'mental_health',
                        'intake', 'work_release', 'trusty',
                        'death_row', 'solitary', 'dormitory'
                    )),
    security_level  TEXT CHECK (security_level IN (
                        'minimum', 'medium', 'maximum', 'supermax'
                    )),
    gender_designation TEXT CHECK (gender_designation IN (
                        'male', 'female', 'mixed'
                    )),
    rated_capacity  INTEGER NOT NULL,
    current_population INTEGER NOT NULL DEFAULT 0,
    parent_unit_id  UUID REFERENCES housing_units(id),  -- pod → cell hierarchy
    is_cell         BOOLEAN NOT NULL DEFAULT false,      -- leaf = individual cell
    bed_count       INTEGER,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_housing_facility ON housing_units (facility_id);
CREATE INDEX idx_housing_type ON housing_units (facility_id, unit_type);
CREATE INDEX idx_housing_parent ON housing_units (parent_unit_id);
CREATE INDEX idx_housing_vacancy ON housing_units (facility_id, current_population, rated_capacity)
    WHERE is_active = true AND is_cell = true;

ALTER TABLE offenders ADD CONSTRAINT fk_offenders_housing
    FOREIGN KEY (current_housing_id) REFERENCES housing_units(id);
```

### movements

```sql
CREATE TABLE movements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    movement_type   TEXT NOT NULL CHECK (movement_type IN (
                        'cell_assignment', 'cell_change', 'facility_transfer',
                        'court_transport', 'medical_transport', 'work_detail',
                        'programme', 'recreation', 'visitation',
                        'intake_processing', 'release_processing',
                        'administrative', 'emergency', 'escape',
                        'cell_check', 'prea_tour', 'head_count'
                    )),
    from_location   TEXT,
    to_location     TEXT,
    from_housing_id UUID REFERENCES housing_units(id),
    to_housing_id   UUID REFERENCES housing_units(id),
    recorded_by_id  UUID NOT NULL REFERENCES users(id),
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Verification
    verification_method TEXT CHECK (verification_method IN (
                        'rfid_scan', 'barcode_scan', 'manual',
                        'biometric', 'gps', 'camera'
                    )),
    device_id       TEXT,                    -- handheld/scanner ID
    verified        BOOLEAN NOT NULL DEFAULT false,
    -- PREA tour specific
    prea_compliant  BOOLEAN,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_movements_offender ON movements (offender_id, recorded_at);
CREATE INDEX idx_movements_facility ON movements (facility_id, recorded_at);
CREATE INDEX idx_movements_type ON movements (movement_type, recorded_at);
CREATE INDEX idx_movements_prea ON movements (facility_id, movement_type, recorded_at)
    WHERE movement_type IN ('cell_check', 'prea_tour');
```

---

## Programmes & Assessments

### programmes

```sql
CREATE TABLE programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    programme_type  TEXT NOT NULL CHECK (programme_type IN (
                        'education_ged', 'education_college', 'education_literacy',
                        'vocational_training', 'substance_abuse',
                        'cognitive_behavioural', 'anger_management',
                        'domestic_violence', 'sex_offender_treatment',
                        'parenting', 'life_skills', 'work_assignment',
                        'religious', 'mentoring', 'reentry_planning',
                        'community_service'
                    )),
    programme_name  TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'enrolled' CHECK (status IN (
                        'waitlisted', 'enrolled', 'active', 'completed',
                        'withdrawn', 'removed', 'transferred'
                    )),
    enrolled_date   DATE NOT NULL,
    start_date      DATE,
    completion_date DATE,
    sessions_total  INTEGER,
    sessions_attended INTEGER NOT NULL DEFAULT 0,
    sessions_missed INTEGER NOT NULL DEFAULT 0,
    instructor      TEXT,
    outcome         TEXT CHECK (outcome IN (
                        'successful', 'partial', 'unsuccessful',
                        'administrative_removal', 'transferred', 'pending'
                    )),
    -- RNR alignment
    criminogenic_need TEXT CHECK (criminogenic_need IN (
                        'antisocial_cognition', 'antisocial_associates',
                        'antisocial_personality', 'family_marital',
                        'education_employment', 'leisure_recreation',
                        'substance_abuse', 'none_specified'
                    )),
    -- Credits
    earned_credit_eligible BOOLEAN NOT NULL DEFAULT false,
    credit_days_earned INTEGER NOT NULL DEFAULT 0,
    certificate_issued BOOLEAN NOT NULL DEFAULT false,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_programmes_offender ON programmes (offender_id);
CREATE INDEX idx_programmes_facility ON programmes (facility_id);
CREATE INDEX idx_programmes_status ON programmes (status) WHERE status IN ('enrolled', 'active');
CREATE INDEX idx_programmes_type ON programmes (programme_type);
CREATE INDEX idx_programmes_need ON programmes (criminogenic_need);
```

### assessments

```sql
CREATE TABLE assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    assessment_type TEXT NOT NULL CHECK (assessment_type IN (
                        'pretrial_risk', 'custody_classification',
                        'risk_needs', 'substance_abuse', 'mental_health',
                        'suicide_screening', 'prea_screening',
                        'reentry_readiness', 'violence_risk',
                        'responsivity', 'programme_eligibility'
                    )),
    instrument      TEXT NOT NULL,           -- e.g., 'psa', 'oj_classification', 'agency_custom'
    instrument_version TEXT,
    status          TEXT NOT NULL DEFAULT 'completed' CHECK (status IN (
                        'in_progress', 'completed', 'reviewed', 'superseded'
                    )),
    assessed_by_id  UUID NOT NULL REFERENCES users(id),
    reviewed_by_id  UUID REFERENCES users(id),
    assessment_date DATE NOT NULL,
    scores_json     JSONB NOT NULL,
    -- PSA example: { "fta_score": 3, "nca_score": 4, "nvca_flag": true,
    --   "recommendation": "release_with_conditions" }
    -- Classification: { "security_level": "medium", "points": 42,
    --   "override": false, "override_reason": null }
    overall_risk    TEXT CHECK (overall_risk IN (
                        'low', 'low_moderate', 'moderate', 'moderate_high', 'high'
                    )),
    recommendations TEXT[],
    next_assessment_due DATE,
    -- Bias audit (for AI-assisted)
    bias_audit_json JSONB,
    -- { "demographic_parity": true, "equalized_odds": 0.92,
    --   "calibration_by_race": {...}, "audit_date": "2026-05-01" }
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assessments_offender ON assessments (offender_id);
CREATE INDEX idx_assessments_type ON assessments (assessment_type);
CREATE INDEX idx_assessments_instrument ON assessments (instrument);
CREATE INDEX idx_assessments_due ON assessments (next_assessment_due)
    WHERE next_assessment_due IS NOT NULL AND status != 'superseded';
CREATE INDEX idx_assessments_risk ON assessments (overall_risk);
```

---

## Incidents & Discipline

### incidents

```sql
CREATE TABLE incidents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    incident_number TEXT NOT NULL,
    incident_type   TEXT NOT NULL CHECK (incident_type IN (
                        'assault_inmate', 'assault_staff', 'fight',
                        'contraband', 'destruction_property', 'escape_attempt',
                        'escape', 'fire', 'hostage', 'riot',
                        'sexual_assault', 'sexual_harassment', 'prea_report',
                        'substance_use', 'self_harm', 'suicide_attempt',
                        'medical_emergency', 'use_of_force',
                        'disobedience', 'theft', 'gang_activity', 'other'
                    )),
    severity        TEXT NOT NULL CHECK (severity IN (
                        'minor', 'moderate', 'major', 'critical'
                    )),
    status          TEXT NOT NULL DEFAULT 'reported' CHECK (status IN (
                        'reported', 'under_investigation', 'hearing_scheduled',
                        'hearing_held', 'adjudicated', 'closed'
                    )),
    incident_date   TIMESTAMPTZ NOT NULL,
    location        TEXT,
    housing_unit_id UUID REFERENCES housing_units(id),
    reported_by_id  UUID NOT NULL REFERENCES users(id),
    -- Involved parties
    offenders_involved UUID[] NOT NULL DEFAULT '{}',  -- offender IDs
    staff_involved  UUID[] DEFAULT '{}',              -- user IDs
    victims         UUID[] DEFAULT '{}',              -- offender or user IDs
    -- Narrative
    narrative       TEXT NOT NULL,
    -- PREA specific
    prea_report     BOOLEAN NOT NULL DEFAULT false,
    prea_category   TEXT CHECK (prea_category IN (
                        'inmate_on_inmate', 'staff_on_inmate',
                        'inmate_on_staff', 'other'
                    )),
    -- Use of force
    use_of_force    BOOLEAN NOT NULL DEFAULT false,
    force_type      TEXT CHECK (force_type IN (
                        'verbal', 'physical_restraint', 'chemical',
                        'electronic', 'firearm', 'impact_weapon'
                    )),
    -- Disciplinary hearing
    hearing_date    TIMESTAMPTZ,
    hearing_officer_id UUID REFERENCES users(id),
    finding         TEXT CHECK (finding IN (
                        'guilty', 'not_guilty', 'dismissed',
                        'reduced', 'continued', 'pending'
                    )),
    sanction_json   JSONB,
    -- { "sanctions": [
    --   { "type": "loss_of_privileges", "duration_days": 30 },
    --   { "type": "segregation", "duration_days": 15 },
    --   { "type": "good_time_loss", "days": 30 },
    --   { "type": "restitution", "amount_cents": 5000 }
    -- ] }
    appeal_filed    BOOLEAN NOT NULL DEFAULT false,
    appeal_outcome  TEXT,
    evidence_refs   TEXT[] DEFAULT '{}',   -- document/photo references
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_incidents_number ON incidents (facility_id, incident_number);
CREATE INDEX idx_incidents_facility ON incidents (facility_id, incident_date);
CREATE INDEX idx_incidents_type ON incidents (incident_type);
CREATE INDEX idx_incidents_status ON incidents (status) WHERE status NOT IN ('closed');
CREATE INDEX idx_incidents_offenders ON incidents USING GIN (offenders_involved);
CREATE INDEX idx_incidents_prea ON incidents (prea_report, incident_date) WHERE prea_report = true;
CREATE INDEX idx_incidents_force ON incidents (use_of_force, incident_date) WHERE use_of_force = true;
```

---

## Community Supervision

### supervision

```sql
CREATE TABLE supervision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),  -- supervising office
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
    assigned_officer_id UUID REFERENCES users(id),
    risk_level      TEXT CHECK (risk_level IN (
                        'low', 'moderate', 'high', 'intensive'
                    )),
    start_date      DATE NOT NULL,
    end_date        DATE,
    expiration_date DATE,                    -- max supervision end
    -- Conditions
    conditions_json JSONB NOT NULL DEFAULT '[]',
    -- [{ "condition": "no alcohol", "type": "substance",
    --    "compliance": "compliant", "last_checked": "2026-05-20" },
    --  { "condition": "weekly check-in", "type": "reporting",
    --    "frequency": "weekly", "compliance": "compliant" },
    --  { "condition": "GPS monitoring", "type": "electronic",
    --    "vendor": "bi_smartlink", "device_id": "..." }]
    -- Contact schedule
    contact_standard TEXT CHECK (contact_standard IN (
                        'monthly', 'bi_weekly', 'weekly',
                        'daily', 'intensive_daily'
                    )),
    last_contact_date DATE,
    next_contact_due DATE,
    -- Drug testing
    drug_test_frequency TEXT,
    last_drug_test_date DATE,
    last_drug_test_result TEXT CHECK (last_drug_test_result IN (
                        'negative', 'positive', 'dilute', 'refused', 'pending'
                    )),
    -- Violations
    violation_count INTEGER NOT NULL DEFAULT 0,
    active_violation BOOLEAN NOT NULL DEFAULT false,
    -- ICAOS (interstate compact)
    icaos_sending_state TEXT,
    icaos_receiving_state TEXT,
    icaos_transfer_date DATE,
    -- Fee tracking
    fees_assessed   BIGINT NOT NULL DEFAULT 0,  -- cents
    fees_paid       BIGINT NOT NULL DEFAULT 0,  -- cents
    fees_waived     BIGINT NOT NULL DEFAULT 0,  -- cents
    restitution_owed BIGINT NOT NULL DEFAULT 0,
    restitution_paid BIGINT NOT NULL DEFAULT 0,
    -- Court reference
    court_case_number TEXT,
    sentencing_judge TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_supervision_offender ON supervision (offender_id);
CREATE INDEX idx_supervision_officer ON supervision (assigned_officer_id);
CREATE INDEX idx_supervision_status ON supervision (facility_id, status) WHERE status = 'active';
CREATE INDEX idx_supervision_contact ON supervision (next_contact_due)
    WHERE status = 'active' AND next_contact_due IS NOT NULL;
CREATE INDEX idx_supervision_type ON supervision (supervision_type);
CREATE INDEX idx_supervision_icaos ON supervision (icaos_sending_state, icaos_receiving_state)
    WHERE icaos_sending_state IS NOT NULL;
```

---

## Court & Documents

### court_events

```sql
CREATE TABLE court_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID NOT NULL REFERENCES offenders(id),
    event_type      TEXT NOT NULL CHECK (event_type IN (
                        'warrant_received', 'warrant_served', 'warrant_recalled',
                        'detainer_lodged', 'detainer_lifted',
                        'court_date', 'court_appearance', 'disposition',
                        'sentence_imposed', 'sentence_modified',
                        'bond_set', 'bond_posted', 'bond_revoked',
                        'parole_hearing', 'parole_granted', 'parole_denied',
                        'violation_hearing', 'revocation',
                        'appeal_filed', 'appeal_decided'
                    )),
    event_date      TIMESTAMPTZ NOT NULL,
    court_name      TEXT,
    judge_name      TEXT,
    case_number     TEXT,
    -- Warrant/detainer specifics
    warrant_number  TEXT,
    ncic_number     TEXT,                    -- NCIC warrant number
    nlets_message_id TEXT,                   -- NLETS message reference
    issuing_agency  TEXT,
    -- Details
    details_json    JSONB,
    -- For disposition: { "plea": "guilty", "verdict": "...", "sentence": {...} }
    -- For parole hearing: { "board_members": [...], "decision": "granted",
    --   "conditions": [...], "release_date": "2026-08-01" }
    document_id     UUID,                    -- FK to documents
    recorded_by_id  UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_court_events_offender ON court_events (offender_id, event_date);
CREATE INDEX idx_court_events_type ON court_events (event_type);
CREATE INDEX idx_court_events_warrant ON court_events (warrant_number)
    WHERE warrant_number IS NOT NULL;
CREATE INDEX idx_court_events_ncic ON court_events (ncic_number)
    WHERE ncic_number IS NOT NULL;
CREATE INDEX idx_court_events_case ON court_events (case_number)
    WHERE case_number IS NOT NULL;
```

### documents

```sql
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID REFERENCES offenders(id),
    document_type   TEXT NOT NULL CHECK (document_type IN (
                        'booking_sheet', 'mugshot', 'fingerprint_card',
                        'warrant', 'court_order', 'commitment_paper',
                        'incident_report', 'disciplinary_report',
                        'classification_form', 'case_plan',
                        'programme_certificate', 'medical_release',
                        'release_order', 'parole_certificate',
                        'supervision_conditions', 'violation_report',
                        'reentry_plan', 'correspondence',
                        'legal_document', 'consent_form', 'other'
                    )),
    title           TEXT NOT NULL,
    file_name       TEXT,
    mime_type       TEXT,
    file_size_bytes BIGINT,
    storage_path    TEXT,
    storage_encrypted BOOLEAN NOT NULL DEFAULT true,
    contains_phi    BOOLEAN NOT NULL DEFAULT false,
    contains_42cfr2 BOOLEAN NOT NULL DEFAULT false,  -- 42 CFR Part 2 data
    contains_cjis   BOOLEAN NOT NULL DEFAULT false,
    confidential    BOOLEAN NOT NULL DEFAULT false,
    uploaded_by_id  UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_offender ON documents (offender_id);
CREATE INDEX idx_documents_facility ON documents (facility_id);
CREATE INDEX idx_documents_type ON documents (document_type);
CREATE INDEX idx_documents_phi ON documents (contains_phi) WHERE contains_phi = true;
CREATE INDEX idx_documents_42cfr2 ON documents (contains_42cfr2) WHERE contains_42cfr2 = true;
```

---

## AI & Audit

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id     UUID NOT NULL REFERENCES facilities(id),
    offender_id     UUID REFERENCES offenders(id),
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
    model_version   TEXT,
    suggestion_json JSONB NOT NULL,
    confidence      NUMERIC(4, 3),
    explanation     TEXT,
    bias_audit_json JSONB,
    accepted_by_id  UUID REFERENCES users(id),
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
    user_id         UUID REFERENCES users(id),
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
    part2_accessed  BOOLEAN NOT NULL DEFAULT false,  -- 42 CFR Part 2
    prea_relevant   BOOLEAN NOT NULL DEFAULT false,
    reason          TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_facility ON audit_log (facility_id, created_at);
CREATE INDEX idx_audit_log_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_log_entity ON audit_log (entity_type, entity_id);
CREATE INDEX idx_audit_log_cjis ON audit_log (cjis_relevant, created_at)
    WHERE cjis_relevant = true;
CREATE INDEX idx_audit_log_hipaa ON audit_log (hipaa_relevant, created_at)
    WHERE hipaa_relevant = true;
CREATE INDEX idx_audit_log_part2 ON audit_log (part2_accessed, created_at)
    WHERE part2_accessed = true;
CREATE INDEX idx_audit_log_prea ON audit_log (prea_relevant, created_at)
    WHERE prea_relevant = true;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Facility & Staff | 2 | Multi-facility with sentence jurisdiction config |
| Offender | 1 | Master person record with biometric refs and custody/supervision status |
| Booking & Charges | 2 | Intake lifecycle with sentence computation fields |
| Housing & Movements | 2 | Self-referencing unit hierarchy; movement audit trail |
| Programmes & Assessments | 2 | RNR-aligned programmes; pluggable risk instruments |
| Incidents | 1 | Disciplinary lifecycle with PREA and use-of-force tracking |
| Community Supervision | 1 | Probation/parole with conditions, contacts, ICAOS |
| Court & Documents | 2 | Warrants/detainers with NCIC/NLETS; compliance-flagged documents |
| AI & Audit | 2 | Explainable AI with bias audit; partitioned audit log |
| **Total** | **15** | |

---

## Key Design Decisions

1. **Single offender record spanning custody and community** — one `offenders` row with both `custody_status` and `supervision_status` tracks the full lifecycle. A person who is booked, serves time, is paroled, violates, and is re-incarcerated maintains one identity throughout.

2. **Charges as separate table with sentence computation fields** — each charge carries its own sentence, credits, and computed release dates. The sentence-computation engine reads these columns directly and writes back computed dates, supporting concurrent/consecutive sentence logic through `concurrent_with` / `consecutive_to` arrays.

3. **Self-referencing housing hierarchy** — `housing_units` models facility → pod → cell via `parent_unit_id`, supporting both single-cell assignments and dormitory tracking. The vacancy index enables classification-driven housing assignment queries.

4. **Keep-separate enforcement** — `bookings.keep_separate_from` stores offender IDs that must not share housing. Application logic cross-references this during cell assignment, and the data is available for AI-assisted housing optimisation.

5. **PREA tour verification as movement events** — cell checks and PREA tours are recorded in the `movements` table with `prea_compliant` flag, creating the tamper-resistant audit trail required by 28 CFR Part 115.

6. **Bring-your-own-instrument risk assessment** — `assessments.instrument` and `scores_json` store results from any assessment tool without embedding proprietary content. The openly licensed PSA is the default, with `bias_audit_json` for AI-assisted scoring.

7. **RNR-aligned programme tracking** — `programmes.criminogenic_need` links each programme to the Risk-Need-Responsivity framework, enabling outcome analysis by targeted criminogenic need.

8. **42 CFR Part 2 separation** — substance use treatment data carries its own compliance flag (`contains_42cfr2` on documents, `part2_accessed` on audit log), enforcing the stricter-than-HIPAA re-disclosure constraints.

9. **ICAOS interstate compact fields** — `supervision` tracks sending/receiving state for interstate transfers, supporting the data exchange requirements of the Interstate Commission for Adult Offender Supervision.

10. **Audit log with four compliance dimensions** — CJIS, HIPAA, 42 CFR Part 2, and PREA flags on every audit entry enable targeted compliance reporting without full-table scans.
