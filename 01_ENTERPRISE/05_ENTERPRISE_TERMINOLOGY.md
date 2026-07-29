# Enterprise Terminology

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active (baseline definitions; refine via Decision)  
**Last Updated:** 2026-07-29

---

# Purpose

Provide official enterprise definitions for core business terms used across all architecture documents.

---

# Business Objective

Ensure Business Owner, PMO, Cursor, developers, and QA share one vocabulary.

---

# Scope

## In Scope

Official definitions for the minimum term set listed below.

## Out of Scope

- Database column mapping  
- UI label localization  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-TERM-001 | Official terms | Terms below are official for architecture documents |
| BR-TERM-002 | Change by Decision | Material definition changes require Decision Register entry |
| BR-TERM-003 | Glossary alignment | Keep [02_GLOSSARY.md](../00_GOVERNANCE/02_GLOSSARY.md) consistent |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-TERM-001 | One definition | Each term has one active official definition |
| ER-TERM-002 | No code-defined meaning | Product code must not invent alternate enterprise meaning |

---

# Definitions

| Term | Official definition |
|------|---------------------|
| **Item** | The enterprise sellable/stockable identity managed in Item Master at the level used for operations and commerce (refined by Item Master Blueprint). |
| **Product** | The conceptual offering defined by the Product Definition Engine; may group or precede operational items/variants. |
| **Variant** | A distinct stockable/sellable expression of a product/item defined by approved variation axes (e.g. pack, size) without changing core product identity. |
| **Product Family** | A high-level grouping of related products for merchandising, planning, or reporting. |
| **Product Group** | A mid-level grouping under a family (or equivalent) for classification and navigation. |
| **Category** | A classification node used to organize products/items for master data and reporting. |
| **Sub Category** | A child classification under a Category. |
| **Brand** | The commercial brand identity associated with a product/item. |
| **Template** | A governed pattern of required attributes/fields used to create products/items consistently. |
| **Owner** | The party accountable for a business object’s meaning and outcomes (context-specific: Business Owner vs data owner). |
| **Inventory Owner** | The role/party accountable for inventory quantity truth and inventory policy for a scope (firm/warehouse/item as defined in Inventory Ownership Engine). |
| **Custodian** | The role/party responsible for physical or operational care of stock without necessarily owning quantity truth. |
| **Legal Entity** | The legal/commercial firm under which transactions and ownership are recognized. |
| **Warehouse** | A physical or logical site where stock is held and warehouse operations occur. |
| **Zone** | A logical subdivision within a warehouse (e.g. ambient, receiving, dispatch). |
| **Rack** | A structural storage address component within a zone/aisle model (used with aisle/shelf/bin as defined in Location Model). |
| **Bin** | The lowest addressable storage location used for putaway, pick, and count operations. |
| **MRP** | Maximum Retail Price (or enterprise-approved price ceiling construct) associated with batch/pack commerce rules — exact commercial rules TBD by Decision. |
| **Batch** | A production/receipt grouping identity used for traceability and commercial attributes (e.g. MRP) as defined by Batch & MRP rules. |
| **Lot** | A traceability grouping that may align with or refine Batch depending on Approved domain rules. |
| **Stock** | Inventory quantity in an approved stock state under the Stock Model. |
| **Reservation** | A governed claim against available stock that reduces availability without necessarily moving physical goods until consumption/release rules apply. |
| **Transaction** | An auditable inventory or commercial event that changes state/quantity/ownership per Approved rules. |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [02_GLOSSARY.md](../00_GOVERNANCE/02_GLOSSARY.md) | Short-form glossary |
| Item Master / Inventory domains | Consume and refine these terms |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-TERM-001 | Domain docs must use official terms when available | High |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Batch vs Lot overlap | Resolve via Inventory Decision; both terms remain until superseded |

---

# Future Scope

- Expanded commercial terms (GST, HSN, price types)  
- Role terminology alignment with Security domain  

---

# Open Questions

1. Is Lot always distinct from Batch in VTC, or an alias in some flows?  
2. Is “Owner” overloaded — should Business Owner be a separate glossary entry only?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial official terminology baseline |
