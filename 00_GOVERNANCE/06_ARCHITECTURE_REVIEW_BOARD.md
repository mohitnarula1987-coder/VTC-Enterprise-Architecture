# Architecture Review Board

**Repository:** VTC-Enterprise-Architecture  
**Version:** 0.2.0  
**Status:** Active  
**Last Updated:** 2026-07-29

---

# Purpose

Define architecture governance, roles, and approval authority for the VTC Enterprise Architecture Repository and for authorizing downstream implementation.

---

# Business Objective

Ensure no enterprise rule enters product systems without clear ownership, review, and approval.

---

# Scope

## In Scope

- Architecture governance model  
- Roles: Business Owner, PMO, Cursor, Future Architects  
- Approval processes for documents, decisions, and implementation  

## Out of Scope

- Day-to-day product coding practices  
- Database / UI / API design  

---

# Business Rules

| ID | Rule | Description |
|----|------|-------------|
| BR-ARB-001 | Docs before code | Architecture documentation must exist before implementation of new enterprise rules |
| BR-ARB-002 | PMO final | PMO / Business Owner holds final approval authority |
| BR-ARB-003 | No silent merge | Architecture changes require Decision Register updates |

---

# Enterprise Rules

| ID | Rule | Description |
|----|------|-------------|
| ER-ARB-001 | SoT | This repository is the only official enterprise architecture source of truth |
| ER-ARB-002 | Independent review | Review roles may challenge proposals; they do not implement product code by default |

---

## Architecture Governance

```text
Proposal / Workshop
        ↓
Draft domain documentation
        ↓
Decision Register (Proposed / Under Review)
        ↓
Architecture Review (PMO + Business Owner; optional Architects)
        ↓
Approved Decision
        ↓
Blueprint / domain docs updated
        ↓
Implementation authorization (product repos)
        ↓
QA → Release
```

---

## Roles

### Business Owner

- Owns business meaning and commercial outcomes  
- Approves or rejects enterprise decisions with material business impact  
- Confirms go/no-go for Controlled Business Trial and production readiness gates  

### PMO

- Owns programme governance and Decision Register discipline  
- Coordinates workshops and session summaries  
- Final checkpoint for architecture → implementation authorization  
- Ensures Stabilization / Collect-first rules are respected when applicable  

### Cursor

- Documentation and (when authorized) implementation agent  
- **Must never implement architecture that is not Approved**  
- May draft documents and Proposed Decisions  
- May implement product code only after Approval and only in authorized product repositories  

### Future Architects

- Independent architecture review (when appointed)  
- Challenge completeness, conflicts, and principle violations  
- Do not silently redefine business meaning without Decision Register  

---

## Approval Process

1. Author drafts documentation and Proposed Decision.  
2. Session Summary records discussion.  
3. Status moves to Under Review.  
4. Business Owner + PMO decide: Approved / Approved with Conditions / Rejected.  
5. Changelog updated on repository release.  
6. Only then may implementation begin in a product repository.

---

## Change Approval Rules

| Change type | Requires |
|-------------|----------|
| Typo / non-normative clarification | PMO acknowledgment; Changelog PATCH optional |
| New or changed business rule | Decision Register entry |
| Superseding an Approved Decision | New Decision ID referencing prior ID; prior ID remains |
| Principle conflict | Decision + update to Enterprise Principles / Vision docs |

---

## Document Approval Rules

| Document status | Meaning |
|-----------------|---------|
| Draft | Work in progress; not binding |
| Under Review | Submitted for PMO / Business Owner |
| Approved | Binding for implementation authorization |
| Deprecated / Archived | Retained for history; not active |

Every normative document must retain the mandatory section template.

---

## Implementation Approval Rules

1. Corresponding architecture documentation must be Approved.  
2. Decision Register must show Approved (or Approved with Conditions with conditions met).  
3. Cursor / implementers must cite Decision IDs in implementation evidence.  
4. No schema, RLS, workflow, or enterprise rule invention outside Approved docs.  
5. QA verifies behaviour against Approved rules — not against informal chat.

---

# Definitions

| Term | Definition |
|------|------------|
| Architecture Review Board | Governance construct for review and approval of enterprise architecture |
| Implementation authorization | Explicit permission to change a product repository per Approved Decisions |

---

# Relationships

| Related Document | Relationship |
|------------------|--------------|
| [08_IMPLEMENTATION_POLICY.md](08_IMPLEMENTATION_POLICY.md) | Implementation gate sequence |
| [09_STATUS_DEFINITIONS.md](09_STATUS_DEFINITIONS.md) | Status vocabulary |
| [03_DECISION_REGISTER.md](03_DECISION_REGISTER.md) | Binding decisions |

---

# Validation Rules

| ID | Validation | Severity |
|----|------------|----------|
| VR-ARB-001 | Implementation without Approved Decision is a governance breach | Critical |

---

# Edge Cases

| Case | Handling |
|------|----------|
| Emergency product hotfix | Allowed as ops; retrospective Decision within 5 business days if enterprise rule changed |

---

# Future Scope

- Named Architect roster  
- Formal review SLAs  

---

# Open Questions

1. Who are the standing Architect reviewers for v0.3.0+?  
2. Is “Approved with Conditions” time-boxed?

---

# Approved Decisions

| Decision ID | Title | Status |
|-------------|-------|--------|
| DEC-20260729-001 | Initialize Enterprise Architecture Repository | Approved |
| DEC-20260729-002 | Adopt v0.2.0 governance framework | Approved |

---

# Revision History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.2.0 | 2026-07-29 | PMO / Cursor | Initial ARB document |
