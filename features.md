# Corrections & Offender Management — Feature & Functionality Survey

> Candidate #379 · Researched: 2026-05-06

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Tyler Technologies — Enterprise Justice / JMS | Enterprise jail management | Commercial (subscription + services) | https://www.tylertech.com/products/enterprise-justice |
| Syscon Justice Systems — Elite | Enterprise OMS for prisons & DOCs | Commercial (enterprise licence) | https://syscon.net/ |
| Marquis Software — eOMIS | Statewide OMS | Commercial | https://www.marquisware.com/ |
| Equivant — Northpointe Suite (incl. COMPAS) | Risk/needs assessment + case mgmt | Commercial | https://www.equivant.com/ |
| Omnigo Corrections | Public-safety suite module | Commercial (SaaS / on-prem) | https://www.omnigo.com/corrections |
| SmartCOP Corrections | Integrated LE/Corrections RMS/JMS | Commercial | https://www.smartcop.com/solutions/corrections/ |
| Corrections Software Solutions (CSS) | Community supervision case mgmt | Commercial (SaaS) | https://correctionssoftware.com/ |
| Spillman Flex Jail (Motorola) | Mid-market JMS | Commercial | https://www.motorolasolutions.com/en_us/products/spillman-flex.html |
| GUARDIAN RFID | Inmate tracking / mobile officer logs | Commercial (hardware + SaaS) | https://guardianrfid.com/ |
| ATG/JailTracker (Central Square) | County jail management | Commercial | https://www.centralsquare.com/ |
| Vant4ge | AI-driven case planning & risk | Commercial (SaaS) | https://vant4ge.com/ |
| Corrisoft AIR | Community supervision / GPS / mobile | Commercial | https://corrisoft.com/ |

## Feature Analysis by Solution

### Tyler Technologies — Enterprise Justice / JMS

**Core features**
- Booking, classification, housing assignment, movement tracking
- Sentence and credit calculation
- Property and trust accounting; commissary integration
- Court interface (calendars, dispositions, warrants)
- Incident and disciplinary management
- Integrated medical / mental-health records module

**Differentiating features**
- Tight integration with Tyler's Enterprise Justice court suite (single shared person record across courts, prosecutor, jail)
- Statewide deployments with multi-tenant configuration

**UX patterns**
- Form-heavy, role-based dashboards
- "Officer at console" workflows for booking floor staff with minimal training overhead

**Integration points**
- LiveScan/ABIS biometrics, NCIC/NLETS, court CMS, sheriff RMS, eFiling
- HL7 v2 to clinical EHRs

**Known gaps**
- Reporting customisation often requires Tyler professional services
- Mobile officer experience lags pure-mobile competitors
- AI capabilities limited to packaged risk scores

**Licence / IP notes**
- Closed-source; data export contractually constrained

### Syscon Justice Systems — Elite

**Core features**
- Adult corrections case management (intake → release)
- Sentence computation engine with jurisdiction-specific rules
- Programmes & education tracking
- Parole board scheduling and decision capture
- Trust fund and inmate banking
- Visitation and call management

**Differentiating features**
- Configurable rules engine for sentence calculation across jurisdictions (US states, Canadian provinces, UK)
- Strong parole hearing workflow

**UX patterns**
- Workflow wizards for high-stakes events (release, transfer)
- Heavy use of validation gates to prevent illegal releases

**Integration points**
- Biometric devices, eOffender kiosks, telephony providers (Securus, GTL/ViaPath)
- Health EHRs via HL7

**Known gaps**
- Limited self-service analytics; BI usually via exports to data warehouse
- UI modernisation lags newer entrants

**Licence / IP notes**
- Closed-source enterprise contracts; some customer-funded customisations remain Syscon IP

### Marquis Software — eOMIS

**Core features**
- End-to-end offender record (custody + community)
- Classification and housing
- Programme and education tracking
- Disciplinary process workflow
- Pre-release planning checklists
- Robust reporting library

**Differentiating features**
- Long-running statewide deployments (e.g., several US DOCs) with deep configuration libraries
- Strong PREA tracking workflow

**UX patterns**
- Tab-and-form classic enterprise UI; consistent action bar
- Heavy permissioning by role and facility

**Integration points**
- Finance/ERP (Workday, Peoplesoft) for staffing and payroll cross-reference
- Court interfaces, NCIC

