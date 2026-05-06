# Standards & API Reference

> Project: Corrections & Offender Management · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

- **ISO/IEC 27001:2022 — Information Security Management Systems** — https://www.iso.org/standard/27001 — Baseline security management framework relevant to any system handling sensitive criminal-justice data, often referenced alongside CJIS Security Policy.
- **ISO/IEC 27017:2015 — Cloud Security Controls** — https://www.iso.org/standard/43757.html — Cloud-specific controls useful for SaaS deployments of an OMS.
- **ISO/IEC 27018:2019 — Protection of PII in Public Clouds** — https://www.iso.org/standard/76559.html — PII protection in cloud-hosted offender data.
- **ISO/IEC 27701:2019 — Privacy Information Management** — https://www.iso.org/standard/71670.html — Extension to 27001 for privacy controls applicable to offender personal data.
- **ISO/IEC 19794 series — Biometric Data Interchange Formats** — https://www.iso.org/standard/50862.html — Standardised representations for fingerprint, face, and iris data captured at booking.
- **ISO 19092:2023 — Financial Services Biometrics** — https://www.iso.org/standard/79742.html — Referenced for secure biometric workflows; relevant where biometric authentication gates access.
- **ISO 8601 — Date and Time Representation** — https://www.iso.org/iso-8601-date-and-time-format.html — Mandatory for movement, sentence, and audit timestamps across jurisdictions.
- **ISO/IEC 11179 — Metadata Registries** — https://www.iso.org/standard/35343.html — Useful when modelling jurisdiction-specific charge and sentence vocabularies.

### W3C & IETF Standards

- **RFC 9110 — HTTP Semantics** — https://www.rfc-editor.org/rfc/rfc9110 — Foundation for any REST API surface.
- **RFC 9457 — Problem Details for HTTP APIs** — https://www.rfc-editor.org/rfc/rfc9457 — Recommended error envelope for OMS APIs.
- **RFC 7519 — JSON Web Token (JWT)** — https://www.rfc-editor.org/rfc/rfc7519 — Token format for stateless API authentication.
- **RFC 6749 — OAuth 2.0** — https://www.rfc-editor.org/rfc/rfc6749 — Authorisation framework for third-party (e.g. court, healthcare) integrations.
- **RFC 7591 / 7592 — OAuth Dynamic Client Registration** — https://www.rfc-editor.org/rfc/rfc7591 — Useful for onboarding partner agency integrations.
- **RFC 8259 — JSON** — https://www.rfc-editor.org/rfc/rfc8259 — Default payload format.
- **RFC 7807 — Problem Details for HTTP APIs (predecessor of 9457)** — https://www.rfc-editor.org/rfc/rfc7807 — Still widely deployed.
- **RFC 5246 / 8446 — TLS 1.2 / 1.3** — https://www.rfc-editor.org/rfc/rfc8446 — Required transport security for CJIS-touching systems.
- **W3C WCAG 2.2** — https://www.w3.org/TR/WCAG22/ — Accessibility for kiosks, supervisee portals, and officer interfaces.
- **W3C Verifiable Credentials Data Model 2.0** — https://www.w3.org/TR/vc-data-model-2.0/ — Emerging relevance for portable reentry credentials (e.g., programme completion).
- **W3C Decentralized Identifiers (DID) 1.0** — https://www.w3.org/TR/did-core/ — Forward-looking option for cross-agency identity federation.

### Data Model & API Specifications

