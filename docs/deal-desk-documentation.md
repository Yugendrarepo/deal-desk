# Deal Desk Guardrails: metadata documentation

This document describes the Salesforce metadata that controls discounts on Opportunities: what each part does and why it is there. It is for admins and developers who maintain it. The business rules come from `Requirements/reqs.md` and `Requirements/specs.md`.

## Overview

Sales reps can give small discounts freely. A discount above 20% needs approval, and larger discounts need more approvals:

| Discount % | Approvals needed |
|---|---|
| 20 or less | None |
| Above 20, up to 40 | Manager |
| Above 40, up to 60 | Manager, then VP |
| Above 60 | Manager, then VP, then CRO |

When a user saves a discount:

1. The **validation rules** block the save if the discount is out of range or a required reason is missing.
2. If the discount is new or changed and is above 20, the **flow** sets Deal Desk Status to `Pending` and submits the deal.
3. The **approval process** sends the deal to each step that applies, in order.
4. When the process ends, a **field update** sets Deal Desk Status to `Approved` or `Rejected`.

Everything is built on the standard Opportunity object, with no custom object and no Apex. All file paths below start from `force-app/main/default/`.

## Names at a glance

| Item | Name |
|---|---|
| Org | Mallow (Salesforce CLI alias `ws-dev`) |
| Approver | Deal Desk Approver (`yugi1832.approver@claudeworkshop.com`) |
| Fields | Discount %, Discount Reason, Deal Desk Status |
| Layout | Opportunity Layout, Deal Desk section |
| Validation rules | `Discount_Range`, `Discount_Reason_Required` |
| Permission set | Deal Desk Access (`Deal_Desk_Access`) |
| Approval process | Discount Approval (`Discount_Approval`) |
| Flow | Submit Discount for Approval (`Submit_Discount_for_Approval`) |
| Claude Code skill | `add-approval-step`, used to add the VP and CRO steps |

## 1. Fields

Files: `objects/Opportunity/fields/`

| Field | API name | Type | What it does |
|---|---|---|---|
| Discount % | `Discount_Percent__c` | Number (5, 2) | The discount on the deal, from 0 to 100 |
| Discount Reason | `Discount_Reason__c` | Text (255) | Why the discount is being given |
| Deal Desk Status | `Deal_Desk_Status__c` | Picklist | Where the deal stands: `Not Required` (default), `Pending`, `Approved` or `Rejected` |

**Why they are built this way**

- **Discount %** drives every rule, so all the other parts read it. It is a Number rather than a Percent so that 45 means 45%, and formulas can compare it directly with 20, 40 and 60.
- **Discount Reason** gives the approver the context for the decision.
- **Deal Desk Status** shows the outcome on the deal itself, and stops the flow from submitting a deal that is already in approval. Only the flow and the approval process are meant to change it.

## 2. Page layout

File: `layouts/Opportunity-Opportunity Layout.layout-meta.xml`

**What it does:** adds a **Deal Desk** section, below Opportunity Information, to the default Opportunity layout. Discount % and Discount Reason are editable; Deal Desk Status is read-only.

**Why:** it keeps the discount, the reason and the approval status together. The status is read-only so that nobody can mark their own deal as approved.

The rest of the layout is unchanged from the org's original. Deploying a layout replaces the whole layout, so retrieve the current version before editing this file.

## 3. Validation rules

Files: `objects/Opportunity/validationRules/`. Both rules are active.

| Rule | Blocks the save when | Error message | Shown on |
|---|---|---|---|
| `Discount_Range` | Discount % is below 0 or above 100 (blank is allowed) | Discount % must be between 0 and 100. | Discount % |
| `Discount_Reason_Required` | Discount % is above 10 and Discount Reason is blank | Enter a Discount Reason for discounts above 10%. | Discount Reason |

**Why:** the range rule keeps impossible values out of the approval logic. The reason rule makes sure every deal that reaches an approver comes with an explanation. Between 10% and 20%, a reason is required but approval is not.

## 4. Permission set

File: `permissionsets/Deal_Desk_Access.permissionset-meta.xml`

**What it does:** `Deal Desk Access` gives this access:

