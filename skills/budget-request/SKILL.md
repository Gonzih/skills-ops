---
name: budget-request
description: Write a budget request memo with business case, cost breakdown, expected ROI, risk of not funding, and a clear ask.
triggers: ["write a budget request", "make a business case for funding", "budget approval memo", "request budget for"]
---

# Budget Request

## What this skill does
Drafts a concise, persuasive budget request memo structured for finance and executive review. It frames the investment in business terms, provides a transparent cost breakdown, quantifies the expected return, articulates the cost of inaction, and closes with a specific funding ask and timeline.

## How to invoke
/budget-request [what you need funding for] [amount, if known]

## Workflow steps

### Step 1 — Gather context
Identify: What is being requested? What problem or opportunity does it address? Who owns it? What is the proposed timeline? Ask the user for any numbers they have — headcount impact, current costs, projected savings or revenue. If amounts are unknown, use placeholder ranges and flag them clearly.

### Step 2 — Draft the memo
Structure the document as follows:
- **To / From / Date / Re** — standard memo header
- **Executive Summary** — 2–3 sentence overview of the ask and the business rationale
- **Problem or Opportunity Statement** — what situation makes this investment necessary or compelling right now
- **Proposed Solution** — what will be purchased, built, or hired, and how it addresses the problem
- **Cost Breakdown** — itemized table: line item, one-time cost, recurring cost (monthly/annual), notes
- **Expected ROI** — quantified benefits where possible (cost savings, revenue uplift, hours saved × loaded rate, risk reduction value); include assumptions and time-to-value estimate
- **Risk of Not Funding** — what happens if this is deferred or denied (operational risk, competitive impact, compliance exposure, escalating cost)
- **Ask** — specific dollar amount, approval required by date, and proposed next steps

### Step 3 — Sharpen and pressure-test
Review for: Is the ask specific? Are ROI assumptions defensible? Is the risk of inaction concrete, not abstract? Tighten numbers, flag any that need validation, and suggest who should sign off.

## Example outputs
A 500–700 word memo in professional business format with a cost table, ROI summary, and a single clear funding ask — suitable for a finance review meeting or async approval workflow.

## Live Data Sources
- **BLS productivity statistics** — Bureau of Labor Statistics API (api.bls.gov) for labor cost benchmarks and productivity data to support ROI calculations
- **Federal Reserve economic indicators (FRED)** — FRED API (fred.stlouisfed.org) for interest rates, inflation, and macroeconomic context
- **Census Business Patterns data** — U.S. Census Bureau API for industry cost benchmarks and market sizing data
