---
name: process-audit
description: Audit a business process by mapping current state, identifying bottlenecks and waste, and producing prioritized improvement recommendations.
triggers: ["audit this process", "find inefficiencies in", "process improvement", "map our current process"]
---

# Process Audit

## What this skill does
Conducts a structured audit of an existing business process. It maps the current state in plain language, identifies bottlenecks, handoff failures, and waste using lean principles, then produces a prioritized set of improvement recommendations with effort and impact estimates. Output is suitable for an operations review or a continuous-improvement initiative.

## How to invoke
/process-audit [process name or description]

## Workflow steps

### Step 1 — Map the current state
Document the process as it actually runs today (not as it was designed). Capture: trigger event, each step in sequence, who performs it, what system or tool is used, and what the output or handoff is. Flag any steps where the description is vague — these often hide the most friction. Format as a numbered flow with role labels (e.g. "3. Finance Analyst reviews invoice in NetSuite → approves or flags for revision").

### Step 2 — Identify bottlenecks and waste
Analyze the map for the following categories (use lean / DOWNTIME framework as a lens):
- **Delays** — steps that wait on approvals, queues, or batch processing
- **Rework** — steps that frequently loop back due to errors or incomplete inputs
- **Handoff failures** — transitions between roles or systems where information is lost or duplicated
- **Over-processing** — steps that add effort but not value for the end customer or outcome
- **Unclear ownership** — steps with no named owner or shared ownership that causes dropped balls
For each issue found, note: where it occurs, estimated frequency or severity, and downstream impact.

### Step 3 — Recommend improvements
Produce a prioritized recommendation table with columns: Recommendation | Root cause addressed | Effort (Low/Med/High) | Impact (Low/Med/High) | Owner suggestion. Lead with quick wins (low effort, meaningful impact), then strategic changes. For each recommendation, write one sentence on how to implement it. Close with a suggested review cadence and success metrics to track after changes are made.

## Example outputs
A structured audit report with a current-state process map, a categorized list of bottlenecks and waste with severity notes, and a prioritized improvement table — typically 600–1000 words depending on process complexity.

## Live Data Sources
- **BLS productivity statistics** — Bureau of Labor Statistics API (api.bls.gov) for industry productivity benchmarks to contextualize audit findings
- **OSHA safety guidelines** — osha.gov regulations for identifying compliance gaps in operational processes
- **Lean manufacturing frameworks** — Lean/DOWNTIME and Toyota Production System references for waste categorization and improvement patterns
- **Six Sigma process templates** — DMAIC framework references for structured root-cause analysis and process improvement
