---
name: bronson-linear-rules
description: Bronson rules for Linear tickets (issues): split a user story into issues, create an issue, file a bug, mark an issue blocked, and close an issue after the work is merged (hand it over for acceptance). Use whenever the user asks to create, write, split, update, finish, close or hand over a Linear ticket or issue, or names an issue ID like ENG-123 or BRONSON-123.
---

# Linear tickets at Bronson

This file owns how issues are written, estimated and handed over. Branch names, the PR
body and the develop/main flow come from `bronson-engineering-workflow`, `start-ticket`
and `pr-create`; where both cover a point, they say the same thing. Always use the issue's
real ID.

Use the Linear MCP tools to read and write. If a tool cannot set a field (for example estimate,
milestone or cycle), say which field and ask the user to set it in Linear.

The team document "How we use Linear at Bronson" (Engineering team, Documents tab) says the same
in one page for people.

## Our Linear

- Engineers file **new** issues in team **Engineering (ENG)**. Older issues keep their IDs (many
  are BRONSON-nnn); use the ID as it is.
- Support work (checks, data quality, coordination) is filed in team
  **Product Support (PS)**, with the project of the product it supports.
- **Initiative** = priority (P0 client commitments, P1 stretch, P2 paused, R&D, OPS). Product owns these.
- **Project** = a product. **Milestone** = a result with a target date.
  A milestone's description starts with **Done when:** and its checks.
- **Issue** = one piece of work, at most 5 points, one owner. **Cycle** = one week, starting Monday.
- Statuses: Backlog, Needs Triaged (the default for a new issue), Todo, In Progress, In Review,
  Blocked, Ready for acceptance, Done, Canceled, Duplicate.
- A merged pull request moves an ENG issue to **Ready for acceptance**. Only the person who
  accepts sets **Done**: product for product projects, the tech lead for technical (platform) projects.
- Every Friday the project lead writes a project update: "By Friday [what], checked [where], by
  [who]. Step toward [milestone]." Health: On track, At risk or Off track.

## Always

1. **Show before you write.** If you wrote the text (tickets, comments), show it in full and wait
   for one yes. If the user gave the exact change ("mark ENG-203 blocked"), just do it.
2. **Never create issues in bulk without review.** Show every proposed issue in full, including its
   Done-when checks, and create them after one yes. Drop anything the user does not confirm.
3. **One issue = one checkable result.** A decision, a question or "set up a meeting" is not an
   issue. Put it in a comment on the related issue, or tell the user to raise it with product.
4. **Search before creating.** Look for an open issue with the same result in the project.
   If one exists, show it and suggest updating it.
5. **Do not touch other people's issues** (owner, status, estimate) unless the user asks.
6. **Do not create or change** initiatives, projects, milestones, labels or cycles. Use what exists.
   If the right project or milestone is missing, say so and stop.
7. **No patient data and no secrets in Linear.** No client or patient names, birth dates or text
   from medical records: use the record set ID or test set ID. No passwords,
   keys, tokens or values from `.env` files.
8. **Plain English.** Short sentences. Many readers are not native English speakers.

## Create an issue

Input is a user story from product, or the engineer's own work.

1. Find the **project** and its **milestone**. List the project's milestones and ask which one
   this work serves. Every issue needs a milestone.
2. Split the work into issues of **at most 5 points**. Bigger: split again. Several tiny changes
   (a few minutes of attention each): put them into one issue, so they get one review and one
   acceptance.
