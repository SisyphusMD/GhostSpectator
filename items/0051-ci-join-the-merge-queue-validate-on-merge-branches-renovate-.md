# #51 ci: join the merge queue (Validate on merge branches, Renovate labels)

- Kind: pull, state: closed, by cody, created 2026-12-07T11:29:07-08:00
- Labels: none; milestone: none
- refs/pull/51/head -> main, merged: True

Closes #50

Step 1 of joining the merge queue.

- Validate also runs on pushes to `gitea-mq/**`. Its job condition is true for the push event, so it runs there and never skips; the concurrency group was already per ref.
- Renovate's patch and digest rule adds the `merge-queue` label instead of merging by itself. No rule holds a dependency back apart from the disabled ones, which open no pull requests.
- The restore step failed on the runner image (no libicu for the dotnet host), so dotnet now runs in invariant globalization mode.
- CONTRIBUTING and the changelog describe the above.

Proof: the same commit pushed to `gitea-mq/proof-50` ran `Validate / Restore + project parse (push)` and passed; the branch is deleted. Nothing publishes: the publish workflows trigger on tags and manual dispatch only.


## forgejo-actions, 2026-12-07T11:33:06-08:00

<!-- ai-review -->
**AI review** of `7370b11c16`: Clean, well-scoped CI/workflow change that extends Validate to gitea-mq branches, switches Renovate from automerge to merge-queue labels, and fixes a runner-image libicu issue needed for the restore step to pass. Docs and changelog updated; proof provided in the PR description.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
