# flow-sandbox

A disposable sandbox for testing the release workflow v2: the `flow` and `flow-setup` skills, the checks and the `flow` Action. Not for real work.

## What runs here

The test story, in this order:

1. A pre-policy seed shaped like perflink-code: a release branch with its epic, labels, open PRs, and a tag `TSTv0.9` on `main`.
2. `flow-setup` brings the repo under the policy, adopting the existing release.
3. Three passes of the release story: open, issue, start, PR, merged and ship, with hotfixes, catch-ups, carry-overs and defers. Versions are `TSTv1.x`, then `TSTv2.x`, then `TSTv3.x`.

`flow-sandbox-create` runs `flow-setup`'s other path, creating the first release.

## Rules

- Everything here is test data. Issues, branches, PRs, tags and labels are made and changed by the test harness and the agent under test.
- The repo can't be reset. When a run breaks partway, the next run uses a new repo.
- Board: "Flow sandbox" (the account's project 5), shared with `flow-sandbox-create`. Never The PerfLink.
- Delete this repo when testing is done.

The test design is `release-workflow/v2/test-suite.md` in the owner's notes.