- **OpenAPI Specification 3.1** — https://spec.openapis.org/oas/v3.1.0 — API contract format; recommended for the OMS public API.
- **JSON Schema 2020-12** — https://json-schema.org/specification — Schema validation aligned with OpenAPI 3.1.
- **GraphQL** — https://spec.graphql.org/ — Alternative API style; useful for officer dashboards aggregating heterogeneous data.
- **HL7 v2.x** — https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185 — Dominant clinical messaging format used by correctional health EHRs.
- **HL7 FHIR R5 / R4B** — https://www.hl7.org/fhir/ — Modern resource-based health interop; increasingly required by correctional healthcare partners.
- **NIEM (National Information Exchange Model) 6.0** — https://niem.github.io/ — US-government-led XML/JSON model for justice data exchange (charges, persons, court events). Includes the **Justice domain** specifically for criminal-justice exchanges.
- **GJXDM (Global Justice XML Data Model)** — predecessor to NIEM Justice; legacy systems still use it — https://it.ojp.gov/initiatives/niem
- **Electronic Court Filing (ECF) 5.0 (OASIS)** — https://docs.oasis-open.org/legalxml-courtfiling/ecf/v5.0/ — Standardised court eFiling messages relevant to warrant/disposition exchange.
- **Court Document Specification (CDS)** — https://www.oasis-open.org/committees/legalxml-courtfiling/ — Document conventions used with ECF.
- **N-DEx (National Data Exchange) Information Exchange Package Documentation (IEPD)** — https://le.fbi.gov/informational-tools/ndex — FBI-curated packages for sharing criminal-justice records.

### Security & Authentication Standards

- **CJIS Security Policy (FBI)** — https://le.fbi.gov/cjis-division/cjis-security-policy-resource-center — Mandatory security policy for any system handling criminal-justice information in the US (includes Advanced Authentication, audit, encryption, personnel screening).
- **NIST SP 800-53 Rev. 5** — https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final — Security and privacy controls catalogue commonly used as the CJIS underlay.
- **NIST SP 800-63-3 — Digital Identity Guidelines** — https://pages.nist.gov/800-63-3/ — IAL/AAL/FAL levels relevant to officer authentication (CJIS Advanced Authentication maps here).
- **NIST SP 800-66 Rev. 2 — Implementing HIPAA Security Rule** — https://csrc.nist.gov/publications/detail/sp/800-66/rev-2/final — Operational guidance for medical data within corrections.
- **NIST SP 800-171 Rev. 3** — https://csrc.nist.gov/pubs/sp/800-171/r3/final — CUI protection (relevant to federal contracts).
- **OWASP ASVS 4.0.3** — https://owasp.org/www-project-application-security-verification-standard/ — Application security verification.
- **OWASP API Security Top 10 (2023)** — https://owasp.org/API-Security/editions/2023/en/0x00-header/ — API-specific risks.
- **OpenID Connect Core 1.0** — https://openid.net/specs/openid-connect-core-1_0.html — Identity layer above OAuth 2.0 for SSO.
- **SAML 2.0 (OASIS)** — http://docs.oasis-open.org/security/saml/v2.0/ — Still widely deployed for state/agency SSO.
- **FIDO2 / WebAuthn** — https://fidoalliance.org/fido2/ — Phishing-resistant authentication, increasingly accepted as CJIS Advanced Authentication.
- **HIPAA Privacy & Security Rules** — https://www.hhs.gov/hipaa/ — Protected health information handling.
- **42 CFR Part 2 (Confidentiality of Substance Use Disorder Patient Records)** — https://www.ecfr.gov/current/title-42/chapter-I/subchapter-A/part-2 — Stricter-than-HIPAA constraints on substance-use treatment data common in corrections.
- **PREA (Prison Rape Elimination Act) Standards (28 CFR Part 115)** — https://www.ecfr.gov/current/title-28/chapter-I/part-115 — Mandatory reporting and audit requirements.

### MCP Server Specifications

- **Model Context Protocol Specification** — https://modelcontextprotocol.io/specification — Relevant if exposing OMS data to LLM-based assistants (e.g., officer copilot, parole-board summarisation). Special care needed: MCP server must enforce CJIS, HIPAA, and 42 CFR Part 2 access controls before returning data to a model context.
- **MCP Authorization (OAuth 2.1 profile)** — https://modelcontextprotocol.io/specification/draft/basic/authorization — Token-based auth profile for MCP servers; mappable onto OAuth 2.0/OIDC infrastructure.

### Other Domain-Relevant Frameworks

