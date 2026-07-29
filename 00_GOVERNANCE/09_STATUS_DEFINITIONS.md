# Status Definitions

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Define the official status vocabulary for Decisions (and aligned document lifecycle language) so governance is unambiguous.

---

# Business Objective

Prevent confusion between “draft idea,” “approved rule,” and “implemented in product.”

---

# Scope

## In Scope

Decision Status values and explanations.

## Out of Scope

- Product ticket statuses (Jira etc.)  
- Git branch names (see README Branch Strategy)

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-ST-001 | One status | A Decision has exactly one current Status |
| BR-ST-002 | History retained | Prior statuses remain visible via Revision / Changelog / Session notes |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-ST-001 | Canonical set | Only the statuses listed below are valid for Decisions |
| ER-ST-002 | Implemented ≠ Approved | Implemented means product delivery occurred after Approval |

---

# Definitions

## Decision Status

| Status | Meaning |
|--------|---------|
| **Draft** | Informal or incomplete decision text; not yet submitted for review. Not binding. |
| **Proposed** | Formally entered in the Decision Register for consideration. Not binding. |
| **Under Review** | Actively being evaluated by PMO / Business Owner / reviewers. Not binding. |
| **Approved** | Binding enterprise decision. Authorizes documentation updates and, where applicable, implementation. |
| **Implemented** | Approved decision has been delivered in a product repository and verified. Architecture remains governed by Approved meaning. |
| **Deprecated** | Still on record but should not be used for new work; prefer a successor Decision. |
| **Rejected** | Explicitly not accepted. Authorizes no implementation. Remains on record. |
| **Archived** | Retained for historical audit only; no longer active for planning or implementation. |

### Typical transitions

```text
Draft → Proposed → Under Review → Approved → Implemented
                              ↘ Rejected
Approved → Deprecated → Archived
Approved → (superseded by new Decision ID; prior may become Deprecated/Archived)
```

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [03_DECISION_REGISTER.md](03_DECISION_REGISTER.md) | Uses these statuses |
| [08_IMPLEMENTATION_POLICY.md](08_IMPLEMENTATION_POLICY.md) | Gates on Approved / Implemented |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-ST-001 | Decision Status must be one of the eight values | Critical |
| VR-ST-002 | Implemented requires prior Approved | Critical |

---

# Edge Cases

| Case | Handling |
|------|----------|
| “Approved with Conditions” (legacy phrasing) | Treat as Approved with conditions recorded in Description/Revision until conditions cleared |
| Superseded | Prefer new Decision ID; mark prior Deprecated or Archived |

---

# Future Scope

- Document-level status enum alignment checklist  

---

# Open Questions

1. Should “Approved with Conditions” become a ninth formal status?  

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial status definitions |
