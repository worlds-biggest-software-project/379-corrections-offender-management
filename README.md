# Corrections & Offender Management

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An AI-native, open-source offender management system unifying inmate tracking, programmes, release planning, and community supervision in a single auditable platform.

Corrections agencies—jails, prisons, and probation/parole departments—rely on fragmented legacy tools where booking, medical, programmes, and community supervision systems do not communicate in real time. This project provides an end-to-end platform covering the offender lifecycle from intake through release and community supervision, built for engineering teams and corrections agencies that need a transparent, standards-aligned alternative to closed enterprise suites.

---

## Why Corrections & Offender Management?

- Incumbents like Tyler Enterprise Justice, Syscon Elite, and Marquis eOMIS are closed-source, and reporting customisation typically requires vendor professional services.
- Mobile officer experiences in legacy OMS platforms lag purpose-built handhelds; agencies are forced to bolt on systems like GUARDIAN RFID for verifiable cell checks.
- Algorithmic risk tools such as COMPAS face ongoing legal and civil-rights scrutiny (e.g. *State v. Loomis*, ProPublica analyses) yet provide limited transparency into model internals.
- Sentence-computation logic is jurisdiction-specific and legally consequential, but no open, versioned, community-maintained rule engine exists.
- The cloud-based OMS market is growing at approximately 12% CAGR and is projected to exceed $6 billion by 2033, indicating sustained investment pressure to modernise.

---

## Key Features

### Custody Lifecycle

- Booking and intake with warrant verification, identity confirmation via biometrics, charge recording, classification screening, and property/medication management.
- Real-time inmate location and movement tracking with auditable history.
- Housing and cell assignment with separation ("keep apart") rule enforcement.
- Disciplinary workflow from incident through hearing to sanction.
- Pluggable sentence-computation engine with jurisdiction-specific rule packs.

### Programmes, Health, and Case Planning

- Programme catalogue with enrolment, attendance, and completion tracking for education, vocational training, substance abuse, and cognitive-behavioural interventions.
- Medical and mental-health integration including medication administration records (MAR) and HL7 interfaces to correctional EHR systems.
- Case management and case planning with goal-setting, milestone tracking, and re-entry plans covering housing, employment, and community support.
- PREA tour-compliance reporting and audit logs.

### Release and Community Supervision

- Release-date calculation accounting for credits, detainers, and concurrent/consecutive sentences, with notifications to courts and supervision agencies.
- Probation and parole caseload management with check-in scheduling, contact recording, and conditions monitoring.
- GPS monitoring integration and violation processing.
- Court calendar interface and warrant/detainer feeds.

### Reporting, Compliance, and Access Control

- Population dashboards, length-of-stay analytics, and programme-outcome reporting.
- Federal and state compliance reporting including PREA.
- Role-based access control with facility scoping and complete immutable audit trail.

---

## AI-Native Advantage

AI capabilities are scoped as augmentation with human-in-the-loop and bias auditing as first-class concerns. Candidate uses include free-text incident report drafting from officer voice notes, case-plan recommendations grounded in validated Risk-Need-Responsivity needs assessments with explainability, document and disclosure summarisation for parole boards, anomaly detection in movement and tour data, and plain-language translation of conditions and orders for supervisees and families. Any deployed scoring model ships with a bias-audit toolkit and explainability surfaces, in contrast to the black-box risk instruments that dominate the current market.

---

## Tech Stack & Deployment

The platform targets self-hosted and cloud deployment with REST APIs for handheld-agnostic movement and cell-check verification. Integrations include LiveScan/ABIS biometrics, NCIC/NLETS, court CMS, HL7 v2 / FHIR for clinical EHRs, and adapters for GPS monitoring vendors. The sentence-computation engine is designed as a pluggable, versioned rule engine to support multi-jurisdiction contributions. Risk assessment is a bring-your-own-instrument framework, avoiding reproduction of proprietary instruments such as COMPAS and favouring openly licensed alternatives like the Public Safety Assessment (PSA).

---

## Market Context

The cloud-based offender management system market is growing at approximately 12% CAGR and is projected to exceed $6 billion by 2033 (DeveloApps, 2026). Buyers include county sheriffs' offices, state departments of corrections, and probation/parole agencies; 2026 priorities include AI-powered risk assessment, interoperability with adjacent systems, and mobile access for field officers. Incumbents are uniformly closed-source enterprise contracts with vendor-mediated customisation.

---

## Project Status

> This project is in the **research and specification phase**.  
> Contributions, feedback, and domain expertise are welcome.

This is a high-complexity domain (complexity 9/10 per the candidate catalogue) operating under CJIS Security Policy, HIPAA, and 42 CFR Part 2. Domain availability and demand for an open-source entrant are both rated Low in the candidate catalogue, reflecting the regulated, procurement-driven nature of the buyer market.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

Contributors should note that proprietary risk-assessment instruments (COMPAS, LSI-R, ORAS) must not be reproduced. Use openly licensed instruments or the bring-your-own-instrument framework.

---

## Licence

Licence to be determined. Source files suggest Apache-2.0 or MIT with explicit warranty disclaimers, paired with clear deployment guidance given the legal liability of sentence-computation errors.
