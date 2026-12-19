<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/SkyNet

## What matters

- The tree is two Python entry points, `SkyNet.py` and `ShameDetector.py`, with `requirements.txt` as the only dependency manifest.
- The README names no command, so a change is judged on the script text it touches.

## Blocking

- A change that adds an import without listing the package in `requirements.txt`.
- A change that adds a new entry point without a line in the README naming it.

## Accepted

- The absence of a test tree and README prose is the current state, not a defect introduced by a change.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- The repository names no test command; the PR body records the exact command run and its exit code.
- A changed script is run on the data path it names, with the observed result in the PR body.
