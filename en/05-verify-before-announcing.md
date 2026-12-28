# 05 · Verify before announcing

## The rule
The agent writes "done", "fixed" or "it works" only after checking it itself, on the real system, and it says how.

## Why
An unverified announcement costs more than a delay: the person believes it, goes to test, and loses trust when it does not work.

## How
- Run the project's full checks (lint, types, tests, build), not only today's test.
- Look at the screen when there is one: a green measurement does not say the rendering is right.
- Check where the user will be (the right environment, the right database).
- Say what was not verified rather than keeping quiet about it.

## Checkpoint to declare
`verified`: the commands run and their results, the screens looked at, the environment.

## Pitfalls
- A presence test ("the element exists") that says nothing about its size or position.
- Checking on the development database while announcing production.
- A report that assumes what it did not read.
