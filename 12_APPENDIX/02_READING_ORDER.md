# Reading Order

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Provide suggested reading sequences for Business Owner, PMO, Cursor, new developers, and QA.

---

# Business Objective

Reduce onboarding time and prevent readers from starting in the wrong domain.

---

# Scope

## In Scope

Role-based reading sequences and links.

## Out of Scope

- Training schedules  
- Product user manuals  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-RO-001 | Start with governance | All roles begin with README + Charter + Principles |
| BR-RO-002 | Follow dependencies | Domain reading should respect Domain Dependency Map |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-RO-001 | Non-normative aid | This document guides readers; Decisions remain binding |

---

# Definitions

| Term | Definition |
|------|------------|
| Reading order | Recommended sequence of documents for a role |

---

## Suggested reading sequence

### Business Owner

1. [README](../README.md)  
2. [Project Charter](../00_GOVERNANCE/00_PROJECT_CHARTER.md)  
3. [Enterprise Principles](../00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md)  
4. [Architecture Review Board](../00_GOVERNANCE/06_ARCHITECTURE_REVIEW_BOARD.md)  
5. [Decision Register](../00_GOVERNANCE/03_DECISION_REGISTER.md)  
6. [Enterprise Terminology](../01_ENTERPRISE/05_ENTERPRISE_TERMINOLOGY.md)  
7. [Domain Dependency Map](../01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md)  
8. Domain charters relevant to current programme (e.g. VTC GO, Inventory)

### PMO

1. README → Charter → Vision & Principles → Enterprise Principles  
2. Status Definitions → Implementation Policy → ARB  
3. Decision Register → Changelog → Session Summaries  
4. Domain Dependency Map → Terminology  
5. Active domain blueprints under workshop  

### Cursor

1. README (Repository Rules + workflows)  
2. Implementation Policy (**never implement unapproved architecture**)  
3. Enterprise Principles  
4. Status Definitions + Decision Register  
5. Domain Dependency Map  
6. Active Approved domain documents for the authorized task only  

### New Developer

1. README  
2. Enterprise Principles + Terminology  
3. Implementation Policy  
4. Domain Dependency Map  
5. Item Master / Inventory charters as applicable  
6. Product repository coding standards (outside this repo)

### QA

1. README  
2. Status Definitions (Approved vs Implemented)  
3. Implementation Policy (QA gate)  
4. Enterprise Terminology  
5. Approved Decisions + domain rules under test  
6. Edge Cases sections of relevant domain docs  

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [04_DOMAIN_DEPENDENCY_MAP.md](../01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md) | Domain order |
| [README](../README.md) | Repository entry |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-RO-001 | Links in this document must resolve | High |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Urgent hotfix reading | Still check Implementation Policy emergency clause |

---

# Future Scope

- Role-specific checklists downloadable as one-pagers  

---

# Open Questions

1. Should Sales/POS have a dedicated onboarding path in v0.3.0?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial reading order |
