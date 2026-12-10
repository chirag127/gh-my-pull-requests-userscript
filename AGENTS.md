# gh-my-pull-requests

One userscript per repo. Root file: `gh-my-pull-requests.user.js`.

- Plain JavaScript, `@grant none`, no build step, no dependencies.
- Runs on `https://github.com/*` only.
- Keep the injected element id `chirag-my-pull-requests-link` so re-mounts never duplicate it.
- Clone GitHub's existing header link so the button matches the native navigation.
- Verify with `node --check`, then load on GitHub and check the button opens `https://github.com/pulls`.
- Bump `@version` in the script when behaviour changes; raw `main` is the update URL.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check gh-my-pull-requests.user.js` from this repository. This checks syntax, not installed or live-site behavior.
