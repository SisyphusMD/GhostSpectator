# #57 chore(ci): drop the workflow permissions field (Forgejo ignores it and warns on every run, #56)

- Kind: pull, state: closed, by cody, created 2026-12-29T21:27:37-08:00
- Labels: merge-queue; milestone: none
- chore/workflow-permissions -> main, merged: True

Closes #56.

Forgejo does not support `permissions` in workflows: it ignores the field and shows a warning on every run. This removes it from `build.yml`, `publish.yml`. No job changes what it does or may do.

Workflows under `.github/` are left alone, because GitHub does use the field there.

No tests: only an ignored field is removed.


## forgejo-actions, 2026-12-29T21:27:50-08:00

<!-- ai-review -->
**AI review** of `e919ad19f9`: Clean, minimal removal of the Forgejo-ignored `permissions` field from two workflow files, with a CHANGELOG entry. The change matches issue #56 exactly, the diff is small, and the `No tests:` justification is appropriate since the field had no effect under Forgejo.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
