# What the evidence establishes

Choose an observation that would fail if the suspected defect were present. Run required
project gates and check the affected user path where possible.

| Claim | Useful evidence | Remaining gap |
| --- | --- | --- |
| A saved version is retrieved | Select it after saving a different version and compare content | An authorized account alone cannot prove isolation |
| Access is restricted | Try an unrelated identity against a known existing record | A missing record can hide an authorization error |
| A tool works in the host | Observe invocation and result in the intended client | Discovery alone shows availability |
| A release is live | Compare the running identity and health with the intended release | A successful build establishes packaging |

Reuse checks while the inputs relevant to their conclusions remain valid. Recheck mutable facts
such as the current PR head or deployed version before consequential actions. Diagnose a failure
from its first relevant error before retrying.

Creating jobs, spending money, changing data or restarting services requires appropriate
authorization even during verification. Prefer synthetic fixtures and disposable environments.
For authorized operations, follow the runbook through cleanup, rollback checks and lock release.

Stop when the requested outcome and required checks are accounted for. Investigate further
only if a failed invariant, missing criterion or unexplained discrepancy could change the verdict.
Distinguish local, hosted, provider and production results. State anything still unverified.