**Known gaps**
- Mobile-first experiences limited
- AI features early-stage

**Licence / IP notes**
- Closed-source

### Equivant — Northpointe Suite (incl. COMPAS)

**Core features**
- Risk-needs assessment (COMPAS) for pretrial, custody, and community
- Case planning aligned to criminogenic needs
- Reentry planning
- Assessment scoring history and re-assessment scheduling
- Supervision contact recording

**Differentiating features**
- Dominant US risk-assessment instrument with extensive validation literature
- Built-in case planning tied directly to assessment results

**UX patterns**
- Assessment-driven workflow: complete instrument → generate plan → assign interventions
- Officer dashboard organised by upcoming reassessments and contacts

**Integration points**
- DOC/sheriff OMS (data import for population), court systems
- API and flat-file integrations

**Known gaps**
- COMPAS faces ongoing scrutiny over algorithmic bias (notably *State v. Loomis*; ProPublica analyses)
- Limited transparency into model internals

**Licence / IP notes**
- Closed-source; COMPAS instrument items and scoring are proprietary; using COMPAS publicly may raise IP concerns; open alternatives exist (e.g., PSA, ORAS — note ORAS licensing also restricted)

### Omnigo Corrections

**Core features**
- Incident reporting and investigation
- Inmate property/evidence tracking
- Visitor management
- Activity logging for officers
- Compliance reporting (PREA, audits)

**Differentiating features**
- Cross-vertical (also healthcare security, gaming) — strong incident analytics carried across modules
- Configurable reports and dashboards

**UX patterns**
- Modern web UI; mobile-friendly
- Drag-and-drop dashboards

**Integration points**
- Access control, video management systems, badge systems
- LDAP/SAML SSO

**Known gaps**
- Not a full OMS — typically deployed alongside primary JMS
- Limited sentence-calculation depth

**Licence / IP notes**
- Closed-source

### SmartCOP Corrections

**Core features**
- Booking, classification, movement
- Integrated with SmartCOP CAD/RMS for cross-agency record continuity
- Inmate banking & commissary
- Incident reporting

**Differentiating features**
- Single vendor for CAD, RMS, JMS, mobile — appealing to smaller sheriffs' offices
- Consolidated person-master across LE and corrections

**UX patterns**
- Officer-friendly screens; CAD-style consoles

**Integration points**
- NCIC/NLETS, LiveScan, courts
- Telephony & visitation vendors

**Known gaps**
- Less depth in programmes & re-entry vs. statewide OMS
- Smaller customer base limits community-driven extensions

**Licence / IP notes**
- Closed-source

### Corrections Software Solutions (CSS)

**Core features**
- Probation/parole caseload management
- Contact and field-visit recording
- Court order tracking, conditions monitoring
- Drug-test scheduling and results
- Fee and restitution accounting

**Differentiating features**
- Deep specialisation in community supervision (vs. custody-first competitors)
- Strong fee accounting (a major operational pain in probation departments)

**UX patterns**
- Caseload-centric officer dashboard
- Mobile field-contact app

**Integration points**
- Court CMS, drug-test labs, GPS monitoring vendors (BI, Sentinel, Attenti)

**Known gaps**
- Limited custody-side functionality
- Reporting customisation often via vendor

**Licence / IP notes**
- Closed-source

### Spillman Flex Jail (Motorola)

**Core features**
- Booking, housing, classification
- Inmate tracking and head counts
- Property and commissary
- Visitation scheduling
- Integrated with Spillman CAD/RMS

**Differentiating features**
- Strong fit for agencies already on Spillman public-safety platform
- Single shared person record across CAD/RMS/Jail

**UX patterns**
- Classic public-safety UI; keyboard-driven for speed

**Integration points**
- LiveScan, NCIC, court systems
- Motorola radio/dispatch ecosystem

**Known gaps**
- Modernisation pace tied to Motorola roadmap
- Programmes/re-entry shallow

**Licence / IP notes**
- Closed-source

### GUARDIAN RFID

**Core features**
- RFID/barcode-based inmate movement and cell-check verification
- Mobile officer pocket-device workflows (Cmd-Cloud)
- Incident reporting
- Tour/round verification with timestamping
- Automated PREA tour compliance

**Differentiating features**
- Hardware + software bundle purpose-built for officers on the floor
- Verifiable, tamper-resistant cell-check audit trail

