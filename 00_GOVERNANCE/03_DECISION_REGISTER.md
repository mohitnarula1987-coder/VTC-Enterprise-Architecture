# Decision Register

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Maintain the **master Decision Register** for every enterprise architecture decision.  
Decisions are never deleted. History is never overwritten. Supersession is explicit.

---

# Business Objective

Ensure every material enterprise choice is:

- Identifiable  
- Justified  
- Impact-assessed  
- Approved  
- Traceable across modules  
- Risk-rated and implementation-trackable  

---

# Scope

## In Scope

- Decision records and status lifecycle  
- Required fields for every decision  
- Supersession rules  

## Out of Scope

- Implementation tickets  
- Code reviews  
- Database migrations  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-DEC-001 | Mandatory fields | Every decision must include all fields listed below |
| BR-DEC-002 | No deletion | Decision rows are never removed |
| BR-DEC-003 | Supersede explicitly | Replacement decisions must reference the prior Decision ID via Superseded By / Related Decisions |
| BR-DEC-004 | No ID reuse | Existing Decision IDs are never changed |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-DEC-001 | Binding when Approved | Approved decisions bind downstream implementation |
| ER-DEC-002 | ID format | `DEC-YYYYMMDD-NNN` (UTC date of proposal/registration) |
| ER-DEC-003 | Status model | Canonical statuses defined in [09_STATUS_DEFINITIONS.md](09_STATUS_DEFINITIONS.md) |

---

# Definitions

| Term | Definition |
|------|------------|
| Decision ID | Unique identifier `DEC-YYYYMMDD-NNN` |
| Decision Status | Lifecycle state of a decision (see Status Definitions) |
| Superseded By | Decision ID of the successor decision, if any |

---

## Required fields (every future decision)

| Field | Description |
|-------|-------------|
| Decision ID | `DEC-YYYYMMDD-NNN` |
| Title | Short name |
| Description | What was decided |
| Reason | Why |
| Business Impact | Effect on operations / risk / value |
| Business Risk | Business risk if wrong / delayed / ignored |
| Technical Risk | Technical/product risk if wrong / delayed / ignored |
| Priority | Critical / High / Medium / Low |
| Affected Modules | Domains/modules impacted |
| Decision Status | Draft / Proposed / Under Review / Approved / Implemented / Deprecated / Rejected / Archived |
| Approved By | Person / role (when Approved or later) |
| Approved Date | YYYY-MM-DD (when Approved or later) |
| Implementation Version | Product/architecture release where implemented (or `N/A` / `Pending`) |
| Superseded By | Successor Decision ID, or `—` |
| Related Decisions | Related Decision IDs, or `—` |
| Revision Number | Starts at 1; increments on material amendment of the same Decision ID lineage |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [Changelog](04_CHANGELOG.md) | Release-level history |
| [Session Summaries](05_SESSION_SUMMARIES.md) | Discussion origin |
| [09_STATUS_DEFINITIONS.md](09_STATUS_DEFINITIONS.md) | Status vocabulary |
| Domain documents | Cite Decision IDs in Approved Decisions sections |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-DEC-001 | No Approved Decision without Approved By + Approved Date | Critical |
| VR-DEC-002 | Affected Modules must list at least one domain folder | High |
| VR-DEC-003 | Decision Status must be a canonical status | Critical |
| VR-DEC-004 | Existing Decision IDs must not be altered | Critical |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Emergency product change without prior Decision | Retrospective Decision within 5 business days |
| Duplicate proposals | Keep both Proposed; approve one; reject or supersede the other |
| Legacy “Approved with Conditions” phrasing | Record conditions in Description; Status remains Approved until Deprecated/Superseded |

---

# Future Scope

- Machine-readable decision index  
- Traceability matrix Decision → product release  

---

# Open Questions

1. Who may set Decision Status = Proposed?  
2. Is revision of an Approved decision a new Decision ID or Revision Number bump?

---

# Approved Decisions

### DEC-20260729-001

| Field | Value |
|-------|-------|
| Decision ID | DEC-20260729-001 |
| Title | Initialize VTC Enterprise Architecture Repository |
| Description | Create repository `VTC-Enterprise-Architecture` as the sole documentation source of truth for business rules and enterprise decisions before implementation. Documentation only — no application code, SQL, UI, or API design. |
| Reason | Prevent silent redesign of enterprise rules inside product repositories; establish governance before further architecture workshops. |
| Business Impact | All future enterprise rule changes must be documented and approved here before implementation in VTC ONE or other systems. |
| Business Risk | Without this SoT, enterprise meaning drifts across modules and trials. |
| Technical Risk | Uncontrolled schema/UI/workflow invention in product repos. |
| Priority | Critical |
| Affected Modules | Governance; Enterprise; Item Master; Inventory; Warehouse; Purchase; Receiving; Inventory Operations; Sales/POS; VTC GO; Security; Reporting; Appendix |
| Decision Status | Approved |
| Approved By | PMO / Business Owner |
| Approved Date | 2026-07-29 |
| Implementation Version | Architecture repo v0.1.0 |
| Superseded By | — |
| Related Decisions | DEC-20260729-002 |
| Revision Number | 2 |

### DEC-20260729-002

| Field | Value |
|-------|-------|
| Decision ID | DEC-20260729-002 |
| Title | Adopt v0.2.0 governance and enterprise framework |
| Description | Upgrade the Enterprise Architecture Repository to v0.2.0 by adding Architecture Review Board, Enterprise Principles, Implementation Policy, Status Definitions, Domain Dependency Map, Enterprise Terminology, Reading Order, and expanded Decision Register fields — without deleting existing documents or changing existing Decision IDs. |
| Reason | PMO recommendations for enforceable governance, clear dependency order, and official terminology before domain deep-dives. |
| Business Impact | Enables controlled architecture → approval → implementation workflow; clarifies reading paths for Owner/PMO/Cursor/QA. |
| Business Risk | Low if adopted; high if ignored (unapproved implementation continues). |
| Technical Risk | Low (documentation only); residual risk if product teams ignore gates. |
| Priority | Critical |
| Affected Modules | Governance; Enterprise; Appendix; all downstream domains by policy |
| Decision Status | Approved |
| Approved By | PMO / Business Owner |
| Approved Date | 2026-07-29 |
| Implementation Version | Architecture repo v0.2.0 |
| Superseded By | — |
| Related Decisions | DEC-20260729-001 |
| Revision Number | 1 |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1.0 | 2026-07-29 | PMO / Cursor | Initial Decision Register with DEC-20260729-001 |
| 0.2.0 | 2026-07-29 | PMO / Cursor | Expanded required fields; status link; DEC-20260729-001 enriched (ID unchanged); added DEC-20260729-002 |
