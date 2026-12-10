---
type: Architecture
description: How the userscript locates GitHub's header nav and injects one link.
tags: [userscript, github, dom]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

A single IIFE in `gh-my-pull-requests.user.js` (v1.0.0). No build, no dependencies, `@grant none`.

## Flow

1. `mount()` returns early if an element with id `chirag-my-pull-requests-link` exists.
2. It finds the nav: `.AppHeader-nav`, then `nav[aria-label="Global"]`, then `header nav`.
3. It clones the first `a[href]` in the nav (or its parent `li`) as a template. With no template it creates a fresh `li` and `a`.
4. It sets id, href `https://github.com/pulls`, text and title `My pull requests`, and adds class `chirag-gh-nav-button`.
5. It strips `data-hotkey`, `aria-current`, `data-selected-links` and `data-ga-click` from the clone.
6. It appends the item to the nav if the nav is a `ul`, else to the first inner `ul`, else to the nav.

`mount()` runs once, then on every DOM mutation via a `MutationObserver` on `document.documentElement` (childList, subtree). This handles GitHub client-side navigation.

## Files

- `gh-my-pull-requests.user.js` is the only script file. The catalog, README and `@updateURL` use it.
- `navigation.test.cjs` loads `gh-my-pull-requests.user.js` into `node:vm` with a strict fake DOM.
