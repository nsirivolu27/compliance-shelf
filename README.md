# Compliance Shelf

### VT × Accenture Build Challenge · Built by Nihal Sirivolu

[![Verify submission](https://github.com/nsirivolu27/compliance-shelf/actions/workflows/verify.yml/badge.svg)](https://github.com/nsirivolu27/compliance-shelf/actions/workflows/verify.yml)

Compliance Shelf brings records, supporting documents, review decisions, and funding requests into one workspace for federal agency reviewers and auditors.

A reviewer can answer three questions: **What supports this decision? What needs attention? How did the case change?** The demonstration follows synthetic Department of Veterans Affairs (VA) and Social Security Administration (SSA) cases.

[Watch demo](https://youtu.be/uC40SgEkYcU) · [Reviewer guide](docs/REVIEWER_GUIDE.md) · [Walkthrough](docs/DEMO.md) · [API reference](apps/records-contracting/docs/API.md)

![Compliance Shelf — VT × Accenture Build Challenge](docs/media/title-card.png)

## The workflow

**Open a case → inspect evidence → record an assessment → follow up → review funding → export the history.**

| Work | What the reviewer can do |
|---|---|
| Compliance review | Connect checks to documents and cited passages; compare earlier and current assessments. |
| Records | Track ownership, schedules, and holds alongside the case. |
| Follow-up | Assign tasks, inspect missing documentation, and track entered deadlines. |
| VA and SSA intake | Organize form references, worksheets, and missing information. |
| Funding | Simulate proposals, approvals, and reversals with budget checks and separate agency balances. |
| Auditing | Inspect saved decisions, their rationale, and before/after values; export supporting case packets. |

## Follow one decision

The VA portal case starts with an accessibility evaluation and keyboard defects. A later retest supports a new assessment while the earlier assessment remains available. The records hold stays visible throughout.

The reviewer then approves a $420,000 monitoring proposal against a $1.2 million budget. Remaining funds change from $700,000 to $280,000. A $900,000 request is refused by the budget rule. The case packet connects the funding decision to its supporting evidence and history.

## Architecture and code

| Layer | Implementation |
|---|---|
| Interface | HTML, CSS, and browser JavaScript in [public](apps/records-contracting/public/) |
| Decision rules | Pure TypeScript in [core](apps/records-contracting/src/lib/core/) |
| Backend | Eight Node.js services in [services](services/): gateway, workflow, documents, jobs, policies, audit, assistant, and worker |
| Persistence | JSON stores with revision checks, retry receipts, and recorded changes |
| Guided assistant | Deterministic tools in one [registry](apps/records-contracting/src/lib/tools/registry.mjs) |
| Extension design | Planned OpenAI evidence summaries and reviewer drafts; [AWS infrastructure](infra/) |

The [reviewer guide](docs/REVIEWER_GUIDE.md) maps each workflow to its source files and tests. [Automated checks](https://github.com/nsirivolu27/compliance-shelf/actions/workflows/verify.yml) cover application tests, service integration, TypeScript, and builds on Windows and Ubuntu.
