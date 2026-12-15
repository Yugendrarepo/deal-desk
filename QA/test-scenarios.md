# Test Scenarios (Deal Desk Guardrails)

**Workshop:** Skills That Scale: Building Salesforce Faster with Claude Code
**Lab 3:** after the deployment, have Claude summarize these scenarios and flag any gaps, then run them and record the results.

**These are the scenarios for the workshop.** Claude runs them against your org once the approval process and the flow are active.

## How to test

- Use the sample Opportunities from Lab 1. In Lab 3, ask Claude to pick five open deals and set Discount % to 20, 25, 45, 45 and 65, each with a reason. Each deal that enters approval is locked, so each approval scenario needs its own deal: one 45 is rejected (T6) and the other is approved (T6b). For the other values (150, -5 and 15 with no reason), try them on any Opportunity.
- Approvals are approved or rejected by the **approver user** (your second user). Do not let Claude approve for you. In Setup, Users, click **Login** next to the approver, click the bell icon, open the approval request and click Approve or Reject, then click "Log out as ...".
- After each scenario, check three things: whether the save was allowed, the **Deal Desk Status**, and the approval history on the Opportunity.

## Key scenarios

| ID | Scenario | Steps | Expected result |
|---|---|---|---|
| T1 | Discount out of range | Save an Opportunity with Discount % of 150. Then try -5. | Both saves are blocked with "Discount % must be between 0 and 100." |
| T2 | Reason required above 10% | Save with Discount % of 15 and no Discount Reason. Then add a reason and save again. | The first save is blocked with "Enter a Discount Reason for discounts above 10%." The second saves. Deal Desk Status stays `Not Required`. |
| T3 | No approval at 20% or below | Save with Discount % of 20 and a reason. | It saves. Deal Desk Status stays `Not Required`. No approval request is created. |
| T4 | Manager only | Save with Discount % of 25 and a reason. Approve as the approver. | Deal Desk Status becomes `Pending` and one approval request goes to the approver. After it is approved, the VP and CRO steps do not apply, and the status becomes `Approved`. |
| T5 | Full chain | Save with Discount % of 65 and a reason. Approve three times as the approver. | Status is `Pending`. Requests arrive in order: Manager, then VP, then CRO. After the third approval, the status becomes `Approved`. |
| T6 | Rejection | Save with Discount % of 45 and a reason. Approve the Manager step, then reject the VP step. | Status becomes `Rejected` and the process ends. The CRO step is never reached. |
| T6b | 45 approved all the way | Save a second deal with Discount % of 45 and a reason. Approve the Manager step, then approve the VP step. | Status becomes `Approved` after the VP approval. The CRO step is skipped. |

## Optional checks

| ID | Check | Expected result |
|---|---|---|
| T7 | Permission set | In Setup, open Deal Desk Access and view its field permissions. | Discount % and Discount Reason are Read and Edit. Deal Desk Status is Read only. |
| T8 | Layout | Open an Opportunity record page. | A Deal Desk section shows the three fields, with Deal Desk Status read-only. |
| T9 | Setup is complete | In Setup, check Approval Processes and Flows. | `Discount Approval` is active with three steps, and `Submit Discount for Approval` is active. |

## Record your results

Ask Claude to fill this in as it runs each scenario, or fill it in yourself.

| ID | Discount % | Result (pass or fail) | Deal Desk Status | Notes |
|---|---|---|---|---|
| T1 | | | | |
| T2 | | | | |
| T3 | | | | |
| T4 | | | | |
| T5 | | | | |
| T6 | | | | |
| T6b | | | | |

## If a scenario fails

Paste what you saw to Claude, ask it to find the cause in the metadata, fix it and redeploy, then run the scenario again. The most likely causes are the approval step criteria, the flow condition, or the process not being active.
