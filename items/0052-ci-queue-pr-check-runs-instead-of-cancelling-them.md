# #52 ci: queue PR check runs instead of cancelling them

- Kind: pull, state: closed, by cody, created 2026-12-07T13:48:38-08:00
- Labels: none; milestone: none
- refs/pull/52/head -> main, merged: True

Refs SisyphusMD/project-rules#183

Re-copy of the shared CI caller after SisyphusMD/project-rules#202: `cancel-in-progress: false` keeps PR check runs queued instead of cancelled, because Forgejo kept re-posting a cancelled run's "Has been cancelled" failure over the newer green run. Copies match requires it.

No tests: copies the shared CI caller; the shared gate's Copies match check proves the copy.


Re-run after SisyphusMD/project-rules#202 merged.

## forgejo-actions, 2026-12-07T13:57:15-08:00

<!-- ai-review -->
**AI review** of `0cf3a1f4b6`: Single-line change to `cancel-in-progress` in the CI workflow, re-copied from the shared caller after project-rules#202. The change is minimal, well-commented, correctly addresses the linked issue, and the `No tests:` justification (Copies match check validates the copy) is appropriate for a CI workflow file.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