**UX patterns**
- Pocket-form-factor handheld; minimal-tap workflows
- "Always-on" body-worn scanner workflows

**Integration points**
- Pushes events into JMS of record (Tyler, Syscon, etc.)
- API/webhook ingestion

**Known gaps**
- Not a full OMS — augments primary system
- Hardware lock-in

**Licence / IP notes**
- Closed-source; hardware patents

### Central Square — JailTracker / ATG

**Core features**
- County jail booking → release lifecycle
- Inmate accounting & commissary
- Programmes, classification
- Court interface
- Visitation & telephony integration

**Differentiating features**
- Mid-market county jail focus with broad existing install base
- Pre-built integrations with common county finance systems

**UX patterns**
- Web-based, role-based screens; legacy-modernisation in progress

**Integration points**
- LiveScan, NCIC/NLETS, LE RMS

**Known gaps**
- Customer reports of slow release-cycle for new features
- Limited AI

**Licence / IP notes**
- Closed-source

### Vant4ge

**Core features**
- AI-augmented case planning aligned with Risk-Need-Responsivity (RNR) model
- Programme matching to assessed needs
- Outcome tracking
- Officer decision support

**Differentiating features**
- AI-driven recommendations explicitly tied to validated criminological theory (RNR)
- Open about model behaviour and human-in-the-loop design

**UX patterns**
- Recommendation cards with rationale
- Officer can accept / modify / reject, with reason captured

**Integration points**
- OMS data ingestion via SFTP / API
- Assessment instruments (ORAS, LSI-R variants)

**Known gaps**
- Not a system of record; still requires OMS
- Smaller install base than COMPAS

**Licence / IP notes**
- Closed-source SaaS

### Corrisoft AIR

**Core features**
- Smartphone-based community supervision (check-ins, location, voice biometric ID)
- Officer dashboard for caseload monitoring
- Schedules and curfews
- Alerts on violations

**Differentiating features**
- Phone-as-monitor model (vs. ankle bracelet) reducing stigma and cost for low/medium-risk supervisees
- Voice biometric authentication

**UX patterns**
- Two apps: supervisee app and officer dashboard
- Calendar-centric supervisee view

**Integration points**
- Probation/parole case management systems
- GIS/mapping providers

**Known gaps**
- Not suited for high-risk populations needing tamper-resistant tethering
- Coverage limited to supervisee-owned smartphones

**Licence / IP notes**
- Closed-source; voice biometric patents likely

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Booking workflow (identity, charges, property, classification screening, mugshot, biometrics)
- Inmate location & movement tracking with auditable history
- Housing/cell assignment with separation rules ("keep separate" lists)
- Sentence computation with jurisdiction-specific rule sets
- Programmes enrolment, attendance, completion
- Disciplinary process (incident → hearing → sanction)
- Visitation scheduling and check-in
- Commissary, trust fund, inmate banking
- Medical & medication administration record (MAR) integration (HL7)
- PREA reporting and tour-verification logs
- Release planning checklist + warrants/detainer review
- Community supervision: caseload, contacts, conditions, violations
- Court calendar interface; warrant/detainer in/out feeds (NCIC/NLETS)
- Role-based access control with facility scoping; full audit trail

### Differentiating Features
- Configurable sentence-calculation rules engine across jurisdictions
- Tight cross-product integration (CAD/RMS/JMS shared person record)
- Body-worn / handheld officer workflow with verifiable RFID cell checks
- AI-driven case planning aligned to validated criminological frameworks (RNR)
- Phone-based community supervision with biometric verification
- Strong self-service analytics and outcome dashboards (recidivism, programme efficacy)
- Reentry coordination across housing, employment, healthcare partners

### Underserved Areas / Opportunities
- **Open data standards adoption:** most vendors implement custom interfaces; NIEM and emerging FHIR-for-corrections adoption is uneven
- **Family / loved-ones experience:** visitation booking, deposit, and communication portals are often outsourced to predatory telephony vendors
- **Reentry case-coordination across agencies:** seamless handoff to community partners (housing, employment services, behavioural health) remains manual
- **Plain-language inmate-facing experiences:** kiosks and tablets are commercially controlled with limited transparency about pricing and content
- **Bias auditing & explainability for risk tools:** most current instruments are black-box and contested
- **Independent, open-source sentence-calculation engines** with versioned, jurisdiction-specific rule packs
- **Real-time data sharing under interstate compacts** (ICAOS) without bespoke ETL

