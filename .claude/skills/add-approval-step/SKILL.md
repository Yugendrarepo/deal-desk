also ---
name: add-approval-step
description: Adds one step to the Discount Approval process on Opportunity by editing its metadata file. Use whenever the user asks to add an approval step, approver or approval level (for example "add a VP step" or "CRO must approve above 60"), even if they do not name this skill.
---

# Add an approval step

Process: `force-app/main/default/approvalProcesses/Opportunity.Discount_Approval.approvalProcess-meta.xml`
Business detail: `Requirements/specs.md`, section 5.

## Inputs
- **Step name** (required), for example `VP`.
- **Approver** (required): username of an active user. Ask if it is missing or a placeholder. Never guess.
- **Minimum Discount %** (optional): the step applies only **above** this number; otherwise it is skipped. Leave it out for a step that always applies.

## Steps
1. Read the process file. List its current steps in order, with their criteria.
2. Stop and tell the user if the step name already exists, if `<active>` is `true`, or if the process was ever activated in the org. Steps cannot be added after the first activation.
3. Build the new `<approvalStep>` from the template. With no minimum, leave out `<entryCriteria>`.
4. Insert it directly after the last `</approvalStep>`. If its minimum is lower than an existing step's, ask where it belongs.
5. Fix the step that **was** last: if it has `<entryCriteria>`, add `<ifCriteriaNotMet>GotoNextStep</ifCriteriaNotMet>` right after `</entryCriteria>`. If it has none, leave it alone.
6. Run the done check, then show the user the steps in order. For several steps, repeat from step 1 for each one, in order.

## Template (based on the Manager step)
```xml
    <approvalStep>
        <allowDelegate>false</allowDelegate>
        <assignedApprover>
            <approver>
                <name>APPROVER_USERNAME</name>
                <type>user</type>
            </approver>
            <whenMultipleApprovers>FirstResponse</whenMultipleApprovers>
        </assignedApprover>
        <description>Applies when Discount % is above MINIMUM.</description>
        <entryCriteria>
            <criteriaItems>
                <field>Opportunity.Discount_Percent__c</field>
                <operation>greaterThan</operation>
                <value>MINIMUM</value>
            </criteriaItems>
        </entryCriteria>
        <label>STEP_NAME</label>
        <name>STEP_NAME</name>
        <rejectBehavior>
            <type>RejectRequest</type>
        </rejectBehavior>
    </approvalStep>
```
`<name>` allows only letters, numbers and underscores.

## Rules
- Every `assignedApprover` needs `whenMultipleApprovers` set to `FirstResponse`, even with one approver.
- Only steps that have criteria and are **not last** carry `ifCriteriaNotMet`. The last step never has it.
- Final actions are field updates in `workflows/Opportunity.workflow-meta.xml`. Do not change them, `recordEditability` or the process entry criteria.
- Keep the process inactive. Edit the file only: never deploy or activate.

## Done check
Re-read the file and confirm: it is valid XML, there is exactly one more step than before, the new step is last (or where the user asked), minimums rise from step to step, and every rule above holds. Fix any failure and check again. Say that deployment is not proven until the user runs a check-only deployment.
