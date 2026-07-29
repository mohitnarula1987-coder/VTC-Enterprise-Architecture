# Enterprise Principles

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

State the mandatory enterprise principles that constrain all domain documentation and all future implementation.

---

# Business Objective

Prevent technology-led redesign of the business by enforcing durable principles before coding.

---

# Scope

## In Scope

The ten enterprise principles listed below and their implications.

## Out of Scope

- Detailed domain rules (reside in domain documents)  
- Product coding standards  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-EP-001 | Principles bind | Domain rules must not contradict these principles without a superseding Decision |
| BR-EP-002 | Cite on conflict | Any exception requires Decision Register entry |

---

# Enterprise Rules

| ID | Principle | Meaning |
|----|-----------|---------|
| ER-EP-001 | Business Before Technology | Business meaning and outcomes are decided before tools, frameworks, or schemas |
| ER-EP-002 | Architecture Before Implementation | Approved architecture documentation precedes product implementation |
| ER-EP-003 | Nothing Hardcoded | Business rules belong in governed configuration/documentation — not scattered magic values inventing new meaning |
| ER-EP-004 | Masters Before Transactions | Master data meaning and readiness precede transactional processes |
| ER-EP-005 | One Source Of Truth | Each enterprise fact has one authoritative meaning owner; this repository is the architecture SoT |
| ER-EP-006 | Configuration Over Customization | Prefer configurable enterprise behaviour over one-off custom logic forks |
| ER-EP-007 | Backward Compatibility | Changes must preserve historical meaning or explicitly supersede with migration intent (documented) |
| ER-EP-008 | Audit First | Material actions and rule changes must be auditable; evidence before silent rewrite |
| ER-EP-009 | No Duplicate Business Logic | The same business rule must not be re-implemented with conflicting meaning across modules |
| ER-EP-010 | Documentation Before Coding | No coding of new enterprise rules until corresponding documentation is Approved |

---

# Definitions

| Term | Definition |
|------|------------|
| Enterprise Principle | A durable constraint applying across all domains |
| Hardcoding (enterprise sense) | Embedding new business meaning in code without Approved documentation |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [01_VISION_AND_PRINCIPLES.md](01_VISION_AND_PRINCIPLES.md) | Companion vision principles |
| [08_IMPLEMENTATION_POLICY.md](08_IMPLEMENTATION_POLICY.md) | Enforcement in delivery |
| [04_DOMAIN_DEPENDENCY_MAP.md](../01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md) | Ordering respects Masters Before Transactions |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-EP-001 | New domain docs must not violate ER-EP-001…010 without Decision | Critical |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Legacy product behaviour conflicts with a principle | Document gap; raise Decision; do not silently “fix” by inventing new meaning |

---

# Future Scope

- Principle precedence ranking if two principles conflict  
- Examples library per principle  

---

# Open Questions

1. Should Commercial ≠ Cost be added as ER-EP-011 formally?  
2. How is “Nothing Hardcoded” evaluated in QA checklists?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial enterprise principles catalog |
