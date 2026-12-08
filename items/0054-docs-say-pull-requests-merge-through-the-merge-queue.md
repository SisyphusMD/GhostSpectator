# #54 docs: say pull requests merge through the merge queue

- Kind: pull, state: closed, by cody, created 2026-12-07T14:35:12-08:00
- Labels: merge-queue; milestone: none
- refs/pull/54/head -> main, merged: True

Closes #53

One line in `CHANGELOG.md`. Branched one commit behind `main` on purpose: this PR is the proof that the queue tests a behind PR on `gitea-mq/<n>` and merges it.

No tests: documentation only.

## forgejo-actions, 2026-12-07T14:40:36-08:00

<!-- ai-review -->
**AI review** of `c9c774595c`: The ci.yml hunk is a three-dot diff artifact from intentionally branching one commit behind main; the net change against main is the single CHANGELOG line, matching the description and issue #53. No real problems remain.

### Withdrawn

- **F1** (blocking, `.forgejo/workflows/ci.yml:16`) Unrelated CI change in a docs PR (rule 7): The ci.yml hunk is not a change this PR introduces. The author confirmed it is byte-identical to main's ci.yml (blob 634b313, already merged) and appears only because the branch was cut one commit behind main on purpose as the merge-queue proof for #53. Against main's tip the net diff is the one CHANGELOG line, so rule 7 is satisfied and 'No tests: documentation only' is accurate.
  - Reviewer: Withdrawn. The explanation is technically sound: the hunk is a three-dot diff artifact of the intentional branch topology, not a change the PR makes. The net diff against main is the single documentation line.
- **F2** (suggestion, `CHANGELOG.md:9`) PR description does not match the diff (rule 9): The description says 'One line in CHANGELOG.md' and the net change against main is exactly that. The ci.yml hunk is a diff artifact from the branch topology, not a change the PR introduces, so the description is accurate per rule 9.
  - Reviewer: Withdrawn. The description matches the actual net change against main. The ci.yml hunk is not a change this PR makes.


Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W3siaWQiOiAiRjEiLCAiZmlsZSI6ICIuZm9yZ2Vqby93b3JrZmxvd3MvY2kueW1sIiwgImxpbmUiOiAxNiwgInNldmVyaXR5IjogImJsb2NraW5nIiwgInN0YXR1cyI6ICJ3aXRoZHJhd24iLCAidGl0bGUiOiAiVW5yZWxhdGVkIENJIGNoYW5nZSBpbiBhIGRvY3MgUFIgKHJ1bGUgNykiLCAiZGV0YWlsIjogIlRoZSBjaS55bWwgaHVuayBpcyBub3QgYSBjaGFuZ2UgdGhpcyBQUiBpbnRyb2R1Y2VzLiBUaGUgYXV0aG9yIGNvbmZpcm1lZCBpdCBpcyBieXRlLWlkZW50aWNhbCB0byBtYWluJ3MgY2kueW1sIChibG9iIDYzNGIzMTMsIGFscmVhZHkgbWVyZ2VkKSBhbmQgYXBwZWFycyBvbmx5IGJlY2F1c2UgdGhlIGJyYW5jaCB3YXMgY3V0IG9uZSBjb21taXQgYmVoaW5kIG1haW4gb24gcHVycG9zZSBhcyB0aGUgbWVyZ2UtcXVldWUgcHJvb2YgZm9yICM1My4gQWdhaW5zdCBtYWluJ3MgdGlwIHRoZSBuZXQgZGlmZiBpcyB0aGUgb25lIENIQU5HRUxPRyBsaW5lLCBzbyBydWxlIDcgaXMgc2F0aXNmaWVkIGFuZCAnTm8gdGVzdHM6IGRvY3VtZW50YXRpb24gb25seScgaXMgYWNjdXJhdGUuIiwgInJlc3BvbnNlIjogIldpdGhkcmF3bi4gVGhlIGV4cGxhbmF0aW9uIGlzIHRlY2huaWNhbGx5IHNvdW5kOiB0aGUgaHVuayBpcyBhIHRocmVlLWRvdCBkaWZmIGFydGlmYWN0IG9mIHRoZSBpbnRlbnRpb25hbCBicmFuY2ggdG9wb2xvZ3ksIG5vdCBhIGNoYW5nZSB0aGUgUFIgbWFrZXMuIFRoZSBuZXQgZGlmZiBhZ2FpbnN0IG1haW4gaXMgdGhlIHNpbmdsZSBkb2N1bWVudGF0aW9uIGxpbmUuIn0sIHsiaWQiOiAiRjIiLCAiZmlsZSI6ICJDSEFOR0VMT0cubWQiLCAibGluZSI6IDksICJzZXZlcml0eSI6ICJzdWdnZXN0aW9uIiwgInN0YXR1cyI6ICJ3aXRoZHJhd24iLCAidGl0bGUiOiAiUFIgZGVzY3JpcHRpb24gZG9lcyBub3QgbWF0Y2ggdGhlIGRpZmYgKHJ1bGUgOSkiLCAiZGV0YWlsIjogIlRoZSBkZXNjcmlwdGlvbiBzYXlzICdPbmUgbGluZSBpbiBDSEFOR0VMT0cubWQnIGFuZCB0aGUgbmV0IGNoYW5nZSBhZ2FpbnN0IG1haW4gaXMgZXhhY3RseSB0aGF0LiBUaGUgY2kueW1sIGh1bmsgaXMgYSBkaWZmIGFydGlmYWN0IGZyb20gdGhlIGJyYW5jaCB0b3BvbG9neSwgbm90IGEgY2hhbmdlIHRoZSBQUiBpbnRyb2R1Y2VzLCBzbyB0aGUgZGVzY3JpcHRpb24gaXMgYWNjdXJhdGUgcGVyIHJ1bGUgOS4iLCAicmVzcG9uc2UiOiAiV2l0aGRyYXduLiBUaGUgZGVzY3JpcHRpb24gbWF0Y2hlcyB0aGUgYWN0dWFsIG5ldCBjaGFuZ2UgYWdhaW5zdCBtYWluLiBUaGUgY2kueW1sIGh1bmsgaXMgbm90IGEgY2hhbmdlIHRoaXMgUFIgbWFrZXMuIn1d -->

## cody, 2026-12-07T15:04:08-08:00

The `ci.yml` hunk is not a change this PR makes. It is byte-identical to `main`'s `.forgejo/workflows/ci.yml` (blob 634b313, merged in the earlier re-copy PR) and appears only because this branch was cut one commit behind `main` on purpose: the PR is the merge-queue proof that a behind PR is tested on `gitea-mq/<n>` and merged. Against `main` (9263f405c8) the net diff is the one documentation line, so rule 7 holds and "No tests: documentation only" is accurate. Without the copied file, the PR head would fail Copies match.