- **Risk-Need-Responsivity (RNR) Model** — Andrews & Bonta (open academic framework, not a copyrighted instrument) — guides design of case-planning workflows.
- **Public Safety Assessment (PSA)** — https://advancingpretrial.org/psa/ — Openly licensed pretrial risk-assessment instrument; safe to embed unlike COMPAS/LSI-R.
- **Interstate Commission for Adult Offender Supervision (ICAOS) Rules** — https://www.interstatecompact.org/ — Defines required data exchanges between states for supervision transfers.
- **NLETS XML Message Specifications** — https://www.nlets.org/ — Format for nationwide LE/court message exchange (warrants, drivers' records, etc.).
- **NCIC 2000 Operating Manual (FBI, controlled distribution)** — Reference only; access requires CJIS-vetted channel.

## Similar Products — Developer Documentation & APIs

### Tyler Technologies — Enterprise Justice
- **Description:** Statewide and county-level justice platform spanning court, prosecutor, jail, and supervision modules.
- **API Documentation:** Customer-portal-only; no public API docs published.
- **SDKs/Libraries:** Not publicly distributed; integrations typically delivered via Tyler professional services.
- **Developer Guide:** Not public.
- **Standards:** NIEM-based exchanges, HL7 v2 for clinical, custom REST/SOAP for internal modules.
- **Authentication:** SAML 2.0 / OIDC SSO; Active Directory federation common.

### Syscon Justice Systems — Elite
- **Description:** Enterprise OMS for prisons and statewide DOCs.
- **API Documentation:** Not public; partner integrations via NDA.
- **SDKs/Libraries:** None public.
- **Developer Guide:** Not public.
- **Standards:** HL7 v2 to clinical EHRs; XML/REST custom interfaces.
- **Authentication:** SAML 2.0; LDAP integration.

### Equivant — Northpointe Suite
- **Description:** Risk-needs assessment (COMPAS) and case management.
- **API Documentation:** Customer-only.
- **SDKs/Libraries:** None public.
- **Developer Guide:** Not public.
- **Standards:** Flat-file batch exchanges and REST custom integrations.
- **Authentication:** Username/password with optional SSO.

### Omnigo Corrections
- **Description:** Corrections incident, visitor, and property management; module of larger public-safety suite.
- **API Documentation:** https://www.omnigo.com/ (request via vendor; not openly hosted).
- **SDKs/Libraries:** None public.
- **Developer Guide:** Not public.
- **Standards:** REST/JSON internally; SCIM for user provisioning.
- **Authentication:** SAML 2.0, OIDC.

### Central Square — JailTracker
- **Description:** County jail management widely deployed in mid-market sheriffs' offices.
- **API Documentation:** Customer portal; no public docs.
- **SDKs/Libraries:** None public.
- **Developer Guide:** Not public.
- **Standards:** REST/SOAP custom; NIEM for justice exchanges.
- **Authentication:** SAML/OIDC; CJIS-compliant Advanced Authentication.

### GUARDIAN RFID — Command Cloud
- **Description:** Mobile officer platform for inmate movement, tour verification, and incident logging.
- **API Documentation:** Partner-only (request via vendor).
- **SDKs/Libraries:** None public.
- **Developer Guide:** Not public.
- **Standards:** REST/JSON event push; webhooks to JMS of record.
- **Authentication:** API key + OAuth.

### Securus / ViaPath (telephony & inmate tablets)
- **Description:** Inmate communications and tablet platform; relevant integration target for visitation/communication features.
- **API Documentation:** Partner-only.
- **SDKs/Libraries:** None public.
- **Developer Guide:** Not public.
- **Standards:** Custom REST and CDR (call detail record) feeds.
- **Authentication:** Mutual TLS, API key.

### LexisNexis Risk Solutions — Accurint for Law Enforcement
- **Description:** Identity, address, and asset data lookups widely used for booking identity verification.
- **API Documentation:** https://risk.lexisnexis.com/products/accurint-virtual-crime-center (developer access via vetted contract).
- **SDKs/Libraries:** REST API; partner SDKs.
- **Developer Guide:** Customer portal.
- **Standards:** REST/JSON; SOAP legacy.
- **Authentication:** OAuth 2.0 with mTLS; CJIS-compliant deployment.

