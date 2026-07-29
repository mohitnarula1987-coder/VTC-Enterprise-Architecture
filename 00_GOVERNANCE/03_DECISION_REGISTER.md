# Decision Register

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.1.0  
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
| BR-DEC-003 | Supersede explicitly | Replacement decisions must reference the prior Decision ID |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-DEC-001 | Binding when Approved | Approved decisions bind downstream implementation |
| ER-DEC-002 | ID format | `DEC-YYYYMMDD-NNN` (UTC date of proposal/registration) |
| ER-DEC-003 | Status model | Proposed → Approved → Approved with Conditions → Rejected → Superseded |

---

# Definitions

| Term | Definition |
|------|------------|
| Decision ID | Unique identifier `DEC-YYYYMMDD-NNN` |
| Status | Lifecycle state of a decision |
| Superseded | Prior decision remains on record but is no longer active |

---

## Required fields (every future decision)

| Field | Description |
|-------|-------------|
| Decision ID | `DEC-YYYYMMDD-NNN` |
| Title | Short name |
| Description | What was decided |
| Reason | Why |
| Business Impact | Effect on operations / risk / value |
| Affected Modules | Domains/modules impacted |
| Status | Proposed / Approved / Approved with Conditions / Rejected / Superseded |
| Approved By | Person / role |
| Approved Date | YYYY-MM-DD |
| Revision Number | Starts at 1; increments on material amendment of the same Decision ID lineage |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [Changelog](04_CHANGELOG.md) | Release-level history |
| [Session Summaries](05_SESSION_SUMMARIES.md) | Discussion origin |
| Domain documents | Cite Decision IDs in Approved Decisions sections |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-DEC-001 | No Approved Decision without Approved By + Approved Date | Critical |
| VR-DEC-002 | Affected Modules must list at least one domain folder | High |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Emergency product change without prior Decision | Retrospective Decision within 5 business days |
| Duplicate proposals | Keep both Proposed; approve one; reject or supersede the other |

---

# Future Scope

- Machine-readable decision index  
- Traceability matrix Decision → product release  

---

# Open Questions

1. Who may set Status = Proposed?  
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
| Affected Modules | Governance; Enterprise; Item Master; Inventory; Warehouse; Purchase; Receiving; Inventory Operations; Sales/POS; VTC GO; Security; Reporting; Appendix |
| Status | Approved |
| Approved By | PMO / Business Owner |
| Approved Date | 2026-07-29 |
| Revision Number | 1 |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1.0 | 2026-07-29 | PMO / Cursor | Initial Decision Register with DEC-20260729-001 |