### AI-Augmentation Candidates
- Free-text incident report drafting from officer voice notes (with human review)
- Case-plan recommendations grounded in validated needs assessments, with explainability
- Document/disclosure summarisation for parole boards (case file → structured brief)
- Anomaly detection in movement and tour data (missed checks, abnormal patterns)
- Plain-language translation/summarisation of conditions and orders for supervisees and families
- Programme-matching: recommend programmes given needs, eligibility, capacity
- Early-warning indicators for self-harm, gang-related conflict, or medical decompensation — strictly with human-in-loop and bias auditing
- Multi-language translation of officer/supervisee communications
- Automated PREA tour audit and exception triage

## Legal & IP Summary

This domain is highly regulated and ethically charged. Key legal and IP considerations:

- **Algorithmic risk assessment** (e.g., COMPAS, LSI-R, ORAS) are proprietary instruments. Reproducing their item content, scoring weights, or normative tables without licence likely infringes copyright and possibly patent claims. An AI-native open-source project should avoid reproducing proprietary instruments and instead implement **published, openly licensed instruments** (e.g., the Public Safety Assessment (PSA) under Advancing Pretrial Policy & Research's open licence) or supply the framework with which agencies plug in their licensed instrument.
- **Hardware patents** likely cover handheld officer devices and tour-verification mechanisms (GUARDIAN RFID and similar). Software-only equivalents that don't replicate specific patented mechanisms are generally safe.
- **Health data:** HIPAA and 42 CFR Part 2 (substance-use treatment) impose strict access and disclosure constraints. Re-disclosure of Part 2 records without specific consent carries significant federal penalties.
- **Criminal Justice Information Services (CJIS) Security Policy** governs handling of NCIC/NLETS-derived data and applies to any system touching criminal-history information; FBI auditing applies.
- **Legal liability of sentence computation:** errors leading to over-detention or wrongful release have produced damages awards. An open-source rule engine should clearly document jurisdiction provenance, versioning, and recommended human review checkpoints; licence terms (Apache-2.0 or MIT with explicit warranty disclaimers) should be paired with clear deployment guidance.
- **Civil-rights scrutiny:** algorithmic tools touching detention, classification, or release decisions are subject to constitutional challenge (Due Process / Equal Protection); transparency, explainability, audit, and bias-testing must be first-class.

No copyrighted text or proprietary specifications should be incorporated into the project; standards references and competitor descriptions herein are based on publicly available marketing material.

## Recommended Feature Scope

**Must-have (MVP)**
- Booking → housing → release lifecycle for a single-facility jail (forms, biometrics integration via standard interfaces, mugshot)
- Inmate person record with identifiers, charges, housing, sentence, and audit trail
- Movement tracking with cell-check / tour verification (handheld-agnostic, REST API)
- Classification screening with separation/keep-apart enforcement
- Sentence-computation engine with at least one jurisdiction rule pack (pluggable architecture)
- Disciplinary workflow (incident → hearing → sanction)
- Programmes catalogue with enrolment / attendance / completion
- Role-based access control with facility scoping; complete immutable audit log
- PREA tour-compliance reporting

**Should-have (v1.1)**
- Community supervision module: caseload, contact recording, conditions, violations
- Court interface (warrants in/out via configurable adapter; NCIC/NLETS via partner)
- Health interface to EHR via HL7 v2 / FHIR
- Visitation scheduling and check-in
- Trust fund / commissary accounting
- Reentry plan with referrals to community partners (housing, employment, BH)
- Open analytics dashboard (population, length of stay, programme outcomes, recidivism placeholder)

**Nice-to-have (backlog)**
- AI-assisted incident-report drafting (voice → structured report) with full human review
- AI case-plan recommendation engine bound to RNR principles, with explainability
- Family/loved-ones portal for visitation booking, messaging, deposits — non-extractive pricing
- Plain-language conditions/orders translator for supervisees
- Multi-jurisdiction sentence rule packs with community contribution model
- Interstate compact (ICAOS) data exchange adapters
- Pluggable risk-assessment framework (bring-your-own-instrument)
- Bias-audit toolkit for any deployed scoring model
