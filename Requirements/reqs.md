# Requirements: Deal Desk Guardrails

**Workshop:** Skills That Scale: Building Salesforce Faster with Claude Code
**Org:** your own Salesforce Developer Edition org
**Your task:** read these requirements and the design in `Design/design.md`, have Claude summarize them, then build from the exact detail in `Requirements/specs.md`.

## 1. Business scenario

Sales reps discount Opportunities. Small discounts go through freely. Discounts above 20% must be approved before the deal can move forward, with more approvers as the discount grows:

| Discount % | Approvals needed |
|---|---|
| 20 or less | None |
| Above 20, up to 40 | Manager |
| Above 40, up to 60 | Manager, then VP |
| Above 60 | Manager, then VP, then CRO |

The approvals run in sequence, as one approval process with three steps. A discount above 40 but not above 60 ends after the VP step: the CRO step does not apply.

## 2. What you are building

| # | Component | Count |
|---|---|---|
| 1 | Custom fields on the standard **Opportunity** object | 3 |
| 2 | Opportunity page layout change | 1 |
| 3 | Validation rules on Opportunity | 2 |
| 4 | Permission set (provided: you add it and check it) | 1 |
| 5 | Approval process on Opportunity, with three steps | 1 |
| 6 | Record-triggered flow on Opportunity | 1 |
| 7 | Your own skill, `add-approval-step` | 1 |

There is **no custom object**. Everything is built on the standard Opportunity object.

## 3. Acceptance checks

- [ ] The three fields exist on Opportunity, each with a description, and show in a **Deal Desk** section on the layout.
- [ ] Deal Desk Status is read-only on the layout and in the permission set; the other two fields are editable.
- [ ] A Discount % of 150 is blocked. A Discount Reason is required above 10%, so a Discount % of 15 with no reason is blocked.
- [ ] A Discount % of 20 or less saves with Deal Desk Status still `Not Required`, and no approval starts.
- [ ] A Discount % of 25 sets Deal Desk Status to `Pending` and starts the approval (Manager step only).
- [ ] A Discount % of 45 needs the Manager, then the VP, and ends `Approved` with the CRO step skipped. A Discount % of 65 needs the Manager, VP and CRO.
- [ ] A second user exists (created in the prerequisites) and is the approver at all three steps.
- [ ] Approving at the last step that applies (logged in as the second user with Login As, then the bell icon) sets Deal Desk Status to `Approved`. Rejecting sets `Rejected`.
- [ ] `Deal Desk Access` is assigned to your user.
- [ ] Claude has documented the metadata you built (fields, layout, validation rules, permission set, approval process and flow).

## 4. Out of scope

Reports, dashboards, email alerts or templates, Apex, and loading data other than the sample Opportunities Claude creates in Lab 1 and the test discounts you set on them in Lab 3.
