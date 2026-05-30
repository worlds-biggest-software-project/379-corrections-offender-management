# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Corrections & Offender Management · Created: 2026-05-26

## Philosophy

In corrections, every action has legal consequences: a missed cell check may violate PREA, an incorrect sentence computation can result in wrongful detention, and a failure to verify identity at booking creates liability. This model makes the immutable event log the single source of truth. Every booking, movement, cell check, disciplinary action, sentence computation, programme milestone, and supervision contact is an append-only event. Current state is derived by replaying events into materialised read models optimised for officer consoles, population dashboards, sentence computation, and compliance reporting.

This architecture is uniquely suited to corrections because the domain already requires an immutable audit trail under CJIS Security Policy (AU controls), PREA tour verification, and sentence-computation audit. Rather than maintaining a mutable database with a secondary audit log, the event store IS the audit trail. Every query about "what happened and when" — the central question in incident reviews, litigation, parole hearings, and PREA audits — is a natural event-stream replay.

The sentence-computation engine benefits particularly: instead of reading mutable columns, it replays charge, credit, and sentence-modification events to compute release dates. Every computation is deterministic and reproducible. When jurisdiction rules change (a new good-time statute), the engine re-projects from events using the new rules without data migration.

**Best for:** State DOCs requiring full CJIS/PREA audit compliance, agencies with complex sentence-computation needs across multiple jurisdictions, and deployments where legal defensibility of the data record is paramount.

**Trade-offs:**
- (+) Complete, immutable audit trail satisfies CJIS AU, PREA, and HIPAA controls by design
- (+) Sentence computation is deterministic and reproducible from events
- (+) Temporal queries ("what was the housing assignment at 2:00 AM?") are natural replays
- (+) PREA tour compliance is verifiable from the event stream without separate reporting
- (+) AI pattern detection on anonymised event streams for early-warning indicators
- (-) Read models must be maintained and rebuilt when projections change
- (-) Event schema versioning required as jurisdiction rules and charge codes evolve
- (-) Higher storage requirements — events are never deleted (CJIS retention: minimum 7 years)
- (-) Eventual consistency between event store and read models

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CJIS Security Policy | Event store satisfies AU-2/AU-3/AU-12; every CJI access is an event |
| NIEM Justice Domain 6.0 | NIEM identifiers on offender/charge streams for event export |
| NLETS / NCIC | Warrant/detainer events reference NLETS/NCIC message IDs |
| HL7 FHIR R4/R5 | Medical events reference FHIR resource IDs |
| HIPAA / 42 CFR Part 2 | PHI events flagged; Part 2 events isolated with consent tracking |
| PREA (28 CFR Part 115) | Tour/cell-check events with verification metadata |
| ISO 19794 | Biometric capture events reference ISO 19794 format identifiers |
| PSA | Assessment events store PSA scores as default instrument |
| ICAOS | Interstate transfer events with compact identifiers |
| CloudEvents 1.0 | Event envelope follows CloudEvents specification |
| NIST SP 800-53 Rev 5 | Event store + read models satisfy full AU, AC, and SI control families |

---

## Infrastructure Tables

### event_store

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
                        'facility', 'offender', 'booking', 'charge',
                        'housing', 'movement', 'programme', 'incident',
                        'assessment', 'supervision', 'court',
                        'document', 'ai', 'config'
                    )),
    stream_id       UUID NOT NULL,
    sequence_num    BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    event_data      JSONB NOT NULL,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- CloudEvents envelope
    ce_source       TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_type         TEXT NOT NULL,
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Actor
    actor_id        UUID,
    actor_type      TEXT NOT NULL DEFAULT 'user' CHECK (actor_type IN (
                        'user', 'system', 'ai', 'integration', 'cron',
                        'handheld_device', 'kiosk', 'rfid_scanner',
                        'gps_monitor', 'biometric_device',
                        'court_feed', 'nlets_connector', 'ehr_connector',
                        'sentence_engine'
                    )),
    actor_role      TEXT,
    device_id       TEXT,
    -- Compliance flags
    cjis_relevant   BOOLEAN NOT NULL DEFAULT false,
    hipaa_relevant  BOOLEAN NOT NULL DEFAULT false,
    phi_accessed    BOOLEAN NOT NULL DEFAULT false,
    part2_relevant  BOOLEAN NOT NULL DEFAULT false,
    prea_relevant   BOOLEAN NOT NULL DEFAULT false,
    -- Correlation
    correlation_id  UUID,
    causation_id    UUID,
    facility_id     UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_num)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_type, stream_id, sequence_num);
