---
name: vendor-evaluation
description: Create a vendor evaluation scorecard with criteria weighting, scoring rubric, comparison table, and a final recommendation.
triggers: ["evaluate vendors", "compare vendors", "create a vendor scorecard", "vendor selection"]
---

# Vendor Evaluation

## What this skill does
Builds a structured vendor evaluation framework tailored to the purchase category. It defines weighted criteria, a consistent scoring rubric, a side-by-side comparison table for up to five vendors, and a written recommendation with rationale. Suitable for software, services, suppliers, or any third-party relationship.

## How to invoke
/vendor-evaluation [what you are buying] [vendor names, comma-separated]

## Workflow steps

### Step 1 — Define evaluation criteria
Identify the dimensions that matter most for this category (e.g. price, implementation effort, support quality, security posture, scalability, contract flexibility). Assign a weight to each criterion so weights sum to 100%. Prompt the user if key context is missing (budget ceiling, must-have requirements, deal-breakers).

### Step 2 — Build the scoring rubric
Define a 1–5 scale with anchors for each criterion so scores are applied consistently:
- **1** — Does not meet requirements
- **2** — Partially meets, significant gaps
- **3** — Meets baseline requirements
- **4** — Exceeds requirements in meaningful ways
- **5** — Best-in-class, sets the standard

Include guidance on how to gather evidence for each criterion (demos, RFP responses, reference calls, security questionnaires, pricing sheets).

### Step 3 — Populate the comparison table and recommend
Create a matrix: rows = criteria, columns = vendors. For each cell, show raw score (1–5) and weighted score (raw × weight %). Sum weighted scores to produce a total. Below the table, write a recommendation section covering: top-scoring vendor, key differentiators, notable risks, and suggested next steps (e.g. negotiate contract, request pilot, escalate to legal).

## Example outputs
A Markdown document with a criteria-weight table, a 1–5 rubric with anchors, a scored comparison matrix with weighted totals, and a 2–3 paragraph recommendation — ready to share with stakeholders for a go/no-go decision.

## Live Data Sources
- **Dun & Bradstreet business credit signals** — D&B API for vendor credit scores, payment history, and financial stability ratings
- **BBB ratings** — Better Business Bureau ratings API for vendor reputation and complaint history
- **G2/Capterra software reviews** — G2 and Capterra APIs for crowd-sourced software vendor reviews and ratings
- **SEC EDGAR vendor financials** — SEC EDGAR public filings API for reviewing financial health of publicly traded vendors
