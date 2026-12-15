# Guide: Build Your Own Skill (add-approval-step)

**Workshop:** Skills That Scale: Building Salesforce Faster with Claude Code
**Lab 2:** you build one approval step by hand, turn it into a skill, reuse the skill for the VP and CRO steps, and write the flow. Nothing is deployed until Lab 3.
**Where to type:** in Claude Code in VS Code, so no terminal is needed. The same prompts are in the portal, with Copy buttons.

## 1. What a skill is

A skill is a folder with one required file, `SKILL.md`, that tells Claude how to do one repeatable task. Claude loads it when your request matches the skill's description.

| Where it lives | What it is |
|---|---|
| `CLAUDE.md` (project root) | Short rules that are always true for the project. Optional in this workshop. |
| `.claude/skills/add-approval-step/SKILL.md` | The skill you write: a procedure for **one** repeatable task. |

**Rule of thumb:** if you would give Claude the same instructions three times, it should be a skill.

## 2. What you are building

An `add-approval-step` skill that adds **one step** to the `Discount Approval` approval process on Opportunity. You use it twice: once for the VP step and once for the CRO step. The Manager step you build by hand first, so the skill is based on something that works.

The steps and approval settings are in `Requirements/specs.md`, section 5.

## 3. Anatomy of a good skill

`SKILL.md` starts with a short header, then the instructions:

```markdown
---
name: add-approval-step
description: Add one step to the Discount Approval process on Opportunity. Use when a new approver level is needed.
---

(instructions)
```

| Part | What to put in it |
|---|---|
| **Name** | Lowercase words with dashes. Matches the folder name. |
| **Description** | One or two sentences: what it does and **when to use it**. Claude uses this to decide when to load the skill. |
| **Inputs** | What Claude needs each time: step name, approver, and the minimum Discount % for the step to apply. |
| **Steps** | Numbered, in order: read the current process, add the step in the right position, edit the process file only (never deploy), verify. |
| **Template** | One worked example of the step metadata, copied from the Manager step you built, including `whenMultipleApprovers`. Claude fills in the next ones from it. |
| **Done check** | How Claude confirms it worked: the step exists, it is in the right order, and the process still deploys. |
| **Rules** | Things not to do, for example: do not change the record editability setting, do not activate the process, and never write `ifCriteriaNotMet` on the last step. |

Keep it short, about 40 to 60 lines. Long skills are harder for Claude to follow.

## 4. Your sequence in Labs 2 and 3

| Step | Time | What you do |
|---|---|---|
| 1. Build the approval (Lab 2) | 8 min | Use prompt 1. Claude creates the approval process file with a Manager step. Nothing is deployed yet. |
| 2. Turn it into a skill (Lab 2) | 8 min | Use prompt 2. Claude writes the skill from what just worked. Compare it with section 3. |
| 3. Reuse the skill (Lab 2) | 8 min | Use prompt 3. You don't name the skill: Claude should pick it up on its own from your request. Watch it run twice. The process file now has three steps. |
| 4. Wire it up (Lab 2) | 6 min | Use prompt 4. Claude writes the flow that submits the Opportunity for approval, saved as Draft. |
| 5. Validate and deploy (Lab 3) | 14 min | Check-only deployment, fix the error, deploy, then activate the process and then the flow. |

## 5. Example prompts

**Prompt 1: build the approval**

```
Create an approval process on Opportunity called Discount Approval. It applies when Discount % is above 20. Add one step, Manager, that sends the record to <approver username> as the approver. On final approval, set Deal Desk Status to Approved. On final rejection, set it to Rejected. Leave the process inactive for now. Do not deploy anything yet. Show me the file you created.
```

**Prompt 2: turn it into a skill**

```
Create a skill called add-approval-step from what we just did. It should add one step to the Discount Approval process and take a step name, an approver and an optional minimum Discount % for the step to apply (skip the step if the discount is lower). Write its description so you use it whenever I ask to add an approval step. Include when to use it, the steps, a metadata template based on the approval we built, and a check that the step was added in the right order.
```

**Prompt 3: reuse the skill**

Ask in plain language. Do not mention the skill by name:

```
Add a VP approval step to the Discount Approval process that applies when Discount % is above 40, then add a CRO step that applies when Discount % is above 60. Use <approver username> as the approver for both. Do not deploy yet. Confirm the process file now has three steps.
```

**Prompt 4: wire it up**

```
Create a record-triggered flow on Opportunity that runs after the record is saved when Discount % is created or changed, is above 20, and Deal Desk Status is not Pending. It should set Deal Desk Status to Pending and submit the record for approval. Save it as Draft. Write the flow XML directly: do not use the automation-flow-generate skill or any flow generator tool. Do not deploy yet.
```

## 6. Tips

- **One approver for all three steps:** Manager, VP and CRO are step names, not different people. Use your second user at every step. Replace `<approver username>` in the prompts with that user's username. The steps differ by their entry criteria, not by person.
- **Reference:** ask Claude to use the `platform-metadata-api-context-get` skill for the `ApprovalProcess` metadata structure.
- **Stuck on a deploy error:** paste the error to Claude and ask it to fix and redeploy. Approval metadata is fussy, so check the first step file carefully before you build the skill. The check-only deployment in Lab 3 catches errors.
- **Automatic use:** Claude picks a skill by matching your request to the skill's description. Watch the output for the skill being used. If Claude builds the steps without it, say "Use the add-approval-step skill", then improve the skill's description so it matches next time.
- **Locking:** keep the default setting where only administrators can edit a record during approval.
- **Approval rules Salesforce enforces:** every approver needs `whenMultipleApprovers` (`FirstResponse`), even with one approver. The last step must have no `ifCriteriaNotMet`; earlier steps with criteria use `GotoNextStep`. Steps can only be added while the process has never been activated.

## 7. Check your skill

- [ ] `SKILL.md` is in `.claude/skills/add-approval-step/`.
- [ ] It has a name and a description that says when to use it.
- [ ] It lists its inputs (step name, approver, minimum Discount %).
- [ ] It has numbered steps, a template based on your Manager step, and a done check.
- [ ] It is under about 60 lines.
- [ ] Claude used the skill for the VP and CRO steps without being told its name.
- [ ] The process file has three steps: Manager, VP, CRO. You activate it after the Lab 3 deployment.

## 8. If you fall behind

Ask a facilitator for the working `add-approval-step` skill and the working flow file, and carry on from step 3.