CREATE INDEX idx_events_type ON event_store (event_type, created_at);
CREATE INDEX idx_events_actor ON event_store (actor_id, created_at);
CREATE INDEX idx_events_facility ON event_store (facility_id, created_at);
CREATE INDEX idx_events_correlation ON event_store (correlation_id) WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_events_cjis ON event_store (cjis_relevant, created_at) WHERE cjis_relevant = true;
CREATE INDEX idx_events_hipaa ON event_store (hipaa_relevant, created_at) WHERE hipaa_relevant = true;
CREATE INDEX idx_events_part2 ON event_store (part2_relevant, created_at) WHERE part2_relevant = true;
CREATE INDEX idx_events_prea ON event_store (prea_relevant, created_at) WHERE prea_relevant = true;
```

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    sequence_num    BIGINT NOT NULL,
    snapshot_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_snapshots_stream ON stream_snapshots (stream_type, stream_id, sequence_num);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Taxonomy

### Facility Stream
| Event | Key Fields |
|-------|------------|
| `facility.created` | name, type, security_level, state_code, ori_number |
| `facility.config_updated` | sentence_jurisdiction, rules_version, charge_code_set |
| `facility.housing_unit_added` | unit_id, name, type, capacity, gender |
| `facility.housing_unit_deactivated` | unit_id, reason |
| `facility.staff_added` | user_id, role, badge, cjis_certified |
| `facility.staff_role_changed` | user_id, old_role, new_role |
| `facility.programme_added` | programme_id, name, type, instructor, capacity |
| `facility.programme_cancelled` | programme_id, reason |

### Offender Stream
| Event | Key Fields |
|-------|------------|
| `offender.registered` | offender_number, name, dob, gender, race |
| `offender.identity_verified` | method (fingerprint/photo/biometric), verified_by |
| `offender.biometrics_captured` | fingerprint_ref, mugshot_ref (ISO 19794) |
| `offender.demographics_updated` | changed_fields, old, new |
| `offender.merged` | merged_from_id, resolved_fields |
| `offender.medical_alert_set` | alert_type (medical/mental_health/suicide), reason (phi_accessed=true) |
| `offender.substance_use_flagged` | consent_to_disclose (part2_relevant=true) |
| `offender.prea_screened` | risk_level, screening_date |
| `offender.deceased` | date, cause, facility |

### Booking Stream
| Event | Key Fields |
|-------|------------|
| `booking.created` | booking_number, type, arresting_agency, date |
| `booking.property_inventoried` | items with storage_location |
| `booking.medications_received` | medications (phi_accessed=true) |
| `booking.classified` | score, level, instrument, classified_by |
| `booking.reclassified` | new_score, new_level, reason |
| `booking.separation_ordered` | other_offender_id, reason |
| `booking.released` | release_type, date, released_by |

### Charge Stream
| Event | Key Fields |
|-------|------------|
| `charge.filed` | statute, description, class, ncic_code, niem_charge_id |
| `charge.status_changed` | old_status, new_status (filed/convicted/dismissed) |
| `charge.sentenced` | sentence_type, duration, start_date |
| `charge.credit_applied` | credit_type (jail/good_time/earned), days |
| `charge.good_time_lost` | days, incident_id, reason |
| `charge.release_date_computed` | computed_release, parole_eligibility, mandatory_release, max_expiration, rule_version |
| `charge.sentence_modified` | modification, court_order, judge |
| `charge.detainer_lodged` | agency, warrant, ncic_number (cjis_relevant=true) |
| `charge.detainer_lifted` | reason |
| `charge.bond_set` | type, amount |
| `charge.bond_posted` | posted_by, surety |
| `charge.concurrent_ordered` | other_charge_id |
| `charge.consecutive_ordered` | other_charge_id |

### Housing Stream
| Event | Key Fields |
|-------|------------|
| `housing.assigned` | offender_id, unit_id, cell_id, reason |
| `housing.transferred` | offender_id, from_unit, to_unit, reason |
| `housing.emergency_move` | offender_id, reason, ordered_by |
| `housing.population_updated` | unit_id, new_count |

### Movement Stream
| Event | Key Fields |
|-------|------------|
| `movement.recorded` | offender_id, type, from, to, recorded_by |
| `movement.cell_check` | offender_id, unit_id, cell_id, verified, method (prea_relevant=true) |
| `movement.prea_tour` | officer_id, unit_id, offenders_checked, all_verified (prea_relevant=true) |
| `movement.head_count` | unit_id, expected, actual, discrepancies |
| `movement.facility_transfer` | offender_id, from_facility, to_facility, transport |
| `movement.court_transport` | offender_id, court, departed, returned |
| `movement.escape` | offender_id, discovered_at, last_known_location |
| `movement.escape_captured` | offender_id, captured_at, location, agency |

### Programme Stream
| Event | Key Fields |
|-------|------------|
| `programme.enrolled` | offender_id, programme_id, criminogenic_need |
| `programme.session_attended` | offender_id, session_number, date |
| `programme.session_missed` | offender_id, session_number, reason |
| `programme.completed` | offender_id, outcome, credit_earned |
| `programme.withdrawn` | offender_id, reason |
| `programme.certificate_issued` | offender_id, certificate_type |

### Incident Stream
| Event | Key Fields |
|-------|------------|
| `incident.reported` | number, type, severity, narrative, location, reported_by |
| `incident.offenders_identified` | offender_ids, roles |
| `incident.investigated` | findings, evidence_refs |
| `incident.hearing_scheduled` | hearing_date, hearing_officer |
| `incident.hearing_held` | finding (guilty/not_guilty/dismissed) |
| `incident.sanctioned` | sanctions (segregation/good_time_loss/privileges/restitution) |
| `incident.prea_reported` | category, referred_to (prea_relevant=true) |
| `incident.use_of_force_documented` | force_type, justification, injuries |
| `incident.appealed` | appeal_date |
| `incident.appeal_decided` | outcome |

### Assessment Stream
| Event | Key Fields |
|-------|------------|
| `assessment.completed` | offender_id, type, instrument, scores, overall_risk |
| `assessment.reviewed` | reviewer_id, approved, modifications |
| `assessment.bias_audited` | model_id, metrics, demographic_parity |
| `assessment.superseded` | new_assessment_id, reason |

### Supervision Stream
| Event | Key Fields |
|-------|------------|
| `supervision.started` | offender_id, type, officer_id, conditions, risk_level |
| `supervision.officer_assigned` | old_officer, new_officer, reason |
| `supervision.contact_recorded` | type (office/field/phone), notes, drug_test, location |
| `supervision.condition_compliance_updated` | condition, old_status, new_status |
| `supervision.drug_test_result` | result (negative/positive/dilute/refused), substance |
| `supervision.gps_alert` | alert_type (curfew/exclusion_zone/tamper), location, time |
| `supervision.violation_filed` | type, description |
| `supervision.violation_hearing` | date, outcome, sanction |
| `supervision.revoked` | reason, return_to_custody |
| `supervision.completed` | outcome |
| `supervision.fee_assessed` | type, amount |
| `supervision.payment_received` | amount, type, method |
| `supervision.interstate_transfer_requested` | sending_state, receiving_state |
| `supervision.interstate_transfer_accepted` | compact_case_id |

### Court Stream
| Event | Key Fields |
|-------|------------|
| `court.warrant_received` | warrant_number, ncic_number, issuing_court (cjis_relevant=true) |
| `court.warrant_served` | date, served_by |
| `court.warrant_recalled` | reason |
| `court.date_scheduled` | case_number, date, court, judge |
| `court.appearance_recorded` | outcome, next_date |
| `court.disposition_entered` | plea, verdict, sentence |
| `court.parole_hearing_scheduled` | date, board |
| `court.parole_decided` | decision (granted/denied), conditions, release_date |

### Document Stream
| Event | Key Fields |
|-------|------------|
| `document.uploaded` | type, title, contains_phi, contains_42cfr2, uploaded_by |
| `document.viewed` | viewer_id, reason (phi_accessed=true if contains_phi) |
| `document.e_signed` | signer, signed_at |

### AI Stream
| Event | Key Fields |
|-------|------------|
| `ai.suggestion_generated` | type, model_id, confidence, explanation |
| `ai.suggestion_accepted` | suggestion_id, accepted_by, modifications |
| `ai.suggestion_rejected` | suggestion_id, rejected_by, reason |
| `ai.incident_drafted` | offender_id, voice_note_ref, draft_text |
| `ai.case_plan_recommended` | offender_id, rnr_needs, programmes, explanation |
| `ai.parole_summary_generated` | offender_id, summary, pii_sanitised |
| `ai.anomaly_detected` | type, location, pattern, severity |
| `ai.early_warning` | offender_id, risk_type, indicators, confidence |
| `ai.bias_audit_completed` | model_id, metrics, findings |

---

## Read Models

### rm_offender_360

```sql
CREATE TABLE rm_offender_360 (
    offender_id         UUID PRIMARY KEY,
    facility_id         UUID NOT NULL,
    offender_number     TEXT NOT NULL,
    full_name           TEXT NOT NULL,
    date_of_birth       DATE NOT NULL,
    custody_status      TEXT NOT NULL,
    current_facility    TEXT,
    -- Current booking
    current_booking     JSONB,
    -- { booking_number, type, date, classification_level, keep_separate }
    -- Current charges & sentence
    charges             JSONB NOT NULL DEFAULT '[]',
    -- [{ statute, description, class, status, sentence, computed_release,
    --    credits, detainer }]
    earliest_release    DATE,
    parole_eligibility  DATE,
    -- Housing
    current_housing     JSONB,
    -- { unit, cell, since }
    -- Programmes
    active_programmes   INTEGER NOT NULL DEFAULT 0,
    completed_programmes INTEGER NOT NULL DEFAULT 0,
    total_credit_earned INTEGER NOT NULL DEFAULT 0,
    programmes          JSONB NOT NULL DEFAULT '[]',
    -- Assessments
    current_classification TEXT,
    current_risk_level  TEXT,
    last_assessment     JSONB,
    next_assessment_due DATE,
    -- Incidents
    incident_count      INTEGER NOT NULL DEFAULT 0,
    active_sanctions    JSONB NOT NULL DEFAULT '[]',
    -- Medical alerts (non-PHI)
    medical_alert       BOOLEAN NOT NULL DEFAULT false,
    mental_health_alert BOOLEAN NOT NULL DEFAULT false,
    suicide_watch       BOOLEAN NOT NULL DEFAULT false,
    -- PREA
    prea_risk_level     TEXT,
    -- Reentry
    reentry_plan        JSONB,
    -- Supervision (if on community)
    supervision_status  TEXT,
    supervision_type    TEXT,
    assigned_officer    TEXT,
    -- AI
    pending_suggestions INTEGER NOT NULL DEFAULT 0,
    last_early_warning  JSONB,
    -- External IDs
    niem_person_id      TEXT,
    fbi_number          TEXT,
    -- Metadata
    last_event_at       TIMESTAMPTZ NOT NULL,
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_offender_facility ON rm_offender_360 (facility_id);
CREATE INDEX idx_rm_offender_status ON rm_offender_360 (custody_status);
CREATE INDEX idx_rm_offender_release ON rm_offender_360 (earliest_release)
    WHERE earliest_release IS NOT NULL;
CREATE INDEX idx_rm_offender_name ON rm_offender_360 (full_name);
CREATE INDEX idx_rm_offender_number ON rm_offender_360 (offender_number);
```

### rm_facility_status

```sql
CREATE TABLE rm_facility_status (
    facility_id         UUID PRIMARY KEY,
    facility_name       TEXT NOT NULL,
    facility_type       TEXT NOT NULL,
    rated_capacity      INTEGER NOT NULL,
    current_population  INTEGER NOT NULL,
    occupancy_pct       NUMERIC(5, 2) NOT NULL,
    -- Housing breakdown
    housing_units       JSONB NOT NULL DEFAULT '[]',
    -- [{ unit_id, name, type, capacity, population, vacancy,
    --    security_level, gender }]
    -- Population by classification
    pop_by_class        JSONB NOT NULL DEFAULT '{}',
    -- { "minimum": 45, "medium": 120, "maximum": 30, ... }
    -- Today's activity
    bookings_today      INTEGER NOT NULL DEFAULT 0,
    releases_today      INTEGER NOT NULL DEFAULT 0,
    transfers_today     INTEGER NOT NULL DEFAULT 0,
    incidents_today     INTEGER NOT NULL DEFAULT 0,
    -- PREA compliance
    prea_tours_due      INTEGER NOT NULL DEFAULT 0,
    prea_tours_completed INTEGER NOT NULL DEFAULT 0,
    prea_compliance_pct NUMERIC(5, 2),
    last_prea_tour      TIMESTAMPTZ,
    -- Programmes
    active_programmes   INTEGER NOT NULL DEFAULT 0,
    total_enrolled      INTEGER NOT NULL DEFAULT 0,
    -- Staff on duty
    staff_on_duty       JSONB NOT NULL DEFAULT '[]',
    -- Upcoming
    upcoming_releases   JSONB NOT NULL DEFAULT '[]',
    -- [{ offender_id, name, release_date, release_type }]
    upcoming_court_dates JSONB NOT NULL DEFAULT '[]',
    -- Metadata
    last_event_at       TIMESTAMPTZ NOT NULL,
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### rm_supervision_dashboard

```sql
CREATE TABLE rm_supervision_dashboard (
    officer_id          UUID PRIMARY KEY,
    facility_id         UUID NOT NULL,
    officer_name        TEXT NOT NULL,
    officer_role        TEXT NOT NULL,
    -- Caseload
    active_cases        INTEGER NOT NULL DEFAULT 0,
    caseload_max        INTEGER,
    cases_by_risk       JSONB NOT NULL DEFAULT '{}',
    -- { "low": 8, "moderate": 12, "high": 5, "intensive": 2 }
    cases_by_type       JSONB NOT NULL DEFAULT '{}',
    -- { "probation": 15, "parole": 10, "pretrial": 2 }
    -- Compliance
    contacts_due_today  JSONB NOT NULL DEFAULT '[]',
    -- [{ supervision_id, offender_name, type, last_contact, overdue_days }]
    overdue_contacts    INTEGER NOT NULL DEFAULT 0,
    drug_tests_due      INTEGER NOT NULL DEFAULT 0,
    -- Violations
    active_violations   INTEGER NOT NULL DEFAULT 0,
    pending_hearings    JSONB NOT NULL DEFAULT '[]',
    -- GPS alerts
    unresolved_gps_alerts INTEGER NOT NULL DEFAULT 0,
    -- Absconders
    absconders          INTEGER NOT NULL DEFAULT 0,
    -- Fees
    total_fees_outstanding BIGINT NOT NULL DEFAULT 0,
    total_restitution_outstanding BIGINT NOT NULL DEFAULT 0,
    -- Outcomes (rolling 12 months)
    completions_12m     INTEGER NOT NULL DEFAULT 0,
    revocations_12m     INTEGER NOT NULL DEFAULT 0,
    -- Metadata
    last_event_at       TIMESTAMPTZ NOT NULL,
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_supervision_facility ON rm_supervision_dashboard (facility_id);
```

### rm_programme_outcomes

```sql
CREATE TABLE rm_programme_outcomes (
    programme_id        UUID PRIMARY KEY,
    facility_id         UUID NOT NULL,
    programme_name      TEXT NOT NULL,
    programme_type      TEXT NOT NULL,
    criminogenic_need   TEXT,
    -- Capacity
    capacity            INTEGER NOT NULL DEFAULT 0,
    currently_enrolled  INTEGER NOT NULL DEFAULT 0,
    waitlisted          INTEGER NOT NULL DEFAULT 0,
    -- Completion stats (all time)
    total_enrolled      INTEGER NOT NULL DEFAULT 0,
    total_completed     INTEGER NOT NULL DEFAULT 0,
    total_withdrawn     INTEGER NOT NULL DEFAULT 0,
    total_removed       INTEGER NOT NULL DEFAULT 0,
    completion_rate     NUMERIC(5, 2),
    -- Attendance
    avg_attendance_rate NUMERIC(5, 2),
    -- Credits
    total_credits_awarded INTEGER NOT NULL DEFAULT 0,
    avg_credits_per_completer NUMERIC(5, 2),
    -- Recidivism (if tracked)
    completers_rebooked INTEGER NOT NULL DEFAULT 0,
    recidivism_rate     NUMERIC(5, 2),
    -- Current roster
    current_roster      JSONB NOT NULL DEFAULT '[]',
    -- [{ offender_id, name, enrolled_date, sessions_attended, sessions_total }]
    -- Metadata
    last_event_at       TIMESTAMPTZ NOT NULL,
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_programme_facility ON rm_programme_outcomes (facility_id);
CREATE INDEX idx_rm_programme_type ON rm_programme_outcomes (programme_type);
CREATE INDEX idx_rm_programme_need ON rm_programme_outcomes (criminogenic_need);
```

### rm_compliance_monitor

```sql
CREATE TABLE rm_compliance_monitor (
    facility_id         UUID PRIMARY KEY,
    report_date         DATE NOT NULL DEFAULT CURRENT_DATE,
    -- PREA compliance
    prea_tours_expected INTEGER NOT NULL DEFAULT 0,
    prea_tours_completed INTEGER NOT NULL DEFAULT 0,
    prea_compliance_pct NUMERIC(5, 2),
    prea_incidents_ytd  INTEGER NOT NULL DEFAULT 0,
    prea_overdue_tours  JSONB NOT NULL DEFAULT '[]',
    -- [{ unit_id, unit_name, last_tour, minutes_overdue }]
    -- Sentence computation audit
    sentences_computed_today INTEGER NOT NULL DEFAULT 0,
    computation_overrides INTEGER NOT NULL DEFAULT 0,
    upcoming_releases_7d JSONB NOT NULL DEFAULT '[]',
    -- [{ offender_id, name, release_date, computation_verified }]
    overdue_computations INTEGER NOT NULL DEFAULT 0,
    -- CJIS audit
    cjis_events_today   INTEGER NOT NULL DEFAULT 0,
    cjis_access_by_role JSONB NOT NULL DEFAULT '{}',
    -- { "booking_officer": 45, "records_clerk": 12, ... }
    unauthorized_access_attempts INTEGER NOT NULL DEFAULT 0,
    -- Use of force
    use_of_force_incidents_mtd INTEGER NOT NULL DEFAULT 0,
    use_of_force_by_type JSONB NOT NULL DEFAULT '{}',
    -- Classification
    overdue_reclassifications INTEGER NOT NULL DEFAULT 0,
    -- Medical
    phi_access_events_today INTEGER NOT NULL DEFAULT 0,
    part2_access_events_today INTEGER NOT NULL DEFAULT 0,
    -- Head counts
    last_head_count     JSONB,
    -- { time, expected, actual, discrepancies }
    head_count_discrepancies_mtd INTEGER NOT NULL DEFAULT 0,
    -- Metadata
    last_event_at       TIMESTAMPTZ NOT NULL,
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Event Replay

### Reproduce sentence computation for legal review

```sql
SELECT e.ce_time, e.event_type, e.event_data,
       e.actor_type, e.actor_id
FROM event_store e
WHERE e.stream_type = 'charge'
  AND e.stream_id = $1              -- charge stream ID
  AND e.event_type IN (
      'charge.filed', 'charge.sentenced', 'charge.credit_applied',
      'charge.good_time_lost', 'charge.release_date_computed',
      'charge.sentence_modified', 'charge.concurrent_ordered',
      'charge.consecutive_ordered'
  )
ORDER BY e.sequence_num ASC;
```

### PREA tour compliance audit for a specific shift

```sql
SELECT e.ce_time, e.event_type,
       e.event_data->>'unit_id' AS unit,
       e.event_data->>'officer_id' AS officer,
       (e.event_data->>'all_verified')::boolean AS all_verified,
       e.event_data->>'offenders_checked' AS checked_count
FROM event_store e
WHERE e.stream_type = 'movement'
  AND e.facility_id = $1
  AND e.prea_relevant = true
  AND e.ce_time BETWEEN $2 AND $3   -- shift window
ORDER BY e.ce_time;
```

### Reconstruct offender location at a specific time (incident investigation)

```sql
SELECT e.ce_time, e.event_type,
       e.event_data->>'from' AS from_location,
       e.event_data->>'to' AS to_location,
       e.event_data->>'verification_method' AS method,
       e.device_id
FROM event_store e
WHERE e.stream_type = 'movement'
  AND e.event_data->>'offender_id' = $1::text
  AND e.ce_time <= $2                -- point in time
ORDER BY e.ce_time DESC
LIMIT 1;
```

### 42 CFR Part 2 disclosure audit

```sql
SELECT e.ce_time, e.event_type, e.actor_id, e.actor_type,
       e.event_data->>'reason' AS access_reason
FROM event_store e
WHERE e.part2_relevant = true
  AND e.event_data->>'offender_id' = $1::text
  AND e.ce_time BETWEEN $2 AND $3
ORDER BY e.ce_time;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | Partitioned event store, snapshots, projection checkpoints |
| Read Models | 5 | Offender 360, facility status, supervision dashboard, programme outcomes, compliance monitor |
| **Total** | **8** | |

---

## Key Design Decisions

1. **14 stream types covering the full offender lifecycle** — facility, offender, booking, charge, housing, movement, programme, incident, assessment, supervision, court, document, ai, config. The charge stream is separate from booking because sentences evolve independently (credits, modifications, recomputations).

2. **Sentence computation as event replay** — the sentence engine reads charge events (filed, sentenced, credit_applied, good_time_lost, concurrent/consecutive) and deterministically computes release dates. When jurisdiction rules change, the engine replays from events with the new rules. Every `charge.release_date_computed` event records the rule version used, making computations legally defensible.

3. **PREA compliance from event stream** — cell checks and tours are `movement.cell_check` and `movement.prea_tour` events with `prea_relevant = true`. The `rm_compliance_monitor` projection continuously calculates compliance percentages and overdue tours. PREA auditors can verify compliance directly from the event stream.

4. **Five compliance dimensions on every event** — `cjis_relevant`, `hipaa_relevant`, `phi_accessed`, `part2_relevant`, and `prea_relevant` enable targeted compliance queries without payload parsing. This is critical for CJIS audits (FBI can request all CJI access events) and HIPAA breach scoping.

5. **Device provenance** — `device_id` and device-specific actor types (`handheld_device`, `rfid_scanner`, `gps_monitor`, `biometric_device`, `kiosk`) trace every event to the physical device that generated it. This supports GUARDIAN RFID-style tamper-resistant audit trails.

6. **Sentence engine as actor** — `sentence_engine` is a dedicated actor type. Every computation event records which version of the rule engine produced it, enabling re-computation and audit when rules change or errors are discovered.

7. **Supervision stream with GPS integration** — `supervision.gps_alert` events from the GPS monitoring vendor flow into the event store, creating an integrated supervision record. Officers see alerts in the `rm_supervision_dashboard` without querying the vendor system.

8. **Compliance monitor as real-time projection** — `rm_compliance_monitor` aggregates PREA, CJIS, sentence, use-of-force, and medical access metrics per facility. This replaces the periodic compliance reports that most OMS platforms generate from batch queries.

9. **Correlation chains for incident investigation** — `correlation_id` and `causation_id` link event chains: arrest warrant → booking → identity verification → classification → housing assignment → cell check. Incident investigators can trace the complete chain of events leading to any situation.

10. **No event deletion** — events are immutable and never deleted, satisfying CJIS minimum 7-year retention and providing the permanent record needed for parole hearings, litigation, and public records requests. Corrections to errors are compensating events (e.g., `charge.credit_corrected` rather than modifying `charge.credit_applied`).
