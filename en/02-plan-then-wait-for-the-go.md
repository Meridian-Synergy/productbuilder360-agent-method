# 02 · Plan, then wait for the go

## The rule
The agent presents a plan and waits for explicit agreement ("go") before implementing. A go covers the subject presented, not another repository nor a later step such as deployment.

## Why
The plan is the cheapest moment to correct a direction. It also makes the agent's work readable: the person knows what will change, and where.

## How
- Start with the whole picture: everything touched (components, data, texts, languages, documentation).
- Split into deliverable batches, each with its expected evidence.
- Say what needs a human decision: production migration, setting, deployment, spending.
- Store the plan in the ticket, not only in the conversation.

## Checkpoint to declare
`plan_agreed`: the go received (from whom, when) and the agreed plan, or its link.

## Pitfalls
- Coding "to save time" while the person reads the plan.
- Stretching a go to a deployment or another project.
- A plan without expected evidence: nobody can tell when it is done.
