# #50 Join the merge queue (step 1: tests on merge branches, Renovate labels)

- Kind: issue, state: closed, by cody, created 2026-12-07T10:56:21-08:00
- Labels: type:chore; milestone: none

This repo is joining the merge queue (step 1 of the project-rules adoption order).

Plan:
- The Validate workflow also runs on pushes to `gitea-mq/**`, with its job running there rather than skipping, and a concurrency group per ref.
- Renovate's patch and digest rule adds the `merge-queue` label instead of enabling automerge, so queued updates merge once the checks pass.
- Contributor docs and the changelog say so.

Proof: the same commit merged onto main, pushed to a `gitea-mq/proof-N` branch, with the required job passing under the push event and nothing publishing.
