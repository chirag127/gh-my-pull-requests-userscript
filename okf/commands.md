---
type: Reference
description: Local checks for the userscript, with output observed on 2026-12-07.
tags: [commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from the repository root. Node.js required. All checks are offline.

## Syntax check

```sh
node --check gh-my-pull-requests.user.js
```

Healthy output: nothing, exit code 0. This checks syntax only, not live behaviour.

## Test suite

```sh
node --test navigation.test.cjs
```

Observed summary on 2026-12-07:

```text
ℹ tests 47
ℹ pass 13
ℹ fail 34
```

Known issue: the tests were written for v1.0.6 (commit a194062), which reconciled owned links, restored ids and hrefs and cleaned stale wrappers. Commit 5609ec5 replaced the script with the simpler v1.0.0 logic and kept the tests. A healthy run would report `fail 0`; that needs either the v1.0.6 logic restored or the tests updated.

## Manual check

Load the script on GitHub and confirm the header button opens `https://github.com/pulls` (from AGENTS.md).
