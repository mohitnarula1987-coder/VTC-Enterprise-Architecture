# Changelog

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Maintain a **complete version history** of this repository.  
Never delete historical entries. Never overwrite prior release notes.

---

# Business Objective

Provide an immutable audit trail of architecture documentation releases and material updates.

---

# Scope

## In Scope

- Repository release history  
- Material document additions and decision registrations  

## Out of Scope

- Product (VTC ONE) release notes  
- Git commit spam without architectural meaning  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-CL-001 | Append only | Prior changelog entries are never deleted or rewritten |
| BR-CL-002 | Version on release | Each published repository version gets a changelog section |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-CL-001 | Semantic versioning | MAJOR.MINOR.PATCH |
| ER-CL-002 | Link decisions | Material changes should cite Decision IDs |

---

# Definitions

| Term | Definition |
|------|------------|
| Release | Tagged/published repository version |
| Material change | Change that affects rules, decisions, or domain meaning |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [Decision Register](03_DECISION_REGISTER.md) | Decision history |
| [README](../README.md) | Versioning rules |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-CL-001 | Every release version appears once as a heading | High |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Typo in old entry | Add a dated correction note; do not rewrite the original entry |

---

# Future Scope

- Automated release notes from Decision Register  

---

# Open Questions

1. Who cuts MINOR vs PATCH releases?  

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Approved |
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1.0 | 2026-07-29 | PMO / Cursor | Initial changelog |
| 0.2.0 | 2026-07-29 | PMO / Cursor | Added v0.2.0 release section |

---

## [0.2.0] — 2026-07-29

### Added

- `00_GOVERNANCE/06_ARCHITECTURE_REVIEW_BOARD.md`  
- `00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md`  
- `00_GOVERNANCE/08_IMPLEMENTATION_POLICY.md`  
- `00_GOVERNANCE/09_STATUS_DEFINITIONS.md`  
- `01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md`  
- `01_ENTERPRISE/05_ENTERPRISE_TERMINOLOGY.md`  
- `12_APPENDIX/02_READING_ORDER.md`  
- Decision **DEC-20260729-002** — Adopt v0.2.0 governance framework  

### Changed

- `README.md` — Reading Order, workflows, repository rules, versioning, branch strategy, contribution rules  
- `03_DECISION_REGISTER.md` — expanded fields (Decision Status, Priority, Implementation Version, Superseded By, Related Decisions, Business/Technical Risk); DEC-20260729-001 enriched **without changing Decision ID**  
- `VERSION` → `0.2.0`  

### Notes

- No existing documents deleted  
- No existing Decision IDs changed  
- Documentation only — VTC ONE not modified  

---

## [0.1.0] — 2026-07-29

### Added

- Repository `VTC-Enterprise-Architecture` initialized  
- Governance set: Charter, Vision & Principles, Glossary, Decision Register, Changelog, Session Summaries  
- Enterprise domain scaffolds  
- Item Master domain scaffolds (9 documents)  
- Inventory domain scaffolds (4 documents)  
- Domain charters + indexes for Warehouse, Purchase, Receiving, Inventory Operations, Sales/POS, VTC GO, Security, Reporting, Appendix  
- Decision **DEC-20260729-001** — Initialize Enterprise Architecture Repository  

### Notes

- Documentation only — no application code, SQL, UI, or API design  
- Downstream product repositories (including VTC ONE) were not modified  
