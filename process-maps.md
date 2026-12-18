# Process analysis: current state and proposed future state

## Scope and assumptions

The fictional organisation, **Harbourline Business Services**, receives internal business service requests. This exercise examines intake, triage, approval decisions, exception management, fulfilment and reporting—not full service desk operations or a commercial customer deployment. Assumptions are explicitly illustrative; no real interviews or operational data have been collected.

## AS-IS: assumed fragmented process

```mermaid
flowchart TD
  A[Employee emails request] --> B[Shared inbox receives email]
  B --> C{Coordinator notices request?}
  C -- Delayed --> D[Employee follows up]
  D --> B
  C -- Yes --> E[Copy details into spreadsheet]
  E --> F{Information complete?}
  F -- No --> G[Email requester for details]
  G --> B
  F -- Yes --> H[Email manager for informal decision]
  H --> I[Forward to staff]
  I --> J[Staff respond by email]
  J --> K[Manual spreadsheet update]
```

### Hypothesised weaknesses

| ID | Assumed weakness | Consequence to investigate | Future-state response |
|---|---|---|---|
| P-01 | Inbox-only intake | Unclear request ownership | One Jira work item and assignee |
| P-02 | Informal sign-off | Untraceable approval decision | Explicit approval-required rule and decision comment |
| P-03 | Unstructured missing-info follow-up | Rework and stalled requests | `On Hold` with reason and return to review |
| P-04 | Email-based urgency | Unclear escalation visibility | Priority + escalation label/comment |
| P-05 | Spreadsheet reporting after the fact | Unreliable status visibility | Workflow states and saved filters |

No numerical baseline is claimed.

## TO-BE: proposed controlled workflow

```mermaid
flowchart TD
  A[Request received] --> B[Received]
  B --> C[Under Review: owner assigned, completeness and risk checked]
  C --> D{Complete enough?}
  D -- No --> E[On Hold: explain missing information]
  E --> F[Requester supplies details]
  F --> C
  D -- Yes --> G{Approval required?}
  G -- No --> J[In Progress]
  G -- Yes --> H[Awaiting Approval]
  H --> I{Decision recorded?}
  I -- Approved --> J
  I -- Rejected --> R[Rejected: record reason]
  I -- Not yet --> H
  J --> K{Work done and evidence recorded?}
  K -- No --> J
  K -- Yes --> L[Completed]
  C --> X[Escalation flag, priority and owner update]
  X --> C
  J --> Y[Escalation flag, priority and owner update]
  Y --> J
```

### Transition decision rules

1. **Received → Under Review:** assign triage owner and record request category.
2. **Under Review → On Hold:** record exactly what is missing and who must respond.
3. **On Hold → Under Review:** resume only after the new information is available.
4. **Under Review → Awaiting Approval:** approval-required request; identify decision-maker.
5. **Awaiting Approval → In Progress:** record approver role, decision and date; manual check in the minimum demonstration.
6. **Awaiting Approval → Rejected:** record decision rationale; no fulfilment.
7. **Under Review → In Progress:** only if no approval is required; document reason.
8. **In Progress → Completed:** owner records completion evidence and closure summary.
9. **Escalation:** flag priority, assign escalation owner and comment; keep the work item in its actual processing status.

### Responsible roles

| Role | Responsibility |
|---|---|
| Requester | Describes need, provides missing information |
| Triage coordinator | Classifies, prioritises, allocates and checks completeness |
| Approver | Records approval or rejection for flagged requests |
| Delivery owner | Executes the agreed work and documents outcome |
| Process owner | Reviews exceptions, reporting and improvement opportunities |

All roles in the demonstration may be simulated by one authorised Jira user **with role-labelled comments**, so an approval is **not** presented as independent sign-off by a real manager.
