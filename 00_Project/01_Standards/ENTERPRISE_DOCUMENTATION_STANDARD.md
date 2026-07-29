# EcomHub Enterprise Documentation Standard

> **Document Type:** Governance Standard
> **Applies To:** Every document in this repository, all 17 numbered domains (`00_Project` through `16_AI_Context`) and any domain added thereafter
> **Authority:** Subordinate to `00_Project/00_Master/MASTER_PROJECT_BIBLE.md`; binding on all human and AI contributors

---

## Metadata

| Field | Value |
|---|---|
| Document ID | ECOMHUB-STD-001 |
| Title | Enterprise Documentation Standard |
| Version | 1.0.0 |
| Status | Draft |
| Owner | Documentation Architect |
| Approved By | *(pending — see Section 10)* |
| Created | 2026-07-29 |
| Last Updated | 2026-07-29 |
| Review Cycle | Quarterly, or upon any change to this standard |
| Classification | Internal — Governance |

**Purpose.** This standard defines *how* every document in the EcomHub repository must be written, named, versioned, linked, reviewed, and maintained. It does not describe *what* EcomHub is or does — that belongs to the Master Project Bible and the domain folders (`01_Business` through `16_AI_Context`). This document is implementation-independent: it contains no technology choices, no code, and no product detail, and remains valid regardless of what stack, cloud provider, or feature set EcomHub eventually adopts.

