# Reviewer guide

[Watch the demonstration](https://youtu.be/uC40SgEkYcU) · [Walk through the application](DEMO.md) · [API contract](../apps/records-contracting/docs/API.md)

## The problem and the user

A case can spread across documents, emails, task lists, and spreadsheets. A reviewer needs to connect the supporting material to a decision; a records officer needs to track what must be preserved; an auditor needs to reconstruct what changed and why.

Compliance Shelf brings that work into a case workspace. It connects documents, cited passages, checks, assessments, tasks, records, and funding decisions so the next person can follow the same trail.

## Why I built it

I built Compliance Shelf for the VT × Accenture Build Challenge. My earlier Agentick concept explored connected data and agent-assisted analysis. Conversations with peers and AFS employees helped me focus the final build on a specific user and decision: how a federal reviewer evaluates a case and preserves the evidence behind it.

That focus shaped the architecture: explicit TypeScript rules evaluate the saved facts, reviewers record judgments and rationale, and the application retains the decision history.

## A complete review

The synthetic VA portal delivery case demonstrates the full sequence. SSA examples extend the same workspace to benefit-statement review, intake, and a separate funding budget.

| Step | What to inspect | What it demonstrates |
|---|---|---|
| Open the VA case | Delivery details, review checks, and linked documents | A shared starting point for the review |
| Compare evidence | DOC-04's earlier evaluation and DOC-09 v2.0's final accessibility retest | A check connected to specific document versions and passages |
| Inspect assessments | The earlier “More evidence needed” decision and the later assessment | A current conclusion with its earlier history preserved |
| Review records and follow-up | Active hold, assigned tasks, and entered planning dates | Records protection and visible responsibility for the next action |
| Review funding | $420,000 monitoring proposal with its linked case evidence | A recorded decision changes approved funds to $920,000 and remaining funds to $280,000 |
| Exercise the budget rule | $900,000 redesign request after that approval | The server refuses a request exceeding the remaining budget by $620,000 |
| Switch to SSA | $800,000 budget, $300,000 approved, $500,000 remaining | Independent agency totals |
| Export | Case packet, audit report, activity, and workspace export | Evidence, assessments, and funding history available for another reviewer |

The [walkthrough](DEMO.md) gives the exact actions and local setup.

## How the application works

```mermaid
flowchart TD
  UI["Browser workspace"] --> G["Node.js gateway"]
  G --> W["Workflow API"]
  G --> D["Documents"]
  G --> J["Jobs"]
  G --> P["Policies"]
  G --> A["Audit"]
  G --> T["Guided assistant"]
  W --> R["Pure TypeScript decision rules"]
  W --> S["Workspace JSON and event history"]
  W --> D
  D --> DS["Document versions and passages"]
  K["Worker"] --> J
  K --> D
  A --> W
  A --> D
  T --> W
```

The gateway routes browser requests. The workflow service owns cases, assessments, records, tasks, paperwork, and funding. Documents stores document versions and extracted passages. Jobs and the worker coordinate processing. Policies exposes source information; Audit collects export data; the guided assistant uses the shared tool registry to explain and navigate case information.

For a saved change, the backend validates the request and its revision, applies the relevant rules, and saves the result with its event and retry receipt. A repeated request with the same idempotency key returns its stored result. A stale revision asks the client to reload. Funding arithmetic uses whole cents, and an approval checks the current available balance.

## Where to review the implementation

All application paths below are under [apps/records-contracting](../apps/records-contracting/).

| Question | Source | Tests |
|---|---|---|
| How are checks and records evaluated? | [compliance.ts](../apps/records-contracting/src/lib/core/compliance.ts), [workflow.mjs](../apps/records-contracting/src/workflow.mjs) | [compliance](../apps/records-contracting/tests/compliance.test.mjs), [workflow](../apps/records-contracting/tests/workflow.test.mjs) |
| How are citations and assessments connected? | [evidence-review.ts](../apps/records-contracting/src/lib/core/evidence-review.ts) | [evidence review](../apps/records-contracting/tests/evidence-review.test.mjs) |
| How are policy versions tracked? | [policy.ts](../apps/records-contracting/src/lib/core/policy.ts) | [policy](../apps/records-contracting/tests/policy.test.mjs) |
| How do missing documentation and planning work? | [documentation.ts](../apps/records-contracting/src/lib/core/documentation.ts) | [documentation](../apps/records-contracting/tests/documentation.test.mjs) |
| How are agency forms organized? | [benefits.ts](../apps/records-contracting/src/lib/core/benefits.ts), [paperwork.ts](../apps/records-contracting/src/lib/core/paperwork.ts) | [benefits](../apps/records-contracting/tests/benefits.test.mjs), [paperwork](../apps/records-contracting/tests/paperwork.test.mjs) |
| How are funding decisions calculated? | [funding.ts](../apps/records-contracting/src/lib/core/funding.ts) | [funding](../apps/records-contracting/tests/funding.test.mjs), [complete demo sequence](../services/tests/funding-seed.test.mjs) |
| How are saves and retries handled? | [store.mjs](../apps/records-contracting/src/store.mjs), [persistence.mjs](../apps/records-contracting/src/lib/persistence.mjs) | [store](../apps/records-contracting/tests/store.test.mjs), [persistence](../apps/records-contracting/tests/persistence.test.mjs) |
| What goes into the audit output? | [packet.mjs](../apps/records-contracting/src/packet.mjs), [audit-report.ts](../apps/records-contracting/src/lib/core/audit-report.ts), [audit service](../services/audit.mjs) | [additive API](../apps/records-contracting/tests/additive-api.test.mjs), [audit report](../apps/records-contracting/tests/audit-report.test.mjs) |

## Engineering choices

- **Pure rules:** decision logic runs independently of the browser and storage, making individual behaviors directly testable.
- **Versioned evidence:** assessments reference the evidence reviewed; freshness checks identify later changes.
- **Recorded changes:** rationale and before/after values connect a saved action to its history.
- **Independent services:** documents, processing, policy access, and exports have explicit HTTP boundaries.
- **Repeatable demonstration:** [funding-demo.mjs](../services/funding-demo.mjs) prepares the case and budgets in a fresh workspace.

The planned OpenAI integration places evidence summaries and draft reviewer notes behind the backend for human review. The existing rules continue to calculate balances and enforce holds. AWS source includes [API Gateway, Lambda, Cognito, and S3 templates](../infra/aws/) and [full demo hosting packages](../infra/aws-demo/).

## Verification

[GitHub Actions](https://github.com/nsirivolu27/compliance-shelf/actions/workflows/verify.yml) runs the application and service suites, TypeScript, and the build on Windows and Ubuntu. The [submission verification record](VERIFICATION.json) records 111 application tests and 26 service tests on Node.js 22.23.5.

The funding integration test starts eight services, seeds the documents and budgets, performs the approval and refusal, checks reversal history and agency separation, and verifies the exported decision.
