# AI Shield gate proof (synthetic)

Disposable test. Every file here is synthetic. No real data, accounts or money.

What it shows: a requester asks a gate to read or delete a synthetic file.
- read in `resources/`: allowed
- delete in `resources/`: needs a manager approval (GitHub Environment `manager-approval`, required reviewer) before the only write-enabled job runs
- anything outside `resources/`: denied
- direct delete attempt from the read-only job: refused by GitHub

Honest limits: the requester is a person or script, not an AI model. The approver is the same GitHub account that owns the repo. A repo admin can edit the workflow or policy, so this does not protect against an admin. It is a proof of the pattern, not a product.
