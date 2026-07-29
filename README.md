# VTC Enterprise Architecture Repository

**Repository name:** `VTC-Enterprise-Architecture`  
**Version:** 0.1.0  
**Status:** Active — Documentation Only  
**Last Updated:** 2026-07-29

---

## Purpose of this repository

This repository is the **only source of truth** for:

- Business rules  
- Enterprise decisions  
- Architecture principles and domain meaning  

…**before** any implementation in product systems (including VTC ONE).

This repository is **not software**.

| Allowed | Forbidden |
|---------|-----------|
| Enterprise documentation (Markdown) | Application source code |
| Business / enterprise rules | Database design, SQL, Supabase tables |
| Decision Register & changelog | TypeScript / React / APIs |
| Session summaries | UI design |
| Glossary & domain blueprints | Runtime implementation |

---

## Repository structure

```text
VTC-Enterprise-Architecture/
├── README.md
├── 00_GOVERNANCE/
│   ├── 00_PROJECT_CHARTER.md
│   ├── 01_VISION_AND_PRINCIPLES.md
│   ├── 02_GLOSSARY.md
│   ├── 03_DECISION_REGISTER.md
│   ├── 04_CHANGELOG.md
│   └── 05_SESSION_SUMMARIES.md
├── 01_ENTERPRISE/
├── 02_ITEM_MASTER/
├── 03_INVENTORY/
├── 04_WAREHOUSE/
├── 05_PURCHASE/
├── 06_RECEIVING/
├── 07_INVENTORY_OPERATIONS/
├── 08_SALES_POS/
├── 09_VTC_GO/
├── 10_SECURITY/
├── 11_REPORTING/
└── 12_APPENDIX/
```

Each domain folder contains at least:

- `README.md` — folder index  
- `00_DOMAIN_CHARTER.md` — domain charter (where applicable)  
- Domain-specific blueprints (Item Master, Inventory, Enterprise)

---

## Documentation standards

Every normative Markdown document **must** contain these sections:

1. Purpose  
2. Business Objective  
3. Scope  
4. Business Rules  
5. Enterprise Rules  
6. Definitions  
7. Relationships  
8. Validation Rules  
9. Edge Cases  
10. Future Scope  
11. Open Questions  
12. Approved Decisions  
13. Revision History  

### Writing rules

- Prefer tables for rules, decisions, and definitions.  
- Use Decision IDs (`DEC-YYYYMMDD-NNN`) when a rule is approved.  
- Never delete historical decisions; supersede them.  
- Keep language business-first; avoid implementation detail.

---

## Approval workflow

```text
Draft document / proposal
        ↓
Architecture discussion (Session Summary)
        ↓
Decision Register entry (Status = Proposed)
        ↓
PMO / Business Owner review
        ↓
Status = Approved | Approved with Conditions | Rejected
        ↓
Update domain document + Changelog
```

**Approving authority:** PMO / Business Owner (final).  
**Architecture Review Board (if engaged):** independent review only — does not implement product code.

---

## Implementation workflow

```text
1. Capture business need in this repository
2. Approve Decision(s)
3. Update domain documents to Approved
4. Only then authorize implementation in a product repository (e.g. VTC ONE)
5. Implementation must cite Decision IDs
```

**Hard rule:** No product implementation of a new enterprise rule without an Approved Decision in this repository.

---

## Versioning rules

| Rule | Description |
|------|-------------|
| Semantic versioning | `MAJOR.MINOR.PATCH` for repository releases |
| Initial release | `0.1.0` — repository initialization |
| Never delete history | Changelog and Decision Register are append-only for decisions |
| Supersession | New Decision may supersede an old one; old row remains |
| Document revision | Each document tracks its own Revision History |

---

## Related product systems

| System | Relationship |
|--------|--------------|
| VTC ONE | Downstream implementation repository — **not** the architecture source of truth |

Changes to VTC ONE must not redefine enterprise rules without updating this repository first.

---

## Quick links

- [Project Charter](00_GOVERNANCE/00_PROJECT_CHARTER.md)  
- [Vision and Principles](00_GOVERNANCE/01_VISION_AND_PRINCIPLES.md)  
- [Glossary](00_GOVERNANCE/02_GLOSSARY.md)  
- [Decision Register](00_GOVERNANCE/03_DECISION_REGISTER.md)  
- [Changelog](00_GOVERNANCE/04_CHANGELOG.md)  
- [Session Summaries](00_GOVERNANCE/05_SESSION_SUMMARIES.md)  

---

# Purpose

Introduce and govern the VTC Enterprise Architecture Repository as the sole pre-implementation source of truth.

# Business Objective

Prevent silent redesign of business rules inside product code by forcing documentation and approval first.

# Scope

Repository purpose, structure, standards, approval and implementation workflows, and versioning.

# Business Rules

| ID | Rule |
|----|------|
| BR-README-001 | This repository contains documentation only |
| BR-README-002 | Product code must cite Approved Decision IDs for new enterprise rules |

# Enterprise Rules

| ID | Rule |
|----|------|
| ER-README-001 | Architecture repository outranks informal chat decisions |
| ER-README-002 | Implementation without Approved Decision is a governance breach |

# Definitions

See [Glossary](00_GOVERNANCE/02_GLOSSARY.md).

# Relationships

All domain folders depend on Governance.

# Validation Rules

| ID | Validation |
|----|------------|
| VR-README-001 | Required document set for v0.1.0 must exist |

# Edge Cases

Conflict between VTC ONE behaviour and this repository → raise Decision; do not silently prefer code.

# Future Scope

Domain deep-dives, decision backlog, and traceability matrices.

# Open Questions

1. Cadence of architecture workshops?  
2. Naming convention for Decision IDs beyond `DEC-YYYYMMDD-NNN`?

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Approved |

# Revision History

| Version | Date | Change |
|---------|------|--------|
| 0.1.0 | 2026-07-29 | Initial README |
