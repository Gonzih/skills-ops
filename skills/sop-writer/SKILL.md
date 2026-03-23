---
name: sop-writer
description: Write a complete Standard Operating Procedure with purpose, scope, step-by-step process, roles, exceptions, and version history.
triggers: ["write an SOP", "create a standard operating procedure", "document this process as an SOP"]
---

# SOP Writer

## What this skill does
Produces a fully structured Standard Operating Procedure document from a brief description of the process. It covers purpose, scope, roles and responsibilities, a numbered step-by-step procedure, exception handling, and a version history table. Output is ready to paste into a doc or wiki.

## How to invoke
/sop-writer [process name or description]

## Workflow steps

### Step 1 — Clarify scope
Ask (or infer from context): What process are we documenting? Who performs it? What triggers it and what does "done" look like? Identify any known exceptions or edge cases.

### Step 2 — Draft the SOP structure
Write the document using this template:
- **Title & SOP ID** — descriptive name and a reference code (e.g. OPS-001)
- **Purpose** — one paragraph on why this procedure exists and what problem it solves
- **Scope** — who this applies to, what systems or departments are in or out of scope
- **Definitions** — any acronyms or domain terms that need clarification
- **Roles & Responsibilities** — table of role → key responsibilities for this procedure
- **Procedure** — numbered steps, each with: action, responsible role, expected output or decision point
- **Exceptions & Escalations** — what to do when the standard path can't be followed
- **Related Documents** — links or references to policies, forms, or other SOPs
- **Version History** — table with version, date, author, and summary of changes

### Step 3 — Review and finalize
Check that every step has a clear owner, that the procedure can be followed without prior knowledge, and that exceptions are actionable. Add a review cadence note (e.g. "Review annually or after any process change").

## Example outputs
A 400–800 word SOP document with clearly numbered steps, a roles table, and a version history footer — formatted in Markdown and ready to drop into Confluence, Notion, or Google Docs.

## Live Data Sources
- **ISO standards summaries** — iso.org public standards catalog for referencing applicable ISO process standards
- **OSHA safety guidelines** — osha.gov regulations and guidelines API for safety-related SOPs
- **Six Sigma process templates** — industry-standard DMAIC and DMADV templates for process documentation
- **Lean manufacturing frameworks** — Lean/Toyota Production System principles for waste reduction and process efficiency
