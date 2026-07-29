# Implementation Policy

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Define the mandatory path from architecture to product release, and forbid implementation of unapproved architecture.

---

# Business Objective

Ensure Cursor and all implementers only build what the enterprise has Approved.

---

# Scope

## In Scope

- Architecture → Release workflow  
- Cursor constraints  
- Gate criteria between stages  

## Out of Scope

- Specific CI tooling  
- Product coding style guides  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-IMP-001 | No unapproved architecture | Cursor must never implement architecture that is not approved |
| BR-IMP-002 | Cite Decision IDs | Implementation evidence must reference Decision IDs |
| BR-IMP-003 | Separate repos | Architecture docs live here; product code lives in product repositories (e.g. VTC ONE) |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-IMP-001 | Gate sequence is mandatory | Stages below cannot be skipped for new enterprise rules |
| ER-IMP-002 | Rejection stops work | Rejected Decisions authorize no implementation |

---

## Mandatory workflow

```text
Architecture
      ↓
Decision Register
      ↓
Blueprint
      ↓
Approval
      ↓
Implementation
      ↓
QA
      ↓
Release
```

| Stage | Meaning | Exit criteria |
|-------|---------|---------------|
| Architecture | Domain docs drafted in this repository | Draft complete; Open Questions listed |
| Decision Register | Decision recorded | Status at least Proposed |
| Blueprint | Normative blueprint / domain rules refined | Blueprint Under Review or Approved |
| Approval | PMO / Business Owner decision | Status = Approved (or Approved with Conditions met) |
| Implementation | Product repository changes | Decision IDs cited; no new undocumented enterprise rules |
| QA | Verify against Approved docs | Pass against Approved rules |
| Release | Product release / deploy authorization | PMO release gate |

---

## Cursor policy

| Allowed | Forbidden |
|---------|-----------|
| Draft architecture docs | Invent enterprise rules only in code |
| Propose Decisions | Implement unapproved architecture |
| Implement after Approval in product repos | Change architecture SoT inside VTC ONE ad hoc |
| Document gaps found in product | “Quietly align” product to undocumented meaning |

**Hard rule:** Cursor must never implement architecture that is not approved.

---

# Definitions

| Term | Definition |
|------|------------|
| Blueprint | Approved or under-review normative domain document set |
| Implementation | Changes in a product repository |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [06_ARCHITECTURE_REVIEW_BOARD.md](06_ARCHITECTURE_REVIEW_BOARD.md) | Roles and approval |
| [09_STATUS_DEFINITIONS.md](09_STATUS_DEFINITIONS.md) | Status vocabulary |
| [03_DECISION_REGISTER.md](03_DECISION_REGISTER.md) | Binding record |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-IMP-001 | No Implementation stage without Approved Decision for new enterprise rules | Critical |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Bugfix with no enterprise meaning change | Allowed without new Decision; must not invent new rules |
| Emergency hotfix changing enterprise meaning | Retrospective Decision required |

---

# Future Scope

- Mapping of Decision → release checklist template  

---

# Open Questions

1. Minimum evidence pack required at QA stage?  

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial implementation policy |
