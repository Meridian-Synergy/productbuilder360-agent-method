# 06 · Deliver with evidence

## The rule
Each delivery cites its ticket, goes through a review, and leaves a note for the person: what changes, what to do, where to click to test. Deployment waits for explicit agreement for that deployment.

## Why
The team must be able to say what shipped, why, and how it was checked, without rereading the agent's conversation.

## How
- One branch and one PR per subject and per repository; never push directly to the main branch.
- The line `Ticket: KEY-12` in the body of each PR.
- A review (person or tool) before merging, and fixing what it finds.
- A delivery note on the ticket (`delivery_note`): migration to run, new setting, point to test.
- Stop at the merge and wait for the deployment go.

## Checkpoint to declare
`reviewed`: who or which tool reviewed, and what was fixed.

## Pitfalls
- Merging a PR by an assumed number: reread the PR, merge by its branch name.
- A delivery note written for the next agent, not for the person.
- Taking a development go for a deployment go.
