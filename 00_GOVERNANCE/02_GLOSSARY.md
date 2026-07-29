# Glossary

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.1.0  
**Status:** Draft  
**Last Updated:** 2026-07-29

---

# Purpose

Provide canonical business definitions used across all architecture documents so terminology is unambiguous.

---

# Business Objective

Eliminate conflicting language between warehouse, inventory, item master, purchase, sales, and governance discussions.

---

# Scope

## In Scope

- Enterprise business terms  
- Aliases and forbidden ambiguous usages  

## Out of Scope

- Database column names as definitions of business meaning  
- UI labels that contradict glossary terms (UI must follow glossary)

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-GLOSS-001 | Glossary wins | If two documents conflict on a term, Glossary + Decision Register win |
| BR-GLOSS-002 | No silent rename | Renaming a term requires Decision + Changelog |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-GLOSS-001 | One definition | Each term has exactly one approved definition at a time |
| ER-GLOSS-002 | Alias table | Historical aliases may exist but must point to the canonical term |

---

# Definitions

| Term | Definition | Aliases / Notes |
|------|------------|-----------------|
| Enterprise Architecture Repository | This documentation repository; sole pre-implementation SoT | EAR |
| Decision | Recorded enterprise choice with ID, status, and approval metadata | — |
| Decision Register | Master list of all Decisions | — |
| Item | Sellable/stockable enterprise product identity at the appropriate hierarchy level (detail TBD) | — |
| Variant | Distinct stockable expression of an item/product (axes TBD) | — |
| Warehouse | Physical or logical stock-holding site | WH |
| Location | Addressable place within a warehouse (hierarchy meaning TBD in Location Model) | Bin (common speech) |
| On-hand quantity | Quantity physically/logically held per approved Stock Model | — |
| Source of Truth (SoT) | Authoritative owner of a fact for a given concern | — |
| VTC ONE | Downstream product implementation repository | Not architecture SoT |
| PMO | Programme Management Office — final approval authority | — |
| Stabilization | Collect-issues-first mode before consolidated fixes | — |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| All domain documents | Must use glossary terms |
| [Decision Register](03_DECISION_REGISTER.md) | Approves definition changes |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-GLOSS-001 | New terms used in Approved Decisions must appear here | High |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Product UI uses a different label | UI label may differ; glossary term remains canonical in architecture |

---

# Future Scope

- Expanded Item Master / Inventory terminology after workshops  
- Multilingual display labels (non-normative)

---

# Open Questions

1. Canonical English term for domicile / batch / MRP in VTC context?  
2. Is “Operator” vs “Warehouse” role naming standardized at enterprise level?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1.0 | 2026-07-29 | PMO / Cursor | Initial glossary scaffold |
