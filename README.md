# @gonzih/skills-ops

Claude Code skill suite for operations managers, COOs, and business operations teams.

## Skills included

| Skill | Invoke | What it does |
|---|---|---|
| `sop-writer` | `/sop-writer` | Write a Standard Operating Procedure |
| `vendor-evaluation` | `/vendor-evaluation` | Create a vendor evaluation scorecard |
| `budget-request` | `/budget-request` | Write a budget request memo |
| `process-audit` | `/process-audit` | Audit a business process |

## Install

```bash
npx @gonzih/skills-ops
```

Then restart Claude Code. The four skills will be available immediately.

## Usage examples

```
/sop-writer employee onboarding process

/vendor-evaluation project management software Asana, Monday.com, Linear

/budget-request new data warehouse $120,000

/process-audit monthly expense reimbursement workflow
```

## Skills detail

### `/sop-writer`
Produces a fully structured SOP: title, purpose, scope, roles & responsibilities table, numbered procedure steps with owners, exception handling, related documents, and version history. Ready for Confluence, Notion, or Google Docs.

### `/vendor-evaluation`
Builds a weighted criteria scorecard, a 1–5 rubric with anchors, a side-by-side comparison matrix, and a written recommendation with next steps. Works for software, services, suppliers, or any third-party relationship.

### `/budget-request`
Drafts a finance-ready memo: executive summary, problem statement, cost breakdown table, ROI with assumptions, risk of not funding, and a specific ask with approval timeline. Persuasive and defensible.

### `/process-audit`
Maps the current-state process, identifies bottlenecks and waste using lean principles (delays, rework, handoff failures, over-processing, unclear ownership), and delivers a prioritized improvement table with effort/impact ratings.

## License

MIT
