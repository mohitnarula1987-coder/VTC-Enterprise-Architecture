# Project Charter

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.1.0  
**Status:** Approved for repository initialization  
**Last Updated:** 2026-07-29

---

# Purpose

Establish the charter for the **VTC Enterprise Architecture Repository** as the sole pre-implementation authority for business rules, enterprise decisions, and architecture meaning.

---

# Business Objective

Create a durable, auditable, and enforceable documentation system so that:

1. Business rules are decided before code is written.  
2. Enterprise decisions are never lost or silently overwritten.  
3. VTC ONE and future systems implement against approved meaning — not ad-hoc invention.

---

# Scope

## In Scope

- Governance documents (charter, vision, glossary, decisions, changelog, sessions)  
- Enterprise, Item Master, Inventory, and domain charter documentation  
- Decision and versioning discipline  

## Out of Scope

- Application source code  
- Database / SQL / Supabase design  
- UI / API design  
- Runtime configuration of VTC ONE  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-CHARTER-001 | Documentation only | This repository must not contain product source code |
| BR-CHARTER-002 | Decision before build | New enterprise rules require Approved Decision before implementation |
| BR-CHARTER-003 | Append-only decisions | Decisions are never deleted from the Decision Register |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-CHARTER-001 | Sole SoT | This repository is the only source of truth for enterprise architecture before implementation |
| ER-CHARTER-002 | Separation from VTC ONE | VTC ONE must not be modified as part of architecture documentation work |
| ER-CHARTER-003 | PMO authority | PMO / Business Owner is final approval authority |

---

# Definitions

| Term | Definition |
|------|------------|
| Enterprise Architecture Repository | This documentation repository |
| Decision | A recorded, versioned enterprise choice with status and approval |
| Downstream system | Any product repository that implements approved rules (e.g. VTC ONE) |

---

# Relationships

| Party / Artifact | Relationship |
|------------------|--------------|
| PMO / Business Owner | Final approval |
| Architecture Review Board (if used) | Independent review only |
| VTC ONE | Downstream implementation — not architecture SoT |
| Decision Register | Binding record of approved choices |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-CHARTER-001 | Repository contains no source code / SQL | Critical |
| VR-CHARTER-002 | Decision Register and Changelog exist | Critical |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Urgent production hotfix in VTC ONE | Allowed as product ops; must open retrospective Decision if enterprise rule changed |
| Conflict between two domain docs | Raise Decision; do not silently pick one |

---

# Future Scope

- RACI matrix for domain owners  
- Formal review board cadence  
- Traceability from Decision → product release notes  

---

# Open Questions

1. Who is the named Business Owner approver for each domain?  
2. What is the SLA for Proposed → Approved decisions?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1.0 | 2026-07-29 | PMO / Cursor | Initial charter |
