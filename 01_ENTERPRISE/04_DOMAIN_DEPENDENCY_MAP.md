# Domain Dependency Map

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Document the dependency order among enterprise domains so workshops and implementation authorization follow a coherent sequence.

---

# Business Objective

Prevent building transactions, warehouse ops, or GO programmes on undefined masters and product meaning.

---

# Scope

## In Scope

- Recommended dependency order  
- Explanation of each module dependency  

## Out of Scope

- Sprint schedules  
- Technical package dependencies  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-DEP-001 | Upstream first | A domain should not be Approved for implementation before its upstream dependencies are sufficiently Approved |
| BR-DEP-002 | Document gaps | If product reality differs from this order, raise Decision — do not silently invert |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-DEP-001 | Masters before transactions | Aligns with Enterprise Principle ER-EP-004 |
| ER-DEP-002 | Architecture SoT first | Enterprise folder governs cross-cutting meaning |

---

## Recommended dependency order

```text
Enterprise
      ↓
Masters
      ↓
Product Definition Engine
      ↓
Item Master
      ↓
Purchase
      ↓
Receiving
      ↓
Inventory
      ↓
Warehouse
      ↓
Sales
      ↓
VTC GO
```

---

## Dependency of every module

| Module / Domain | Depends on | Why |
|-----------------|------------|-----|
| **Enterprise** | Governance | Cross-cutting dictionary, principles, terminology, dependency map |
| **Masters** | Enterprise | Brands, categories, units, parties, and other masters need shared meaning |
| **Product Definition Engine** | Enterprise + Masters | Product identity consumes master classifications |
| **Item Master** | Product Definition + Masters | Items/variants/templates/barcodes require product and master meaning |
| **Purchase** | Item Master + Masters | Buying requires buyable items and supplier masters |
| **Receiving** | Purchase + Item Master + Warehouse location concepts | Receipt accepts purchased goods into stock locations |
| **Inventory** | Item Master + Ownership/Stock models | Quantity truth depends on item identity and ownership rules |
| **Warehouse** | Inventory + Location Model | Warehouse ops move/count stock under inventory rules |
| **Sales** | Item Master + Inventory | Selling requires sellable items and available quantity meaning |
| **VTC GO** | Warehouse + Inventory + Security + Reporting readiness | GO programme assumes operational domains are defined and governed |

Supporting domains:

| Module | Depends on | Why |
|--------|------------|-----|
| Security | Enterprise + role meaning across domains | Access model spans modules |
| Reporting | Upstream domain meaning | KPIs cannot contradict SoT definitions |
| Appendix | All | Non-normative aids |

---

# Definitions

| Term | Definition |
|------|------------|
| Upstream | Domain that must be stable before a downstream domain |
| Downstream | Domain that consumes upstream meaning |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [05_ENTERPRISE_TERMINOLOGY.md](05_ENTERPRISE_TERMINOLOGY.md) | Shared terms |
| [07_ENTERPRISE_PRINCIPLES.md](../00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md) | Masters Before Transactions |
| [02_READING_ORDER.md](../12_APPENDIX/02_READING_ORDER.md) | Human reading sequence |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-DEP-001 | Implementation authorization should cite upstream Approvals | High |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Parallel workshops | Allowed for drafting; Approval order still respects dependencies |

---

# Future Scope

- Explicit “minimum Approved set” checklist per domain  

---

# Open Questions

1. Does Receiving depend on full Warehouse blueprint or only Location Model?  
2. Where does Pricing sit relative to Sales and Item Master?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial dependency map |
