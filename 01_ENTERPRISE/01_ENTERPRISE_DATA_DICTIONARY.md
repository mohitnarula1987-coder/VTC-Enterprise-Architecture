# Enterprise Data Dictionary

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.1.0  
**Status:** Draft — Architecture Documentation Only  
**Last Updated:** 2026-07-29

---

# Purpose

Define enterprise-wide meaning of core business entities and attributes.

---

# Business Objective

Create a shared vocabulary for data used across modules.

---

# Scope

## In Scope
Entities, attributes, ownership of meaning, and cross-module data contracts (conceptual only).

## Out of Scope
- Application source code
- Database schema / SQL / Supabase objects
- UI / UX screens
- API contracts
- Implementation tasks in VTC ONE or any runtime system

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-001 | TBD | To be defined in architecture workshops |
| BR-002 | TBD | To be defined in architecture workshops |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-001 | Single source of truth | This repository is the only authority for enterprise rules before implementation |
| ER-002 | No silent override | Runtime systems must not contradict approved decisions without a Decision Register update |
| ER-003 | Documentation before code | No implementation of this domain in product systems until relevant decisions are Approved |

---

# Definitions

| Term | Definition |
|------|------------|
| TBD | Term to be added during domain workshops |

See also: [02_GLOSSARY.md](../00_GOVERNANCE/02_GLOSSARY.md)

---

# Relationships

| Related Domain | Relationship | Document |
|----------------|--------------|----------|
| Governance | Decision authority | [03_DECISION_REGISTER.md](../00_GOVERNANCE/03_DECISION_REGISTER.md) |
| Enterprise | Cross-domain data meaning | [01_ENTERPRISE_DATA_DICTIONARY.md](../01_ENTERPRISE/01_ENTERPRISE_DATA_DICTIONARY.md) |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-001 | Document sections must remain complete | Mandatory |
| VR-002 | Business rules require Decision IDs when approved | Mandatory |

---

# Edge Cases

| Case | Handling Principle |
|------|--------------------|
| Conflict with existing VTC ONE behaviour | Document gap; raise Decision; do not silently change product |
| Incomplete workshop output | Keep status Draft; list Open Questions |

---

# Future Scope

- Detailed domain rules after PMO workshops
- Cross-links to approved Decision IDs
- Traceability to implementation releases (documentation only)

---

# Open Questions

1. What is the first workshop agenda for this domain?
2. Which existing VTC ONE behaviours must be reverse-documented vs redesigned?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| — | None yet for this document | — |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1.0 | 2026-07-29 | PMO / Cursor | Initial document scaffold |
