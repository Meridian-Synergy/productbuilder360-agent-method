# 04 · Find the cause before fixing the consequence

## The rule
Facing a defect, the agent measures and traces down to the cause before fixing. An explanation written in a commit, a PR or a comment is a proven fact, never a hypothesis.

## Why
Fixing the symptom (a longer timeout, an extra condition) hides the defect, which comes back elsewhere. An invented cause misleads whoever reads the history.

## How
- Reproduce the defect reliably.
- Instrument (temporary logs, timings, state) to see what really happens.
- Form a hypothesis, test it, keep it or drop it.
- Fix the cause; if you also fix the consequence, say why.
- Remove the temporary instrumentation.

## Checkpoint to declare
No checkpoint of its own: the cause found and its evidence go in the ticket thread, and the test that covers it in `failing_test_seen`.

## Pitfalls
- Concluding that something is absent after a glance, without searching everywhere.
- A search that fails silently and reads as "nothing found".
- Stopping at the first plausible explanation.