3. For each issue fill in:
   - **Title**: the result, not the activity. "Request status shows on the case page", not "Work on case page".
   - **Description**, in this form:
     ```
     <One or two lines: why, and a link to the user story.>

     Done when:
     1. <A check anyone can repeat, in Dev.>
     2. ...            (1 to 5 checks)
     ```
   - **Estimate** in points. Points measure the owner's own attention, not the size of the change:
     setting the task for the agent, steering it, reading and checking the result, fixes after
     review, and the evidence. They do not count the agent's run time, the reviewer's time or
     waiting. Scale: 0 = a few minutes, 1 = a couple of hours, 2 = half a day, 3 = about a day,
     5 = 2–3 days. 8 means "too big, split it".
   - **The owner sets the estimate.** Ask the owner for the number; never guess it yourself. If the
     owner is not in the conversation, leave it empty; they set it at Monday planning. Unsure:
     take the larger number. Do not change it later: if the work turns out bigger, put the rest
     into a new issue with its own estimate.
   - **Research (R&D)** is time-boxed: the points are the box (5 = at most 3 days). Done when is
     the answer, decision or prototype, not a working feature.
   - **Assignee**: one person. Ask who, if the user did not say.
   - **Status**: **Todo** for agreed work. Linear's default "Needs Triaged" is for new reports.
     Needs Triaged issues do not show on the sprint planning board.
   - **Labels**: only existing labels. Use the project's label scheme where it has one.
   - **Priority**: leave empty unless the user says it is urgent or high. P0/P1 come from the
     initiative; do not repeat them in priority or labels.
   - **Cycle**: none. Issues go into the week at Monday planning. Add a cycle only if the user
     says it was agreed. ENG adds a started issue to the current cycle by itself; leave that as is.

## File a bug

- Title: what is wrong, in one line.
- Description:
  ```
  Where: <Dev or Production, page or URL>
  Steps: <1, 2, 3>
  Expected: <...>
  Actual: <...>
  Found by: <person or team>, <date>
  ```
- Label **Bug**. Status: leave **Needs Triaged**; the support owner sorts new bugs every day.
- Project and milestone: the product's project and the milestone the bug affects. Ask if unclear.
- Priority **Urgent** only if it stops work in production. Then tell the user to post it in Slack
  for the support owner and the tech lead.

## Work on an issue: branch and pull request

- Branch: `{type}/{first-name}-{KEY}-{description}`, for example
  `feature/kevin-ENG-203-request-status-on-case-page`. Do not use Linear's **Copy branch
  name**. The issue ID in the branch still links branch, PR and issue. `start-ticket` cuts
  the branch; the full rule is in `bronson-engineering-workflow`.
- Pull request: into **develop**. Title `[ENG-203] <issue title>`. One reviewer at least;
  no merge without approval. Never commit or merge to `main`: the Monday release belongs to the tech lead.
- PR description: `pr-create` writes it. Its first line under the heading is
  `Fixes ENG-203`, then what changed and how it was tested.
  `Fixes ENG-203, ENG-204` moves both issues to Ready for acceptance on merge. Use
  `Part of ENG-203` if the PR does only part of the issue; then the merge does not move it.
- Linear moves the status by itself: PR opened: In Progress. Review requested: In Review.
  Merged: Ready for acceptance.

## Close an issue: hand it over for acceptance

When the user says the work is done:

1. For code: check through GitHub that the PR is merged into **develop** and names the issue ID.
   For other work: check the deliverable the issue names.
2. Check the status is **Ready for acceptance**. If Linear set **Done** (some older teams still do
   this on merge), set it back to Ready for acceptance.
3. Read the issue and the PR for evidence that is already there. Ask only for what is missing,
   usually the Dev link and the test data. Do not claim a check you did not see pass.
   Draft one comment, one line per Done-when check:
   ```
   Evidence
   Where: <Dev URL>, test data <test set ID>
   1. <check 1>: <how it was checked, what was seen; screenshot or short video if useful>
   2. ...
   Re-run: <steps, or "steps in the PR">
   ```
4. Post it after yes. **Never set Done.** Product or the tech lead checks it in Dev and sets Done,
   or moves it back to In Progress with a comment. Then fix it, merge again, and post new evidence.
5. Something new found that is not in the Done-when checks: propose a new issue.
6. Not finished by the end of the week: do nothing. Linear moves it to the next cycle.

## Blocked, canceled, duplicate

- **Blocked**: status Blocked and one comment: `Blocked: waiting for <what> from <whom>, expected <date>.`
  Remind the user to post the same line in Slack today.
- **Canceled**: only the user's own issue, with a one-line reason in a comment.
- **Duplicate**: mark it as a duplicate of the other issue and link it.

## When Linear does not match this file

Use the live names and IDs from Linear. Keep the workflow rules above. Tell the user what does not
match so they can tell product. Do not change settings.