| Item | Access |
|---|---|
| Opportunity | Read and Edit (no Create, Delete, View All or Modify All) |
| Discount % | Read and edit |
| Discount Reason | Read and edit |
| Deal Desk Status | Read only |

**Why:** deployed custom fields are not visible to users until field access is granted, and this set is the only thing that grants it. Deal Desk Status is read only because the flow and the approval process update it as the system, so they do not need a user's field access.

**Who needs it:** everyone who enters discounts, and the approver, who otherwise could not see the discount on the deal. It is assigned to the admin user and to the approver.

## 5. Approval process

File: `approvalProcesses/Opportunity.Discount_Approval.approvalProcess-meta.xml`

**What it does:** `Discount Approval` accepts Opportunities with Discount % above 20 and sends them through up to three steps:

| Step | Applies when Discount % is | If it does not apply |
|---|---|---|
| 1. Manager | Above 20 (every deal in the process) | n/a |
| 2. VP | Above 40 | Go to the next step |
| 3. CRO | Above 60 | Last step, so the deal is approved |

A rejection at any step ends the process.

**Why one process with three steps:** the approvals always run in the same order, and each band adds one step to the band below it. "Above" is strict: a 40% discount needs only the Manager, and a 60% discount does not need the CRO.

| Setting | Value | Why |
|---|---|---|
| Approver | `yugi1832.approver@claudeworkshop.com`, at all three steps | Manager, VP and CRO are step names in this build, not different people |
| When multiple approvers | First response | Set on every step, as `specs.md` requires, even with one approver |
| Who can edit during approval | Administrators only | Stops the discount changing while it is being reviewed |
| Who can submit | The Opportunity owner | The owner is responsible for the deal |
| Recall | Not allowed | Submitters cannot withdraw a request |
| After the final decision | The record is unlocked | Lets the owner change the discount, which starts a new approval |
| State | Active | |

### Field updates

File: `workflows/Opportunity.workflow-meta.xml`

| Field update | Runs on | Sets Deal Desk Status to |
|---|---|---|
| `Deal_Desk_Status_Approved` | Final approval | `Approved` |
| `Deal_Desk_Status_Rejected` | Final rejection | `Rejected` |

**Why:** an approval process changes a field through a workflow field update, so these are stored in the Opportunity workflow file.

## 6. Flow

File: `flows/Submit_Discount_for_Approval.flow-meta.xml`

**What it does:** `Submit Discount for Approval` is an active record-triggered flow. It runs after an Opportunity is created or updated, when all of these are true:

- Discount % is new or changed.
- Discount % is above 20.
- Deal Desk Status is not `Pending`.

It then sets Deal Desk Status to `Pending` and submits the Opportunity for approval.

**Why**

- **It submits automatically,** so a rep cannot forget to ask for approval.
- **It checks for a changed discount,** so unrelated edits, such as Next Step, do not start an approval.
- **It runs every time the condition is met,** so changing the discount on an approved or rejected deal to a value above 20 sends it for approval again.
- **It sets the status before submitting,** because the record is locked once it is in approval.
- **It does not name an approval process,** as the specs require. Salesforce uses the active process whose entry criteria the deal meets.
- **It has no error path,** so if the submission fails, the save fails too. A deal is never left as `Pending` without an approval request.

## 7. Maintenance notes

- **Steps are fixed.** The approval process has been activated, so steps cannot be added or removed. A different set of steps needs a new approval process.
- **Activation order.** Activate the approval process before the flow, because the flow submits into it. To switch them off, deactivate the flow first.
- **Changing the approver.** The username is written into all three steps, so update every step.
- **Changing the 20% threshold.** It is set in both the approval entry criteria and the flow condition. Change both together.

## 8. Known limits

- **Older deals have a blank status.** The `Not Required` default applies only to Opportunities created after the field was deployed. A blank status does not stop the flow.
- **Lowering a discount does not reset the status.** An approved or rejected deal that drops to 20% or less keeps its old status, because the flow does not run.
- **Administrators can change the discount during approval.** The flow skips `Pending` deals, so the change is not submitted as a new request.
- **Only the owner can submit.** If anyone else enters or changes a discount above 20, the submission is expected to fail and block the save.
- **The status picklist is not restricted.** Data loads and integrations could save a value outside the four listed.