---

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [Document Lifecycle](#2-document-lifecycle)
3. [Document Metadata Standard](#3-document-metadata-standard)
4. [Naming Conventions](#4-naming-conventions)
5. [Versioning Strategy](#5-versioning-strategy)
6. [Cross-Reference Rules](#6-cross-reference-rules)
7. [AI Documentation Rules](#7-ai-documentation-rules)
8. [NotebookLM Compatibility Rules](#8-notebooklm-compatibility-rules)
9. [Structural & Style Rules](#9-structural--style-rules)
10. [Review & Approval Workflow](#10-review--approval-workflow)
11. [Compliance & Exceptions](#11-compliance--exceptions)

---

## 1. Purpose & Scope

This standard exists because EcomHub is built **documentation-first**: every business decision, product requirement, architectural choice, and data model must be written down, reviewed, and approved *before* any implementation work begins. That discipline only holds if every document is:

- **Discoverable** — a reader or an AI agent can find the right document without prior knowledge of the repository.
- **Trustworthy** — a reader can tell, at a glance, whether a document is a draft idea or an approved instruction.
- **Traceable** — every document declares its owner, version, and history.
- **Machine-consumable** — documents can be safely ingested by AI coding agents and by NotebookLM (or equivalent RAG/LLM tooling) without ambiguity.

This standard applies to **every Markdown document** created under any numbered domain in this repository. It does not apply to source code, configuration files, or binary assets (those are governed separately, where applicable, by domain-specific standards such as `07_Development/03_Code_Standards`).

---

## 2. Document Lifecycle

Every document in this repository moves through exactly four lifecycle states. The current state must always be visible in the document's metadata block (Section 3).

| State | Meaning | Who may edit | Who may cite it as authoritative |
|---|---|---|---|
| **Draft** | Actively being written or reworked. Content may be incomplete, contradictory, or incorrect. | Author(s) only | No one — must not be treated as a decision |
| **Review** | Content-complete and submitted for the approval workflow (Section 10). Open for reviewer comment. | Author(s), with reviewer suggestions | No one — pending decision |
| **Approved** | Reviewed and formally accepted. This is the only state in which a document may be treated as authoritative and cited by other documents, code, or AI agents as a source of truth. | Only via a new version (Section 5); no silent edits | Everyone |
| **Deprecated** | Superseded, retired, or no longer applicable, but preserved for historical/audit traceability. | No edits except the deprecation notice itself | No one — must not be used for new decisions; retained for history only |

**Lifecycle rules:**

- A document **enters at Draft** and may only reach **Approved** through Review.
- A document may **skip forward but never backward silently** — if an Approved document needs substantive rework, it must be versioned (Section 5) and the new version re-enters Review; the old version is marked Deprecated only once its replacement is Approved.
- **No document may be deleted.** Retired documents are marked Deprecated and remain in place, preserving the decision trail required by an enterprise audit process.
- Every Deprecated document must state, in its metadata, which document (if any) supersedes it.

---

## 3. Document Metadata Standard

Every document **must** open with a metadata block, immediately after the H1 title, before any narrative content. This is non-negotiable — it is the single mechanism that makes documents self-describing to humans, AI agents, and NotebookLM alike (see Sections 7–8).

**Required fields:**

```
> **Document Type:** <e.g. PRD, ADR, Policy, Standard, Runbook, Schema Reference>
> **Domain:** <owning numbered folder, e.g. 03_Architecture>
> **Version:** <semantic version, see Section 5>
> **Status:** <Draft | Review | Approved | Deprecated>
> **Owner:** <role or team accountable for content accuracy, not necessarily the author>
> **Last Updated:** <ISO 8601 date, YYYY-MM-DD>
```

**Optional but recommended fields**, used where relevant:

| Field | When to include |
|---|---|
| `Approved By` | Once a document reaches Approved status |
| `Supersedes` / `Superseded By` | When a document replaces or is replaced by another |
| `Related Documents` | When a document depends on or is depended on by specific other documents (see Section 6) |
| `Review Cycle` | For governance/standard/policy documents that require periodic re-review |
| `Classification` | For documents with sensitivity implications (e.g. Internal, Confidential, Restricted) |

**Rule:** metadata fields must use the exact labels above so that automated tooling (linting, AI parsing, NotebookLM source framing) can extract them reliably. Free-form metadata phrasing is not permitted.

---

## 4. Naming Conventions

**Folders.** All documentation-domain folders (currently `01_Business` through `10_Operations`, and `16_AI_Context`) follow:

```
NN_Pascal_Case_With_Underscores
```

Where `NN` is a **two-digit, zero-padded** sequence number establishing reading/priority order within the parent folder. This convention is **mandatory for every documentation domain**, including any new top-level or subordinate folder added in the future.

> **Known deviation on record:** `11_Applications/*` and `12_Shared/*` currently use flat lowercase folder names with no numeric prefix, because they hold application source/config rather than documentation. This deviation is intentional and scoped only to non-documentation, code-bearing folders — it must not be extended to any documentation domain. Any new code-bearing folder must state this exemption explicitly in its own README rather than assume it.

**Files.**

| Content type | Convention | Example |
|---|---|---|
| Governance/standard/master documents | `SCREAMING_SNAKE_CASE.md` | `ENTERPRISE_DOCUMENTATION_STANDARD.md`, `MASTER_PROJECT_BIBLE.md` |
| Regular topical documents | `Title_Case_With_Underscores.md` | `Seller_Onboarding_Workflow.md` |
| Per-folder index files | `README.md` (always exactly this name) | — |
| Architecture/business decision records | `ADR-NNNN-short-kebab-title.md` | `ADR-0007-payment-provider-selection.md` |

**Rules:**
- File names must never encode a version number, date, or status (e.g. `_v2`, `_final`, `_2026`). That information belongs exclusively in the metadata block (Section 3) — encoding it in the filename creates two competing sources of truth and breaks stable cross-references (Section 6).
- File and folder names must be self-explanatory without needing to open the file — avoid abbreviations that are not defined in the repository glossary.
- No spaces in file or folder names, ever.

---

## 5. Versioning Strategy

Every document carries an independent **semantic version**: `MAJOR.MINOR.PATCH`.

| Segment | Increment when |
|---|---|
| **MAJOR** | A change that reverses, contradicts, or fundamentally restructures a prior Approved decision |
| **MINOR** | A material addition of new content that does not contradict existing Approved content (e.g., a new section) |
| **PATCH** | Editorial fixes: typos, formatting, clarification with no change in meaning |

**Rules:**

- A document's version increments **only** when its Status changes to Review or Approved again after edits — casual Draft edits do not need a version bump each save, but the version must be correct at the moment a document re-enters Review.
- Version history does not need a full changelog embedded in every file; significant version jumps (MAJOR changes in particular) must be recorded as an entry in the relevant decision log (`03_Architecture/09_Architecture_Decisions` for architecture, `16_AI_Context/07_Decision_Log` for AI-collaboration decisions, or the Master Project Bible's Decision History for program-level changes).
- The repository as a whole is not single-versioned — there is no one "repo version." Each document's version is independent, because each document has its own approval and change cadence.
- Git tags/releases are reserved for whole-repository milestones (e.g., "MVP documentation complete") and are a separate concern from individual document versions.

---

## 6. Cross-Reference Rules

Cross-references are how a documentation-first repository stays coherent instead of fragmenting into contradictory silos. They are also the rule set most likely to break AI and NotebookLM consumption if done carelessly (see Sections 7–8), so they are treated strictly.

1. **Reference by path and title, never by path alone.** A bare path (`` `04_Database/02_ERD` ``) is meaningless outside this repository's file tree. Every cross-reference must restate enough context to be understood in isolation: *"the entity relationships defined in the Database domain (`04_Database/02_ERD`)"* — not just the path.
2. **Use relative Markdown links within the repository**, formatted as standard Markdown link syntax, so that GitHub renders them as clickable and any static-site or docs tool can resolve them. Do not rely on plain-text paths as a substitute for a real link.
3. **Never assume link traversal for AI or NotebookLM consumption.** Some consumers (notably NotebookLM, see Section 8) do not follow relative links between independently ingested sources. Any cross-reference that is load-bearing for understanding must therefore be **restated in prose**, not left as "see link" with no surrounding context.
4. **No circular authority.** If Document A cites Document B as its source of truth for a topic, Document B must not simultaneously cite Document A as authoritative for the same topic. Authority flows one direction, ultimately rooted in the Master Project Bible.
5. **Deprecated documents must not be linked to as current guidance.** Any existing link to a document that becomes Deprecated must be updated to point to its successor, or annotated inline as historical-only.
6. **Cross-domain references must name the owning domain**, not just the file, so a reader always knows which part of the organization owns the referenced fact (e.g., "per Business domain policy…" rather than an unattributed link).

---

## 7. AI Documentation Rules

These rules govern how AI agents (coding assistants, documentation assistants, or automated reviewers) must read and write documentation under this standard. They are binding in the same way this standard binds human contributors, and they are subordinate to the AI collaboration rules already declared in the Master Project Bible (Section 14) and `16_AI_Context/05_Development_Rules`.

1. **No document may be treated as authoritative unless its Status is Approved.** An AI agent must check the metadata block before citing or acting on any document's content.
2. **An AI agent must not silently invent metadata.** If a document lacks the required metadata block (Section 3), the agent must add a `Draft`-status block rather than proceed as if the document were unversioned or already approved.
3. **An AI agent must not overwrite an Approved document's content in place.** Substantive changes to an Approved document require creating the next version and routing it through Review (Section 2), never a direct silent edit.
4. **AI-authored content must be attributable.** Documents materially drafted by an AI agent should note this in the metadata (`Owner` remains the accountable human/team; authorship tooling can be noted in the document body if relevant) — accountability does not transfer to the AI.
5. **An AI agent must prefer restating context over relying on links** when generating cross-references (per Section 6, Rule 3), since AI-to-AI and AI-to-NotebookLM handoffs cannot assume link traversal.
6. **An AI agent must not expand documentation scope beyond what was requested** (e.g., must not invent new business rules while asked only to format a standard) — consistent with the no-scope-expansion rule already established at the repository level.
7. **Ambiguity must be surfaced, not silently resolved.** If an AI agent finds conflicting guidance between two documents, it must flag the conflict rather than pick a side unilaterally, deferring to the authority order set out in the Master Project Bible.

---

## 8. NotebookLM Compatibility Rules

NotebookLM (and comparable RAG/LLM ingestion tools) treats each uploaded document as an independent source. It does **not** resolve relative file links, does **not** infer folder hierarchy, and cites only what is textually present in the source it was given. Documents in this repository must be written to remain useful under those constraints:

1. **Every document must be self-contained.** A reader of a single document, with no access to the rest of the repository, must still be able to understand its purpose, scope, and status from the metadata block and opening paragraph alone.
2. **Metadata must appear as plain readable text**, not solely as HTML comments or front matter that a rendering step might strip before ingestion — the metadata block defined in Section 3 must always render as visible Markdown.
3. **Avoid "see link" as the sole explanation.** Per Section 6, any fact essential to understanding a document must be restated in prose; a bare reference to another file is invisible to a NotebookLM source that only has this one document loaded.
4. **Keep one document to one clear subject.** Large, multi-topic documents reduce citation precision in AI-assisted Q&A; prefer splitting distinct subjects into separate, well-named files over combining them for convenience.
5. **Use descriptive section headers, not numbering alone**, so that AI-generated citations back to a specific section remain meaningful when read out of context (e.g., `## 4. Naming Conventions`, not just `## 4.`).
6. **Dates, versions, and statuses must be written in full, unambiguous form** (ISO 8601 dates, explicit version numbers) so that an AI summarizing multiple sources can correctly reason about recency and authority without needing external clarification.

---

## 9. Structural & Style Rules

- **Language:** professional, direct, and unambiguous. Avoid marketing language in governance and technical documents.
- **Headings:** use a single H1 per document (the title); all subsequent structure uses H2/H3/H4 in strict hierarchical order — never skip a level.
- **Tables over prose lists** wherever content is naturally tabular (fields, statuses, rules) — tables are easier for both humans and AI tools to parse reliably.
- **No embedded application code.** Documentation domains describe intent, structure, rules, and decisions — not implementation. Illustrative structural examples (e.g., a metadata block template) are permitted as plain text/Markdown, not as executable code.
- **No orphan documents.** Every new document must be linked from at least one parent index (its folder's `README.md`) at the time it is created.

---

## 10. Review & Approval Workflow

| Step | Action | Responsible |
|---|---|---|
| 1 | Author creates document with Status: Draft and complete metadata block | Author |
| 2 | Author self-checks against this standard (Sections 3–9) | Author |
| 3 | Author changes Status to Review and requests review from the domain owner | Author |
| 4 | Reviewer(s) evaluate content accuracy and standard compliance; comments resolved in place or via tracked discussion | Domain Owner / Reviewer(s) |
| 5 | On acceptance, reviewer changes Status to Approved, sets `Approved By`, and confirms version number | Domain Owner |
| 6 | If the document supersedes a prior Approved document, the prior document's Status is set to Deprecated with a `Superseded By` reference | Domain Owner |
| 7 | Any future substantive change restarts at Step 1 under an incremented version | Author |

**Escalation:** conflicts between reviewer and author that cannot be resolved at the domain level are escalated to the Chief Product Architect / Documentation Architect for a binding decision, recorded in the applicable decision log.

**Approval authority by document type:**

| Document Type | Approval Authority |
|---|---|
| Governance/Standard (e.g. this document) | Documentation Architect + Chief Product Architect |
| Business/Product documents | Domain Owner (Business/Product lead) |
| Architecture/ADRs | Principal/Solution Architect |
| API/Database specifications | Domain Owner + Architecture sign-off |
| AI context/rules | Documentation Architect + Chief Product Architect |

---

## 11. Compliance & Exceptions

- This standard is binding on all documentation created after its Approval date. Pre-existing documents (e.g., `MASTER_PROJECT_BIBLE.md`) should be brought into conformance (metadata block, versioning) at their next revision rather than requiring an immediate mass edit.
- Any exception to this standard (e.g., a domain that cannot practically use the standard metadata block) must be documented explicitly in that domain's own README, with rationale — silent non-compliance is not permitted.
- This standard itself follows its own lifecycle: it is currently **Draft** and must pass through Review and Approval (Section 10) before it can be cited as binding.

---

*End of Enterprise Documentation Standard. This document is implementation-independent and contains no application code, technology selection, or product-specific content.*
