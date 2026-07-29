<!--
  MASTER DOCUMENT TEMPLATE — USAGE INSTRUCTIONS (delete this comment block when creating a real document)

  1. Copy this file into the target domain folder (e.g. 03_Architecture, 05_API, 06_Design)
     and rename it following the file-naming rules in the Enterprise Documentation Standard
     (00_Project/01_Standards/ENTERPRISE_DOCUMENTATION_STANDARD.md), Section 4.
  2. Replace every <PLACEHOLDER> with real content. Do not leave placeholders in a document
     that moves to Status: Review or Approved.
  3. Keep every section below — these are the MANDATORY sections required for every document
     type in this repository (Business, Product, Architecture, Database, API, Design,
     Development). A section may state "Not applicable to this document" but must not be deleted.
  4. This template carries BOTH a YAML front-matter block and a visible Markdown metadata
     table containing the same values. The front matter is for machine/tooling parsing;
     the visible table exists because the Enterprise Documentation Standard (Section 8,
     NotebookLM Compatibility Rules) requires metadata to render as plain visible Markdown,
     since front matter alone may be stripped or ignored by document-ingestion tools.
     Keep both in sync manually until both are populated identically.
  5. Do not add project-specific, business-specific, or technical content to this file itself —
     this file is the reusable template, not an instance of a document.
-->

---
document_id: "<DOMAIN-PREFIX-NNN>"
title: "<Document Title>"
document_type: "<Business | Product | Architecture | Database | API | Design | Development | Standard | ADR | Runbook | Other>"
domain: "<Owning numbered folder, e.g. 03_Architecture>"
version: "0.1.0"
status: "Draft"
owner: "<Accountable role or team>"
approved_by: "<Pending until Approved>"
reviewers: []
created: "<YYYY-MM-DD>"
last_updated: "<YYYY-MM-DD>"
review_cycle: "<e.g. Quarterly | On major change | Not applicable>"
classification: "<Internal | Confidential | Restricted>"
related_documents: []
dependencies: []
supersedes: "<Document ID or 'None'>"
superseded_by: "<Document ID or 'None'>"
---

# <Document Title>

> **Document Type:** <Business | Product | Architecture | Database | API | Design | Development | Standard | ADR | Runbook | Other>
> **Domain:** <Owning numbered folder, e.g. 03_Architecture>
> **Version:** <0.1.0>
> **Status:** <Draft | Review | Approved | Deprecated>
> **Owner:** <Accountable role or team>
> **Approved By:** <Name/role, or "Pending">
> **Last Updated:** <YYYY-MM-DD>
> **Review Cycle:** <e.g. Quarterly | On major change | Not applicable>
> **Classification:** <Internal | Confidential | Restricted>

---

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [Owner & Reviewers](#2-owner--reviewers)
3. [Related Documents](#3-related-documents)
4. [Dependencies](#4-dependencies)
5. [Assumptions](#5-assumptions)
6. [Risks](#6-risks)
7. [Content](#7-content)
8. [Change History](#8-change-history)
9. [Approval](#9-approval)

---

## 1. Purpose & Scope

<One to three sentences stating what this document defines and what it deliberately excludes.
This section must be understandable on its own, without requiring any other document to be
open at the same time, per the Enterprise Documentation Standard's NotebookLM Compatibility Rules.>

**In Scope:**
- <Placeholder scope item>

**Out of Scope:**
- <Placeholder exclusion>

---

## 2. Owner & Reviewers

| Role | Name / Team | Responsibility |
|---|---|---|
| Owner | <Accountable role or team> | Accountable for content accuracy and upkeep |
| Reviewer | <Name / role> | <e.g. Domain sign-off> |
| Reviewer | <Name / role> | <e.g. Standards compliance check> |

---

## 3. Related Documents

<State the relationship in prose as well as listing it, so the reference remains meaningful if
this document is read in isolation, per the Enterprise Documentation Standard's Cross-Reference Rules.>

| Related Document | Relationship | Domain |
|---|---|---|
| <Document title and path> | <e.g. Parent authority / Referenced by / References> | <Owning domain> |

---

## 4. Dependencies

<List what this document — or the decision/artifact it describes — depends on to remain valid.
Include upstream documents, decisions, or external constraints. State "None identified" if empty.>

| Dependency | Type | Description |
|---|---|---|
| <Dependency name> | <Document / Decision / External / Technical> | <Why this document depends on it> |

---

## 5. Assumptions

<State conditions assumed true for this document's content to hold. Assumptions must be
revisited if circumstances change; do not leave stale assumptions unflagged.>

| Assumption | Impact if Invalid |
|---|---|
| <Placeholder assumption> | <What breaks or must be re-reviewed if this assumption is false> |

---

## 6. Risks

<Identify risks associated with the content, decision, or approach described in this document.
This is not a general project risk register — only risks directly relevant to this document's subject.>

| Risk | Likelihood | Impact | Mitigation / Owner |
|---|---|---|---|
| <Placeholder risk> | <Low / Medium / High> | <Low / Medium / High> | <Mitigation approach and responsible owner> |

---

## 7. Content

<This is the body of the document and varies by document type. Insert the sections relevant to
this document's type below, following the structural rules in the Enterprise Documentation
Standard (Section 9): tables over prose where content is tabular, one H1 per document, strict
heading hierarchy, no embedded application code. Do not delete this section header even if
subsections are added beneath it — it anchors the mandatory-section structure of this template.>

### 7.1 <Subsection Placeholder>

<Placeholder content specific to the document's subject matter.>

### 7.2 <Subsection Placeholder>

<Placeholder content specific to the document's subject matter.>

---

## 8. Change History

<Every version change is recorded here, per the Enterprise Documentation Standard's Versioning
Strategy. Editorial-only patches may be grouped; MAJOR/MINOR changes must each have their own row.>

| Version | Date | Author | Change Summary |
|---|---|---|---|
| 0.1.0 | <YYYY-MM-DD> | <Name / role> | Initial draft created from Master Document Template |

---

## 9. Approval

<This document may only be cited as authoritative once Status is Approved and this section is
completed, per the Enterprise Documentation Standard's Review & Approval Workflow.>

| Approval Step | Name / Role | Date | Decision |
|---|---|---|---|
| Domain Review | <Name / role> | <YYYY-MM-DD> | <Approved / Changes Requested> |
| Final Approval | <Name / role> | <YYYY-MM-DD> | <Approved / Rejected> |

---

*End of document. Generated from `00_Project/02_Templates/MASTER_DOCUMENT_TEMPLATE.md` — the mandatory base template for all EcomHub documentation, per the Enterprise Documentation Standard.*
