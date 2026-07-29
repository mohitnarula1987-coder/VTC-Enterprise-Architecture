# Item Master Blueprint

| Field | Value |
|-------|-------|
| Repository | VTC-Enterprise-Architecture |
| Repository Version | **0.2.0** (unchanged) |
| Blueprint Version | **Item Master Blueprint v0.1** |
| Status | **Draft — Skeleton Only** |
| Classification | Business Architecture Only |
| Last Updated | 2026-07-29 |
| PMO Checkpoint | **YES** — not Approved for implementation |

> **Phase 1 notice:** This document is a **skeleton**. Business rules are **TBD** unless explicitly marked as referencing an Approved Decision.  
> Nothing in this blueprint is final until Approved via the Decision Register.  
> Do **not** invent business logic. Do **not** implement in VTC ONE from this draft.

---

## Table of Contents

1. [Purpose](#1-purpose)  
2. [Business Objectives](#2-business-objectives)  
3. [Scope](#3-scope)  
4. [Definitions](#4-definitions)  
5. [Business Principles](#5-business-principles)  
6. [Enterprise Principles](#6-enterprise-principles)  
7. [Master Dependencies](#7-master-dependencies)  
8. [Relationship Diagram](#8-relationship-diagram)  
9. [Item Identity](#9-item-identity)  
10. [Product Hierarchy](#10-product-hierarchy)  
11. [Variant Model](#11-variant-model)  
12. [Barcode Model](#12-barcode-model)  
13. [UOM Model](#13-uom-model)  
14. [GST Model](#14-gst-model)  
15. [Template Model](#15-template-model)  
16. [Attribute Model](#16-attribute-model)  
17. [Specification Model](#17-specification-model)  
18. [Inventory Ownership Reference](#18-inventory-ownership-reference)  
19. [Search Model](#19-search-model)  
20. [Naming Rules](#20-naming-rules)  
21. [Validation Rules](#21-validation-rules)  
22. [Lifecycle](#22-lifecycle)  
23. [Audit Trail](#23-audit-trail)  
24. [Version History](#24-version-history)  
25. [Decision References](#25-decision-references)  
26. [Open Questions](#26-open-questions)  

**Mandatory template map (repository standard):** Purpose→§1 · Business Objective→§2 · Scope→§3 · Definitions→§4 · Business Rules→§5/§21 · Enterprise Rules→§6 · Relationships→§7/§8 · Validation Rules→§21 · Edge Cases→§26 · Future Scope→§26 · Approved Decisions→§25 · Revision History→§24  

---

## Cross-reference legend

Each chapter cites:

| Artifact | Path |
|----------|------|
| Decision Register | [03_DECISION_REGISTER.md](../00_GOVERNANCE/03_DECISION_REGISTER.md) |
| Enterprise Data Dictionary | [01_ENTERPRISE_DATA_DICTIONARY.md](../01_ENTERPRISE/01_ENTERPRISE_DATA_DICTIONARY.md) |
| Product Definition Engine | [03_PRODUCT_DEFINITION_ENGINE.md](../01_ENTERPRISE/03_PRODUCT_DEFINITION_ENGINE.md) |
| Enterprise Terminology | [05_ENTERPRISE_TERMINOLOGY.md](../01_ENTERPRISE/05_ENTERPRISE_TERMINOLOGY.md) |
| Domain Dependency Map | [04_DOMAIN_DEPENDENCY_MAP.md](../01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md) |
| Enterprise Principles | [07_ENTERPRISE_PRINCIPLES.md](../00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md) |

---

# 1. Purpose

Establish the official **Enterprise Blueprint** for Item Master within VTC.

This blueprint will evolve through multiple versions. **v0.1 is skeleton only.**

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | Approved governance: DEC-20260729-001, DEC-20260729-002 — Item Master domain rules: **TBD** |
| Enterprise Data Dictionary | **TBD** (item-related entities) |
| Product Definition Engine | Upstream dependency — **TBD** detail |

---

# 2. Business Objectives

| ID | Objective | Status |
|----|-----------|--------|
| BO-IM-001 | Single enterprise meaning for Item / Product / Variant | TBD |
| BO-IM-002 | Governed creation via templates and validation | TBD |
| BO-IM-003 | Stable identity for Purchase, Receiving, Inventory, Sales, Warehouse | TBD |
| BO-IM-004 | Traceable change and audit of item master updates | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | Pending / TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 3. Scope

## In Scope (conceptual)

- Item identity and hierarchy meaning  
- Variant, barcode, UOM, GST, template, attribute, specification models (business meaning)  
- Lifecycle, validation, naming, search, audit principles  
- References to inventory ownership (not ownership engine itself)  

## Out of Scope

- Application source code  
- Database / SQL / Supabase design  
- UI / UX design  
- API design  
- Implementation in VTC ONE  

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | Approved boundary: documentation before coding (DEC-20260729-002) |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 4. Definitions

Baseline terms are taken from Enterprise Terminology. Domain refinements are **TBD**.

| Term | Working reference | Blueprint refinement |
|------|-------------------|----------------------|
| Item | [Enterprise Terminology](../01_ENTERPRISE/05_ENTERPRISE_TERMINOLOGY.md) | TBD |
| Product | Enterprise Terminology | TBD |
| Variant | Enterprise Terminology | TBD |
| Product Family | Enterprise Terminology | TBD |
| Product Group | Enterprise Terminology | TBD |
| Category / Sub Category | Enterprise Terminology | TBD |
| Brand | Enterprise Terminology | TBD |
| Template | Enterprise Terminology | TBD |
| UOM | TBD | TBD |
| Barcode | TBD | TBD |
| HSN / GST | TBD | TBD |
| Specification | TBD | TBD |
| Attribute | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD for term refinements |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 5. Business Principles

| ID | Principle | Status |
|----|-----------|--------|
| BP-IM-001 | TBD | TBD |
| BP-IM-002 | TBD | TBD |
| BP-IM-003 | TBD | TBD |

*Do not invent principles here. Replace TBD via PMO workshop → Decision Register.*

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | Pending / TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 6. Enterprise Principles

Item Master **must** respect repository Enterprise Principles (not redefined here):

| ID | Principle | Application to Item Master |
|----|-----------|----------------------------|
| ER-EP-001 | Business Before Technology | TBD |
| ER-EP-002 | Architecture Before Implementation | This blueprint before any Item Master implementation |
| ER-EP-003 | Nothing Hardcoded | TBD |
| ER-EP-004 | Masters Before Transactions | Item Master before Purchase/Receiving/Inventory/Sales ops |
| ER-EP-005 | One Source Of Truth | TBD |
| ER-EP-006 | Configuration Over Customization | TBD |
| ER-EP-007 | Backward Compatibility | TBD |
| ER-EP-008 | Audit First | TBD |
| ER-EP-009 | No Duplicate Business Logic | TBD |
| ER-EP-010 | Documentation Before Coding | Binding |

Source: [07_ENTERPRISE_PRINCIPLES.md](../00_GOVERNANCE/07_ENTERPRISE_PRINCIPLES.md)

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | Approved: DEC-20260729-002 (framework); Item-specific: TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 7. Master Dependencies

Per [Domain Dependency Map](../01_ENTERPRISE/04_DOMAIN_DEPENDENCY_MAP.md):

```text
Enterprise
   ↓
Masters
   ↓
Product Definition Engine
   ↓
Item Master
   ↓
Purchase / Receiving / Inventory / Warehouse / Sales / VTC GO
```

| Upstream | Dependency meaning | Status |
|----------|--------------------|--------|
| Enterprise | Shared dictionary & principles | Approved framework; content TBD |
| Masters | Brand, Category, Unit, Supplier, etc. | TBD |
| Product Definition Engine | Product meaning before item/variant | TBD |

| Downstream | Consumes Item Master for | Status |
|------------|--------------------------|--------|
| Purchase | Buyable identity | TBD |
| Receiving | Receivable identity | TBD |
| Inventory | Stockable identity | TBD |
| Warehouse | Operable identity | TBD |
| Sales | Sellable identity | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | Pending / TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 8. Relationship Diagram

Conceptual only (not a database ERD):

```text
                    [Legal Entity]
                          |
                    [Product Definition]
                          |
        +-----------------+-----------------+
        |                 |                 |
   [Product Family]  [Brand]          [Category]
        |                                   |
   [Product Group]                    [Sub Category]
        |
     [Product]
        |
     [Item] ----< Template / Attributes / Specifications
        |
     [Variant] ----< Barcodes / UOM / GST attrs
        |
        +-----> Inventory Ownership (reference only)
        +-----> Purchase / Receiving / Sales / Warehouse (downstream)
```

| Element | Status |
|---------|--------|
| Cardinalities | TBD |
| Mandatory vs optional links | TBD |
| Inheritance rules | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 9. Item Identity

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| What uniquely identifies an Item | TBD | TBD |
| Relationship to Product | TBD | TBD |
| Relationship to Variant | TBD | TBD |
| Immutable vs mutable identity fields | TBD | TBD |
| Multi-firm / multi-legal-entity identity | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 10. Product Hierarchy

See also: [02_PRODUCT_HIERARCHY.md](02_PRODUCT_HIERARCHY.md) (domain companion — also Draft/TBD).

| Level | Meaning | Status |
|-------|---------|--------|
| Product Family | TBD | TBD |
| Product Group | TBD | TBD |
| Category / Sub Category | TBD | TBD |
| Product | TBD | TBD |
| Item | TBD | TBD |
| Variant | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 11. Variant Model

See also: [03_VARIANT_ENGINE.md](03_VARIANT_ENGINE.md).

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Variation axes allowed | TBD | TBD |
| When a change creates a new Variant vs new Item | TBD | TBD |
| Stocking level (Item vs Variant) | TBD | TBD |
| Inheritance from Product/Item | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 12. Barcode Model

See also: [07_BARCODE_ENGINE.md](07_BARCODE_ENGINE.md).

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Barcode types | TBD | TBD |
| Uniqueness scope | TBD | TBD |
| Multiple barcodes per Variant | TBD | TBD |
| Primary vs secondary barcode | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 13. UOM Model

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Base UOM | TBD | TBD |
| Alternate UOMs | TBD | TBD |
| Conversion rules | TBD | TBD |
| Pack / case / loose meaning | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 14. GST Model

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| HSN meaning and ownership | TBD | TBD |
| GST % ownership | TBD | TBD |
| Taxability changes over time | TBD | TBD |
| Relationship to commercial price | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 15. Template Model

See also: [06_TEMPLATE_ENGINE.md](06_TEMPLATE_ENGINE.md).

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Template types | TBD | TBD |
| Mandatory fields per template | TBD | TBD |
| Override rules | TBD | TBD |
| Template versioning | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 16. Attribute Model

See also: [04_ATTRIBUTE_ENGINE.md](04_ATTRIBUTE_ENGINE.md).

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Attribute classes | TBD | TBD |
| Applicability (Product/Item/Variant) | TBD | TBD |
| Required vs optional | TBD | TBD |
| Value domains | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 17. Specification Model

See also: [05_SPECIFICATION_ENGINE.md](05_SPECIFICATION_ENGINE.md).

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Specification classes | TBD | TBD |
| Compliance / quality specs | TBD | TBD |
| Relationship to Attributes | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 18. Inventory Ownership Reference

Item Master does **not** own quantity truth. It references Inventory Ownership.

See: [01_INVENTORY_OWNERSHIP_ENGINE.md](../03_INVENTORY/01_INVENTORY_OWNERSHIP_ENGINE.md)

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| What Item Master provides to Inventory | TBD | TBD |
| What Item Master must never redefine | Quantity SoT / stock states | TBD |
| Stockable flag / eligibility | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 19. Search Model

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Searchable business keys | TBD | TBD |
| Barcode search behaviour | TBD | TBD |
| Name / SKU search behaviour | TBD | TBD |
| Ambiguity resolution | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 20. Naming Rules

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Product / Item display name | TBD | TBD |
| Variant name pattern | TBD | TBD |
| SKU pattern | TBD | TBD |
| Forbidden characters / language | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 21. Validation Rules

| ID | Validation | Severity | Status |
|----|------------|----------|--------|
| VR-IM-001 | TBD | TBD | TBD |
| VR-IM-002 | TBD | TBD | TBD |
| VR-IM-003 | TBD | TBD | TBD |

*Repository-level validation (docs only): this blueprint remains Draft until PMO Approves.*

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 22. Lifecycle

See also: [09_ITEM_LIFECYCLE.md](09_ITEM_LIFECYCLE.md).

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| Lifecycle states | TBD | TBD |
| Allowed transitions | TBD | TBD |
| Who may transition | TBD | TBD |
| Impact on Purchase / Sales / Inventory | TBD | TBD |

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 23. Audit Trail

| Topic | Rule / Statement | Status |
|-------|------------------|--------|
| What changes must be audited | TBD | TBD |
| Retention | TBD | TBD |
| Who can see audit history | TBD | TBD |

Aligns with Enterprise Principle **Audit First** (ER-EP-008).

| Cross-reference | Status |
|-----------------|--------|
| Decision Register | TBD |
| Enterprise Data Dictionary | TBD |
| Product Definition Engine | TBD |

---

# 24. Version History

| Blueprint Version | Date | Author | Change |
|-------------------|------|--------|--------|
| v0.1 | 2026-07-29 | PMO / Cursor | Phase 1 skeleton — chapters created; business rules TBD |

| Repository Version | Note |
|--------------------|------|
| 0.2.0 | Remains current EAR release; this blueprint does **not** bump repository version |

---

# 25. Decision References

### Approved (governance — not Item Master domain rules)

| Decision ID | Title | Relevance |
|-------------|-------|-----------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Architecture SoT exists |
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Principles, implementation policy, terminology baseline |

### Pending

| Topic | Notes |
|-------|-------|
| Item identity uniqueness | From Domain Dependency / Session Summaries |
| Batch vs Lot distinction | Terminology open question |
| Domain ownership RACI | Named owners |

### TBD (no Decision yet — workshops required)

| Topic |
|-------|
| Variant axes |
| Barcode uniqueness scope |
| UOM conversion rules |
| GST / HSN ownership |
| Template mandatory fields |
| Lifecycle states |
| Search ambiguity rules |
| Naming / SKU patterns |
| Inventory eligibility flags |

**No new Decision IDs were created in this Phase 1 task.**

---

# 26. Open Questions

1. What uniquely identifies an Item vs a Variant in VTC?  
2. At which hierarchy level is stock held?  
3. Are multiple barcodes allowed, and with what uniqueness scope?  
4. What is the official UOM conversion model?  
5. Who owns HSN / GST attributes — Item Master or Tax master?  
6. Which templates are mandatory for which product classes?  
7. What lifecycle states block Purchase / Sales / Warehouse?  
8. How does Product Definition Engine output become an Item?  
9. What is the minimum Approved Decision set before Item Master implementation may begin?  

### Edge Cases (placeholders)

| Case | Handling |
|------|----------|
| TBD | TBD |

### Future Scope (placeholders)

| Topic | Status |
|-------|--------|
| Image / document engine integration | TBD — see [08_IMAGE_DOCUMENT_ENGINE.md](08_IMAGE_DOCUMENT_ENGINE.md) |
| Full Decision-backed ruleset | Future blueprint versions (v0.2+) |

---

# Purpose

*(Repository template alias — see [§1 Purpose](#1-purpose).)*

# Business Objective

*(Repository template alias — see [§2 Business Objectives](#2-business-objectives).)*

# Scope

*(Repository template alias — see [§3 Scope](#3-scope).)*

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-IM-SKELETON-001 | No invented rules in v0.1 | All domain rules remain TBD until Decision Register Approvals |
| BR-IM-SKELETON-002 | No implementation from Draft | Cursor must not implement Item Master architecture from this skeleton |

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-IM-SKELETON-001 | Documentation before coding | Binding via DEC-20260729-002 / ER-EP-010 |
| ER-IM-SKELETON-002 | Upstream first | Item Master depends on Enterprise → Masters → Product Definition Engine |

# Definitions

*(See [§4 Definitions](#4-definitions).)*

# Relationships

*(See [§7 Master Dependencies](#7-master-dependencies) and [§8 Relationship Diagram](#8-relationship-diagram).)*

# Validation Rules

*(See [§21 Validation Rules](#21-validation-rules).)*

# Edge Cases

*(See [§26 Open Questions](#26-open-questions).)*

# Future Scope

*(See [§26 Open Questions](#26-open-questions) — Future Scope placeholders.)*

# Open Questions

*(See [§26 Open Questions](#26-open-questions).)*

# Approved Decisions

*(See [§25 Decision References](#25-decision-references) — Approved list only; no new IDs.)*

# Revision History

*(See [§24 Version History](#24-version-history).)*
