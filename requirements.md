# Requirements and acceptance criteria

## Business and functional requirements

| ID | Priority | Requirement | Acceptance evidence |
|---|---|---|---|
| FR-01 | Must | Every request has a unique Jira item with summary, category and description | Six distinct Jira keys and six mapped scenario IDs |
| FR-02 | Must | Each active request has an identified assignee | Assignee visible for all active test cases |
| FR-03 | Must | Requests support Received, Under Review, In Progress and Completed | Observed valid status transitions |
| FR-04 | Must | Requests can be placed On Hold with a reason and reopened for review | HBS-004 demonstrates the full round-trip |
| FR-05 | Must | Approval-required requests are routed to Awaiting Approval | HBS-002 and HBS-003 reach approval step |
| FR-06 | Must | Approval or rejection decisions include who/why/when | Timestamped decision comments in HBS-002 and HBS-003 |
| FR-07 | Must | Rejected requests do not proceed to fulfilment | HBS-003 ends Rejected without In Progress |
| FR-08 | Must | Non-approval requests can proceed from review to execution | HBS-001 uses direct route |
| FR-09 | Must | Urgent requests have a visible escalation marker and owner | HBS-005 shows priority, escalation label, comment |
| FR-10 | Must | Users can view active, on-hold, awaiting-approval and finished requests | Saved filter or demonstrable Jira query |

## Non-functional requirements

| ID | Priority | Requirement | Acceptance criterion |
|---|---|---|---|
| NFR-01 | Must | Demonstration is isolated from live VEERA work | Dedicated Jira project/space; existing Command Centre unchanged |
| NFR-02 | Must | No personal or customer data | Only synthetic identities, names and requests used |
| NFR-03 | Must | Traceability | Each scenario ID links to actual Jira key, status path and evidence |
| NFR-04 | Should | Reproducibility without paid features | A user can follow `jira-configuration.md` with available workflow permissions; otherwise the limitation is recorded |

## Decision table

| Condition | Action |
|---|---|
| Missing required information | `On Hold`, record missing details, return to `Under Review` once supplied |
| Approval required | `Awaiting Approval`, record outcome before proceeding |
| Approval rejected | `Rejected`, record reason; do not perform work |
| No approval needed | `Under Review → In Progress` with triage note |
| Urgent issue | Flag priority and escalation owner; maintain true processing state |
| Work completed | Record output or checkable closing note, then `Completed` |

## Design decisions

- **D-01:** Use one request type/issue type if possible; separate categories can be a dropdown, label or description convention.
- **D-02:** Do not depend on paid Jira-native approvals. Use clearly labelled manual decision evidence; document lack of technical gating.
- **D-03:** Escalation is an attribute and management action, not an additional status.
- **D-04:** Avoid automation until a manual six-case run establishes the workflow's correctness.
- **D-05:** Only verified behaviours should appear in public results or LinkedIn claims.

## Out of scope

Real company implementation, live client service levels, personal data, automated emails, integrations, paid plugins, AI agent autonomy, and claims of percentage productivity improvement.
