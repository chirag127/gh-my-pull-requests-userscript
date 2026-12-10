---
type: Decision
description: Design choices evident in the code and Git history.
tags: [decisions, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Clone a native header link.** The button copies GitHub's own nav item so it matches native styling. Tracking, hotkey and selection attributes are removed so the clone does not act like the original.
- **Fixed element id.** `chirag-my-pull-requests-link` is the dedupe guard, so repeated mutations never add a second link.
- **MutationObserver instead of navigation events.** One observer covers initial load, Turbo/pjax navigation and header re-renders.
- **No permissions.** `@grant none` and a plain link to GitHub's own `/pulls` page; no API calls.
- **Raw main as update URL.** `@updateURL` and `@downloadURL` point at raw `main`.
- **One file name.** The `.user.js` was renamed from `gh-my-pull-requests-userscript.user.js` in 5609ec5. The old byte-identical copy was removed on 2026-12-10. Its `@updateURL` and `@downloadURL` already pointed at `gh-my-pull-requests.user.js`, so installs made from the old file keep updating.
