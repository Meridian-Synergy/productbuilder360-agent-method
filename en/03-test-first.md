# 03 · Write the test first, and see it fail

## The rule
For new behaviour or a defect, the agent first writes the test that describes it, runs it, and sees it fail for the right reason. Then it writes the code that makes it pass.

## Why
A test that never failed proves nothing: it may pass because it looks in the wrong place. Seeing it fail, then pass, shows it really protects the behaviour.

## How
- Write the smallest test that describes the expected behaviour.
- Run it and read the failure message: it must be about the missing behaviour, not a syntax or import error.
- Write the minimal code that makes it pass, then clean up.
- For a guard added afterwards: deliberately break the right line of code, check that the guard fails, then restore the code.

## Checkpoint to declare
`failing_test_seen`: the test name and the failure message read, before the fix.

## Pitfalls
- A guard that reads text and finds its target in a comment: it passes without checking anything.
- A mock written from the hypothesis: it validates the hypothesis, not the real system.
- A test so broad it fails for a reason other than the one intended.
