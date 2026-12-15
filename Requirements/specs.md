# Specs: Deal Desk Guardrails

**Workshop:** Skills That Scale: Building Salesforce Faster with Claude Code
**The exact build detail.** Names, types, messages and settings in this file are the ones to use. The business need and the acceptance checks are in `Requirements/reqs.md`.

## 1. Fields (Opportunity)

| ID | Label | API name | Type | Default | Description (required) |
|---|---|---|---|---|---|
| F1 | Discount % | `Discount_Percent__c` | Number (5 digits, 2 decimals) | none | Discount given on the deal, from 0 to 100. A value of 45 means 45%. |
| F2 | Discount Reason | `Discount_Reason__c` | Text (255) | none | Why the discount is being given. |
| F3 | Deal Desk Status | `Deal_Desk_Status__c` | Picklist | Not Required | Where the deal stands with Deal Desk. Set by the flow and the approval process, not typed in by hand. |

- **F3 picklist values:** `Not Required` (default), `Pending`, `Approved`, `Rejected`. Not restricted to admins. Not sorted alphabetically (keep this order).
- **Why Number, not Percent:** Discount % is a plain number from 0 to 100, so the formulas in this workshop compare it to 20, 40 and 60 without percent conversion.
- Every custom field needs a description (see Conventions).

## 2. Page layout

| ID | Requirement |
|---|---|
| L1 | Add a section named **Deal Desk** to the default Opportunity page layout, with the three fields. |
| L2 | **Deal Desk Status** is **read-only** on the layout. **Discount %** and **Discount Reason** are editable. |

## 3. Validation rules (Opportunity)

| ID | Rule name | Fires when | Error message | Shown on |
|---|---|---|---|---|
| V1 | `Discount_Range` | Discount % is not blank and is below 0 or above 100 | Discount % must be between 0 and 100. | Discount % |
| V2 | `Discount_Reason_Required` | Discount % is above 10 and Discount Reason is blank | Enter a Discount Reason for discounts above 10%. | Discount Reason |

- Both rules are active.
- Between 10% and 20% a reason is required, but no approval is.

## 4. Permission set

In the workshop a ready-made version is provided in `Metadata/Deal_Desk_Access.permissionset-meta.xml`. Copy it into the project exactly as it is. You deploy it in Lab 3, and the check-only deployment tells you whether it is right.

| ID | Requirement |
|---|---|
| P1 | Permission set **Deal Desk Access** (API name `Deal_Desk_Access`). No license required. |
| P2 | **Object access:** Opportunity: Read and Edit. |
| P3 | **Field access:** Discount %: Read and **Edit**. Discount Reason: Read and **Edit**. Deal Desk Status: **Read only** (no Edit). |
| P4 | Assign the permission set to **your own user**. |

- **Why a permission set:** new custom fields are not visible to non-admin users until field access is granted. This set grants it.
- **Why Deal Desk Status is read-only:** only the flow and the approval process change it. Those run as the system and are not blocked by field access.

## 5. Approval process (Opportunity)

One approval process, built in three steps. Participants build the first step directly, then write a skill (`add-approval-step`) and use it to add the other two.

| Setting | Value |
|---|---|
| Name | `Discount Approval` (API name `Discount_Approval`) |
| Object | Opportunity |
| Entry criteria | Discount % is above 20 |
| Record editability | Administrators only during approval (the default; do not change it) |
| Approver at every step | The **same approver for all three steps**: your second user (Standard User profile, Salesforce license). A new Developer Edition org has 4 full Salesforce licenses, so there is room for the approver. You create this user in the prerequisites. |
| Process state | Inactive while you add steps; **activate it after the CRO step is added** |

> **Manager, VP and CRO are step names, not different people.** All three steps go to the same approver (your second user). The steps differ by discount, not by person. The approver will receive up to three requests in a row and approves each one.

| Step | Name | Applies when | If it does not apply |
|---|---|---|---|
| 1 | Manager | Always (every record that enters the process) | n/a |
| 2 | VP | Discount % is above 40 | Go to the next step |
| 3 | CRO | Discount % is above 60 | n/a: it is the last step, so the record is approved and no "if criteria not met" setting is written |

| Action | Effect |
|---|---|
| Final approval | Set **Deal Desk Status** to `Approved` |
| Final rejection | Set **Deal Desk Status** to `Rejected` (a rejection at any step ends the process) |

**Approval metadata rules (Salesforce requires these):**

- Every `assignedApprover` block needs `<whenMultipleApprovers>FirstResponse</whenMultipleApprovers>`, even with a single approver.
- Only steps that are not the last and have entry criteria carry `<ifCriteriaNotMet>GotoNextStep</ifCriteriaNotMet>`. The last step has **no** `ifCriteriaNotMet`.
- The two final actions are workflow field updates, so the project also contains `Opportunity.workflow-meta.xml`.
- Steps can only be added while the process has **never been activated**. After the first activation you cannot add or remove steps.

## 6. Flow (Opportunity)

| Setting | Value |
|---|---|
| Name | `Submit Discount for Approval` (API name `Submit_Discount_for_Approval`) |
| Type | Record-triggered flow, **after the record is saved** |
| Runs when | A record is created or updated |
| Run only when | Every time a record is updated and meets the condition requirements (so a changed discount on an approved deal runs the flow again) |
| Condition | Discount % is new or changed, **and** is above 20, **and** Deal Desk Status is not `Pending` |
| Action 1 | Set **Deal Desk Status** to `Pending` |
| Action 2 | **Submit for Approval** for the triggering record (leave the process name blank) |

- Unrelated edits (for example Next Step) do not run the flow. Changing Discount % on an approved deal does, and sends it back through approval.
- The flow is built last, after the approval process is active, because it submits into that process.
- Claude writes this flow directly, as XML. Do not use the `automation-flow-generate` skill or any flow generator tool.

## 7. Build order

| Lab | What you do | Skills |
|---|---|---|
| 1 | Connect your org, create sample deals if the org has fewer than 8 Opportunities, ask Claude about discounts (there is no discount field and no approval history), then read `Requirements/reqs.md` and `Design/design.md` and have Claude summarize them. Nothing is built. | none |
| 2 (files only, nothing deployed) | Plan first. Fields and layout (section 1 and 2), validation rules (3), the permission set (4), the Manager step (5), then write the `add-approval-step` skill, use it to add the VP and CRO steps, and write the flow (6). | Salesforce standard skills, then your own skill |
| 3 | Check-only deploy, fix the one error, deploy, activate the process and then the flow. Claude summarizes `QA/test-scenarios.md`, sets the discounts on five of the sample deals and runs the scenarios. You approve or reject as the second user. Ask Claude to document the metadata you built. | Salesforce deploy skill, Claude |
| Stretch | Create a Deal Desk Review list view (optional). | Salesforce list view skill |

## 8. Conventions

- Deploy only to your own Developer Edition org.
- Every custom field has a description.
- Ask before running anything destructive.
- Use the API names in this file exactly.
