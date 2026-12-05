---
name: ticket-hygiene-sweep
description: Monthly read-only sweep of Linear tickets in a date window to find missing Designation labels, Categorization labels, Capitalizable labels, and points, then fill only the gaps after the user approves.
---

# Ticket hygiene sweep

Run a monthly sweep of Linear tickets. Find gaps, propose fills, and write only what the user approves. This skill owns the sweep procedure. The field rules live in `ticket-authoring` (Designation, Categorization, Capitalizable) and `ticket-pointing` (points). Follow those rules and do not restate them differently here.

## Terms

- **Designation:** the Linear label group that names the product, for example Gloo Workspace: Mission Control or Gloo Workspace: Messaging Mobile App. One per ticket.
- **Categorization:** the Linear label group for the type of work: Feature, bug, chore, Documentation, or Security. One per ticket.
- **Capitalizable:** a standalone label, not part of either group.

## Inputs

Confirm these before scanning:
- Team (for example, Mission Control).
- Date window, by completed date. For a monthly run, default to tickets completed in the previous calendar month. This matches the month-end accounting report, which counts tickets completed in the month and ignores when they were created. State the exact start and end dates back to the user before scanning. The end date is checked by hand, because the date filters are lower bounds only.
- States to include (for example, Done, Live in Prod / Done, Merged to Dev).
- The Linear project each ticket belongs to, confirmed by the user before any write.
- The person who approves writes.

## Steps

1. **Scan (read-only).** Use list_issues with the team and one state at a time. Use limit 250 and request the completedAt field. Page with the cursor until hasNextPage is false.
   - Done and Live in Prod / Done: use completedAt as the lower bound. Drop any ticket completed after the end date.
   - Merged to Dev: these tickets have no completed date. Use updatedAt as the lower bound, drop any updated after the end date, and mark the dates as approximate in the report.
2. **Check each ticket against the rules:**
   - Designation: exactly one label from the Designation group. Missing is a Gap. Two or more is a Conflict.
   - Gloo Workspace: Messaging Mobile App: only on the mobile app project. Confirm the project before proposing it.
   - Categorization: exactly one of Feature, bug, chore, Documentation, or Security. Missing is a Gap. Two or more is a Conflict.
   - Capitalizable: apply the current capitalization rubric (`references/capitalization-rubric.md` in `ticket-authoring`). Add the label only when the ticket's project is not launched. If the project is launched, do not add it. Add only if missing. Never remove it, and do not relabel other tickets when a project's launch state changes.
     - Read the project's launch state from its "Public release" milestone (list_milestones on the project). A milestone with no date means not launched. A milestone with a date means launched on that date.
     - A project with no "Public release" milestone has no known launch state. Mark its tickets as Decision and list the project so a milestone can be added.
     - Capitalization ends at the milestone date, not at ticket status. Do not use Live in Prod / Done to decide launch.
     - Compare the ticket's completed date to the milestone date. If the project has a release date and the ticket was completed on or before it, the work was pre-release and gets the label. If it was completed after, do not add it. For Merged to Dev tickets with no completed date, use the last updated date and mark it approximate.
   - Points: Fibonacci 1, 2, 3, 5, 8, from `ticket-pointing`. Missing is a Gap. Parent tickets get no points. Never overwrite an existing estimate. A parent with points is a Decision.
   - Blocks in descriptions: if a description already has an estimate or capitalization block, report it. Never add a duplicate block, and never edit the description.
3. **Sort the results.** Put each ticket and field in one list:
   - **Gap:** the field is missing and the rule gives a clear value.
   - **Conflict, value:** a field has a value that differs from the rule. Report only.
   - **Conflict, Designation:** two or more Designation labels are on one ticket. Report only.
   - **Conflict, Categorization:** two or more Categorization labels are on one ticket. Report only.
   - **Decision:** the rule does not give a clear answer. Includes parents with points and any project with no "Public release" milestone. Ask.
   - **OK:** nothing is missing.
4. **Propose.** Show one table with ticket, field, proposed value, and reason. Include any milestone changes from the Milestone upkeep section. Then list conflicts and decisions separately, each with a recommendation. Write nothing yet.
5. **Wait for an explicit yes.** Anything not approved stays unchanged. Ask about each decision item on its own.
6. **Write only approved changes.**
   - Labels: use addLabels. Never send a full label set, because it replaces every label on the ticket.
   - Points: set only the estimate, and only where it is empty.
   - Never change assignee, project, description, status, cycle, or existing labels.
7. **Read back.** Call get_issue on each written ticket. Write responses can be stale. Retry any ticket that still shows the old value, then report it if it still fails.
8. **Report.** List what was written, what was skipped, each conflict by type, the decisions still open, and any retries that failed. End with a "Released this month" list for accounting: each project whose "Public release" milestone date falls in the window, with the project name and release date.

## Milestone upkeep

The "Public release" milestone is how the sweep knows a project is launched. Keep it current in this order:

1. **Missing milestone:** for each project in the window with no "Public release" milestone, propose creating one with no date.
2. **Looks released, no date:** for each project whose status is Completed, or whose tickets are all Live in Prod / Done, and whose milestone has no date, ask the user for the actual public release date. Do not guess it from ticket dates.
3. **Date confirmed:** once the user gives the date, propose setting the milestone to it. After approval, write it with save_milestone and read it back.
4. **Effect:** from the next sweep, tickets in that project no longer get Capitalizable. Existing Capitalizable labels stay, per the rubric.

Ongoing projects on live products (for example maintenance, tech debt, and operations) never release on their own. Date their "Public release" milestone to the date the product went live, so work completed after that date is not capitalizable. New functionality in a live product gets its own project, with its own milestone.

The sweep never creates a milestone or sets a date without the user's approval. The user can also set the date directly in Linear at release, and the sweep reads it from there.

## Project status check

Run this with every sweep, for the projects of the tickets in the window. Report only. Change a project's status after the user approves.

- **Backlog, but work has started:** the project has tickets that are started or completed. Propose In Progress.
- **In Progress, but quiet:** no ticket in the project has been updated for 30 days or more. Ask whether it is paused, done, or still active.
- **All tickets done, project not Completed:** propose Completed, and ask for the public release date if the milestone has none.
- **No "Public release" milestone:** see Milestone upkeep.
- **Completed, milestone has no date:** ask the user for the release date.
- **Holding bins:** a project that says in its description that it will be deleted is not a release. Skip it and report it.

Archived projects cannot be edited by the tools. List them as Decisions with the missing field.

## Rules

- Gaps only. Never override a value someone set.
- Keep the team's terms: Designation, Categorization, Capitalizable, points.
- No em dashes in ticket text or messages.
- If a field rule is unavailable or unclear, mark those tickets as Decision. Do not guess the rule.
