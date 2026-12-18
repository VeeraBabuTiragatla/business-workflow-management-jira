# Business Workflow Management and Process Improvement

**A self-directed business analysis and Jira workflow demonstration**  
**Scenario:** Harbourline Business Services (fictional)  
**Prepared by:** Veera Babu Tiragatla  
**Proposed repository:** `business-workflow-management-jira`

> **Project status — design phase complete; Jira execution pending (18 December 2026).** Business-process analysis, planned workflow, requirements and six synthetic test scenarios are documented. Jira configuration, live work items, test results and screenshots **have not yet been implemented or verified**. This is a self-directed portfolio design exercise, **not** a real client engagement or proof of operational savings.

## Business problem

Harbourline receives internal service requests through disconnected email threads and spreadsheets. A coordinator cannot consistently identify ownership, approval decisions, missing information or the current status. Staff follow up manually and management has no comparable request-level measures.

The exercise applies business analysis techniques to a bounded improvement: a visible, repeatable request-intake and fulfilment workflow with documented exceptions.

## Business objectives

1. Give each request a single record, owner and state.
2. Separate triage from execution and ensure approvals are documented when needed.
3. Handle missing information, rejection and escalation without losing context.
4. Provide a reproducible six-case demonstration, with auditable transitions.
5. Define measurable indicators without inventing improved results.

## Deliverables

| File | Purpose | Current state |
|---|---|---|
| [process-maps.md](process-maps.md) | As-is and to-be flow diagrams | Prepared |
| [requirements.md](requirements.md) | Requirements, decisions and acceptance tests | Prepared |
| [jira-configuration.md](jira-configuration.md) | Minimal Jira setup and implementation checklist | Prepared; not executed |
| [sample-requests.csv](sample-requests.csv) | Six synthetic request scenarios | Prepared |
| [results.md](results.md) | Test protocol and evidence-based results register | Template; no pass claims |
| [evidence/](evidence/) | Evidence rules and future real screenshots | No screenshots yet |

## Proposed workflow

`Received → Under Review → [Awaiting Approval if required] → In Progress → Completed`

Exceptions: `On Hold` (missing information), `Rejected` (documented negative decision). Escalation is recorded through priority, owner, labels and a timestamped comment **rather than an invented workflow state**. A request can move to `In Progress` directly from `Under Review` if it does not require approval.

> This is a designed human-reviewed approval process. **Native Jira approval gating is not claimed**. If the eventual Jira plan supports native approvals, that is an optional enhancement, not a prerequisite.

## Key analytical artifacts

- **Current state:** fragmented inbox + spreadsheet → unclear ownership and manual follow-ups.
- **Future state:** Jira item + explicit owner and status → review, approval/exception handling and closure evidence.
- **Requirements:** traceability IDs `FR-01`–`FR-10`, `NFR-01`–`NFR-04`.
- **Test coverage:** six synthetic cases `HBS-001` through `HBS-006` (these are **scenario IDs**, not actual Jira issue keys).
- **Measurement:** cycle time, first-pass completeness, approval turnaround, exception counts and on-time completion. All actual KPI values remain **unmeasured** until execution.

## Implementation boundary

Use a new, isolated Jira demonstration space/project only. **Do not edit the existing “VEERA — Command Centre” Jira space.** Use synthetic requestors and data; no real client details, credentials or sensitive attachments. Do not purchase a Jira plan. Capture evidence only after performing the relevant action.

**Next action:** Publish these clearly labelled **design-phase artifacts** to GitHub as approved by the author. Separately, when Jira execution is available, implement the isolated workflow, test the six cases and record verified evidence in [results.md](results.md). A LinkedIn portfolio entry must describe only the phase actually completed.
