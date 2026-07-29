# VTC Enterprise Architecture Repository

**Repository name:** `VTC-Enterprise-Architecture`  
**Version:** 0.2.0  
**Status:** Active — Documentation Only  
**Last Updated:** 2026-07-29  
**GitHub:** https://github.com/mohitnarula1987-coder/VTC-Enterprise-Architecture

---

## Purpose of this repository

This repository is the **ONLY official source of truth** for:

- Business rules  
- Enterprise decisions  
- Architecture principles and domain meaning  

…**before** any implementation in product systems (including VTC ONE).

**Future implementation MUST follow this repository.**  
**No architectural implementation may be performed until corresponding documentation is approved.**

This repository is **not software**.

| Allowed | Forbidden |
|---------|-----------|
| Enterprise documentation (Markdown) | Application source code |
| Business / enterprise rules | Database design, SQL, Supabase tables |
| Decision Register & changelog | TypeScript / React / APIs |
| Session summaries | UI design |
| Glossary, terminology, blueprints | Runtime implementation |

---

## Reading Order

See **[12_APPENDIX/02_READING_ORDER.md](12_APPENDIX/02_READING_ORDER.md)** for role-based sequences:

- Business Owner  
- PMO  
- Cursor  
- New Developer  
- QA  

**Quick start for everyone:**

1. This README  
2. [Project Charter](00_GOVERNANCE/00_PROJECT_CHARTER.md)  
3. [Enterprise Principles](00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md)  
4. [Implementation Policy](00_GOVERNANCE/08_IMPLEMENTATION_POLICY.md)  
5. [Decision Register](00_GOVERNANCE/03_DECISION_REGISTER.md)  
6. [Domain Dependency Map](01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md)

---

## Architecture Workflow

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

Details: [08_IMPLEMENTATION_POLICY.md](00_GOVERNANCE/08_IMPLEMENTATION_POLICY.md)

---

## Approval Workflow

```text
Draft document / proposal
        ↓
Architecture discussion (Session Summary)
        ↓
Decision Register (Proposed → Under Review)
        ↓
PMO / Business Owner review (ARB roles)
        ↓
Decision Status = Approved | Rejected | …
        ↓
Update domain documents + Changelog
        ↓
Implementation authorized (product repos only)
```

Details: [06_ARCHITECTURE_REVIEW_BOARD.md](00_GOVERNANCE/06_ARCHITECTURE_REVIEW_BOARD.md)

---

## Repository Rules

1. **Documentation only** — no code, SQL, database design, UI, or API design.  
2. **Do not modify VTC ONE** as part of architecture documentation tasks.  
3. **Never delete** existing architecture documents or Decision IDs.  
4. **Never overwrite** decision history; supersede explicitly.  
5. **Cursor must never implement architecture that is not approved.**  
6. Every normative Markdown document must include the mandatory section template.  
7. Material rule changes require a Decision Register entry.

---

## Versioning Policy

| Rule | Description |
|------|-------------|
| Semantic versioning | `MAJOR.MINOR.PATCH` |
| Current release | `0.2.0` |
| Append-only history | Changelog and Decision Register preserve history |
| Document revision | Each document keeps Revision History |
| Tags | Git tags match repository versions (`v0.2.0`) |

---

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Canonical published architecture documentation |
| `docs/*` (optional) | Draft documentation branches before merge to `main` |
| No feature/code branches | This repository has no application code |

Merges to `main` should correspond to reviewed documentation changes and Changelog updates for material releases.

---

## Contribution Rules

1. Propose changes via documentation PRs/commits on docs branches when used.  
2. Add or update Session Summaries for workshops.  
3. Register Decisions before claiming Approval.  
4. Do not invent enterprise meaning only in product code.  
5. Cite Decision IDs in downstream implementation evidence.  
6. Keep language business-first; avoid implementation detail in normative docs.

---

## Repository structure

```text
VTC-Enterprise-Architecture/
├── README.md
├── VERSION
├── 00_GOVERNANCE/          (Charter → Status Definitions, ARB, Principles, Policy)
├── 01_ENTERPRISE/          (Dictionary, Masters, PDE, Dependency Map, Terminology)
├── 02_ITEM_MASTER/
├── 03_INVENTORY/
├── 04_WAREHOUSE/ … 11_REPORTING/
└── 12_APPENDIX/            (Audits, Reading Order)
```

---

## Documentation standards

Every normative Markdown document **must** contain:

Purpose · Business Objective · Scope · Business Rules · Enterprise Rules · Definitions · Relationships · Validation Rules · Edge Cases · Future Scope · Open Questions · Approved Decisions · Revision History

---

## Related product systems

| System | Relationship |
|--------|--------------|
| VTC ONE | Downstream implementation repository — **not** architecture SoT |

---

## Quick links

| Document | Link |
|----------|------|
| Decision Register | [03_DECISION_REGISTER.md](00_GOVERNANCE/03_DECISION_REGISTER.md) |
| Enterprise Principles | [07_ENTERPRISE_PRINCIPLES.md](00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md) |
| Implementation Policy | [08_IMPLEMENTATION_POLICY.md](00_GOVERNANCE/08_IMPLEMENTATION_POLICY.md) |
| Status Definitions | [09_STATUS_DEFINITIONS.md](00_GOVERNANCE/09_STATUS_DEFINITIONS.md) |
| Domain Dependency Map | [04_DOMAIN_DEPENDENCY_MAP.md](01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md) |
| Enterprise Terminology | [05_ENTERPRISE_TERMINOLOGY.md](01_ENTERPRISE/05_ENTERPRISE_TERMINOLOGY.md) |
| Reading Order | [02_READING_ORDER.md](12_APPENDIX/02_READING_ORDER.md) |
| Changelog | [04_CHANGELOG.md](00_GOVERNANCE/04_CHANGELOG.md) |

---

# Purpose

Introduce and govern the VTC Enterprise Architecture Repository as the sole pre-implementation source of truth.

# Business Objective

Prevent silent redesign of business rules inside product code by forcing documentation and approval first.

# Scope

Repository purpose, reading order, workflows, rules, versioning, branching, and contribution standards.

# Business Rules

| ID | Rule |
|----|------|
| BR-README-001 | This repository contains documentation only |
| BR-README-002 | Product code must cite Approved Decision IDs for new enterprise rules |
| BR-README-003 | Unapproved architecture must not be implemented |

# Enterprise Rules

| ID | Rule |
|----|------|
| ER-README-001 | Architecture repository outranks informal chat decisions |
| ER-README-002 | Implementation without Approved Decision is a governance breach |

# Definitions

See [Enterprise Terminology](01_ENTERPRISE/05_ENTERPRISE_TERMINOLOGY.md) and [Glossary](00_GOVERNANCE/02_GLOSSARY.md).

# Relationships

All domain folders depend on Governance; delivery depends on Implementation Policy.

# Validation Rules

| ID | Validation |
|----|------------|
| VR-README-001 | Repository remains Markdown documentation only |

# Edge Cases

Conflict between VTC ONE behaviour and this repository → raise Decision; do not silently prefer code.

# Future Scope

Domain deep-dives (Item Master, Inventory Ownership) under Approved workshop agendas.

# Open Questions

1. Cadence of architecture workshops?  
2. Named domain owners (RACI) for v0.3.0?

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Approved |
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

# Revision History

| Version | Date | Change |
|---------|------|--------|
| 0.1.0 | 2026-07-29 | Initial README |
| 0.2.0 | 2026-07-29 | Reading Order, workflows, repository rules, versioning, branch & contribution rules |
