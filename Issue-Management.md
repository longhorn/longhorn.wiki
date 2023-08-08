# General Issue Management

Longhorn issues will be tracked in GitHub milestones and their status will be managed by the [longhorn Sprint Zenhub board](https://github.com/longhorn/longhorn#workspaces/longhorn-sprint-59d8105b2fbdf4155c4589ef/board).

> If don't have permission to access the Longhorn Zenhub board, check with the PJM (Rebbeca)

##  New

- For any issue that has been created, it will be in the new state. The PM or Maintainers will review it and move it to the planning milestone for the following plan. 
- If it's a bug, it may be moved to the upcoming milestone, depending on its severity and impact.

##  Backlog (PM or Maintainer)

> Maintainers can assign issues to a milestone. RDs can also raise issues as a high priority, so the PM or Maintainer can help with setting the milestone.

- The PM will move an issue to the backlog state when it is planned to a milestone and has an assignee.

## Analysis and Design (RD)

- When the assignee starts working on the issue for LEP/POC, the issue should be moved to the `analysis and design` state. 

## Implement (RD)

- When the assignee starts working on the development, the issue should be moved to the `implement` state.

## Review (RD)

- After the corresponding PRs ready including the test PRs, the issue should be moved to the `review` state. Also, need to provide the wrap-up information to the ready-for-test comment in the issue like https://github.com/longhorn/longhorn/issues/4826#issuecomment-1633577799. 

## Ready for Testing (QA)

- When the issue is ready for QA testing, the assignee should move it to the `ready for testing` state, and then QA will take over to help with the following testing. 
- A QA will be assigned to help with the testing.
- The QA should review the ready-for-test comment of the issue to see if enough info has been provided and the required PRs all ready, especially test and doc PRs. If any of them is not ready, return the issue back to the `implement` state, and the assignee should continue working on it to make it ready again. 

## Testing (QA)

- The issue should be moved to the `testing` state when the QA starts testing. If the test fails, the issue should be returned to the `implement` state. 
- After testing, the QA should also review if any tests can be improved later and create corresponding tickets for that.

## Close (QA)

- After the test passes, the issue should be closed with a verification comment. If the issue doesn't require any QA e2e testing, the PM can close it directly with a reason.

# QA or DevOps Issue Management

- For QA specific issues, we use a Kanban board to track instead. https://github.com/orgs/longhorn/projects/4. 
- Regarding QA priority, ready-to-test issues will be the top priority, especially those that belong to the upcoming milestone. Otherwise, QA can organize issues in their backlog and plan the task accordingly, unless there is any priority requested by the manager.
