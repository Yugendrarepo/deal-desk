# Design: Deal Desk Guardrails

**Workshop:** Skills That Scale: Building Salesforce Faster with Claude Code
**The design for the workshop.** Read it in Lab 1, then build from it. The exact names and settings are in `Requirements/specs.md`. If anything here differs from `specs.md`, `specs.md` wins.

## 1. Purpose

Discounts on Opportunities need controls. Small discounts go through freely. Discounts above 20% need approval, and the number of approvers grows with the discount. Everything is built on the standard **Opportunity** object in your own Developer Edition org. There is no custom object and no Apex. In Lab 1 Claude creates sample Opportunities if your org has fewer than 8, and in Lab 3 you test on them.

## 2. Components

| # | Component | Name | Built in |
|---|---|---|---|
| 1 | Custom fields (3) | `Discount_Percent__c`, `Discount_Reason__c`, `Deal_Desk_Status__c` | Lab 2 |
| 2 | Page layout section | Deal Desk (the three fields; status read-only) | Lab 2 |
| 3 | Validation rules (2) | `Discount_Range`, `Discount_Reason_Required` | Lab 2 |
| 4 | Permission set | `Deal_Desk_Access` (provided, you add it) | Lab 2 |
| 5 | Approval process | `Discount_Approval` (Manager, VP, CRO) | Manager step by hand, VP and CRO with your skill, all in Lab 2 (files only) |
| 6 | Record-triggered flow | `Submit_Discount_for_Approval` | Lab 2 (file only) |
| 7 | Custom skill | `add-approval-step` (your own) | Written and used in Lab 2 |

## 3. Data model (Opportunity)

| Field | Type | Notes |
|---|---|---|
| Discount % | Number (5, 2) | 0 to 100. A value of 45 means 45%. |
| Discount Reason | Text (255) | Required above 10%. |
| Deal Desk Status | Picklist | `Not Required` (default), `Pending`, `Approved`, `Rejected`. Set by the flow and the approval process, never typed in. |

Every custom field has a description.

## 4. Rules

- **Range:** Discount % must be between 0 and 100 (blocked otherwise).
- **Reason:** a Discount Reason is required when Discount % is above 10.
- **Approval:** needed above 20%. Above 40% adds the VP step. Above 60% adds the CRO step. Steps run in sequence.

## 5. Approval design

One approval process with three steps, all sent to the same approver (your second user). Manager, VP and CRO are step names, not different people.

| Step | Applies when | If it does not apply |
|---|---|---|
| Manager | Always (the record entered the process) | n/a |
| VP | Discount % above 40 | Go to the next step |
| CRO | Discount % above 60 | n/a: last step, so the record is approved |

- Final approval sets Deal Desk Status to `Approved`. A rejection at any step sets `Rejected` and ends the process.
- Record editability stays at the default: only administrators can edit during approval.
- The process stays **inactive** while steps are added. You activate it in Lab 3, after the deployment.
- Salesforce needs `whenMultipleApprovers` on every approver, and the last step must have no "if criteria not met" setting. Steps cannot be added once a process has been activated.

## 6. Flow design

A record-triggered flow on Opportunity runs after save when Discount % is new or changed, is above 20, and Deal Desk Status is not `Pending`. Changing the discount on an approved deal therefore sends it back through approval. It sets the status to `Pending` and submits the record for approval. It is built **last**, and you activate it after the approval process is active.

## 7. Security

The `Deal_Desk_Access` permission set gives Opportunity Read and Edit, edit access to Discount % and Discount Reason, and **read-only** access to Deal Desk Status. It is assigned to your user. The flow and the approval process change the status as the system, so they are not blocked by field access.

## 8. Build order

1. **Lab 1:** connect your org, create sample deals if needed, ask Claude about discounts in your org, then read the requirements and this design.
2. **Lab 2 (files only, nothing deployed):** a plan first, then fields and layout, validation rules, the permission set, the first approval step by hand, the `add-approval-step` skill, the VP and CRO steps with the skill, then the flow.
3. **Lab 3:** check-only deployment, fix the error, deploy, then activate the process and the flow. Summarize the test scenarios, apply the discounts to five sample deals and run the scenarios, approve or reject as the second user. Ask Claude to document the metadata.
4. **Stretch (optional):** a Deal Desk Review list view.

## 9. Risks

| Risk | Handling |
|---|---|
| Approval metadata fails to deploy | Check the first step carefully before writing the skill. The check-only deployment in Lab 3 catches errors. Paste the error to Claude and ask for a fix. |
| Claude does not use the skill on its own | Improve the skill description. As a last resort, name the skill in the prompt. |
| Adding a step to an approval process that was activated | Salesforce does not allow it. Add all steps before the first activation. |
| Flow submits into an inactive process | Build the flow last, and activate the process before the flow. |
| New fields invisible to the approver | Grant field access through the permission set. |

## 10. Testing

Cover each discount band (20 or less, above 20, above 40, above 60), both validation rules, an approval and a rejection. A 45% deal approved at the VP step ends `Approved` with the CRO step skipped. See `test-scenarios.md` for a reference list.

## 11. Out of scope

Reports, dashboards, email alerts, Apex, and loading data other than the sample Opportunities Claude creates in Lab 1 and the test discounts you set on them in Lab 3.