### Thomson Reuters CLEAR
- **Description:** Investigative data platform used for booking identity and warrant searches.
- **API Documentation:** https://legal.thomsonreuters.com/en/products/clear-investigation-software (partner access).
- **SDKs/Libraries:** REST API.
- **Developer Guide:** Customer portal.
- **Standards:** REST/JSON.
- **Authentication:** OAuth 2.0 + IP allow-listing.

### HL7 FHIR — Public Reference
- **Description:** Open healthcare interoperability standard; primary route for OMS↔correctional-health-EHR integration.
- **API Documentation:** https://www.hl7.org/fhir/
- **SDKs/Libraries:** HAPI FHIR (Java) https://hapifhir.io/ ; fhir.js (JavaScript) https://github.com/FHIR/fhir.js ; fhirclient (Python) https://github.com/smart-on-fhir/client-py ; firely-net-sdk (.NET) https://github.com/FirelyTeam/firely-net-sdk
- **Developer Guide:** https://www.hl7.org/fhir/overview-dev.html
- **Standards:** FHIR R4 / R4B / R5; SMART on FHIR for app launch.
- **Authentication:** SMART on FHIR (OAuth 2.0 with custom scopes).

### Advancing Pretrial — Public Safety Assessment (PSA)
- **Description:** Openly licensed pretrial risk-assessment instrument; usable as a non-proprietary alternative to COMPAS.
- **API Documentation:** No hosted API; the instrument and scoring rules are documented openly.
- **SDKs/Libraries:** Reference materials at https://advancingpretrial.org/psa/factors/
- **Developer Guide:** https://advancingpretrial.org/
- **Standards:** N/A (a scoring instrument, not an API).
- **Authentication:** N/A.

### NLETS (National Law Enforcement Telecommunications System)
- **Description:** Backbone for inter-agency criminal-justice messaging in the US (warrants, vehicle, driver, immigration).
- **API Documentation:** Member-only at https://www.nlets.org/ (Member Services portal).
- **SDKs/Libraries:** XML-over-HTTPS message specs; some member states publish wrappers.
- **Developer Guide:** Member portal.
- **Standards:** NLETS XML message standards; many adapt NIEM.
- **Authentication:** Per-member trust, mTLS, CJIS.

### NIEMOpen Tooling
- **Description:** Open-source tooling for building NIEM-conformant exchanges, useful for justice-domain message design.
- **API Documentation:** https://niem.github.io/
- **SDKs/Libraries:** NIEM Movement IEPD tools, NIEM Naming and Design Rules (NDR) validators.
- **Developer Guide:** https://niem.github.io/training/
- **Standards:** NIEM 6.0, GJXDM (legacy).
- **Authentication:** N/A (modelling tooling).

## Notes

- **Public API surface in this market is sparse.** Most incumbent vendors gate documentation behind customer or partner agreements. An open-source AI-native OMS could differentiate sharply by publishing OpenAPI 3.1 specs, GraphQL schemas, and sample SDKs openly.
- **NIEM Justice domain is the canonical exchange model** for US criminal-justice interop, but adoption is uneven and many vendors still ship custom XML/JSON. Aligning the project's exchange layer with NIEM 6.0 from day one would meaningfully reduce integration cost for state and county adopters.
- **CJIS Security Policy compliance is the gating non-functional requirement** for any production deployment touching FBI-derived data. Architecture decisions (encryption, MFA, audit, personnel screening of cloud operators) must be made early; Vercel/AWS GovCloud or Azure Government regions are common deployment targets.
- **Healthcare interop is shifting from HL7 v2 to FHIR R4/R5.** Designing both adapters from the start positions the project for current and emerging correctional-healthcare partners.
- **Interstate compact data exchange (ICAOS)** lacks a modern open API standard; this is a real gap and an opportunity for an open reference implementation.
- **Risk-assessment IP risk is real.** Avoid embedding proprietary instruments (COMPAS, LSI-R, ORAS) and instead provide a pluggable framework with the openly licensed PSA shipped as the default.
- **MCP for justice data needs careful access control.** Any LLM-facing MCP server must enforce CJIS, HIPAA, and 42 CFR Part 2 controls before returning context to a model and must log every retrieval for audit.
