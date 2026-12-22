---
name: web-pwa
description: >-
  Progressive Web App features: manifest, service worker, caching strategy, offline, updates, installability, push notifications. Use it when you create or change any of these.
---

# Progressive Web Apps

The repository's own rules (`AGENTS.md`, `CLAUDE.md`, the linter configuration) and the code next to yours win over this skill. Read the manifest, the service worker source and the build plugin that generates it first.

## Read the source

```bash
gh api repos/mdn/content/contents/files/en-us/web/progressive_web_apps/guides --jq '.[].name'
curl -sL https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/progressive_web_apps/guides/<guide>/index.md
```

For Workbox, read the version in `package.json` and its docs at `https://developer.chrome.com/docs/workbox/`. Check browser support for each capability (push on iOS, background sync, file handling) with the Baseline check in the `web-css` skill; many are limited to some browsers.

## Decisions

- **Caching**: precache the hashed app shell. Never cache per-user API responses in a cache that users of the same device share, without a reason.
- **Updates**: decide on purpose how the app takes a new service worker: prompt for a reload, or `skipWaiting` with `clients.claim` only when old pages can work with new assets. Changing either silently can mix old HTML with new JavaScript.
- **Offline**: navigation requests that are not cached get a fallback page or state.
- **Installability**: Lighthouse has no PWA category any more (removed in 12); check it in the DevTools Application panel. Include a maskable icon.
- **Push**: ask for permission after a user action that explains why, never on page load. Handle an expired subscription on the server.

## Verify before you hand over

Build the production bundle (service workers often do not run in the dev server) and serve it. In a browser, or with Playwright:

1. Confirm the service worker is active (`navigator.serviceWorker.ready`) and that the manifest loads without errors in DevTools.
2. Go offline (`context.setOffline(true)` in Playwright) and reload the pages that must work offline.
3. Deploy a changed build over the old one and check that the update path you chose happens.

Run the repository's PWA tests if it has them. Report what ran; if no browser was available, say so.
