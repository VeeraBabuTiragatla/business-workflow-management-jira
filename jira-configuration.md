# Jira setup — implementation-ready specification (NOT yet executed)

## Starting conditions

- Existing authorised Jira access: **previously confirmed by the user-provided Work report**.
- Proposed space/project name: `Harbourline Business Services — Workflow Demonstration`.
- Suggested key: `HBS` **only if available**; actual key must be read from Jira after creation.
- Existing `VEERA — Command Centre` Jira space: **do not alter**.
- No subscription upgrade, external integrations or new agents.

## Minimum viable Jira configuration

1. Create a separate team-managed business/software space **if permitted**; otherwise stop and record the missing create permission. Do not use any existing production project.
2. Use one task or request work type with fields available in the actual plan. Jira UI terminology may say *issues*, *work items*, *projects* or *spaces*.
3. Configure statuses: **Received**, **Under Review**, **Awaiting Approval**, **In Progress**, **On Hold**, **Completed**, **Rejected**.
4. Configure only these directed transitions (add the reverse explicitly where stated):

| From | To | Action name / rule |
|---|---|---|
| Received | Under Review | Begin triage |
| Under Review | In Progress | Start work — no approval required |
| Under Review | Awaiting Approval | Request approval |
| Under Review | On Hold | Request missing information |
| On Hold | Under Review | Resume review |
| Awaiting Approval | In Progress | Approval received — **manual evidence check** |
| Awaiting Approval | Rejected | Reject — **record decision** |
| In Progress | On Hold | Pause work |
| On Hold | In Progress | Resume work if information received during delivery |
| In Progress | Completed | Close with evidence |

5. Prefer existing standard **Priority**, **Assignee**, **Description**, **Labels** and **Comments** fields rather than adding custom fields. Use a description template for the following logical fields:

```text
Scenario ID:
Request category:
Business need:
Requester (synthetic):
Approval required: Yes / No
Approver role (if required):
Expected outcome / acceptance criterion:
Requested-by date (fictional):
Missing information / exception details:
```

6. For approval-required cases, leave a timestamped comment labelled `DEMO DECISION: APPROVED` or `DEMO DECISION: REJECTED`, naming **the simulated approver role**, not impersonating real approval. A status change alone is **not** evidence of an authorised decision.
7. For escalations, add label `hbs-escalated`, set priority to High/Highest using actual available values, and comment with the reason/assigned escalation owner.
8. Apply `hbs-demo` label to all six synthetic work items. Adapt if labels are unavailable.

### Important capability boundary

The steps above specify a **manual control demonstration**. Some Jira approval features depend on product edition and plan; **do not claim a native approval gate or automatic prevention of improper transitions** unless it is genuinely configured and tested. If the exact workflow cannot be configured with current permissions, document the nearest safe supported implementation and its limitation rather than purchasing features.

## Six-case execution and expected outcomes

| Scenario | Main behaviour to demonstrate | Expected path |
|---|---|---|
| HBS-001 | Routine, no approval | Received → Under Review → In Progress → Completed |
| HBS-002 | Approval granted | Received → Under Review → Awaiting Approval → In Progress → Completed |
| HBS-003 | Approval rejected | Received → Under Review → Awaiting Approval → Rejected |
| HBS-004 | Missing data recovered | Received → Under Review → On Hold → Under Review → Awaiting Approval → In Progress → Completed |
| HBS-005 | Priority escalation | Received → Under Review → In Progress → Completed; escalation flag/comment during review |
| HBS-006 | Fulfilment blocked, then resumed | Received → Under Review → In Progress → On Hold → In Progress → Completed |

## Suggested read-only validation

- List the six actual Jira keys and map them to HBS-001…006.
- Check status history and timestamped decisions against the expected paths.
- Check that HBS-003 has no In Progress transition.
- Check escalation label/priority/owner in HBS-005.
- Check reason for hold and resume in HBS-004 and HBS-006.
- Check that the existing VEERA Command Centre configuration is unchanged.
- Capture genuine screenshots only after actions have happened.

## Example filters (adapt to actual project key)

```jql
project = HBS AND labels = hbs-demo ORDER BY created DESC
```

```jql
project = HBS AND status in ("On Hold", "Awaiting Approval") ORDER BY updated DESC
```

```jql
project = HBS AND labels = hbs-escalated ORDER BY updated DESC
```

Filter availability depends on the actual Jira space, permissions and field configuration.

## Stop conditions

Stop rather than attempting a workaround if a new isolated space cannot be created, the user lacks workflow permissions, or a proposed change would affect the existing VEERA Command Centre. Report the exact constraint and the smallest safe alternative.

**Repository may be published now as a design-phase portfolio artifact with explicit implementation-pending disclosures, as separately approved. Do not claim Jira implementation, test results or operational benefits until verified.**
